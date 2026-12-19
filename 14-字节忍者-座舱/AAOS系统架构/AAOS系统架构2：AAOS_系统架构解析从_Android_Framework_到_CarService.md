原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493400&idx=1&sn=aa2f729d3576a93878c1b464706d9fb1&chksm=c1ae53a9413d2978b8f8152ccc92043a1ab12d141e4c7df74cb6e2810fc2d627a0f1c3078953

# AAOS系统架构2：AAOS 系统架构解析从 Android Framework 到 CarService

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-13 07:00

![封面图](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_16.jpg)


如果刚开始做 Android Automotive，很容易产生一个错觉：

| AAOS 不就是把 Android 装进汽车里吗？

真正做过一段时间之后就会发现，完全不是。

普通 Android 应用主要面对 Activity、Service、WindowManager、PackageManager 等系统能力；而 AAOS 还要处理车速、档位、车门、空调、座椅、电源、驾驶状态等车辆能力。

这些数据不能让 App 直接访问 CAN 总线，也不能让每个 App 自己实现一套车辆通信。

因此，AAOS 在传统 Android Framework 之上增加了一套非常重要的 Car Framework。其中最核心的链路就是：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_01.png)

图 1　Car Framework 的四层主干：API → 服务 → HAL → 硬件

理解这条链路，后面再学习 CarPropertyManager、CarAudioManager、CarPowerManager、VHAL、CarWatchdog 等组件，就不会再是一堆零散 API。

## 一、AAOS 到底比普通 Android 多了什么？

先看普通 Android 的能力栈，再看 AAOS 增加的 Car Stack，两者的分层差异如下：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_02.png)

图 2　普通 Android 能力栈与 AAOS Car Stack 的分层对照

AAOS 并没有推翻这套架构，而是在上面增加了汽车专用的 Car Stack。

与此同时，CarService 还需要和 Android 的 system_server 协作：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_03.png)

图 3　system_server 与 com.android.car 两进程通过 Binder 协作

这里一定要注意：

| CarService 和 CarServiceHelperService 不在同一个进程。   这是理解 AAOS 架构时非常容易搞错的一点。

## 二、CarService 到底运行在哪里？

先给出结论：

| CarService 运行在独立的 com.android.car 进程中。

而不是把它挂在 system_server 之下（即图 4 左侧那种理解）。更准确的关系是：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_04.png)

图 4　错误理解与真实进程边界的对照

AOSP 的 CarServiceHelperService 继承自 SystemService，因此它属于 Android system_server 侧的系统服务；而 Car Service 本身作为汽车系统服务运行在 com.android.car 进程。

这意味着：

| CarServiceHelperService　≠　CarService   两者虽然名字非常接近，但职责和进程都不同。

## 三、CarServiceHelperService 是干什么的？

可以把 CarServiceHelperService 理解成：

| SystemServer 侧负责连接和协作 CarService 的桥接服务。

它本身不是 CarPropertyService，也不是整个 Car Framework。它主要位于 Android Framework → SystemServer 这条系统服务链上，并通过 Binder 指向 com.android.car 中的 CarService：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_05.png)

图 5　桥接服务在 SystemServer 侧，而非 CarService 之下

AOSP 源码中可以看到：

| public class CarServiceHelperService extends SystemService

也就是说，它是真正注册到 SystemServer 生命周期中的 SystemService。

它负责在系统启动过程中启动/连接 CarService，并向 CarService 提供部分 SystemServer 能力。

所以不要把它理解成 CarService 下面挂着一个 CarServiceHelperService；更准确的是：system_server → CarServiceHelperService →（Binder）→ com.android.car → CarService，也就是图 5 下半部分。

## 四、CarService 进程里到底有什么？

CarService 也不是一个简单的 Java Service。在 com.android.car 进程中，会初始化大量 CarSystemService。例如：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_06.png)

图 6　CarService 是入口，能力实现分布在各 CarSystemService

所以从源码角度看，CarService 更像是整个 Car Framework 的服务入口和生命周期容器。真正实现各种汽车能力的是里面的一组 CarSystemService。例如：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_07.png)

图 7　两类 Manager 经 ICar 落到不同的 Service

这就是为什么后续阅读 AAOS 源码时，不能只搜索 CarService.java。真正大量的业务逻辑分布在 CarPropertyService、CarAudioService、CarPowerManagementService、CarInputService 等服务中。

## 五、App 和 CarService 是什么关系？

App 所在进程和 CarService 也不是同一个进程：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_08.png)

图 8　Manager 与 Service 分属两个进程

App 首先通过下面的代码连接 CarService：

| Car car = Car.createCar(context);

然后获取对应的汽车服务：

| CarPropertyManager manager =   　　　　(CarPropertyManager) car.getCarManager(   　　　　　　　　Car.PROPERTY_SERVICE);

这里最重要的是：

| CarPropertyManager 在 App 进程。   CarPropertyService 在 com.android.car 进程。   二者之间通过 Binder 通信。

所以可以简单记成：App Process →（Binder）→ com.android.car。

## 六、完整走一遍：读取车辆速度

假设仪表盘 App 要显示 当前车速：80 km/h。App 代码可能只是：

| CarPropertyManager manager =   　　　　(CarPropertyManager) car.getCarManager(   　　　　　　　　Car.PROPERTY_SERVICE);

然后读取车辆属性。但实际调用链是：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_09.png)

图 9　读取车速的完整下行调用链

数据返回时则反过来：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_10.png)

图 10　车辆属性数据的上行返回链

一个看似简单的 getProperty() 实际上跨越了：

| App 进程 → Binder → CarService 进程 → HAL → 车辆硬件。   这也是 AAOS 开发和普通 Android App 开发最大的区别之一。

## 七、AAOS 的核心进程关系图

如果把几个关键进程全部放到一起，建议记住下面这张图：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_11.png)

图 11　AAOS 三大进程与两层链路的全景

这里有一个非常重要的理解：

| CarServiceHelperService 是 SystemServer 侧的桥，不是 CarService 的子服务。

## 八、为什么 CarService 不直接放进 SystemServer？

这是理解 AAOS 架构设计的关键。

如果所有汽车服务都直接塞进 system_server，那么 CarPropertyService、CarAudioService、CarPowerService、CarInputService 等都会成为 SystemServer 进程的一部分。

汽车系统本身功能复杂、服务数量多，而且还需要连接 VHAL、Car Watchdog 等汽车专用组件。因此 AAOS 将大量汽车 Framework 逻辑放到 com.android.car，形成相对独立的 Car Framework 服务进程；而 CarServiceHelperService 留在 system_server，负责 SystemServer 与 CarService 之间的协作：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_12.png)

图 12　进程隔离带来的独立生命周期与故障边界

这种设计带来的一个直接好处就是：

| CarService 崩溃和 SystemServer 崩溃不是一回事。   CarService 有独立的进程生命周期，系统还可以对 CarService 的异常进行检测和恢复。

## 九、以后遇到问题应该怎么排查？

理解进程边界之后，AAOS 问题定位会清晰很多。例如：

### 问题 1：App 获取不到车辆属性

不要只看 App，应该按照下面这条链路逐层排查：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_13.png)

图 13　车辆属性读取失败的逐层排查顺序

### 问题 2：CarService 崩溃

| 首先看 com.android.car，而不是默认认为 system_server 出了问题。

### 问题 3：SystemServer 与 CarService 协作异常

这时才重点看 system_server → CarServiceHelperService →（Binder）→ com.android.car 这条链：

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_14.png)

图 14　系统级协作异常的排查范围

尤其是 CarService 启动、连接、Binder 调用和系统生命周期相关逻辑。

## 十、第一篇真正需要记住的 6 句话

如果刚开始学习 AAOS，先记住这六句话：

| 1 | AAOS 是在 Android Framework 之上增加 Car Framework，而不是简单的车载平板。 |
| --- | --- |
| 2 | CarService 不运行在 system_server，而是运行在独立的 com.android.car 进程。 |
| 3 | CarServiceHelperService 运行在 system_server，负责 SystemServer 与 CarService 的系统级协作。 |
| 4 | App 通过 Car API 与 com.android.car 中的 CarService 进行 Binder 通信。 |
| 5 | CarService 内部又包含大量 CarSystemService，例如 CarPropertyService、CarAudioService、CarPowerManagementService。 |
| 6 | CarService 再通过 Vehicle HAL 等接口连接真正的车辆硬件。 |

最终把 AAOS 的核心链路记成下面这张图；旁边还有一条系统协作链：system_server → CarServiceHelperService →（Binder）→ com.android.car。

![](AAOS系统架构2：AAOS_系统架构解析从_Android_Framework_到_CarService_img_15.png)

图 15　能力主链（左）与系统协作旁路（右）

这才是 AAOS Car Framework 最基础、也最容易被误解的进程关系。

后面学习 CarProperty、CarAudio、CarPower、CarInput、CarWatchdog、VHAL、Vehicle Property、权限机制 时，都可以沿着这张图继续向下拆。

| 先把进程边界搞清楚，再看源码，很多 AAOS 的设计就顺了。