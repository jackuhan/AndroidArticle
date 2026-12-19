原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483705&idx=1&sn=8069ceb6e0d0d545419f9ccabb93b4af&chksm=f40bf1c2c37c78d498e570dc87eb4eeb2df743d2355ce346528d1a7baf301b718b39b4481ce8

# Android面试笔记4：Android SystemServer 进程

公众号：Q先生的奇思妙想 | 作者：Q先生 | 发布时间：2026-10-16 15:39

![封面图](Android面试笔记4：Android_SystemServer_进程_img_01.jpg)


Android SystemServer 进程启动流程

从 Zygote fork 到开机完成

基于 AOSP 源码（Android 12–14 主线）

一、概述

SystemServer 是 Android Framework 的承载进程，AMS、PMS、WMS 等上百个系统服务都运行在其中。它由 Zygote 在开机阶段 fork 而来，启动过程可以划分为四个阶段：

| 阶段 | 名称 | 核心内容 |
| --- | --- | --- |
| A | fork 与特化 | Zygote fork 出子进程，关闭 fd、卸载外存、初始化运行时、开启 Binder 线程池 |
| B | 进程级初始化 | SystemServer.main() / run() 前置：时间、VM、Binder、Looper、系统 Context |
| C | 三阶段启动服务 | startBootstrapServices / startCoreServices / startOtherServices |
| D | 就绪与开机完成 | AMS.systemReady() 拉起 SystemUI、Home、三方应用，退出开机动画 |

二、整体链路

Zygote.forkSystemServer()

-> Zygote.forkSystemServer()  -> nativeForkSystemServer()

-> 子进程 handleSystemServerProcess()

· 关闭继承的 socket fd

· Zygote.nativeUnmountStorageOnInit()

· RuntimeInit.commonInit()         通用运行时初始化

· ZygoteInit.nativeZygoteInit()    启动 Binder 线程池  ★

· RuntimeInit.applicationInit()    抛 MethodAndArgsCaller / 返回 Runnable

-> SystemServer.main() -> new SystemServer().run()

startBootstrapServices()   引导服务（强依赖）

startCoreServices()        核心服务

startOtherServices()       其他服务（约 100+）

AMS.systemReady()          -> 启动 SystemUI / Home / 三方应用

-> Looper.loop()                主线程进入死循环

三、阶段 A：Zygote 侧 fork 与特化

3.1　fork 传入的关键参数

| 参数 | 取值 / 说明 |
| --- | --- |
| --nice-name | system_server |
| --setuid / --setgid | 1000 / 1000 |
| --setgroups | bluetooth、inet、net_bt_admin、sdcard_rw、media 等 |
| --capabilities | 按 system_server 声明的 capability 集 |
| --runtime-args | 后续参数是 JVM 参数（类名 + main 参数） |
| --target-sdk-version | 用于兼容性与 hidden API 策略 |
| seinfo | SELinux u:r:system_server:s0 |
| --mount-external | 由 vold.decrypt 决定（加密盘不挂载外存） |

3.2　子进程分支的关键步骤

fork 后子进程执行 handleSystemServerProcess()，依次完成：

1.ZygoteConnection.handleParentProcess() —— 关闭从 Zygote 继承的 socket fd，避免 fd 泄漏。

2.Zygote.nativeUnmountStorageOnInit() —— 卸载外部存储，完成存储隔离。

3.createSystemServerClassLoaderPath() —— 组装 /system/framework/* 的 classpath，供后续加载 libandroid_servers 使用。

4.RuntimeInit.commonInit() —— 设置 UncaughtHandler、时区、UserAgent、LogManager、NetworkManagementSocketTagger。

5.ZygoteInit.nativeZygoteInit() —— 进入 AppRuntime::onZygoteInit()，调用 ProcessState::self()->startThreadPool()，打开 /dev/binder 并开启 Binder 线程池。这是 system_server 能对外提供 Binder 服务的起点。

6.RuntimeInit.applicationInit() —— invokeStaticMain() 反射取 SystemServer.main，抛出 Zygote.MethodAndArgsCaller 清空调用栈（新版本改为返回 Runnable），从而以干净的栈帧进入 main()。

为什么要抛异常：fork 出来的子进程栈上还残留 Zygote 的调用帧，通过抛出 MethodAndArgsCaller 并在顶层 catch 后执行 caller.run()，可以彻底清空调用栈，使 SystemServer.main() 处于栈底。

四、阶段 B：SystemServer.main() 初始化

public static void main(String[] args) { new SystemServer().run(); }

run() 中的前置初始化（按执行顺序）：

| 动作 | 说明 |
| --- | --- |
| 系统时间校正 | 若早于 1970，强制设为 1970，避免证书校验与时间逻辑异常 |
| SystemProperties 持久化 | 时区、语言/地区、指纹等从 persist.sys.* 恢复 |
| VMRuntime 调优 | clearGrowthLimit()、setTargetHeapUtilization(0.8) |
| Hidden API 豁免 | VMRuntime.setHiddenApiExemptions(...)，系统进程可访问隐藏 API |
| Binder 调优 | BinderInternal.setMaxThreads(31)、disableBackgroundScheduling(true) |
| 主线程 Looper | Looper.prepareMainLooper()，全程末尾 Looper.loop() |
| 加载 native 库 | System.loadLibrary("android_servers") 加载 libandroid_servers.so |
| createSystemContext() | ActivityThread.systemMain() 创建系统 Context 并设置默认主题 |
| SystemServiceManager | 注册到 LocalServices，负责后续所有服务的生命周期管理 |
| SystemServerInitThreadPool | Android 12+ 并行初始化线程池，缩短开机耗时 |

Binder 线程数：system_server 通过 BinderInternal.setMaxThreads(31) 放宽默认 15 个 Binder 线程的上限，以应对大量并发系统服务调用。

五、阶段 C：三阶段启动服务

服务被拆成三组，本质上是按依赖关系排序：引导服务彼此强依赖且被所有服务依赖；核心服务依赖引导服务但不依赖三方应用；其他服务数量最多、依赖最杂，放在最后。

5.1　startBootstrapServices() —— 引导服务

●Watchdog.getInstance().init(...)（仅初始化，稍后 start）

●Installer（对接 installd）、DeviceIdentifiersPolicyService、UriGrantsManagerService

●ActivityTaskManagerService + ActivityManagerService.Lifecycle（AMS）

●PowerManagerService、ThermalManagerService、RecoverySystemService、LightsService

●DisplayManagerService、UserManagerService、OverlayManagerService

●startSensorService()（native）

●PackageManagerService.main(...) —— 扫包，开机最耗时的一段

●mActivityManagerService.setSystemProcess() —— 把 activity、procstats、meminfo 等注册进 ServiceManager

●mPackageManagerService.onAmsCreated()

5.2　startCoreServices() —— 核心服务

依赖引导服务，但不依赖第三方应用：BatteryService、UsageStatsService、WebViewUpdateService、CachedDeviceStateService、BinderCallsStatsService、LooperStatsService、BugreportManagerService、GpuService 等。

5.3　startOtherServices() —— 其余服务（约 100+）

| 分组 | 代表服务 |
| --- | --- |
| 输入 / 窗口 | InputManagerService、WindowManagerService.main()、VrManagerService、AccessibilityManagerService |
| 网络 / 连接 | NetworkManagementService、ConnectivityService、NetworkPolicyManagerService、NetworkStatsService、NsdService、WifiScanningService、EthernetService |
| 音频 / 媒体 | AudioService、MediaSessionService、MediaRouterService、CameraServiceProxy |
| 通信 / 定位 | TelephonyRegistry、TelecomLoaderService、LocationManagerService |
| UI / 交互 | StatusBarManagerService、NotificationManagerService、UiModeManagerService、WallpaperManagerService、DreamManagerService |
| 数据 / 存储 | DropBoxManagerService、DeviceStorageMonitorService、BackupManagerService、ClipboardService |
| 设备策略 | DevicePolicyManagerService、LockSettingsService、UsbService、TrustManagerService、JobSchedulerService |
| 其他 | AlarmManagerService、SearchManagerService、PrintManagerService、IncidentDaemon、BluetoothService |

关键收尾动作

7.mActivityManagerService.installSystemProviders() —— 装载 SettingsProvider 等系统 ContentProvider。

8.Watchdog.getInstance().start() —— 开始监控关键服务与 Binder 调用死锁。

9.mActivityManagerService.systemReady() —— 进入阶段 D。

六、阶段 D：AMS.systemReady() 与开机完成

systemReady 的 goingCallback 中依次执行：

10.AMS.startObservingNativeCrashes()，各服务 systemReady()（PMS、WMS、Display、NetworkPolicy 等）。

11.startSystemUi(context) —— 启动 com.android.systemui 进程（状态栏 / 导航栏）。

12.startPersistentApps() —— 拉起 android:persistent="true" 的应用（如电话、蓝牙）。

13.startHomeOnAllDisplays() —— 启动 Launcher（ACTION_HOME）。

14.startBootPhase(PHASE_THIRD_PARTY_APPS_CAN_START) —— 第三方应用允许启动。

15.WMS performEnableScreen() -> SurfaceFlinger.bootFinished() —— 退出开机动画、亮屏。

16.解锁用户后进入 PHASE_BOOT_COMPLETED，广播 LOCKED_BOOT_COMPLETED / BOOT_COMPLETED。

最后执行 Looper.loop()，system_server 主线程常驻，等待并处理各服务投递过来的消息。

七、SystemService 生命周期与 Boot Phase

SystemServiceManager.startService(Class) 的套路：

反射构造 -> mServices.add(service) -> service.onStart()

-> publishBinderService(name, binder) -> ServiceManager.addService(...)

也可 publishLocalService() 注册到 LocalServices（仅进程内可见，免去 Binder 开销）

一个 SystemService 有三种对外暴露方式：publishBinderService（跨进程，进 ServiceManager）、publishLocalService（进程内，进 LocalServices）、SystemServiceRegistry（客户端侧缓存，供 getSystemService 使用）。

Boot 阶段回调 startBootPhase(int)，数值即先后顺序：

| Phase | 常量 | 含义 |
| --- | --- | --- |
| 100 | PHASE_WAIT_FOR_DEFAULT_DISPLAY | 等待默认显示 |
| 480 | PHASE_LOCK_SETTINGS_READY | Settings 可读写 |
| 500 | PHASE_SYSTEM_SERVICES_READY | 核心系统服务就绪 |
| 550 | PHASE_ACTIVITY_MANAGER_READY | AMS 就绪，可启动应用进程 |
| 600 | PHASE_THIRD_PARTY_APPS_CAN_START | 三方应用可启动 |
| 1000 | PHASE_BOOT_COMPLETED | 开机完成 |

八、崩溃与守护

●RuntimeInit 的 UncaughtHandler 捕获 system_server 未处理异常：写 DropBox、打印日志，然后 killProcess 自杀。

●Zygote 的 pid-watcher 检测到 system_server 死亡：Zygote 连带自杀，framework 整体重启（kernel 不重启，属于 framework reboot）。

●init 的 onrestart 负责重新拉起 zygote、surfaceflinger 等依赖服务。

●Watchdog 负责检测 Binder 调用卡死与关键服务锁死，超时同样触发 framework 重启。

九、调试与性能观测点

adb logcat -b events | findstr boot_progress

boot_progress_start / boot_progress_system_run

boot_progress_pms_start / pms_system_scan_start / pms_data_scan_start

boot_progress_pms_scan_end / boot_progress_pms_ready

boot_progress_ams_ready / boot_progress_enable_screen

adb logcat -s SystemServer SystemServiceManager

典型耗时：PMS 扫包与 startOtherServices 是 system_server 启动的两大耗时点，整体通常为数秒级。可用 boot_progress 事件之间的时间差定位瓶颈阶段。

十、总结

SystemServer = Zygote fork 出的 framework 承载进程：先完成运行时与 Binder 初始化，再按依赖关系分三批启动上百个系统服务，最后由 AMS.systemReady() 拉起 SystemUI、Launcher 与三方应用，退出开机动画后主线程进入 Looper.loop() 常驻。

附录　关键源码文件清单

| 文件 | 作用 |
| --- | --- |
| frameworks/base/services/java/com/android/server/SystemServer.java | 主入口与三阶段编排 |
| .../core/java/com/android/server/SystemServiceManager.java | 服务生命周期、startBootPhase |
| .../core/java/com/android/server/SystemService.java | 服务基类与 Phase 常量 |
| .../core/java/com/android/server/am/ActivityManagerService.java | setSystemProcess() / systemReady() |
| .../core/java/com/android/server/pm/PackageManagerService.java | main() 扫包与就绪回调 |
| .../core/java/com/android/server/Watchdog.java | 死锁与卡死监控 |
| frameworks/base/core/java/com/android/internal/os/ZygoteInit.java | forkSystemServer、zygoteInit |
| frameworks/base/core/jni/com_android_internal_os_Zygote.cpp | nativeForkSystemServer |
| frameworks/base/cmds/app_process/app_main.cpp | onZygoteInit 启动 Binder 线程池 |