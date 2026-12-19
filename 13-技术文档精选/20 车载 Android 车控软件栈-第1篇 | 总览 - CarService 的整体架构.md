https://mp.weixin.qq.com/s/QWa1R4WrOLxtU5ylLyAQQQ

> **导读**：同样运行 Android，车机要面对手机没有的问题：上下电由整车决定、多屏多乘员、行驶中限制交互、读写成百上千个车辆信号。AAOS 把这些问题集中交给一个系统进程——CarService。本篇给出它的全景：在系统中的位置、应用如何使用它、内部四十余个服务如何按九个领域组织，以及它依赖的四类下游组件。

> 本文基于 Android 16 QPR2（android-16.0.0\_r4，VHAL V4）源码。文中类名与 `文件:行号` 均以该 tag 的 AOSP 源码为准（`Car/` 指 `packages/services/Car`），官方文档出处见文末。

***

同样运行 Android，车机面对的问题与手机有很大不同。

手机的开关机由用户按电源键决定；车机的上下电由整车决定，熄火后还可能要在后台完成系统更新，再进入休眠。手机通常只有一块屏幕、一个使用者；车机可能有中控屏、仪表屏、副驾屏和后排屏，对应驾驶员和多名乘客，每个座位还有自己的音区。手机上的应用在任何时候都可以自由操作；车机上的应用在车辆行驶时必须受到限制，以免分散驾驶员的注意力。手机只需要读取少量传感器；车机要读写成百上千个车辆信号，挂入倒挡时还必须立即显示倒车影像。

这些问题，标准 Android 框架都没有覆盖。AAOS 的做法是把它们集中交给一个系统进程处理，这个进程就是 **CarService**。本篇不深入任何一个子系统，而是给出一张全景图：CarService 在 AAOS 中处于什么位置，上游如何使用它，内部有哪些服务，下游依赖哪些组件。

***

## 一、CarService 在 AAOS 中的位置

![](assets/image_132_b687a3487a51.png)

### 1.1 一个独立的系统进程

CarService 运行在独立的 `com.android.car` 进程中，不在 system\_server 里。它在清单中声明为 `persistent="true"`、`directBootAware="true"`（`service-builtin/AndroidManifest.xml:97,99`），以系统 uid 运行，异常退出后会被系统自动拉起。Google 官方培训材料《Car Framework Core》对此的表述是：

> Car Service runs as 'com.android.car' process and is highly privileged.

system\_server 与 CarService 的关系是"拉起 + 协作"：开机时由 system\_server 中的 `CarServiceHelperService` 启动 CarService，之后双方通过一组 binder 接口协作，处理用户切换、屏幕分配等需要系统特权的事务（见第四节）。

CarService 以 user 0（系统用户）运行，不随前台用户切换而重启，因此可以同时服务驾驶员和多名乘客。AAOS 中的 user 0 是一个没有界面的后台用户（headless system user），真正的驾驶员和乘客使用的是 user 10 及以上的普通用户。

### 1.2 "内置壳 + 可更新实现"的两层包

CarService 由两个 APK 组成，一个负责被系统启动，另一个承载真正的业务代码：

内置壳 `com.android.car`

可更新实现 `com.android.car.updatable`

源码

`service-builtin/`

，只有 8 个 Java 文件

`service/`

，CarService 的全部业务代码

清单

以系统 uid 运行，声明 `CarService`、`CarPerUserService` 等组件

声明权限和资源（如 `config.xml`），不声明任何 service 组件

进程

运行在自己的 `com.android.car` 进程中

没有自己的进程，只提供代码和资源

启动时，系统实例化的是壳中的 `CarService`。它继承 `ServiceProxy`，在 `onCreate()` 中完成三步（`service-builtin/.../ServiceProxy.java:83-96`、`UpdatablePackageContext.java:50-73`）：

1. **定位实现包**：读取系统属性 `ro.android.car.carservice.package`，默认值为 `com.android.car.updatable`（`car_product/build/car.mk:136`），并确认它是系统应用；

2. **加载实现包的代码**：以 `CONTEXT_INCLUDE_CODE | CONTEXT_IGNORE_SECURITY` 创建该包的 Context，取得它的类加载器；

3. **反射创建实现对象**：加载 `com.android.car.CarServiceImpl` 并调用其默认构造函数。

此后，壳收到的 `onCreate`、`onBind`、`dump` 等回调都原样转发给 `CarServiceImpl`。因此，可更新包中的代码运行在 `com.android.car` 进程里，使用壳的系统 uid。按用户运行的 `CarPerUserService` 采用同样的结构。

这种拆分的用意，是让业务代码可以脱离平台独立更新：壳随系统镜像发布，基本不变；实现包可以打进 `com.android.car.framework` APEX，像 Mainline 模块一样单独升级。但在 Android 16 的源码中，产品配置 `USE_CAR_FRAMEWORK_APEX` 默认为 false（`car_product/build/car.mk:272`），此时实现包以普通特权应用 `CarServiceUpdatableNonModule` 的形式编进系统，APEX 本身也标注为 `updatable: false`。**结构上已经为独立更新做好了准备，实际仍随系统 OTA 一起更新。**

### 1.3 进程内的服务集合

`CarServiceImpl` 启动时依次完成四件事（`CarServiceImpl.java:53-88`）：连接 VHAL，构造 `ICarImpl`，初始化全部服务，以 `car_service` 的名字注册到 ServiceManager。

`ICarImpl` 是 CarService 对外的总入口，它实现 `ICar.aidl`，并在构造函数中按固定顺序创建全部服务，共四十余个服务对象（`ICarImpl.java:267-523`），其中可选功能未开启时不会创建。它们都在同一个进程中，彼此之间通过 `CarLocalServices` 在进程内直接调用，不需要跨进程。

这些服务的规模差别很大。按源码行数计，最大的是音频（约 2.3 万行），其次是 hal 层（约 1.9 万行）、看门狗（约 1.2 万行）、遥测、电源；CarService 的 Java 代码合计约 13 万行，另有约 9 万行 C++ 代码（不含测试）分布在各个 native 守护进程中。

**CarService 是 AAOS 中承载全部车载特有能力的独立系统进程：由 system\_server 拉起、以 user 0 常驻，内部有四十余个服务对象，对上提供 Car API，对下连接车辆与系统。**

***

## 二、上游：应用如何使用 CarService

### 2.1 Car 与 Manager

应用通过 car-lib 访问 CarService。car-lib 是编译进应用的 Java 库，入口是 `android.car.Car`：

```
Car car = Car.createCar(context);                          // 连接 CarServiceCarPowerManager power = car.getCarManager(CarPowerManager.class);CarAudioManager audio = car.getCarManager(CarAudioManager.class);
```

`getCarManager()` 按服务名创建对应的 Manager（`Car.java:3094` 起的分发表），每个 Manager 背后是一个 AIDL 接口，连接 CarService 中的一个服务。例如 `CarPowerManager` 对应 `CarPowerManagementService`，`CarAudioManager` 对应 `CarAudioService`。

服务名与服务对象并非一一对应。`property`、`info`、`sensor`、`cabin`、`hvac`、`vendor_extension` 六个服务名，在服务端返回的是同一个 `CarPropertyService`（`ICarImpl.java:689-695`）：早期按功能拆分的车辆信号 Manager 都已废弃，统一收敛到 `CarPropertyManager`。

### 2.2 API 的开放程度

car-lib 中的服务名约有 40 个，但进入公开 SDK 的只有 11 个（依据 `car-lib/api/current.txt`）：

类别

服务名

公开 SDK（第三方应用可用）

`property`

、`info`、`sensor`（已废弃）、`power`、`uxrestriction`、`package`、`app_focus`、`audio`、`car_navigation_service`、`car_occupant_zone_service`、`car_watchdog`

`@SystemApi`

 或 `@hide`（仅系统应用可用）

用户、驾驶状态、输入、媒体、EVS、仪表、诊断、遥测、远程访问、设备策略等其余全部

即便是公开的服务，能力也有限：公开的 `CarPowerManager` 只能读取和监听电源策略，监听电源状态变化、主动应用电源策略都是 `@SystemApi`。**CarService 的大部分能力是提供给 OEM 系统应用的**，例如 CarSystemUI、CarLauncher、空调和设置应用；第三方应用只能使用其中很小的一部分，且要持有相应权限。

**应用经 `Car.createCar()` 与 `getCarManager()` 访问 CarService，每个 Manager 对应一个服务；公开 SDK 只开放 11 个服务名，其余能力只对系统应用开放。**

***

## 三、内部：九个领域的服务

这些服务可以按领域归为九组。下表给出每组的主要服务、它们要解决的车载问题，以及向下依赖的组件：

领域

主要服务

解决的车载问题

主要下游依赖

车辆属性

`CarPropertyService`

、`CarDiagnosticService`

统一读写车辆信号

VHAL

电源

`CarPowerManagementService`

、`GarageModeService`、`CarRemoteAccessService`

上下电由整车决定；熄火后执行后台任务；远程唤醒

VHAL、carpowerpolicyd、remoteaccess HAL

驾驶安全

`CarDrivingStateService`

、`CarUxRestrictionsManagerService`、`CarPackageManagerService`

行驶中限制界面交互

CarPropertyService

用户与乘员

`CarUserService`

、`CarOccupantZoneService`、`CarOccupantConnectionService`

多用户、多屏、多乘员

VHAL（User HAL 属性）、system\_server

音频与媒体

`CarAudioService`

、`CarMediaService`、`AppFocusService`

多音区、焦点仲裁、按总线路由

audiocontrol HAL、AudioPolicy

输入与显示

`CarInputService`

、`ClusterHomeService`、`CarActivityService`、`FixedActivityService`

方向盘按键、仪表屏、常驻界面

VHAL、InputManager、system\_server

外部影像

`CarEvsService`

倒车影像等外部摄像头

evsmanagerd、evs HAL

系统健康

`CarWatchdogService`

、`CarPerformanceService`、`CarTelemetryService`、`CarBugreportManagerService`

资源监控、数据采集、问题取证

carwatchdogd、cartelemetryd、carbugreportd

连接与其他

`CarBluetoothService`

、`CarWifiService`、`CarProjectionService`、`CarLocationService`、`CarNightService` 等

蓝牙回连、热点、投屏、定位缓存、日夜模式

各系统服务、VHAL

下面逐组说明。

### 3.1 车辆属性

`CarPropertyService` 把车速、档位、空调、车窗、座椅等车辆状态统一建模为"车属性"，以 `propertyId + areaId` 定位，向应用提供读、写、订阅三种操作。它是 CarService 内部使用最广的基础服务：驾驶状态、乘员区、日夜模式、EVS、音频的驻车状态监测、蓝牙连接策略、遥测等 8 个服务都通过它读取车辆状态。`CarDiagnosticService` 则负责 OBD-II 诊断数据。这一领域是本系列后续篇目的重点。

### 3.2 电源

电源是车机与手机差别最大的领域。车机的上下电由整车电源控制器决定，Android 与它之间是一套请求与应答的协议：车辆通过 VHAL 属性 `AP_POWER_STATE_REQ` 下发请求，例如"开机""准备关机""取消关机"；Android 通过 `AP_POWER_STATE_REPORT` 回报自己的状态（`hal/PowerHalService.java:86-97`）。`CarPowerManagementService` 实现了这套协议对应的状态机，在准备关机阶段会周期性地回报"推迟关机"，为后台任务争取时间，最终通过写 `/sys/power/state` 进入挂起到内存或挂起到磁盘（`systeminterface/SystemPowerControlHelper.java:43-47`）。

熄火后的后台任务由 `GarageModeService` 管理：进入 Garage Mode 后，系统把设备视为空闲，让 JobScheduler 执行更新、同步等延后的作业，作业清空或超时后再进入休眠。电源策略，即哪些组件（屏幕、音频、蓝牙、Wi-Fi 等）在什么电源状态下开启，由 native 守护进程 `carpowerpolicyd` 统一管理。`CarRemoteAccessService` 则配合车上常电的通信模块（TCU），在车辆熄火后远程唤醒车机执行任务。

### 3.3 驾驶安全

这一组是三个服务组成的链条：`CarDrivingStateService` 根据档位、车速、手刹推导出驾驶状态（驻车、怠速、行驶）（`CarDrivingStateService.java:472-501`）；`CarUxRestrictionsManagerService` 按配置把驾驶状态映射为交互限制，例如禁止键盘输入、禁止播放视频、限制列表长度；`CarPackageManagerService` 在行驶中检查前台界面是否声明为"不分散注意力"，不符合的界面会被拦截页替换。这套机制让应用无需关心不同国家和地区的法规差异，只需响应当前的限制。

### 3.4 用户与乘员

`CarUserService` 管理车上的多用户。开机时使用哪个用户，不由 Android 单方面决定：CarService 会通过 VHAL 的 `INITIAL_USER_INFO` 属性询问车辆，例如车辆可以根据当前使用的钥匙选择对应的驾驶员用户；切换、创建、删除用户时，也会通过 `SWITCH_USER` 等属性与车辆同步（`hal/UserHalService.java:96-102`）。

`CarOccupantZoneService` 定义了"乘员区"：每个座位对应哪块屏幕、哪个音区、哪个用户、哪些输入设备，都在这里建立关联。它是一个横向的枢纽，音频、输入、界面限制等服务都依赖它来回答"这个操作来自哪个座位"。`CarOccupantConnectionService` 则让同一应用在不同乘员区的实例之间互相通信。

### 3.5 音频与媒体

`CarAudioService` 是 CarService 中体量最大的服务。它把车内划分为多个音区，每个音区有独立的音量组和焦点；焦点仲裁按一张"交互矩阵"决定，例如导航播报与音乐并存时，音乐不丢失焦点，而是被压低音量。开启动态路由后，声音的输出通过 Android 的 AudioPolicy 按用途路由到不同的音频总线，音量最终落实为总线上的硬件增益，而不是框架内的音量曲线；动态路由需要 OEM 在配置中开启，AOSP 默认关闭（`service/res/values/config.xml:27` 中 `audioUseDynamicRouting` 为 false）。音区配置优先从 audiocontrol HAL 读取，没有时再读取 `/vendor/etc/car_audio_configuration.xml`。

`CarMediaService` 为每个用户维护唯一的当前媒体源，`AppFocusService` 决定哪个应用是当前的导航应用。

### 3.6 输入与显示

`CarInputService` 处理车辆特有的输入：方向盘按键、旋钮等输入事件由 VHAL 上报，驾驶员侧的按键经处理后注入 Android 的输入系统，乘客侧的按键按座位分发。仪表屏由 `ClusterHomeService` 管理，它通过一组 VHAL 属性与仪表控制器同步显示状态；它与旧版的 `InstrumentClusterService` 不能同时开启（`ICarImpl.java:447-457`）。`CarActivityService` 和 `FixedActivityService` 负责车载场景下的界面管理，例如让仪表或指定屏幕上的界面常驻，崩溃后自动重新启动。

### 3.7 外部影像

`CarEvsService` 基于 EVS（Extended View System）负责倒车影像等外部摄像头画面。它监听 VHAL 的 `EVS_SERVICE_REQUEST` 属性，车辆不支持该属性时改为监听档位，挂入倒挡时启动影像流（`evs/CarEvsService.java:477-503`）。画面经 native 守护进程 `evsmanagerd` 从 EVS HAL 获取，这条路径不经过 Android 的 CameraService，因此可以在系统启动早期就显示画面。需要注意的是，官方在 AAOS 26Q2 发布说明中已宣布弃用 EVS、推荐迁移到 Camera2，但 Android 16 源码中这一服务仍然存在。

### 3.8 系统健康

`CarWatchdogService` 与 native 守护进程 `carwatchdogd` 配合，检查关键进程是否响应，并按前台、后台、Garage Mode 分别统计各应用的磁盘写入量，写入超限的应用会被通知乃至终止。`CarTelemetryService` 按 OEM 下发的配置采集车辆和系统数据，`CarBugreportManagerService` 在车上生成问题报告。

### 3.9 连接与其他

其余服务各自解决一个具体的车载问题，例如：`CarBluetoothService` 在驾驶座有人且车辆驻车时自动回连手机；`CarLocationService` 在驻车时缓存最后的位置，下次上电时恢复；`CarNightService` 把 VHAL 的 `NIGHT_MODE` 映射为系统的日夜模式；`CarProjectionService` 为手机投屏管理热点和按键。

### 3.10 两个贯穿各领域的机制

**创建顺序反映依赖关系。**`ICarImpl` 按固定顺序创建服务：`CarPropertyService` 是 `VehicleHal` 之后最先创建的业务服务，因为驾驶状态、乘员区、界面限制都要依赖它读取车辆状态；`CarUserService` 可以在其他服务之前执行"优先初始化"，尽早确定开机用户；而全部服务初始化完成后的回调中，`CarPowerManagementService` 被刻意放在最后，源码注释给出的理由是它"可能会关闭设备"（`ICarImpl.java:545-554`）。

**功能按需开启。** 并非每辆车都需要全部服务。`CarFeatureController` 把功能分为 19 项必选（另有 5 个已废弃的名称）和 13 项可选（另有 1 项已废弃），此外 Wi-Fi 与显示兼容两项受 feature flag 控制（`CarFeatureController.java:71-149`），可选功能包括诊断、EVS、遥测、远程访问、新版仪表等，由 OEM 通过资源配置开启，车辆也可以通过 VHAL 属性 `DISABLED_OPTIONAL_FEATURES` 关闭。此外，OEM 可以通过 `IOemCarService` 接入自己的定制服务，但在 Android 16 中，这个扩展点只覆盖音频焦点、音量和压低音量（ducking）三项。

**CarService 内部的四十余个服务分属九个领域，各自对应一类手机上不存在的车载问题；它们共享一个进程，通过创建顺序和功能开关组织在一起。**

***

## 四、下游：CarService 依赖的四类组件

CarService 自身不直接操作硬件。从下游看，它依赖四类组件。需要先说明的是，这四类组件的接入方式并不相同：\*\*`VehicleHal` 及其下的 9 个 HalService 只对接 VHAL\*\*，专用 HAL 和 native 守护进程不经过 `VehicleHal`，由各业务服务直接连接（见全景图中 CarService 底部的两栏）。

下游类别

具体组件

使用它的服务

VHAL

`IVehicle`

，经 `VehicleHal` 下的 9 个 HalService 接入

车辆属性、电源、用户、输入、仪表、EVS、诊断、时间等

专用 HAL

audiocontrol、evs、remoteaccess、occupant\_awareness

音频、外部影像、远程访问、乘员感知

native 守护进程

carpowerpolicyd、carwatchdogd、evsmanagerd、cartelemetryd、carbugreportd

电源策略、看门狗、外部影像、遥测、问题报告

system\_server

经 `CarServiceHelperService` 双向通信，以及 AudioPolicy、InputManager、UserManager 等系统服务

用户、界面管理、音频、输入等

### 4.1 VHAL：信号通道与控制协议

VHAL 通常被理解为"车辆信号表"，即车速、档位、空调温度这类数据的读写接口。但从 CarService 的实际用法看，**VHAL 同时也是 Android 与整车控制器之间的控制协议**。

`VehicleHal` 下有 9 个 HalService，除 `PropertyHalService` 承接普通车辆信号外，其余 8 个都在用 VHAL 属性实现某种协议（`hal/VehicleHal.java:350-373`）：

HalService

使用的 VHAL 属性（举例）

实现的协议

`PowerHalService`

`AP_POWER_STATE_REQ`

、`AP_POWER_STATE_REPORT`、`SHUTDOWN_REQUEST`

上下电请求与应答

`UserHalService`

`INITIAL_USER_INFO`

、`SWITCH_USER`、`CREATE_USER` 等 5 个

开机用户选择、用户切换同步

`InputHalService`

`HW_KEY_INPUT`

、`HW_ROTARY_INPUT` 等

方向盘按键、旋钮上报

`ClusterHalService`

`CLUSTER_SWITCH_UI`

、`CLUSTER_REPORT_STATE` 等

仪表显示状态同步

`EvsHalService`

`EVS_SERVICE_REQUEST`

请求显示倒车影像

`TimeHalService`

`EXTERNAL_CAR_TIME`

、`ANDROID_EPOCH_TIME`

车辆与 Android 的时间同步

`DiagnosticHalService`

`OBD2_LIVE_FRAME`

 等

OBD-II 诊断数据

`VmsHalService`

`VEHICLE_MAP_SERVICE`

车辆地图数据的发布与订阅

native 守护进程也在使用这条通道：`carpowerpolicyd` 订阅 `POWER_POLICY_REQ` 接收车辆下发的电源策略，`carwatchdogd` 通过 `VHAL_HEARTBEAT` 与 VHAL 互相确认存活。**车控信号与系统服务在底层走的是同一条通道**，这也是 VHAL 一旦失效，CarService 会整体重启的原因：`CarServiceImpl` 在检测到 VHAL 死亡后不做重连，直接结束自身进程，等待系统重新拉起（`CarServiceImpl.java:128-143`）。

### 4.2 专用 HAL 与 native 守护进程

不适合用属性表达的能力，走专用的 AIDL HAL，并由对应的业务服务直接连接：`CarAudioService` 经 `AudioControlWrapper` 连接 `IAudioControl`，处理音频焦点联动、ducking 和音区配置；`CarRemoteAccessService` 经 `RemoteAccessHalWrapper` 连接 `IRemoteAccess`，处理远程唤醒；`OccupantAwarenessService` 直接连接 `IOccupantAwareness`，获取乘员注视检测结果；`CarEvsService` 则经 JNI 连接守护进程 `evsmanagerd`，再由后者代理 EVS HAL 的 `IEvsEnumerator`。

还有一部分工作放在 native 守护进程中，原因各不相同：`carpowerpolicyd` 以 `early_hal` 启动，比 CarService 更早就绪，开机早期就能执行电源策略；`carwatchdogd` 需要读取系统级的进程和 I/O 统计；`evsmanagerd` 要在系统启动早期提供摄像头画面；`carbugreportd` 调用 `dumpstate` 生成报告。它们与 CarService 之间多数通过 AIDL 通信，`carbugreportd` 则通过本地 socket 回传结果。

### 4.3 system\_server：特权事务的代办

CarService 虽然是系统进程，但一些操作只有 system\_server 能完成，例如把用户分配到指定屏幕、设置常驻的界面任务、调整进程组。这些操作通过 system\_server 中的 `CarServiceHelperService` 代办：CarService 可以调用的 `ICarServiceHelper` 接口共有 21 个方法，system\_server 则通过 `ICarSystemServerClient` 把用户生命周期事件、恢复出厂设置、焦点变化等 4 类事件通知给 CarService（`ICarImpl.java:577-600、1146-1182`）。

**CarService 对下依赖四类组件：VHAL 既承载车辆信号，也承载与整车控制器之间的各种协议；专用 HAL 和 native 守护进程承担不适合属性表达或需要更早启动的能力；system\_server 代办需要平台特权的事务。**

***

## 结语：从全景到车控信号

把上面四节合起来，CarService 的结构可以概括为：**上游**是应用和系统应用，经 car-lib 的 Manager 访问；**内部**是按九个领域组织的四十余个服务；**下游**是 VHAL、专用 HAL、native 守护进程和 system\_server 四类组件。遇到任何一个 `CarXxxManager`，都可以沿着这张图找到它背后的服务，以及该服务依赖的下游组件。

在所有领域中，车辆属性是最基础的一个：它是应用读写车辆状态的唯一入口，也是 CarService 内部多个服务获取车速、档位等状态的来源，还和电源、用户等协议共用 VHAL 这条通道。后续篇目将从车辆属性这条链路开始，逐层深入。

***

## 参考资料

- Car Framework Core（Google Automotive Partner Bootcamp 2024）：CarService 的进程形态、Manager 与服务的关系、启动流程

- Car service feature control：必选与可选功能

- Vehicle HAL overview、Special properties：VHAL 与特殊属性

- Power management、Garage mode、Power policy：电源管理

- User HAL、Multi-user：用户管理

- Driver distraction：驾驶状态与 UX 限制

- Audio：车载音频

- Instrument cluster API、Watchdog、EVS：其他车载系统服务

- AAOS 26Q2 release notes：EVS 弃用说明

- AOSP 源码（`android-16.0.0_r4`）：packages/services/Car、hardware/interfaces/automotive

***

如果觉得有帮助，欢迎点赞、在看、转发三连。

***

**系列导航**：《车载 Android 车控软件栈》从 CarService 全景出发，沿应用 → car-lib → CarService → VHAL 这条链路逐层拆解 Android Automotive 的车控框架；另一个系列《车载 Camera 软件栈》讲应用层如何获取摄像头画面。公众号点「合集」看全部。
