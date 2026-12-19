原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493422&idx=1&sn=0d21802637d864275f55ab870f31728d&chksm=c18cd8fb95add566fbd74f9aa15bf0dd0a0b53b948dff2518bbbc88851ddb88a518b00d57118

# AAOS系统架构3：Android Automotive 启动流程车机从上电到桌面显示经历了什么？

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-14 07:00

![封面图](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_19.jpg)


上一篇我们拆解了 AAOS 的核心架构：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_01.png)

图 1　上一篇回顾：App → Car API → CarService → Vehicle HAL → VMCU / ECU

但还有一个问题：

| 车机刚刚上电时，CarService 还没启动，Launcher 也没启动，甚至 Android 都还没起来。

那么从用户按下电源键，到最终看到车机桌面，中间到底发生了什么？

如果把 AAOS 冷启动压缩成一条主线，大致是：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_02.png)

图 2　冷启动主线：从上电、Bootloader、Kernel、init 一直到首帧显示

但车机还有另一条非常重要的路径：唤醒 Resume。这两条路径必须区分。

## 一、冷启动和唤醒不是一回事

这是做 AAOS 启动优化首先需要搞清楚的问题。

| 对比项 | 冷启动 Cold Boot | 唤醒 Resume |
| --- | --- | --- |
| 系统状态 | 完全关机 | 系统处于 Sleep/Suspend 等低功耗状态 |
| Bootloader | 需要重新执行 | 通常不需要完整执行 |
| Kernel | 重新启动 | 从休眠状态恢复 |
| init | 重新执行 | 通常不重新完整执行 |
| Zygote | 重新创建 | 进程状态仍在/快速恢复 |
| system_server | 重新启动 | 通常已经存在 |
| CarService | 重新初始化 | 通常无需完整重建 |
| VHAL | 重新初始化 | 根据电源状态恢复 |
| Launcher | 重新创建 | 通常直接恢复 |
| 首帧速度 | 较慢 | 明显更快 |
| 优化重点 | 整条 Boot 链路 | Resume、显示恢复、电源状态 |
| 用户感受 | 类似「重新开机」 | 类似「唤醒屏幕」 |

所以两条链路分别是下面这样（Cold Boot 走完整启动链，唤醒只是恢复）：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_03.png)

图 3　Cold Boot 重新创建系统，Resume 恢复已有系统

很多车企会把下面两个场景作为完全不同的性能指标：

| 「从整车完全断电到桌面」　与　「车辆休眠后唤醒到桌面」

## 二、车辆上电：Android 还没有启动

车机的「开机」并不一定意味着 Android 立即开始执行。

首先可能由 VMCU 等车载控制单元管理电源状态，然后决定是否给 Android 所在的 Application Processor 上电。因此第一阶段实际上是：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_04.png)

图 4　VMCU 先管理整车电源状态，再分叉为 Cold Boot 或 Resume

如果车辆处于完全关机状态，走 Power ON → Cold Boot；如果车辆之前处于 Sleep，走 Wake Request → Resume。这两个流程从这里开始就已经不同。

## 三、Boot ROM 与 Bootloader

冷启动时，SoC 首先从 Boot ROM 开始执行：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_05.png)

图 5　Boot ROM → Bootloader → Kernel，以及 Bootloader 的七项职责

Bootloader 负责初始化内存、初始化基础硬件、验证启动镜像、加载 Kernel、加载 Device Tree、准备启动参数、启动 Kernel，然后进入 Linux Kernel。

而 Resume 场景通常不会重新走完整的 Bootloader → Kernel 启动流程，而是进入已有系统状态的恢复路径。

| 如果项目要求「从休眠唤醒必须 1 秒内恢复画面」，就不能把大量精力放在 Bootloader 冷启动优化上。

## 四、Kernel：Android 真正开始运行

Cold Boot 路径是 Bootloader → Linux Kernel：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_06.png)

图 6　Kernel 阶段：初始化硬件并创建 PID 1 init，或恢复设备状态

Kernel 开始初始化 CPU、Memory、Scheduler、Driver、Display、Storage、Network、CAN 等，然后创建 PID 1 → init。而 Resume 是 Sleep → Wakeup → Kernel Resume → 恢复设备状态。

| Cold Boot 是「重新创建系统」，Resume 是「恢复已经存在的系统」。

## 五、init：用户空间启动入口

Cold Boot 进入 init。Android init 会读取 init.rc、init.*.rc、vendor/etc/init/*.rc，然后按照不同阶段启动系统服务。

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_07.png)

图 7　init 的七个阶段与 AAOS 早期拉起的关键基础设施

AAOS 在这里还会启动大量汽车相关基础设施，例如 VHAL、SurfaceFlinger、BootAnimation、vold、servicemanager、Zygote —— 开始逐渐把 Android 和车辆能力搭起来。

## 六、为什么 Android 还没启动，屏幕已经有画面？

这是车机启动中非常容易产生误解的地方。用户可能看到车企 Logo、Android Logo、启动动画，但此时 system_server、CarService、Launcher 可能都还没有完全启动。

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_08.png)

图 8　启动画面来自 init 侧的 SurfaceFlinger / BootAnimation

| 看到启动画面 ≠ Android 启动完成。   更不能认为：看到 Logo ≠ CarService 已经 Ready。

## 七、AAOS 特殊能力：早期倒车影像

车机与手机最大的不同之一，就是有些功能不能等 Android 完全启动。例如倒车影像。

如果车辆已经挂入 R 档，而 Android 还在启动，Android → Launcher → Camera App 这种方案显然太慢。

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_09.png)

图 9　倒车影像的「安全优先」早期路径，不等 Android 完整启动

所以部分 AAOS 方案会把后视摄像头能力提前到 Android 完整启动之前，甚至可能出现「Android 还没完全起来，倒车影像已经显示」。

| 启动过程中存在「安全优先」的特殊路径。   这是汽车系统和普通 Android 最大的工程区别之一。

## 八、Zygote：Java 世界启动

接下来 init → Zygote。Zygote 创建 Android Runtime，并作为后续 Java 进程的孵化器。随后 Zygote → system_server，Android Framework 正式进入核心服务启动阶段。

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_10.png)

图 10　Zygote 孵化 Java 世界，system_server 拉起 Framework 核心服务

## 九、system_server：Android Framework 启动

system_server 是 Android Framework 的核心进程。其中会启动 ActivityManagerService、WindowManagerService、PackageManagerService、PowerManagerService、DisplayManagerService、InputManagerService 等。

到这里，普通 Android Framework 已经逐步建立。但 AAOS 还差关键的一块：Car Framework。

## 十、CarServiceHelperService：连接 Android 与 Car Framework

这里必须记住上一篇文章强调的进程关系：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_11.png)

图 11　进程边界、CarService 服务树，以及三层能力合流

CarService 不运行在 system_server。CarServiceHelperService 位于 system_server 中，负责 SystemServer 与独立 com.android.car 进程中的 CarService 协作。

| CarServiceHelperService　≠　CarService   这是 AAOS 源码阅读中非常重要的一个边界。

## 十一、com.android.car：CarService 正式启动

进入 com.android.car 之后，CarService 开始初始化大量汽车系统服务：CarPropertyService、CarAudioService、CarPowerManagementService、CarInputService、CarUserService、CarDrivingStateService、CarUxRestrictionsService 等，同时建立与 Vehicle HAL 等汽车 HAL 的连接。

于是 Android Framework + Car Framework + Vehicle HAL 才真正形成完整的车载系统能力。

## 十二、Launcher 最终登场

当 Android Framework 和 Car Framework 达到可用状态之后，系统开始启动 Home Activity。AAOS 默认提供的 Car Launcher 可以作为系统 Home。

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_12.png)

图 12　HOME Intent → CarLauncher → 首帧，以及真正的体验指标链

这里还要注意：BOOT_COMPLETED 并不等于 Launcher First Frame，更不等于「用户真正可以操作」。

| 真正的用户体验指标应该继续向下追：   Launcher Start → Window Ready → Surface Ready → Render → First Frame → Interactive

## 十三、把 Cold Boot 和 Resume 放在一起看

现在把两条链路真正放在一起：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_13.png)

图 13　本文核心架构图：两条路径从整车电源分叉，汇合到桌面首帧

这张图非常适合放在文章中间作为核心架构图：左侧是重新创建系统，右侧是恢复已有系统，最终都汇合到桌面首帧。

## 十四、为什么车机启动优化特别难？

因为 AAOS 启动不是简单的 程序 A → 程序 B → 程序 C → 桌面，而是多个子系统同时启动：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_14.png)

图 14　多子系统并发启动的拓扑，任一节点阻塞都会拖慢桌面

任何一个关键节点阻塞，都可能拖慢最终桌面出现。例如：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_15.png)

图 15　两处典型瓶颈：CarService 初始化慢与 PackageManager 扫描慢

所以 AAOS 启动优化不是单纯优化 Launcher。

## 十五、真正定位启动慢，要先建立时间线

假设现场反馈：

| 「车机 15 秒才能进入桌面。」

不要第一时间修改 Launcher。应该先建立时间线：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_16.png)

图 16　T0 → T13 启动时间线，先定位最大耗时段再动手优化

然后分析 T12 − T0 或者 T13 − T0。真正需要优化的是：

| 哪一段耗时最大？   而不是简单地问：Launcher 为什么慢？

## 十六、Cold Boot 和 Resume 应该使用不同指标

这是实际项目中特别容易混淆的一点。

### Cold Boot

更适合关注 Bootloader Time、Kernel Time、init Time、Zygote Time、SystemServer Time、CarService Init Time、Launcher Time、First Frame。

### Resume

更应该关注 Wakeup Latency、Kernel Resume、Display Resume、VHAL Resume、Car Power State、Surface / Render Resume、First Interactive Frame。

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_17.png)

图 17　Cold Boot 与 Resume 各自独立的指标清单

因此测试报告最好直接拆成：

| 指标 | Cold Boot | Resume |
| --- | --- | --- |
| Power ON → Kernel | 重点 | 非重点 |
| Kernel → init | 重点 | 非重点 |
| init → Zygote | 重点 | 非重点 |
| Zygote → system_server | 重点 | 非重点 |
| CarService 初始化 | 重点 | 主要看恢复 |
| Launcher 创建 | 重点 | 通常恢复 |
| Display Resume | 次重点 | 重点 |
| First Frame | 重点 | 重点 |
| Interactive | 最终指标 | 最终指标 |

这样才能避免拿「冷启动 10 秒」和「唤醒 1 秒」直接比较，却不知道两者根本不是同一条启动路径。

## 十七、这一篇真正需要记住的 7 句话

如果刚开始学习 AAOS 启动流程，先记住这七句话：

| 1 | 车机上电不等于 Android 启动，VMCU 首先参与整车电源状态管理。 |
| --- | --- |
| 2 | Cold Boot 会完整经历 Bootloader → Kernel → init → Zygote → system_server。 |
| 3 | Resume 本质上是恢复已经存在的 Android 系统状态，不应该简单理解成重新开机。 |
| 4 | AAOS 会为部分关键汽车能力提供早期启动路径，例如倒车影像。 |
| 5 | CarService 运行在独立的 com.android.car 进程，SystemServer 通过 CarServiceHelperService 与它协作。 |
| 6 | Launcher 首帧才是用户真正看到桌面的关键节点，BOOT_COMPLETED 并不等于桌面已经可交互。 |
| 7 | AAOS 启动优化必须区分 Cold Boot 和 Resume，并分别建立完整时间线。 |

最终可以把 AAOS 启动流程记成下面这两条链：

![](AAOS系统架构3：Android_Automotive_启动流程车机从上电到桌面显示经历了什么？_img_18.png)

图 18　最终要记住的两条链：冷启动链（左）与唤醒链（右）

| 上一篇解决的是「AAOS 的模块和进程怎么组织」；这一篇解决的是「这些模块到底什么时候起来」。