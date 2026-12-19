原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493992&idx=1&sn=f0c4352e3c29ef38a6d8eccf8f0a4814&chksm=c1366a3b215c4a856c190500e6dd0bf0bb7914c4e43568f991898e866bfac5e339842b74d562

# CarService3：CarService 挂了会怎样：AAOS 服务异常恢复机制

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-27 08:00

![封面图](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_18.jpg)


一、CarService 有多重要

在 AAOS（Android Automotive OS）中，CarService 是整车能力的单点入口。App 并不直接操作车辆总线，而是通过 car-lib 的 Car 与 CarPropertyManager 调用 CarService，后者再经 VHAL（Vehicle HAL）访问 CAN / LIN / Automotive Ethernet 上的 ECU。理解它有多重要，先要看它撑起的是哪一层能力。

### 一个进程撑起整车能力

CarService 运行在独立的 com.android.car 进程，以高权限兑现所有 Car API：权限校验在服务端完成，业务逻辑也集中在服务端。它把底层车辆属性加工成 CarPropertyService、CarPowerManagementService、CarAudioService 等一组服务，再通过 ICar 暴露给上层。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_01.png)

图 1　CarService 在 AAOS 中的位置表 1　CarService 内聚合的主要车辆服务

| 核心服务 | 职责 | 客户端 Manager |
| --- | --- | --- |
| CarPropertyService | 属性读写与订阅分发 | CarPropertyManager |
| CarPowerManagementService | 电源状态与关机流程 | CarPowerManager |
| CarAudioService | 音频焦点与音量组 | CarAudioManager |
| CarPackageManagerService | 车载应用权限与安装 | CarPackageManager |

### 为什么必须是独立进程

把车辆能力放在独立进程有三重收益：一是故障隔离，某个车辆服务的空指针不应拖垮 AMS 与 WMS；二是权限集中，涉及车速、车门、空调的调用统一在一个 UID 下鉴权；三是生命周期独立，可以单独 kill 并重启 com.android.car，而不必重启整个 framework。

```
Car car = Car.createCar(context);
CarPropertyManager mgr =
    (CarPropertyManager) car.getCarManager(
        Car.PROPERTY_SERVICE);
int v = mgr.getProperty(
    VehiclePropertyIds.PERF_VEHICLE_SPEED,
    VehicleAreaType.VEHICLE_AREA_TYPE_GLOBAL);
```

## 二、它挂了会发生什么

### 影响面分三层

CarService 崩溃不会让车辆失控：执行器状态由 ECU 保持，方向盘和制动不依赖 Android。真正受影响的是 Android 侧对车辆状态的“可见性”与“控制通路”：HMI 上的车速、空调面板、Cluster 读数会停滞或清空。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_02.png)

图 2　CarService 崩溃的影响面表 2　崩溃影响的三层表现

| 层面 | 典型表现 | 能否自恢复 |
| --- | --- | --- |
| 界面与交互 | HMI 黑屏、空调面板无响应、Cluster 停滞 | 随服务重启恢复 |
| 车辆功能 | PERF_VEHICLE_SPEED 读数丢失、HVAC 设置失效 | 重连 VHAL 后恢复 |
| 系统层面 | 客户端被 kill、Car 实例失效、可能触发重启 | 需客户端重建 |

### 默认行为：客户端一起死

AOSP 的默认策略是：CarService 重启时，所有客户端进程一起被结束。因为无法保证应用能在服务重启后正确工作，系统选择“全部重来”。这对行驶中的导航应用是糟糕的体验，但换来了状态一致性。

```
adb shell ps -A | grep com.android.car
adb logcat -s CarService:V VehicleHal:V CarServiceHelperService:V
adb shell dumpsys activity service com.android.car
# 典型崩溃日志
E AndroidRuntime: FATAL EXCEPTION: main
E AndroidRuntime: Process: com.android.car
E AndroidRuntime: java.lang.NullPointerException
```

## 三、服务架构总览

### 从应用到硬件的五层

整条车控链路跨越五层：App 进程、system_server 进程、com.android.car 进程、VHAL 进程、硬件 ECU。每层之间都是 binder IPC，任何一层的死亡都会向上传导。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_03.png)

图 3　AAOS 服务架构全景表 3　五层架构与进程边界

| 层次 | 进程 | 关键组件 |
| --- | --- | --- |
| 应用 | App 进程 | Car、CarPropertyManager、car-lib |
| 桥接与守护 | system_server | CarServiceHelperService、Watchdog、AMS |
| 车辆服务 | com.android.car | ICarImpl、CarPropertyService、VehicleHal |
| 硬件抽象 | VHAL 进程 | IVehicle、DefaultVehicleHal、IVehicleHardware |
| 车辆网络 | ECU | CAN、LIN、Automotive Ethernet |

### 三条 binder 边界

App 与 CarService 之间是 ICar / ICarProperty；CarService 与 VHAL 之间是 IVehicle 与 IVehicleCallback；VHAL 以下通过 socket 或 PCIe 与 MCU 通信，最终把报文送上物理总线。理解这三条边界，才能定位死亡发生在哪一段。

```
adb shell service list | grep car
adb shell dumpsys car
adb shell dumpsys activity service com.android.car
adb shell ps -A | grep -E "car|vehicle"
```

## 四、SystemServer 与守护

### Helper 只做桥接与重启

CarService 并不像普通 App 那样由 AMS 调度启动。system_server 在启动阶段构造 CarServiceHelperService，把它作为桥接服务发布，然后由它主动 bindServiceAsUser 拉起 com.android.car。Helper 不做任何车载业务逻辑，只在 CarService 崩溃时负责重新拉起。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_04.png)

### 图 4　SystemServer 启动与守护 CarService启动时序

启动顺序是：构造 Helper、注册 car_service_helper、绑定 com.android.car、建立 ICarServiceHelper 通道、顺序初始化各 CarXXXService，最后向 ServiceManager 注册并进入 ready。任一步失败，CarService 都无法就绪。

```
CarServiceHelperService helper =
    new CarServiceHelperService(context);
ServiceManager.addService(
    "car_service_helper", helper.asBinder());
Intent i = new Intent()
    .setPackage("com.android.car");
context.bindServiceAsUser(i, conn,
    Context.BIND_AUTO_CREATE, UserHandle.SYSTEM);
```

表 4　CarService 启动的关键环节

| 环节 | 执行者 | 产物 |
| --- | --- | --- |
| 构造 Helper | SystemServer | CarServiceHelperService 实例 |
| 发布桥接服务 | ServiceManager | car_service_helper |
| 拉起车服进程 | Helper | com.android.car 进程 |
| 初始化服务 | ICarImpl | CarPropertyService 等 ready |

## 五、Watchdog 监控机制

### 心跳与超时判定

Watchdog 是 system_server 内一个名为 watchdog 的线程，默认每 60 秒检查一次它监控的线程与 Monitor。阻塞超过 30 秒会打印各线程栈，超过 60 秒判定为 hang，随后 kill system_server，触发 zygote 自杀并由 init 重启，表现为 framework 重启。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_05.png)

图 5　Watchdog 监控机制表 5　Watchdog 的两种监控方式

| 注册方式 | 监控对象 | 超时含义 |
| --- | --- | --- |
| addThread | Handler 线程 | 消息处理阻塞超过 60s |
| addMonitor | Watchdog.Monitor | 拿不到锁，疑似死锁 |

### addThread 与 addMonitor

addThread 用于监测 Handler 线程；addMonitor 用于监测实现了 Watchdog.Monitor 的服务，monitor() 通常只做一次加锁尝试。二者都以 DEFAULT_TIMEOUT 即 60 秒为默认阈值。

```
Watchdog.getInstance().addThread(
    mHandler, "CarService", 60_000L);
Watchdog.getInstance().addMonitor(this);
 
public void monitor() {
    synchronized (mLock) { }
}
```

## 六、崩溃检测与重启

### 死亡感知的两条路径

重启由两条路径触发：一是 CarService 进程退出后，binder 代理收到死亡通知；二是 VHAL 崩溃后，CarService 主动结束自己并被 Helper 重新拉起。两条路径最终都落到 Helper 的重新绑定逻辑。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_06.png)

### 图 6　崩溃检测与重启流程死亡代理的真实用法

AIDL 客户端通过 IBinder.linkToDeath 注册 DeathRecipient，进程死亡时 binderDied 被调用。注意死亡通知只表示“对端已死”，不能在此线程做耗时操作，应切到自己的 Handler。

```
IBinder b = iCar.asBinder();
b.linkToDeath(new IBinder.DeathRecipient() {
    @Override public void binderDied() {
        mHandler.post(() -> onCarDisconnected());
    }
}, 0);
```

表 6　崩溃重启各阶段的责任方

| 阶段 | 触发者 | 动作 |
| --- | --- | --- |
| 进程退出 | 内核 / ART | 抛 FATAL EXCEPTION |
| 感知 | binder death | binderDied / onCarServiceCrash |
| 重启 | CarServiceHelperService | 重新 bindServiceAsUser |
| 恢复 | CarService | 重连 VHAL、属性重放 |

## 七、服务依赖与级联影响

### ICarImpl 的依赖树

ICarImpl 实现 ICar.aidl，向下聚合一组 CarXXXService。属性路径是 CarPropertyService → PropertyHalService → VehicleHal → AidlVehicleStub → IVehicle。依赖树上的任一环失效，都会向上传导为上层能力缺失。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_07.png)

### 图 7　CarService 服务依赖关系级联路径

VHAL 崩溃会让 CarService 结束并重启；PropertyHalService 异常会让所有属性读写失败；CarPowerManagementService 异常会导致电源状态无法分发。级联是“自下而上”的，因此排查也要自下而上。

```
IBinder b = iCar.getCarService(
    Car.PROPERTY_SERVICE);
ICarProperty prop =
    ICarProperty.Stub.asInterface(b);
ICarPropertyEventListener cb =
    new EventListener();
prop.registerCallback(cb);
```

表 7　依赖层失效与恢复路径

| 失效层 | 上层表现 | 恢复路径 |
| --- | --- | --- |
| VHAL | CarService 结束并重启 | HAL 重启后重连并重放 |
| PropertyHalService | 全部属性读写失败 | 重启 com.android.car |
| CarPowerManagementService | 电源状态不分发 | 恢复电源守护 |

## 八、客户端的死亡感知

### 同步与异步连接

Car.createCar 有两种连接模式。不带监听器时是同步连接，CarService 死亡时客户端默认被 kill；传入 ServiceLifecycleListener 时是异步连接，断开会回调 onLifecycleChanged(car, false)，应用可自行重建。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_08.png)

### 图 8　客户端如何感知 CarService 死亡用生命周期监听器的正确姿势

关键应用应始终使用带监听器的连接。在 ready 为 true 时重建 CarPropertyManager 并重新订阅；为 false 时进入降级状态，停止依赖车辆数据的决策。

```
Car.createCar(context, null,
    Car.CAR_WAIT_TIMEOUT_WAIT_FOREVER,
    (car, ready) -> {
        if (ready) rebuildManagers(car);
        else enterDegradedMode();
    });
```

表 8　两种连接模式对比

| 连接模式 | 监听器 | CarService 死亡时 |
| --- | --- | --- |
| 同步 | 无 | 客户端进程被 kill |
| 异步 | ServiceLifecycleListener | 回调 ready=false，应用重建 |

## 九、binder 服务注册恢复

### 服务名是恢复的锚点

CarService 启动时以 car_service 为名向 ServiceManager 注册 ICar；重启后用同一个名字重新注册。名字不变，但 binder 代理是新的，客户端持有的旧代理会失效。这解释了为什么必须重新发现服务。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_09.png)

### 图 9　binder 服务注册与恢复发布、发现与重建

恢复包含三步：服务端重新 addService；客户端重新 getService 拿到新代理；对需要感知死亡的对象重新 linkToDeath。任何一步遗漏，都会让应用停留在“看起来连着、实际已死”的状态。

```
// CarService 侧：发布
ServiceManager.addService(
    "car_service", iCar.asBinder());
// App 侧：重新发现
IBinder b = ServiceManager.getService(
    "car_service");
ICar car = ICar.Stub.asInterface(b);
```

表 9　注册与恢复的三个环节

| 环节 | 正常态 | 重启后 |
| --- | --- | --- |
| 服务名 | car_service | 同名重新 addService |
| 客户端 | 持有 ICar 代理 | 代理失效需重新 getService |
| 死亡监听 | linkToDeath 已注册 | 重新 linkToDeath |

## 十、状态与数据持久化

### 哪些状态必须落盘

判断是否落盘的标准只有一条：数据能否从车辆现场重新获得。车速、挡位等实时属性由 VHAL 持续上报，不必落盘；READ_ONLY 静态属性在重启后重新读取；ON_CHANGE 与 CONTINUOUS 属性也靠上游重放。只有用户设置这类无法从车辆侧取回的数据才需要持久化。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_10.png)

### 图 10　状态与数据持久化方案用 AtomicFile 原子写

写盘要用 AtomicFile：它在临时文件上写入，成功后原子替换目标文件，避免进程被 kill 时留下半写文件。SharedPreferences 适合小配置，大宗设置建议用 AtomicFile 配合自己的序列化。

```
AtomicFile file = new AtomicFile(
    new File(dir, "car_settings.xml"));
FileOutputStream fos =
    file.startWrite();
fos.write(data);
file.finishWrite(fos);
```

表 10　状态持久化决策

| 状态 | 是否持久化 | 恢复来源 |
| --- | --- | --- |
| 车速 / 挡位 | 否 | VHAL 实时上报 |
| READ_ONLY 属性 | 否 | 重启后从 VHAL 读取 |
| 用户空调 / 座椅设置 | 是 | AtomicFile / SharedPreferences |
| 订阅关系 | 否 | 客户端重新 registerCallback |

## 十一、订阅与回调重建

### 订阅为何会丢

订阅关系存在于进程内存中，Binder 对象随 CarService 重启而消失，VHAL 侧的订阅也随之清理。因此重启后，旧的 ICarPropertyEventListener 不再收到任何 VehiclePropValue 更新，应用看到的车速会冻结。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_11.png)

### 图 11　订阅与回调重建重建步骤与幂等

重建顺序是：拿到新 Car 实例，重建 CarPropertyManager，重新 registerCallback，读取当前值，最后接收服务端的属性重放。注册要幂等：重连后先 unregisterCallback 再 registerCallback，避免重复监听。

```
CarPropertyManager.CarPropertyEventCallback cb =
    this::onPropertyEvent;
mgr.registerCallback(cb,
    VehiclePropertyIds.VEHICLE_SPEED,
    CarPropertyManager.SENSOR_RATE_ONCHANGE);
mgr.unregisterCallback(cb);
mgr.registerCallback(cb, propId, rate);
```

表 11　订阅重建步骤

| 步骤 | 动作 | 注意 |
| --- | --- | --- |
| 1 | 拿到新 Car 实例 | 旧实例全部失效 |
| 2 | 重建 Manager | 从 getCarManager 获取 |
| 3 | 重新 registerCallback | 先反注册再注册 |
| 4 | 读取当前值并重放 | 保证 UI 一致性 |

## 十二、Vehicle HAL 侧的影响

### VHAL 崩溃与重启

VHAL 是 CarService 的关键依赖。AIDL VHAL 由 DefaultVehicleHal 实现 IVehicle 接口，负责参数校验、订阅管理与 checkHealth 心跳；底层 IVehicleHardware 直接对接车辆总线。VHAL 一旦退出，CarService 检测到 IVehicle 断开后会主动结束并重启。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_12.png)

### 图 12　Vehicle HAL 侧的影响AIDL 接口与心跳

IVehicle.aidl 定义了 getAllPropConfigs、getPropConfigs、getValues、setValues、subscribe、unsubscribe 等方法，返回通过 IVehicleCallback 异步送达。超过 Binder 4 KB 限制的属性配置用 LargeParcelable 或共享内存传递。

| AIDL | interface IVehicle {    getAllPropConfigs();    getPropConfigs(int[] props);    getValues(GetValuesRequest req);    setValues(SetValuesRequest req);    subscribe(SubscribeOptions[] opts);    unsubscribe(int[] props);}

表 12　VHAL 异常与表现

| 场景 | CarService 表现 | 日志信号 |
| --- | --- | --- |
| VHAL 进程崩溃 | 结束并重启 com.android.car | IVehicle binder death |
| 属性配置错误 | 卡在 Waiting for vehicle hal | Configuration error, abort |
| 心跳失败 | 触发 HAL 侧自恢复 | checkHealth 超时 |

## 十三、上层应用的容错

### 三层容错

应用要把容错做进三层：连接层用 ServiceLifecycleListener 感知生死，调用层捕获 DeadObjectException 并退避重试，状态层缓存最后已知值并在重连后校验一致性。三层缺一，都会在 CarService 抖动时暴露为崩溃或错误显示。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_13.png)

### 图 13　上层应用的容错策略捕获死亡异常并退避重试

调用 CarPropertyManager.getProperty 时，若 binder 已断开会抛 DeadObjectException。应捕获它、返回缓存值，并用指数退避安排重连，避免重启风暴。切记不要误吞 SecurityException，那是权限问题，重试不会成功。

```
fun readSpeed(mgr: CarPropertyManager): Float =
    try {
        mgr.getProperty(
            VehiclePropertyIds.PERF_VEHICLE_SPEED,
            VEHICLE_AREA_TYPE_GLOBAL).value as Float
    } catch (e: DeadObjectException) {
        scheduleReconnectWithBackoff()
        lastKnownSpeed
    }
```

表 13　应用容错三层策略

| 层 | 策略 | 反模式 |
| --- | --- | --- |
| 连接 | 监听器 + 退避重连 | 同步连接且无恢复 |
| 调用 | 捕获 DeadObjectException | 误吞 SecurityException |
| 状态 | 缓存 + 校验一致性 | 直接清空显示 |

## 十四、真实案例：CarService 崩溃

### 现场还原

某次路试中，车机在行驶时仪表车速突然清空，空调面板卡死两秒后恢复。抓取 logcat 发现 com.android.car 进程抛出 FATAL EXCEPTION，随后 CarServiceHelperService 立即拉起进程。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_14.png)

### 图 14　案例一：CarService 崩溃时间线日志与时间线

时间线显示：异常抛出后毫秒级触发 binder death，Helper 在秒级完成重启，CarService 重连 VHAL 后做属性重放，应用在数秒后重建 Manager。整个过程用户只感到短暂卡顿。

```
adb logcat -s AndroidRuntime:E CarServiceHelperService:V
# 06-12 10:22:31.118 1234 1234 E AndroidRuntime:
#   FATAL EXCEPTION: main
#   Process: com.android.car
#   java.lang.IllegalStateException: HAL not ready
# 06-12 10:22:31.402 2048 2048 I CarServiceHelperService:
#   onCarServiceCrash, restarting com.android.car
# 06-12 10:22:33.771 3102 3102 I CarService:
#   CarService.initAllServices done
```

表 14　案例一的日志对照

| 阶段 | 信号 | 结论 |
| --- | --- | --- |
| 崩溃 | AndroidRuntime: FATAL EXCEPTION | 定位异常栈顶 |
| 守护 | onCarServiceCrash | Helper 触发重启 |
| 就绪 | CarService.initAllServices | 服务重新可用 |

## 十五、真实案例：依赖服务雪崩

### 现场还原

另一台样机反复卡在开机动画，Launcher 迟迟不出。日志显示 CarService 一直停在 Waiting for vehicle hal，而 VHAL 进程已退出。根因是配置文件里写了一个不存在的 area 枚举，VehicleHal 解析时抛异常后 HAL 退出。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_15.png)

### 图 15　案例二：依赖服务雪崩根因定位

排查顺序是：先确认 VHAL 是否起来，再看 CarService 是否卡在等待 HAL，最后才怀疑应用。这个案例里，错误配置沿 VHAL → CarService → framework 逐级放大，最终可能触发 watchdog 重启。

```
adb logcat -s VehicleHal:E CarService:V
# E VehicleHal: Failed to parse property config,
#   error: invalid area
# E VehicleHal: Configuration error, abort!
# I CarService: Waiting for vehicle hal...
adb shell ps -A | grep vehicle
adb shell ls /vendor/etc/automotive/vhalconfig/
```

表 15　案例二的级联定位

| 层级 | 现象 | 定位手段 |
| --- | --- | --- |
| VHAL | Configuration error, abort | logcat VehicleHal |
| CarService | Waiting for vehicle hal | logcat CarService |
| framework | 可能 watchdog 重启 | dropbox 记录 |

## 十六、可观测性与告警

### 四类信号

要定位级联故障，必须采集四类信号：崩溃栈（logcat AndroidRuntime）、看门狗死亡（dropbox 的 system_server_watchdog）、服务状态（dumpsys car）与心跳计数（logcat 中的 !@Sync 序号）。把重启次数做成告警，可尽早发现循环重启。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_16.png)

### 图 16　可观测性与告警指标采集命令

以下是现场最常用的采集命令。dumpsys car 能看到各 CarXXXService 的就绪状态，dumpsys activity service 能看到 com.android.car 的进程信息，dropbox 则保存 watchdog 死亡时的完整栈。

```
adb shell dumpsys car
adb shell dumpsys activity service com.android.car
adb logcat -s Watchdog:E
adb shell dumpsys dropbox --print system_server_watchdog
adb logcat | grep "!@Sync"
```

表 16　可观测信号清单

| 信号 | 获取方式 | 用途 |
| --- | --- | --- |
| 崩溃栈 | logcat AndroidRuntime | 定位 FATAL EXCEPTION |
| 看门狗死亡 | dropbox system_server_watchdog | framework 重启根因 |
| 服务状态 | dumpsys car | 服务是否 ready |
| 心跳计数 | logcat !@Sync | watchdog 是否存活 |

## 十七、总结：把恢复设计进系统

### 恢复闭环

把前面所有机制串起来，就是一个完整的恢复闭环：检测死亡、独立进程隔离、Helper 重启、重连 VHAL 与 binder、重建 Manager 与订阅、重放属性与状态，最后验证 ready 与一致性。每一环都要有可观测信号与幂等保证。

![](CarService3：CarService_挂了会怎样：AAOS_服务异常恢复机制_img_17.png)

### 图 17　恢复机制闭环落地清单

工程落地时，建议把下列清单作为设计评审的必查项：服务侧保证幂等初始化与属性重放；客户端用异步连接、捕获 DeadObjectException、退避重连；状态侧区分可重放数据与必须持久化的数据；监控侧覆盖崩溃、重启、心跳、看门狗四类信号。

l服务端：CarServiceHelperService 保证崩溃后重启，initAllServices 幂等

l客户端：Car.createCar 带 ServiceLifecycleListener，重建全部 CarXXXManager

l调用侧：捕获 DeadObjectException 并退避重试，保留最小可用状态

l状态侧：可重放数据不落盘，用户设置用 AtomicFile 原子写

l监控侧：接入 logcat、dumpsys car、dropbox 与 !@Sync 心跳

```
void onLifecycleChanged(Car car, boolean ready) {
    if (ready) {
        mgr = (CarPropertyManager) car.getCarManager(
            Car.PROPERTY_SERVICE);
        subscribe(mgr);
    } else {
        mgr = null;
        scheduleReconnect();
    }
}
```