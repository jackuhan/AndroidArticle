https://mp.weixin.qq.com/s/ipA9tH8XUzOFsY3hifIaew

> **导读**：一个车载服务每逢 CarService 重启就跟着消失——这不是缺陷，而是 car-lib 有意为之：没有声明能处理断开的客户端，会被直接结束。本篇拆解 `Car` 类：`createCar()` 的五个重载怎么选，断开和重连在源码里如何处理，`getCarManager()` 为什么会返回 null，以及一段可以直接照抄的推荐写法。

> 本文基于 Android 16 QPR2（android-16.0.0\_r4，VHAL V4）源码。文中 `Car.java` 指 `packages/services/Car/car-lib/src/android/car/Car.java`，`ICarImpl.java` 指 `packages/services/Car/service/src/com/android/car/ICarImpl.java`，API 可见性依据 `car-lib/api/current.txt` 与 `system-current.txt`，行号均以该 tag 为准。

***

一个车载系统服务，平时运行正常，但每当 VHAL 或 CarService 重启一次，它的进程也跟着消失。翻开 logcat，car-lib 在杀进程之前留下了一条警告（括号中的包名与类名为示例）：

```
**Car service has crashed. Client(com.example.hvac,HvacService) is not handling it.Client should use Car.createCar(..., CarServiceLifecycleListener, ...) to handle it properly.Check printed callstack to check where other version of Car.createCar() was called.Killing the client process**
```

这不是 CarService 的缺陷，而是 car-lib 有意为之的设计：如果应用在连接 CarService 时没有声明"我能处理断开"，car-lib 就认为它无法在 CarService 重启后正常工作，直接结束它的进程。

应用与 CarService 之间的一切交互，都从 `android.car.Car` 这个类开始。本篇先给出 `Car` 类的完整 API 清单，再逐组说明每个 API 的参数、返回值、线程与失败语义，最后拆解连接建立、断开重连和 Manager 创建在源码中的实现。

***

## 一、Car 类的 API 全景

`Car` 是 car-lib 的入口类，承担三件事：建立并维护与 CarService 的连接，把连接状态通知给应用，按服务名创建并缓存各个 `CarXxxManager`。它的 API 按用途可以分为六组：

**创建与连接**

- `createCar(Context)`（公开）：同步连接，可能返回 null

- `createCar(Context, Handler)`（公开）：同上，可指定 Manager 回调所在的 Handler

- `createCar(Context, Handler, long, CarServiceLifecycleListener)`（公开）：**推荐**，返回值不为 null

- `createCar(Context, ServiceConnection)`、`createCar(Context, ServiceConnection, Handler)`（公开，已废弃）：需再调用 `connect()`

- `connect()`（公开，已废弃）：发起连接或重新连接

- `disconnect()`（公开）：主动断开

**连接状态**

- `isConnected()`、`isConnecting()`（公开）：查询当前连接状态

- `CarServiceLifecycleListener`（公开）：连接状态回调接口

**获取 Manager**

- `getCarManager(String)`、`getCarManager(Class<T>)`（公开）：按服务名或类获取 Manager

**功能查询与开关**

- `isFeatureEnabled(String)`（公开）：查询某项功能是否开启

- `enableFeature(String)`、`disableFeature(String)`（SystemApi）：开关可选功能，重启后生效

- `getAllEnabledFeatures()`、`getAllPendingEnabledFeatures()`、`getAllPendingDisabledFeatures()`（SystemApi）：查询功能列表

**常量**

- 服务名常量，如 `PROPERTY_SERVICE`（公开 11 个，其余 SystemApi）：用于 `getCarManager(String)`

- `CAR_WAIT_TIMEOUT_WAIT_FOREVER`、`CAR_WAIT_TIMEOUT_DO_NOT_WAIT`（公开）：`createCar` 的等待时长

- `META_DATA_REQUIRES_CAR_FEATURE`、`META_DATA_DISTRACTION_OPTIMIZED`（公开）：应用清单中使用的 meta-data 名称

- `FEATURE_REQUEST_*`（SystemApi）：`enableFeature` / `disableFeature` 的返回码

- `PERMISSION_*`（公开或 SystemApi）：各 Manager 所需的权限名

**已废弃**

- `getCarConnectionType()`、`getCarVersion()`、`getPlatformVersion()`、`isApiVersionAtLeast()`、`isApiAndPlatformVersionAtLeast()`（公开，已废弃）：见第七节

下面逐组展开。

***

## 二、createCar：五个重载

### 2.1 参数

五个重载共用以下几类参数：

- \*\*`Context context`\*\*：创建 `Car` 的上下文。不能为 null；如果传入 `ContextWrapper`，它的 base context 也不能为 null，否则抛出 `NullPointerException`。`Car` 在断开时按 Context 类型决定客户端的结局，见第四节

- **`Handler handler`**：各 `CarXxxManager` 的事件回调在哪个线程执行。传 null 时回调到主线程。**`CarServiceLifecycleListener` 不受它影响，始终在主线程回调**

- \*\*`long waitTimeoutMs`\*\*：调用线程最多等待多久。取值见下表

- \*\*`CarServiceLifecycleListener`\*\*：连接状态回调。不能为 null

- \*\*`ServiceConnection`\*\*：旧式连接回调。已废弃

`waitTimeoutMs` 的三种取值：

- **`CAR_WAIT_TIMEOUT_WAIT_FOREVER`（-1）**：一直阻塞到 CarService 就绪；超过 5 秒仍未就绪时打印一条警告日志，然后继续等待

- **`CAR_WAIT_TIMEOUT_DO_NOT_WAIT`（0）**：完全不等待，立即返回尚未连接的 `Car` 对象

- **正数**：最多等待指定毫秒数，超时返回尚未连接的 `Car` 对象

源码注释特别提醒：在主线程上永久阻塞可能触发 ANR，需要在 CarService 重启后继续存活的应用不应在主线程使用 `WAIT_FOREVER`；等待期间线程被中断时，调用会立即返回（`Car.java:2111-2150`）。

### 2.2 各重载的行为

\*\*`createCar(Context)` / `createCar(Context, Handler)`\*\*（`Car.java:2082`、`2102`）

- 同步连接：CarService 已就绪时立即返回；未就绪时最多等待 5 秒，超时返回 **null**。

- 没有任何断开回调。CarService 重启时，car-lib 会结束 Activity 或杀掉进程（第四节）。

- 适合短生命周期、可以接受被连带结束的场景，例如执行一次查询后即退出的组件。

\*\*`createCar(Context, Handler, long, CarServiceLifecycleListener)`\*\*（`Car.java:2148`）

- 返回值标注 `@NonNull`，**永远返回 `Car` 对象**，即使在超时时间内没有连上。

- 连接状态全部通过监听器通知：就绪时回调 `ready=true`，断开时回调 `ready=false`，重新就绪后再次回调 `ready=true`。

- 有一个容易忽略的时序细节：**如果调用线程是主线程，且 CarService 在调用期间已经就绪，`onLifecycleChanged(car, true)` 会在 `createCar()` 返回之前就被调用**；否则稍后在主线程回调。因此在回调中应当使用参数 `car`，而不是等待 `createCar()` 的返回值赋给成员变量后再使用。

- 源码注释的建议是：无论返回的 `Car` 是否已连接，都把与车相关的初始化放在监听器中完成，而不要在返回后检查 `isConnected()`。

\*\*`createCar(Context, ServiceConnection[, Handler])`\*\*（`Car.java:2050`、`2067`，已废弃）

- 只构造 `Car` 对象，不发起连接，需要再调用同样已废弃的 `connect()`。

- 设备没有声明 `PackageManager.FEATURE_AUTOMOTIVE` 时返回 null（`Car.java:2186-2199`）。

- 连接状态通过 `ServiceConnection.onServiceConnected()` / `onServiceDisconnected()` 通知。

所有重载创建的 `Car`，都应在传入的 Context 释放之前调用 `disconnect()`。

**`createCar()` 有三种入口：同步方式可能返回 null 且无法感知断开，`ServiceConnection` 方式已废弃，只有带 `CarServiceLifecycleListener` 的方式能完整感知连接状态。**

***

## 三、连接状态与 disconnect

### 3.1 CarServiceLifecycleListener

```
public interface CarServiceLifecycleListener {    void onLifecycleChanged(@NonNull Car car, boolean ready);}
```

（`Car.java:1632-1644`）

- \*\*`car`\*\*：调用 `createCar()` 时与该监听器关联的 `Car` 对象

- \*\*`ready`\*\*：`true`：CarService 已就绪，可以正常访问；`false`：CarService 已崩溃或被杀，将会重启

接口文档的约定是：收到 `ready=true` 之后才能访问 CarService；收到 `ready=false` 后应停止一切访问，直到再次收到 `ready=true`。该回调**始终在主线程执行**，其中不应做耗时操作。

### 3.2 连接状态查询

`Car` 内部维护三种连接状态：`STATE_DISCONNECTED`、`STATE_CONNECTING`、`STATE_CONNECTED`（`Car.java:1665-1667`）。对外提供两个查询方法：

- \*\*`isConnected()`\*\*：已持有 CarService 的 binder（内部 `mService != null`）（`Car.java:2770`）

- \*\*`isConnecting()`\*\*：状态为 `STATE_CONNECTING`（`Car.java:2780`）

两者都只反映调用时刻的状态。CarService 随时可能重启，因此判断能否访问 CarService，应以监听器回调为准，而不是在每次调用前查询 `isConnected()`。

### 3.3 disconnect

`disconnect()`（`Car.java:2737-2746`）执行三步操作：

1. 标记"客户端主动断开"（`mClientRequestDisconnect = true`）；

2. 调用 `handleCarDisconnectLocked()`：对每个已创建的 Manager 调用 `onCarDisconnected()`，清空 Manager 缓存，置空 binder；

3. 如果之前通过 `bindService()` 绑定过 CarService，解除绑定。

需要注意三点：

- **主动断开不会回调监听器。**`ready=false` 只在 CarService 意外断开时出现。

- 主动断开之后，即使 CarService 再次注册上线，car-lib 也不会自动重新连接（`Car.java:1776-1779`）。需要重新连接时，重新调用 `createCar()`。

- `Car` 的 `finalize()` 中也会调用 `disconnect()`（`Car.java:2748-2764`），但依赖垃圾回收释放连接的时机不可控，应当在组件销毁时显式调用。

**`CarServiceLifecycleListener` 是感知连接状态的唯一可靠途径；`isConnected()` 只是瞬时快照，`disconnect()` 则是应用主动释放连接的出口，不会触发回调。**

***

## 四、连接的内部实现

### 4.1 三种入口与两套实现

三种入口背后，r4 实际保留了两套连接实现，由内部 aconfig flag `create_car_use_notifications` 切换（`Car.java:2217`、`2235`、`2694`）。flag 定义中的说明是："Optimized Car.createCar implementation using ServiceManagerHelper.registerForNotifications and binder death recipient"（`aconfig/flags.aconfig:283-287`）。这个 flag 没有对外导出，它在具体发布版本中的默认值由发布配置决定，r4 源码本身无法给出答案，因此两套实现都需要了解。

- **获取 binder**

- 新实现：先 `ServiceManager.getService("car_service")` 直接取；取不到则注册服务上线通知，用 `mLock.wait()` 等待通知唤醒

- 旧实现：`ServiceManager.getService("car_service")` 每 50ms 轮询一次，同时调用 `bindService()` 绑定 CarService

- **感知断开**

- 新实现：对 binder 调用 `linkToDeath()`，死亡时收到 `binderDied()`

- 旧实现：`bindService()` 的 `onServiceDisconnected()`

- **感知重新就绪**

- 新实现：断开后重新注册上线通知，CarService 重新 `addService` 时收到 `onRegistration()`

- 旧实现：`onServiceConnected()` 再次回调；car-lib 通过比较 binder 是否变化判断 CarService 是否重启过

- **等待方式**

- 新实现：事件驱动，无轮询

- 旧实现：固定间隔轮询，重试次数按"超时时长 ÷ 50ms"计算

新实现用到的 `ServiceManager.registerForNotifications` 是平台的 hidden API，car-lib 无法直接调用，要经过 car-builtin-lib 中的 `ServiceManagerHelper.registerForNotifications()` 转一层（`car-builtin-lib/.../os/ServiceManagerHelper.java:99`）。car-builtin-lib 是专门为 car 框架访问平台隐藏接口而设的桥接库，编译时使用 `core_platform` SDK。

三种入口在两套实现下的具体行为如下：

- **`ServiceConnection` + `connect()`**

- 新实现：`connect()` 中若已有 binder，直接在主线程通知就绪，并注册上线通知

- 旧实现：`connect()` 中调用 `bindService()`，由 `onServiceConnected()` 通知

- **同步方式**

- 新实现：`createCarInternal()`：直接取 binder，取不到则注册通知并最多等 5 秒，超时返回 null（`Car.java:2244-2285`）

- 旧实现：`createCarInternalLegacy()`：轮询 5 秒（50ms × 100 次），同时 `bindService()`，超时返回 null（`Car.java:2297-2352`）

- **生命周期监听方式**

- 新实现：同样走 `createCarInternal()`，按 `waitTimeoutMs` 等待；超时返回未连接的 `Car`，就绪后回调 `ready=true`

- 旧实现：带监听器的 `createCarInternalLegacy()`：按 `waitTimeoutMs` 轮询；`WAIT_FOREVER` 时持续轮询并每 5 秒打印警告；超时返回未连接的 `Car`（`Car.java:2354-2432`）

旧实现的同步方式中有一句值得注意的注释。即使第一次轮询就取得了 binder，它仍然要调用 `startCarService()` 发起 `bindService()`（`Car.java:2313-2316`）：

```
if (!started) {  // specialization for most common case.    // Do this to crash client when car service crashes.    car.startCarService();    return car;}
```

`bindService()` 在这里不是为了获取 binder，而是为了\*\*在 CarService 崩溃时能收到 `onServiceDisconnected()`\*\*，从而触发后文的"结束客户端"逻辑。新实现用 `linkToDeath()` 达到同样的目的。

### 4.2 两套实现的时序

以生命周期监听方式为例，CarService 尚未就绪时两套实现的时序如下：

![](assets/image_092_73d9d371096d.jpg)

**r4 保留了两套连接实现：新实现靠 ServiceManager 上线通知和 `linkToDeath` 事件驱动，旧实现靠轮询和 `bindService`；两者对外的返回语义一致，差别在等待方式和断开感知方式。**

***

## 五、断开与重连

### 5.1 意外断开时的内部处理

以新实现为例，CarService 进程死亡后，`mDeathRecipient.binderDied()` 被调用（`Car.java:1844-1861`），依次完成四步：

1. **清空功能缓存**：`mFeatures.resetCache()`，因为 CarService 重启后可选功能的开关可能变化；

2. **拆除全部 Manager**：`handleCarDisconnectLocked()` 调用 `tearDownCarManagersLocked()`，对每个已创建的 Manager 调用 `onCarDisconnected()`，然后清空缓存表 `mServiceMap`，并把 `mService` 置空（`Car.java:2717`、`3288`）；

3. **通知应用**：切到主线程调用 `notifyCarDisconnected()`；

4. **等待重新就绪**：重新注册上线通知。CarService 被 persistent 机制拉起、再次注册 `car_service` 后，`onRegistration()` 被回调，`Car` 对象重新连接，并通知应用 `ready=true`。

旧实现中，对应的入口是 `onServiceDisconnected()`，后续步骤相同。此外，`onServiceConnected()` 中有一段判断：如果新取得的 binder 与当前持有的不同，说明 CarService 已经重启过，car-lib 会先补一次 `onServiceDisconnected()`，再按新连接处理（`Car.java:1797-1808`）。

第 2 步决定了一个重要的使用约束：**CarService 重启后，应用手中所有旧的 Manager 对象都已失效，不能继续使用，必须在重新就绪后重新调用 `getCarManager()` 获取。**

### 5.2 客户端的三种结局

第 3 步的 `notifyCarDisconnected()` 按创建 `Car` 时传入的参数，分三种情况处理（`Car.java:2575-2586`、`3039-3067`）：

![](assets/image_093_43762f2aef3e.jpg)

两个监听器都没有传入时，`Car` 的构造函数会保存一份创建时的调用栈（`Car.java:2650-2655`），杀进程前把它连同开篇那条警告一起打印出来，方便开发者定位是哪一处 `createCar()` 没有传监听器。也就是说，**同步方式 `createCar(Context)` 创建的 `Car`，在 CarService 重启时必然导致 Activity 被结束或进程被杀**。

### 5.3 推荐写法

需要长期运行、并在 CarService 重启后继续工作的系统应用和服务，应使用生命周期监听方式，并在组件销毁时主动断开：

```
public class HvacService extends Service {    private Car mCar;    private CarPropertyManager mPropertyManager;    @Override    public void onCreate() {        super.onCreate();        mCar = Car.createCar(this, /* handler= */ null,                Car.CAR_WAIT_TIMEOUT_DO_NOT_WAIT, this::onCarLifecycleChanged);    }    // 始终在主线程回调；可能在 createCar() 返回之前就被调用，因此使用参数 car    private void onCarLifecycleChanged(Car car, boolean ready) {        if (ready) {            // 首次就绪与 CarService 重启后的再次就绪走同一处逻辑            mPropertyManager = car.getCarManager(CarPropertyManager.class);            if (mPropertyManager != null) {                subscribeProperties(mPropertyManager);            }        } else {            // 意外断开：旧 Manager 已失效，清理与它相关的全部状态            mPropertyManager = null;        }    }    @Override    public void onDestroy() {        if (mCar != null) {            mCar.disconnect();   // 主动断开，不会回调 ready=false            mCar = null;        }        super.onDestroy();    }}
```

这里选择 `CAR_WAIT_TIMEOUT_DO_NOT_WAIT`，是为了不在主线程上阻塞。

**CarService 意外断开时，car-lib 会拆除所有 Manager 并按创建方式通知应用；没有传入监听器的客户端会被结束 Activity 或杀掉进程，传入了监听器的客户端须在 `ready=true` 时重新获取 Manager。**

***

## 六、getCarManager：从服务名到 Manager

### 6.1 两个重载

- \*\*`@Nullable Object getCarManager(String serviceName)`\*\*（`Car.java:2808`）：按服务名获取，需要强制类型转换

- \*\*`@Nullable <T> T getCarManager(Class<T> serviceClass)`\*\*（`Car.java:2853`）：按 Manager 类获取，无需类型转换

按类获取时，car-lib 先在静态表 `CAR_SERVICE_NAMES` 中把类反查为服务名，再调用按服务名的版本。两个方法都会发起跨进程调用，**获取 `CarAudioManager` 时，如果 CarService 仍在启动早期，调用可能阻塞到音频服务初始化完成**，源码注释对此专门做了提醒，因此不宜在主线程的关键路径上首次获取它。

每个 Manager 的事件回调在哪个线程执行，由 `createCar()` 时传入的 `handler` 决定。

### 6.2 客户端：懒加载与缓存

按服务名获取的流程：

1. `mService` 为 null（尚未连接或已断开）时，直接返回 null；

2. 先查缓存 `mServiceMap`，命中则直接返回，同一个 `Car` 对象对同一服务只创建一个 Manager；

3. 未命中则跨进程调用 `ICar.getCarService(serviceName)`，向 CarService 请求该服务的 binder，取不到时返回 null；

4. 调用 `createCarManagerLocked()`，按服务名构造 Manager 并放入缓存。

`createCarManagerLocked()`（`Car.java:3095-3244`）是一个 `switch` 分发表，r4 中有 37 个 `case`，例如 `PROPERTY_SERVICE` 对应 `new CarPropertyManager(...)`，`POWER_SERVICE` 对应 `new CarPowerManager(...)`。`default` 分支有两层特殊处理：先按 aconfig flag 判断是否为显示兼容或属性模拟这两个受 flag 控制的服务；都不是时，再调用 `ICar.getCarManagerClassForFeature()` 向 CarService 查询 Manager 的类名，通过反射构造（`Car.java:3212-3250`）。反射这条路是留给实验特性的扩展点，正式服务都在 `case` 中显式创建。

所有 Manager 都继承自 `CarManagerBase`（`CarManagerBase.java:39`），它持有所属的 `Car`，并要求子类实现 `onCarDisconnected()`，用于在断开时清理自身状态（`CarManagerBase.java:91`）。

### 6.3 服务端：ICarImpl.getCarService

请求到达 CarService 后，由 `ICarImpl.getCarService()` 处理（`ICarImpl.java:655` 起）。它在返回 binder 之前有三道检查：

- **功能开关**：第一行就是 `if (!mFeatureController.isFeatureEnabled(serviceName)) return null;`。可选功能未开启时，客户端得到的是 null，而不是异常。

- **部分服务的权限检查**：诊断、导航状态、旧版仪表、VMS、测试、存储监控、驾驶状态等服务，在这里先检查调用方权限，不满足则抛出 `SecurityException`；其余服务的权限检查推迟到调用具体方法时进行。

- **音频服务的初始化等待**：`CarAudioService` 的初始化是异步的，请求 `AUDIO_SERVICE` 时最多等待 10 秒，仍未完成则返回 null。

![](assets/image_094_68f863169980.jpg)

### 6.4 getCarManager 返回 null 的原因

原因

位置

`Car`

 尚未连接，或已断开且还未重新就绪

客户端，`mService == null`

按类获取时，该类不在 `CAR_SERVICE_NAMES` 中

客户端

该服务对应的可选功能未开启

服务端，`CarFeatureController`

请求音频服务时，`CarAudioService` 10 秒内未完成初始化

服务端

服务名无法匹配任何 Manager

客户端，`createCarManagerLocked()`

权限不足时抛出的是 `SecurityException`，不是返回 null。

**`getCarManager()` 在客户端按服务名懒加载并缓存 Manager，在服务端经过功能开关、权限和初始化三道检查；返回 null 最常见的原因是尚未连接或功能未开启。**

***

## 七、功能查询、异常处理与废弃 API

### 7.1 功能查询与开关

车上的功能分为必选和可选两类，可选功能是否开启因车型而异。`Car` 提供了查询和开关功能的 API：

- \*\*`boolean isFeatureEnabled(String featureName)`\*\*（公开）：必选功能始终返回 `true`；可选功能按实际配置返回；未连接时返回 `false`

- **`int enableFeature(String)` / `int disableFeature(String)`**（SystemApi，需要 `PERMISSION_CONTROL_CAR_FEATURES`）：开启或关闭可选功能，**重启后生效**；返回 `FEATURE_REQUEST_*`

- \*\*`List<String> getAllEnabledFeatures()`\*\*（同上）：当前已开启的全部功能，包括必选、可选和实验功能

- \*\*`List<String> getAllPendingEnabledFeatures()` / `getAllPendingDisabledFeatures()`\*\*（同上）：已请求、等待重启生效的变更

`enableFeature` / `disableFeature` 的返回码（`Car.java:1684-1703`）：

常量

值

含义

`FEATURE_REQUEST_SUCCESS`

0

请求成功，重启后生效

`FEATURE_REQUEST_ALREADY_IN_THE_STATE`

1

已经是目标状态，无需重启

`FEATURE_REQUEST_MANDATORY`

2

必选功能，不能开关

`FEATURE_REQUEST_NOT_EXISTING`

3

功能不存在；未连接时也返回此值

`isFeatureEnabled()` 的结果会被缓存在 car-lib 的 `CarFeatures` 中，每个功能只向 CarService 查询一次（`CarFeatures.java`）；CarService 重启时缓存被清空，重新查询。使用可选功能对应的 Manager 之前，应当先用它确认功能已开启，而不是直接依赖 `getCarManager()` 返回 null 来判断。

应用还可以在清单中声明自己依赖哪些可选功能，供启动器、应用商店等在不支持该功能的车型上过滤应用：

```
<application ...>    <meta-data android:name="requires-car-feature" android:value="diagnostic" /></application>
```

`android:name` 即常量 `Car.META_DATA_REQUIRES_CAR_FEATURE` 的值（`Car.java:225-239`），必选功能无需声明。同组的另一个常量 `META_DATA_DISTRACTION_OPTIMIZED`（值为 `"distractionOptimized"`）用于在 Activity 上声明"不分散驾驶员注意力"，与行驶中的界面限制相关。

### 7.2 跨进程异常的处理

Manager 调用 CarService 时发生的 `RemoteException`，统一交给 `Car.handleRemoteExceptionFromCarService()` 处理（`Car.java:3030-3037`），所有 Manager 通过基类 `CarManagerBase` 调用它：

- \*\*`TransactionTooLargeException`\*\*：转换为 `CarTransactionException` 抛给应用。它继承自 `UnsupportedOperationException`，通常意味着单次传输的数据超过了 binder 缓冲区上限

- \*\*其他 `RemoteException`\*\*：视为 CarService 已崩溃，只打印日志，Manager 方法返回默认值（例如 null、false 或空列表）

也就是说，**CarService 崩溃期间调用 Manager 方法，通常不会抛出异常，而是得到一个默认返回值**；应用需要结合 `ready=false` 回调来判断这类返回值是否可信。静态版本 `handleRemoteExceptionFromCarService(Service, RemoteException)` 在同样的情况下还会调用 `service.stopSelf()`（`Car.java:3079-3092`）。

### 7.3 已废弃的 API 与替代

- \*\*`createCar(Context, ServiceConnection[, Handler])`、`connect()`\*\*：`createCar(Context, Handler, long, CarServiceLifecycleListener)`

- \*\*`getCarConnectionType()`、`CONNECTION_TYPE_EMBEDDED`\*\*：无需替代：car-lib 直接返回固定值 `CONNECTION_TYPE_EMBEDDED`，不经过 binder

- \*\*`getCarVersion()`、`getPlatformVersion()`\*\*：注释直接指向 `android.os.Build.VERSION.SDK_INT`（`Car.java:1955、1971`）

- **`isApiVersionAtLeast()`、`isApiAndPlatformVersionAtLeast()`、`API_VERSION_MAJOR_INT` 等**：注释指向 `getCarVersion()` 系列（`Car.java:135-150、1980-2015`），而后者本身也已废弃，实际同样以 `SDK_INT` 判断

- **服务名 `SENSOR_SERVICE`、`CABIN_SERVICE`、`HVAC_SERVICE`、`VENDOR_EXTENSION_SERVICE` 及对应 Manager**：`PROPERTY_SERVICE` 与 `CarPropertyManager`；服务端这些名字返回的就是同一个 `CarPropertyService`

版本 API 被废弃的背景是：Android 13 引入 car framework mainline 模块后，设计上 Car API 可以独立于平台升级，"Car API 版本"与"平台版本"曾被分开表示。r4 中这组 API 全部废弃：有的直接指向 `SDK_INT`，有的指向同样已废弃的 `getCarVersion()`，最终都归到 `SDK_INT`。

***

## 八、ICar.aidl：应用与 CarService 的总接口

`Car` 调用的 `getCarService()`、`isFeatureEnabled()` 等方法，定义在 `ICar.aidl` 中。这是应用与 CarService 之间的总接口，r4 中共有 10 个方法（`car-lib/src/android/car/ICar.aidl:30-46`）：

id

方法

对应的 Car API

0

`setSystemServerConnections()`

仅供 system\_server

11

`getCarService()`

`getCarManager()`

12

`getCarConnectionType()`

已废弃

13

`isFeatureEnabled()`

同名方法

14

`enableFeature()`

同名方法

15

`disableFeature()`

同名方法

16

`getAllEnabledFeatures()`

同名方法

17

`getAllPendingDisabledFeatures()`

同名方法

18

`getAllPendingEnabledFeatures()`

同名方法

19

`getCarManagerClassForFeature()`

`getCarManager()`

 的反射分支

transaction id 从 0 直接跳到 11，是这个接口最值得注意的地方。0 号方法专供 system\_server 建立双向连接，源码注释写明其余方法"used for Apps to CarService communication"；1 到 10 号在历史版本中被使用过，方法删除后编号被保留，不再分配给新方法。因为 car-lib 编译进应用，应用携带的 car-lib 版本可能与车机上的 CarService 版本不同，**显式固定 transaction id，保证了旧版本应用调用新版本 CarService 时，同一个编号始终对应同一个方法**。

`ICar` 只负责"找到服务"。获得具体服务的 binder 之后，应用与该服务之间的交互走各自的 AIDL 接口，例如 `CarPropertyManager` 背后的 `ICarProperty`。

***

## 结语：连接层检查清单

- **用哪个入口**：需要长期运行的组件，使用带 `CarServiceLifecycleListener` 的 `createCar()`；不再使用 `ServiceConnection` 方式

- **是否阻塞**：在主线程调用时，`waitTimeoutMs` 使用 `CAR_WAIT_TIMEOUT_DO_NOT_WAIT`，以回调获知就绪

- **回调中用哪个对象**：使用回调参数 `car`；回调可能在 `createCar()` 返回之前发生

- **断开处理**：`ready=false` 时清理与旧 Manager 相关的全部状态；Manager 返回的默认值在此期间不可信

- **Manager 生命周期**：不跨越一次重启缓存 Manager；`ready=true` 时重新获取，并重新订阅

- **可选功能**：先用 `isFeatureEnabled()` 确认；应用依赖的可选功能在清单中用 `requires-car-feature` 声明

- **返回值与异常**：`getCarManager()` 的结果做 null 判断；权限不足抛 `SecurityException`，传输数据过大抛 `CarTransactionException`

- **释放**：组件销毁时调用 `disconnect()`，不依赖 `finalize()`

- **版本判断**：使用 `Build.VERSION.SDK_INT`，不再使用 `Car` 的版本 API

获得 Manager 之后，应用就可以读写车辆状态了。后续篇目将沿着车控信号这条主线，从车属性的数据模型开始，逐个拆解 `CarPropertyManager` 的接口。

***

## 参考资料

- Car（developer.android.com）：`Car` 类的公开 API 说明

- Car Framework Core（Google Automotive Partner Bootcamp 2024）：`Car.createCar` 的同步与异步用法、CarService 崩溃后的客户端处理

- Car service feature control：必选与可选功能

- AOSP 源码（`android-16.0.0_r4`）：Car.java、CarManagerBase.java、ICar.aidl、ICarImpl.java、car-lib/api

***

如果觉得有帮助，欢迎点赞、在看、转发三连。

***

**系列导航**：《车载 Android 车控软件栈》从 CarService 全景出发，沿应用 → car-lib → CarService → VHAL 这条链路逐层拆解 Android Automotive 的车控框架；另一个系列《车载 Camera 软件栈》讲应用层如何获取摄像头画面。公众号点「合集」看全部。
