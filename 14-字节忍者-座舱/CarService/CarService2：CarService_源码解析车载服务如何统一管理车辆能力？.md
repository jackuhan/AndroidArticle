原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493423&idx=1&sn=b2736f5596c9c1c395a6c94692427382&chksm=c1dc39dd41fe2a571f589986e68166ac5fa712f8f17285c83501b66562df68329c0af22d2229

# CarService2：CarService 源码解析车载服务如何统一管理车辆能力？

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-15 07:00

![封面图](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_21.jpg)


前两篇我们分别解决了两个问题：

第一篇：AAOS 的 Car Framework 到底是什么？

第二篇：车机从上电到桌面显示经历了什么？

但还有一个核心问题没有真正进入源码：

| CarService 到底是怎么把空调、车速、档位、音频、电源、输入、用户等几十种车辆能力统一管理起来的？

很多人第一次看 AAOS 源码，会直接去找 CarService.java，然后发现这个类并没有想象中那么复杂。真正值得看的，其实是下面这条链：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_01.png)

图 1　从架构回顾到源码主线：CarService → ICarImpl → CarSystemService → CarXXXService → VehicleHal → VHAL

| CarService 更像「总入口」，ICarImpl 才是整个 Car Framework 的核心编排器。

## 一、先看 CarService 到底做了什么

当前 AOSP 的 CarService 本身是一个 Android Service，运行在独立的 com.android.car 进程中。它的 onCreate() 做的事情其实非常集中：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_02.png)

图 2　CarService.onCreate() 的六项职责与 com.android.car 进程内结构

AOSP 当前实现中，CarService.onCreate() 会先获取 IVehicle，然后创建 ICarImpl，调用 mICarImpl.init()，最后通过 ServiceManager.addService("car_service", mICarImpl) 注册 Binder 服务。

所以不要把 CarService.java 理解成「所有车载业务都写在这里」。它真正承担的是：

| 启动、连接 HAL、创建服务、初始化、注册 Binder、生命周期管理。

## 二、真正的核心：ICarImpl

如果只能选择一个类深入阅读，我建议直接看：

| packages/services/Car/service/src/com/android/car/ICarImpl.java

当前 AOSP 中，ICarImpl 会创建 VehicleHal、CarPropertyService、CarDrivingStateService、CarAudioService、CarPowerManagementService、CarInputService 等大量 CarSystemService，并把它们放入统一的初始化列表。

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_03.png)

图 3　ICarImpl 作为服务总管：三类 CarXXXService 分别对接各自的 HAL

| ICarImpl 是 Car Framework 的「服务总管」。   它负责把不同能力组织起来，同时对外实现 ICar.aidl 定义的 Binder 接口。

## 三、为什么 App 不直接访问 CarXXXService？

App 侧通常是：

| Car car = Car.createCar(context);      CarPropertyManager manager =   　　　　(CarPropertyManager) car.getCarManager(   　　　　　　　　Car.PROPERTY_SERVICE);

开发者看到的是 CarPropertyManager，但真正的调用链是：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_04.png)

图 4　App 侧 CarPropertyManager 背后的真实调用链

其中最关键的一步就是 getCarService(String serviceName)。当前 AOSP ICarImpl 会根据 serviceName 返回对应的 Binder 服务：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_05.png)

图 5　getCarService(serviceName) 的四组典型路由映射

而且不同服务还可以执行不同的权限检查。所以 App 并不是「随便拿一个 CarService」，而是：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_06.png)

图 6　常见误解与真实链路对比：AAOS 的统一服务入口

App → CarManager → ICar Binder → ICarImpl → 指定 CarXXXService。这就是 AAOS 的统一服务入口。

## 四、CarSystemService：为什么几十个服务能够统一管理？

继续往源码里面看 CarSystemService.java，它是 Car Framework 内部服务的统一生命周期接口。

当前 AOSP 定义了几个非常关键的方法：

| interface CarSystemService {      　　void init();   　　default void onInitComplete() {}   　　void release();   　　void dump(IndentingPrintWriter writer);   }

也就是说，每个 Car 服务至少需要遵守：创建 → init() → onInitComplete() → 运行 → release()。

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_07.png)

图 7　CarSystemService 统一生命周期接口与五个阶段

AOSP 当前源码明确把它定义为所有 Car-specific services 的基础接口，同时说明 VehicleHal 和 CarStatsService 直接实现它，而其他 Car 服务通常通过 CarServiceBase 间接实现。

| 这其实就是一个非常典型的统一生命周期设计。

## 五、CarService 是怎么一次性启动这么多服务的？

这部分是源码阅读的重点。ICarImpl 创建所有服务后，会形成 mAllServicesInInitOrder，然后统一执行两段循环：

| for (CarSystemService service : mAllServicesInInitOrder) {   　　service.init();   }      for (CarSystemService service : mAllServicesInInitOrder) {   　　service.onInitComplete();   }

当前 AOSP 源码中还专门通过 TimingsTraceLog 对 CarService.initAllServices 以及每个具体 Service 的初始化过程做 Trace。于是整个启动过程是：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_08.png)

图 8　ICarImpl 通过 mAllServicesInInitOrder 统一 init / onInitComplete

这就解释了一个问题：为什么 CarService 能统一管理几十个不同的汽车服务？答案就是：

| 统一接口 + 统一创建 + 统一初始化 + 统一释放 + 统一 Dump。

## 六、VehicleHal 又是什么位置？

这里特别容易混淆：CarPropertyService 不是直接访问 VHAL，中间还有 VehicleHal。

当前 AOSP 的 VehicleHal 源码注释写得非常清楚：它负责与 native HAL 交互，并进行基础的数据解析和类型检查，然后把事件分发给对应的 HalServiceBase。

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_09.png)

图 9　VehicleHal 的位置，以及它内部统一管理的九类 HAL Service

当前 AOSP 中，这些 HAL Service 被统一放进 VehicleHal 的服务列表，并按照生命周期进行初始化和释放。

| 所以 AAOS 实际上存在两层「服务管理」。

## 七、第一层：Car Framework Service

例如 CarPropertyService、CarAudioService、CarPowerManagementService、CarInputService。它们负责：

Android API、权限、客户端管理、业务语义、事件分发、状态管理。

## 八、第二层：HAL Service

例如 PropertyHalService、PowerHalService、InputHalService、DiagnosticHalService。它们负责：

HAL 数据、Property 转换、HAL 事件、VHAL 调用、类型转换、底层异常。

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_10.png)

图 10　AAOS 的两层服务管理：Car Framework Service 与 HAL Service

于是完整结构变成：App → CarPropertyManager → Binder → CarPropertyService → PropertyHalService → VehicleHal → VHAL → VMCU / ECU。

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_11.png)

图 11　从 Car App 到 VMCU / ECU 的完整车辆数据链路

这才是 AAOS 车辆数据真正的完整链路。

## 九、以「车速」为例，看懂整个调用链

假设 App 要读取 Vehicle Speed：

| manager.getProperty(   　　VehiclePropertyIds.PERF_VEHICLE_SPEED,   　　areaId);

调用逐层下沉进入 CarPropertyService、PropertyHalService、VehicleHal、VHAL，最终到 VMCU / ECU；如果是实时数据变化，则沿原路反向上报。

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_12.png)

图 12　以车速为例：下行 getProperty() 与上行事件回调

PropertyHalService 本身提供 PropertyHalListener，车辆属性变化时会向 CarPropertyService 上报 CarPropertyEvent；同时它负责把 HAL 层的 Property 配置转换成 Manager 层的 CarPropertyConfig。

| CarPropertyService 不是简单的「转发器」，而是 Car Framework 的车辆属性管理层。

## 十、CarService 还承担一个非常重要的职责：权限

为什么不让 App 直接访问 VHAL？除了架构隔离，更重要的是：安全。

例如「读取车速」可能很多 App 都可以申请；但「控制空调」「修改车辆设置」「执行车辆控制」「访问诊断数据」权限要求完全不同。因此权限检查被放到了 Car Service。

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_13.png)

图 13　CarService 作为安全边界：权限、用户、区域、属性与业务策略检查

官方 AAOS Car Framework 资料也明确指出，Car API 的权限检查在 Car Service 中执行，大部分 Car API 的业务逻辑也位于 Car Service。

| 所以 CarService 实际上还是一道非常重要的安全边界。

## 十一、为什么 CarService 崩溃后还能恢复？

这也是它独立进程设计的重要原因。CarService 运行在 com.android.car 而不是 system_server。如果 CarService 发生异常，系统可以对它进行重新启动。

官方 AAOS Framework 资料明确说明 CarService 崩溃后会被重新启动。同时 CarService 还会监控 VHAL 的死亡。当前 AOSP CarService 中可以看到 VehicleDeathRecipient，并且在与 VHAL 建立连接后调用 linkToDeath()。

因此存在两类故障：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_14.png)

图 14　两类故障与恢复：CarService 崩溃、VHAL 崩溃

| 这是工业系统设计中非常典型的：服务级故障隔离 + 依赖级故障检测。

## 十二、源码结构其实非常有规律

把源码目录和核心类压缩一下：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_15.png)

图 15　packages/services/Car 的源码目录结构

AOSP 当前 packages/services/Car 的整体工程也明确划分了 car-lib、service、cpp、packages、tests 等模块。

所以以后看 AAOS 源码，不建议从整个工程漫无目的地翻。最好的路径是：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_16.png)

图 16　最高效的源码阅读路径：沿一条真实业务链路往下钻

沿着一条真实业务链路往下钻，效率最高。CarPropertyManager → ICarProperty.aidl → CarPropertyService → PropertyHalService → VehicleHal → VHAL。

## 十三、CarService 为什么值得单独设计成这一套？

现在再回头看，就能理解 AAOS 的整体设计。如果没有 CarService，App 要分别面对 VHAL、Audio HAL、Power HAL、Input HAL、Diagnostic HAL……每个 App 都要自己处理权限、连接、重连、数据转换、生命周期、用户、事件和异常，整个系统很快就会失控。

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_17.png)

图 17　有没有 CarService 的对比：统一 API、权限、状态、事件与故障处理

上层 App 只面对 Car API，底层硬件变化则被隔离在 Vehicle HAL / HAL Service。中间的 CarService 负责统一：

| API、权限、策略、状态、生命周期、事件和故障处理。   这就是它存在的真正价值。

## 十四、实际开发怎么调 CarService？

AAOS 源码已经提供了非常实用的调试入口：

| 命令 | 作用 |
| --- | --- |
| adb shell dumpsys car_service | 查看整个 CarService 的 Dump 信息 |
| adb shell dumpsys car_service --list | 查看当前有哪些服务 |
| adb shell dumpsys car_service --services CarPropertyService | 只查看某一个指定服务的状态 |

AOSP README 也把 dumpsys car_service 和 adb shell cmd car_service 作为 CarService 集成问题的重要调试手段。

例如遇到「App 获取不到车速」，不要直接去怀疑 App，可以依次检查：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_18.png)

图 18　App 取不到车速时的逐层排查顺序与 dumpsys 调试入口

然后使用下面这条命令查看当前 Property、客户端、订阅和状态：

| adb shell dumpsys car_service --services CarPropertyService

这样定位问题会比「改代码试试看」快得多。

## 十五、把 CarService 源码浓缩成一张图

把 App、Car API、ICarImpl、CarSystemService、HAL Service、VehicleHal、VHAL 全部放到一起：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_19.png)

图 19　本文核心图：CarService 源码全景

真正的核心不是 CarService.java，而是：

![](CarService2：CarService_源码解析车载服务如何统一管理车辆能力？_img_20.png)

图 20　把整篇浓缩成一条链与一句话：让 CarService 统一理解汽车

CarService → ICarImpl → CarSystemService → CarXXXService → HAL Service → VehicleHal → VHAL。

## 十六、这一篇真正需要记住的 7 句话

如果刚开始读 CarService 源码，先记住这七句话：

| 1 | CarService 是 Car Framework 的统一入口，但不是所有业务代码都写在 CarService.java 中。 |
| --- | --- |
| 2 | ICarImpl 才是整个 Car Framework 的核心服务编排器。 |
| 3 | CarSystemService 统一了几十个 Car 服务的 init、release、dump 生命周期。 |
| 4 | ICarImpl 通过 getCarService() 把 Car API 请求路由到具体 CarXXXService。 |
| 5 | VehicleHal 又把 Car Service 与 VHAL 之间隔离开来。 |
| 6 | CarService 不只是数据转发层，还承担权限检查、业务策略、状态管理和故障恢复。 |
| 7 | 排查 AAOS 问题时，最有效的方法不是从 App 往回猜，而是沿着「Manager → CarService → HAL Service → VHAL」逐层定位。 |

最终把 CarService 的核心思想记成一句话：

| 不是让每个 App 自己理解汽车，   而是让 CarService 统一理解汽车，   App 只需要理解 Car API。

这就是 AAOS Car Framework 最重要的设计思想。