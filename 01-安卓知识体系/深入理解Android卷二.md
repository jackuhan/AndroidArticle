# 深入理解 Android 卷II（邓凡平）

## 一、书籍速览

| 项目 | 内容 |
| --- | --- |
| 书名 | 深入理解 Android：卷II |
| 作者 | 邓凡平（ThunderSoft 中科创达，Android Framework 开发与维护） |
| 出版社 / 年份 | 机械工业出版社，2012.08 |
| ISBN | 9787111389187 |
| 篇幅 | 正文 440 页（本 PDF 453 页，含封面与前言）；8 章 |
| 源码基线 | **Android 4.0（ICS / IceCreamSandwich）** |
| 定位 | 卷 I 的姊妹篇。**卷 I 讲 Native 层与系统服务，卷 II 讲 Android Framework 的 Java 层核心服务**，是「Android Java Framework 源码分析」的先头部队 |
| 适合谁 | 已读过卷 I（至少读过卷 I 第 6 章 Binder）、想啃 system_server 里那些服务的工程师；做启动优化、安装/权限、耗电、ANR、跨进程数据的人 |
| 前置知识 | Java + AIDL + Binder 基础、Android 四大组件、Linux 进程与权限模型、SQLite 基础、会读 AOSP Java 源码 |
| 一句话价值 | **把 system_server 里最硬核的四个服务（PKMS / PMS / AMS / ContentProvider）逐个剖开**，让你第一次真正看懂「Android 的 Java 层到底在忙什么」 |

本总结的来源方式说明：原 PDF 为**纯图片扫描件且无书签目录**，无法提取正文与章节结构。本 md 的**章节与小节标题、起始页码均来自出版社公开目录与作者本人公开发布的全文（作者曾在网络上全文转载卷 II）**，可信度较高；具体的类名、方法名、调用链、数据结构是基于 Android 4.0 AOSP 源码与该书公开内容整理还原的领域知识。**章节名与页码可信，代码细节以源码为准**；个别小节内容可能与原书措辞有出入。

一处需要**纠正的常见误解**：MediaScanner 不在卷 II，它在**卷 I 第 10 章**。卷 II 的七大主题是 Java Binder / MessageQueue、SystemServer、PackageManagerService、PowerManagerService、ActivityManagerService、ContentProvider、ContentService + AccountManagerService。

## 二、知识地图

```
┌──────────────────────────────────────────────────────────────────────────┐
│                   第2章 基础设施（Java 层的"地"）                          │
│   Java Binder: IBinder / Binder / BinderProxy / BinderInternal / Parcel   │
│   MessageQueue: nativeInit / nativePollOnce / nativeWake (epoll)          │
└───────────────┬──────────────────────────────────────────────────────────┘
                │  第3章 SystemServer：服务群英会（含 6 个小服务剖析）
┌───────────────┴──────────────────────────────────────────────────────────┐
│                       第四章 ~ 第八章：四大核心服务                        │
│                                                                          │
│   Ch4 PackageManagerService    APK 安装/卸载/解析/查询/权限                │
│        └─ Settings / PackageParser / Installer(installd) / IntentResolver │
│                                                                          │
│   Ch5 PowerManagerService      WakeLock / Power键 / Battery               │
│        └─ LightService / BatteryService / BatteryStatsService             │
│                                                                          │
│   Ch6 ActivityManagerService   Activity 启动 / Broadcast / 进程管理 / Crash│
│        └─ ProcessRecord / ActivityStack / BroadcastQueue / oom_adj        │
│                                                                          │
│   Ch7 ContentProvider          启动/创建 / SQLite / Cursor / fd 跨进程     │
│        └─ ContentResolver / IContentProvider(Transport) / CursorWindow    │
│                                                                          │
│   Ch8 ContentService + AccountManagerService                              │
│        └─ 数据更新通知机制 / 账户管理 / SyncManager 数据同步               │
└──────────────────────────────────────────────────────────────────────────┘
```

一句话：**第 2 章给你工具，第 3 章给你舞台，第 4-8 章是舞台上五个最重要的演员。**

## 三、章节脉络与核心干货

### 第 1 章 搭建 Android 源码工作环境（p1）

| 小节 | 要点 |
| --- | --- |
| 1.1 Android 系统架构（p2） | 与卷 I 呼应，重点是 **Java Framework 层**在整个架构中的位置 |
| 1.2.1/1.2.2 下载与编译（p3/p4） | Android 4.0 源码 `repo init -b android-4.0.1_r1`，JDK 6，`make -j4` |
| 1.2.3 Eclipse 调试 system_process（p5） | **本书方法论的关键**：用 Eclipse 远程 attach 到 `system_server` 进程调试，配合 Coffee Bytes Java 插件折叠代码；这一步决定了后面所有章节的分析方式——**不是静态读代码，而是动态调代码** |

### 第 2 章 深入理解 Java Binder 和 MessageQueue（p12）

#### 2.2 Java 层 Binder 架构（p13）

```
Java 层                                Native 层（通过 JNI 打通）
IBinder (接口)                          IBinder.h / BBinder / BpBinder
 ├─ Binder      （服务端 Bn 代表）  ────  JavaBBinder (android_util_Binder.cpp)
 │    └─ Binder.onTransact() 回调              └─ 持有 jobject，转调 Java onTransact
 └─ BinderProxy （客户端 Bp 代表）  ────  BpBinder（保存在 mObject 里）
      └─ transact() → BinderProxy.transactNative → BpBinder::transact
BinderInternal  (框架内部类，含 GcWatcher)
Parcel          (数据容器，持有 native Parcel*)
```

| 关键点 | 说明 |
| --- | --- |
| 2.2.2 初始化 Java 层 Binder 框架（p14） | `ZygoteInit` 启动时调 `BinderInternal` 的 native 初始化（`android_util_Binder.cpp` 的 `int_register_android_os_Binder` 等），把 Java 类与 native 类的方法表建好；`BinderInternal.getContextObject()` → `ProcessState::getContextObject(NULL)` → 拿到 handle=0 的 `BpBinder`，再包装成 `BinderProxy` |
| 2.2.3 `addService` 实例（p17） | `ServiceManager.addService(name, service)` → `getIServiceManager()`（缓存的单例 `sServiceManager`）→ `BinderProxy.transact(ADD_SERVICE_TRANSACTION)` → 走 native；服务端传进来的 `Binder` 对象在 `Parcel.writeStrongBinder` 时被包成 **JavaBBinderHolder / JavaBBinder**，它的 `onTransact` 反过来调 Java 的 `Binder.execTransact` → `onTransact`。**这是一条 Java→native→Java 的往返链** |
| `GcWatcher` | `BinderInternal` 的内部类，专门处理 **Binder 对象的垃圾回收协调**：Java 层的 `BinderProxy` 需要通知 native 侧减少 `BpBinder` 的引用（`decRefsAndDestroy` / `mObjects` 清理），靠它在 GC 后做一次回调 |
| 2.2.4 总结（p26） | Java 层 Binder 是 native 层 Binder 的**镜像**：`Binder`↔`BBinder`、`BinderProxy`↔`BpBinder`、`Parcel` 同构；真正的通信能力仍在 native |

#### 2.3 心系两界的 MessageQueue（p27）

| 小节 | 核心 |
| --- | --- |
| 2.3.1 创建（p27） | `MessageQueue` 构造 → `nativeInit` → 创建 `NativeMessageQueue`（C++）→ 内部持有一个 native `Looper`；native `Looper` 用 **epoll** 监听 fd，`mWakeReadPipeFd`/`mWakeWritePipeFd`（4.0 时代是 pipe，后续版本改 eventfd）用于唤醒 |
| 2.3.2 提取消息（p28） | `MessageQueue.next()`：先处理 Java 层的「同步屏障/异步消息」与 `IdleHandler`，无消息则 `nativePollOnce(ptr, nextPollTimeoutMillis)` 阻塞 |
| 2.3.3 `nativePollOnce`（p31） | `pollInner` → `epoll_wait`；被唤醒后先处理 **native 层注册的 fd 回调**（`Looper::addFd` 注册的 `LooperCallback`，如 `InputEventReceiver` 把触摸事件接进主线程的 Looper），再返回 Java 层取消息。**这就是「MessageQueue 心系两界」的含义：它同时是 Java 消息队列和 native epoll 循环的载体** |
| 2.3.4 总结（p41） | 唤醒靠 `nativeWake`（写 pipe/eventfd），`enqueueMessage` 在插入头部消息或屏障时触发；`nativeWake` 写一次字节即可打断 `epoll_wait` |

**面试价值点**：Android 主线程的「消息循环」其实是**一个 epoll 循环**，`MessageQueue` 是 Java/native 两界的桥。input 事件不是通过 `Message` 走队列的，而是通过 native `addFd` 挂在同一个 epoll 上——这解释了为什么触摸事件和 `Handler` 消息能在同一个线程里统一调度。

### 第 3 章 深入理解 SystemServer（p44）

| 小节 | 核心 |
| --- | --- |
| 3.2.1 main（p45） | `SystemServer.main` → `init1`（native `system_init`，创建 SurfaceFlinger/SensorService 等 native 服务并回调 `init2`）→ `init2` 创建 `ServerThread` |
| 3.2.2 service 群英会（p48） | 服务**分批**启动：`EntropyService` → `PowerManagerService` → `ActivityManagerService` → `PackageManagerService` → `WindowManagerService` → ... → `ContentService` / `AccountManagerService`；顺序有依赖（PKMS 要在 AMS 之前可用，AMS 的 `installSystemProviders` 依赖 PKMS 就绪） |

六个小服务剖析（本章的定位是「拿软柿子练手，掌握分析套路」）：

| 服务 | 机制 | 一句话 |
| --- | --- | --- |
| `EntropyService`（p49） | 定期把自身生成的随机数据写回 `/dev/urandom`，并维护 `/data/system/entropy.dat` | 保证**重启后系统熵池不为空**，避免启动时随机数质量差导致密钥弱 |
| `DropBoxManagerService`（p50） | `/data/system/dropbox`，`addText`/`addData`，tag 形如 `data_app_crash`、`system_app_anr`、`wtf`；配额由 Settings（`dropbox_age_seconds`、`dropbox_max_files`、`dropbox_quota_kb`）控制 | 系统级的**崩溃/ANR 黑匣子**，`dumpsys dropbox` 可读 |
| `DiskStatsService`（p56） | `reportFreeSpace` 磁盘统计，本质是 `statfs` | 给 `dumpsys diskstats` 用的小工具 |
| `DeviceStorageMonitorService`（p58） | 监听 `/data` 剩余空间，低于阈值广播 `ACTION_DEVICE_STORAGE_LOW`，恢复时 `ACTION_DEVICE_STORAGE_OK`；阈值与 `mMemLowThreshold` 相关 | 「存储空间不足」通知的来源，也影响 `cache` 清理策略 |
| `SamplingProfilerService`（p60） | 基于 `SamplingProfilerIntegration`，用采样方式抓 `system_server` 的栈并 dump | 早期性能剖析工具（现代被 `simpleperf`/`perfetto` 取代） |
| `ClipboardService`（p64） | `IClipboard`，`setPrimaryClip`/`getPrimaryClip`，权限管理（p69）：对剪贴板访问做 uid 校验与「应用在前台/输入法」限制 | 剪贴板是**全局共享的跨进程数据区**，权限是重点 |

### 第 4 章 深入理解 PackageManagerService（p74）

#### 4.3 `main` 与构造函数（p77）：三段式

| 阶段 | 页码 | 核心动作 |
| --- | --- | --- |
| 前期准备（p78） | `PKMS.main` → `new PackageManagerService()` 之前 | 创建 `Settings`（读 `packages.xml`）、创建 `Installer`（连 `installd`）、`PackageParser` 的资源准备、读 `/system/etc/permissions/*.xml` 的 feature 与权限映射、创建 `SharedUserSetting`（`android.uid.system` 等） |
| 扫描 Package（p90） | `scanDirLI` | 依次扫 `/system/framework`、`/system/app`、`/system/priv-app`（4.0 已引入）、`/data/app`、`/vendor/app`；对每个 APK 走 `scanPackageLI` |
| 扫尾（p105） | `updatePermissionsLPw` 等 | 收敛权限、写回 `packages.xml` 与 `packages.list`、为升级做兼容处理 |

#### 核心数据结构

| 类 | 作用 |
| --- | --- |
| `PackageParser.Package` | 一个 APK 解析后的**内存表示**：`activities` / `receivers` / `providers` / `services` / `requestedPermissions` / `mVersionCode` / `applicationInfo` |
| `PackageSetting` | **持久化层**的 package 记录，与 `Package` 配对存在 `Settings.mPackages` 里（区分「解析出来的」和「安装记录」） |
| `Settings` | 全局安装状态：`mPackages`、`mSharedUsers`、`mUserIds`、`mPendingPackages`；读写 `/data/system/packages.xml`（+ `packages-backup.xml`、`packages-stopped.xml`、`packages.list`） |
| `ActivityInfo` / `ServiceInfo` / `ProviderInfo` / `PermissionInfo` | 组件与权限的描述体 |
| `PackageManager`（抽象类）+ `ApplicationPackageManager` | 对 App 暴露的 **SDK 子集**；内部靠 `mPM`（`IPackageManager.Stub.Proxy`）走 Binder |
| `IPackageManager.Stub` / `.Proxy` | aidl 生成，`PKMS` 继承 Stub（服务端），`ApplicationPackageManager` 持 Proxy（客户端） |

#### 4.4 APK 安装流程（p105）

```
adb install / pm install
  → PMS.installPackageWithVerification(uri, observer, flags, installerPackageName)
  → PackageHandler 发 INIT_COPY → 绑定 DefaultContainerService（MCS_BOUND）
  → START_COPY：把 APK 复制到 /data/app（或 ASec 到 sdcard），做空间检查
  → findFlags / 校验签名（PackageParser.collectCertificates）
  → scanPackageLI：解析 AndroidManifest → 生成 Package → 加入 mPackages
  → installd 做 dexopt（生成 odex/dalvik-cache）
  → updateSettingsLI：更新 Settings + 写 packages.xml
  → sendPackageBroadcast(ACTION_PACKAGE_ADDED) + 通知 observer（INSTALL_SUCCEEDED）
```

| 关键点 | 说明 |
| --- | --- |
| `DefaultContainerService` | 一个**独立进程**（`com.android.defcontainer`）里的服务，专门帮 PMS 做「大文件复制」，因为它有 `WRITE_EXTERNAL_STORAGE` 等权限且崩溃不会拖垮 system_server |
| `installd`（p131） | `/system/bin/installd` 守护进程，通过 socket `/dev/socket/installd` 收命令：`dexopt`、`movedex`、`rmdex`、`remove`、`rename`、`fixuid`、`mkuserdata`、`free_cache` 等。**PMS 自己不碰文件系统**，所有涉及 `/data` 的高权限操作都交给 installd |
| `installPackageWithVerification`（p109） | 带**安装验证**：`PackageVerificationState` + `requiredVerifierPackage`，交给验证器（如 Google Play 的 Verify Apps）异步确认，超时或拒绝会中止安装。这是「未知来源应用风险提示」的机制基础 |
| `pm`（p107） | `pm install -r / -d / --user` 的实现走 `Pm` → `IPackageManager`，是调试与自动化测试常用的绕过方式 |

#### 4.5 `queryIntentActivities`（p124）

- `Intent` / `IntentFilter`（p124）：匹配四要素——**action、category、data（URI 的 scheme/host/path + mimeType）、priority**。
- `IntentResolver`（p128）：`ActivityIntentResolver` 内部按 action → category → data scheme/mime 建多级 HashMap 索引，`addFilter` 注册、`queryIntent` 匹配，最后按 priority 排序返回 `ResolveInfo`。
- 这条链是**「隐式 Intent → 具体组件」**的实现，也是 `startActivity` 里 `resolveIntent` 的底层；与 AMS、PKMS 的分工是：**AMS 负责调度，PKMS 负责「这个 Intent 该找谁」**。

### 第 5 章 深入理解 PowerManagerService（p139）

| 小节 | 核心 |
| --- | --- |
| 5.2.1/5.2.2 构造与 `init`（p141） | 由 `ServerThread` 创建；`init` 走 native（`com_android_server_PowerManagerService.cpp`）初始化与 **lights HAL** 的交互，创建 `LightsService`；`init` 里还注册了 `Watchdog.Monitor` |
| 5.2.3 `systemReady`（p147） | 读 `Settings` 的屏幕超时、屏保等配置，注册 `SettingsObserver`，启动电池服务联动 |
| 5.3 `WakeLock`（p149） | 客户端 `PowerManager.newWakeLock` → `PowerManager.WakeLock.acquire()` → `PMS.acquireWakeLock` |

**WakeLock 核心机制**

- 客户端（p149）：`WakeLock` 内部**带引用计数**（不是重入锁，`mCount` 控制首次 acquire 才真正下发、最后一次 release 才释放），可用 `setReferenceCounted(false)` 关掉计数；`acquire(timeout)` 带超时自动释放。
- 服务端（p151）：`PMS.acquireWakeLock(flags, token, tag, ws)` → 校验 `WAKE_LOCK` 权限与 uid → 生成 `PowerManagerService.WakeLock` 放入 `mLocks` → 按 flags 决定行为：
  - `PARTIAL_WAKE_LOCK`（CPU 锁）：写 `/sys/power/wake_lock`，CPU 保持唤醒
  - `SCREEN_DIM_WAKE_LOCK` / `SCREEN_BRIGHT_WAKE_LOCK` / `FULL_WAKE_LOCK`（屏幕锁）：影响 `userActivity` 与屏幕状态机
  - `ACQUIRE_CAUSES_WAKEUP`：acquire 时立刻点亮屏幕
  - `ON_AFTER_RELEASE`：释放后延长一小段亮屏时间
- `Power` / `LightService`（p160）：`Power` 是 native 封装（`android_os_Power.cpp`，写 `wake_lock`/`wake_unlock` 节点）；`LightService` 管理背光、按键灯、通知灯（HAL `lights.h`）。

| 小节 | 核心 |
| --- | --- |
| 5.4.1 `userActivity`（p164） | 任何用户交互（触摸/按键）都会调它，重置屏幕自动关闭的计时器、`mUserState` 状态机推进（亮屏 → dim → off） |
| 5.4.2 Power 键（p167） | `InputManager`（native `com_android_server_InputManager`）拦截 power key → 回调 PMS → `goToSleep`（写 `/sys/power/state` 为 `mem`）/ `wakeUp`；长按走关机/重启菜单 |
| 5.5.1 `BatteryService`（p169） | 监听 `uevent`（`/sys/class/power_supply`）与 native `BatteryPropertiesRegistrar`，广播 `ACTION_BATTERY_CHANGED`（sticky，含 level/scale/plugged/health/status） |
| 5.5.2 `BatteryStatsService`（p172） | 耗电统计核心：记录每个 uid 的 wakelock 持有时间、CPU 时间（`/proc/uid_stat/<uid>/utime`）、网络收发、sensor、GPS、WiFi 用量；持久化到 `batterystats.bin`，供「设置-电池」与 `dumpsys batterystats` 使用 |

### 第 6 章 深入理解 ActivityManagerService（p184）

#### 6.2 初识 AMS（p186）

| 步骤 | 页码 | 动作 |
| --- | --- | --- |
| `main`（p187） | | `AThread` 里 new AMS（因为构造函数需要 Looper），AMS 内部起 `mMainStack`、`mProcessStats`、`mBatteryStatsService`、`mProcessList` 等 |
| `setSystemProcess`（p197） | | 把 `activity`、`meminfo`、`procstats`、`permission` 等注册进 ServiceManager；读取 `/data/system/packages-compat.xml`；`mSystemThread` 绑定，让 system_server 自身也是一个「应用进程」 |
| `installSystemProviders`（p202） | | 安装 SettingsProvider 等系统 ContentProvider，并把它关联到 system_server 进程记录 |
| `systemReady`（p211） | | 启动 `Home`（Launcher）、发 `ACTION_BOOT_COMPLETED`、通知各服务 `systemReady`、启动 `Watchdog` |

**核心数据结构（Android 4.0 版本）**

| 类 | 含义 |
| --- | --- |
| `ProcessRecord` | 一个进程：uid、`ProcessList` 的 adj、`activities`/`services`/`receivers`/`publishers` 集合、`thread`（`IApplicationThread`）、`deathRecipient` |
| `ActivityRecord` | 一个 Activity 实例：`intent`、`info(ActivityInfo)`、`task`(TaskRecord)、`processName`、`state` |
| `TaskRecord` | 任务栈：`mActivities` 列表、`intent`、`affinity`、`numActivities` |
| `ActivityStack`（4.0 里 `mMainStack`） | 栈管理：`mHistory`（`ArrayList<ActivityRecord>`）、`resumeTopActivityLocked`、`startActivityLocked`、各种 `*_LOCKED` 状态 |
| `ServiceRecord` / `BroadcastRecord` / `BroadcastQueue` | Service 与广播的记录体；`BroadcastQueue` 分 **foreground（10s ANR）** 与 **background（60s ANR）** 两条队列 |

#### 6.3 `startActivity`（p219）：全书最长的一条调用链

```
am start -n pkg/.Act
  → AMS.startActivityAndWait (p221)    通过 IActivityManager (ActivityManagerNative.getDefault)
  → ActivityStack.startActivityMayWait → resolveIntent（问 PKMS）
  → ActivityStack.startActivityLocked (p230)
        · 权限校验 (checkPermission)
        · Intent.FLAG_ACTIVITY_NEW_TASK / CLEAR_TOP / SINGLE_TOP 处理
        · launchMode (standard/singleTop/singleTask/singleInstance) 决定复用哪个 Task
        · taskAffinity 归属
        · 找到或创建 TaskRecord，构造 ActivityRecord 压入 mHistory
  → ActivityStack.resumeTopActivityLocked
        → 若目标 Activity 所在进程已存在：realStartActivityLocked → app.thread.scheduleLaunchActivity
        → 若进程不存在：ActivityStackSupervisor.startSpecificActivityLocked
              → AMS.startProcessLocked → Process.start("android.app.ActivityThread")  → zygote fork
  → 新进程 ActivityThread.main → attach(false) → AMS.attachApplication
        → bindApplication → installContentProviders → realStartActivityLocked
  → ActivityThread.scheduleLaunchActivity → handleLaunchActivity → performLaunchActivity
        · LoadedApk.getClassLoader 加载 dex
        · ContextImpl.createActivityContext
        · Instrumentation.newActivity（反射构造）
        · Activity.attach（建 Window、WindowManager）
        · Instrumentation.callActivityOnCreate → Activity.onCreate
  → handleResumeActivity → onResume → makeVisible（通过 WMS 真正显示）
```

**必背的几个分支点**：`launchMode` 决定「复用还是新建」、`taskAffinity` 决定「归到哪个栈」、`FLAG_ACTIVITY_*` 决定「清栈还是叠加」、`startActivityForResult` 会限制 `NEW_TASK`（用了就拿不到 result）。

#### 6.4 Broadcast（p265）

| 阶段 | 页码 | 机制 |
| --- | --- | --- |
| `registerReceiver`（p267） | | App 侧 `LoadedApk.ReceiverDispatcher` 里有一个 **`InnerReceiver`（`IIntentReceiver.Stub`，是 Binder）**，把它和 `IntentFilter` 一起交给 AMS 注册。AMS 侧存 `mRegisteredReceivers` + `mReceiverResolver` |
| `sendBroadcast`（p272） | | `broadcastIntentLocked`：静态注册的（Manifest 声明）走 `mParallelBroadcasts`? 实际是——**动态注册（registered）的进 parallel 队列一次性并行分发，静态注册的与有序广播进 ordered 队列串行分发**，按 priority 排序；还要做权限、protection level、`FLAG_RECEIVER_*` 处理 |
| `BROADCAST_INTENT_MSG`（p276） | | `scheduleBroadcastsLocked` 发消息，主循环 `processNextBroadcast` 逐个投递 |
| 应用进程处理（p282） | | `ApplicationThread.scheduleRegisteredReceiver` → `ReceiverDispatcher.performReceive` → `BroadcastReceiver.onReceive` → 必须调 `finish()`（有序广播要把 result 传下去） |
| ANR（p284） | | 从投递开始计时，**前台队列 10s、后台队列 60s** 内没 `finish` 就触发 `BroadcastQueue` 的 `broadcastTimeoutLocked` → `appNotResponding` |

#### 6.6 进程管理（p287）

- 6.6.1 Linux 进程管理（p287）：`oom_score`、`/proc/<pid>/oom_score_adj`、内核 OOM killer。
- 6.6.2 Android 的进程管理（p289）：**按「重要性」而不是「内存占用」杀进程**——`ProcessList` 定义了一批 adj 常量：

| adj | 含义 |
| --- | --- |
| `FOREGROUND_APP_ADJ = 0` | 前台应用进程 |
| `VISIBLE_APP_ADJ = 1` | 可见但非前台（如被 dialog 盖住） |
| `PERCEPTIBLE_APP_ADJ = 2` | 可感知（如后台音乐播放） |
| `SERVICE_ADJ = 5` | 有正在运行的 Service |
| `HOME_APP_ADJ = 6` | Launcher |
| `PREVIOUS_APP_ADJ = 7` | 上一个应用（为快速回退保留） |
| `HIDDEN_APP_MIN/MAX_ADJ = 7/15` | 后台进程，按 LRU 排序 |
| `SERVICE_B_ADJ = 8`、`CACHED_APP_*_ADJ` | Service 的次级与纯缓存进程 |

- `updateOomAdjLocked`（p294）：AMS 在组件状态变化时重算所有进程的 adj，通过 `ProcessList.setOomAdj` 写到 `/proc/<pid>/oom_score_adj`；真正动刀的是内核的 **LowMemoryKiller（lmk）** 驱动，按剩余内存阈值 + adj 分级收割。
- **「杀进程」不是 AMS 直接 kill**，AMS 只负责**打分**，内核 lmk 负责**执行**。

#### 6.7 App Crash（p305）

`handleApplicationCrash`（p306）→ 收集 `ApplicationErrorReport`（进程名、栈、时间）→ 写 DropBox（`data_app_crash`）→ 弹 `AppErrorDialog`（用户可选「强行关闭」）→ `killProcess` 清理 → `binderDied`（p309）触发 `AppDeathRecipient.binderDied` → `cleanUpApplicationRecordLocked` 摘掉该进程的所有 Activity/Service/Receiver/provider 记录。

### 第 7 章 深入理解 ContentProvider（p316）

| 小节 | 核心 |
| --- | --- |
| 7.2.1 `getContentResolver`（p318） | `ContextImpl.getContentResolver()` → `ApplicationContentResolver`（`ContextImpl` 的内部类），它只是 `ContentResolver` 的一个带进程信息的壳 |
| 7.2.2 `MediaStore.Images.Media.query`（p319） | 以 MediaProvider 为实例剖析 Provider 的启动：`acquireProvider(uri)` → `ActivityThread.acquireProvider` → 若本地已有（同进程）直接返回；否则 `AMS.getContentProviderImpl` → 若 Provider 未启动则 `startProcessLocked`（**拉起 MediaProvider 所在进程**）→ 新进程 `ActivityThread.installProvider` 创建实例并调 `onCreate` → 把 `IContentProvider` 注册回 AMS → 客户端拿到 `ContentProviderProxy` |
| Provider 的 Binder 实体 | `ContentProvider.Transport`（继承 `ContentProviderNative`），即 `IActivityManager.ContentProviderHolder` 里携带的 `IContentProvider`。**Provider 是四大组件里唯一在进程启动时就可能被拉起、且可以「按需启动」的组件** |
| 7.3 SQLite（p330） | `SQLiteDatabase` / `SQLiteOpenHelper` / `SQLiteSession` / `SQLiteConnectionPool` / `SQLiteQuery` / `SQLiteCursorDriver` / `CursorWindow`；`enableWriteAheadLogging`（WAL）与 `setMaxSqlCacheSize` 等 |
| 7.4 `Cursor.query`（p345） | `SQLiteQueryBuilder` 拼 SQL → `rawQueryWithFactory` → `SQLiteCursor.fillWindow`：**Cursor 不是一次性把所有行读出来，而是把查询结果加载到一个 `CursorWindow`（ashmem 共享内存块，默认 2MB）里，按页填充**；`getCount` 可能触发额外填充，`moveToPosition` 越界会触发重新定位 |
| 7.5 `Cursor.close`（p368） | 客户端 `close` → 通过 `IContentProvider` 通知服务端释放 → 服务端 `SQLiteCursor.close` 释放 `CursorWindow`；`finalize` 兜底（p372，靠 `CloseGuard` 在泄漏时报 `A SQLite object was leaked`）。**忘记 close Cursor 会造成 ashmem 与 sqlite statement 泄漏** |
| 7.6 `openAssetFileDescriptor`（p373） | 跨进程传递**文件描述符**：`ContentProvider.openTypedAssetFile` 返回 `ParcelFileDescriptor` → Binder 传递 fd 时由内核 `dup` 到目标进程（binder 驱动特判 `BINDER_TYPE_FD`）→ 客户端获得一个可用的 fd（p379 讨论了这种传递的生命周期与泄漏风险）。这是「文件不落拷贝、直接共享 fd」的关键能力 |

### 第 8 章 深入理解 ContentService 和 AccountManagerService（p386）

#### 8.2 数据更新通知机制（p387）

```
ContentResolver.registerContentObserver(uri, notifyForDescendents, observer)
  → ContentService.registerContentObserver（IContentService，Binder 到 system_server）
        → ObserverNode 树：按 URI 的 path 段建树，注册者挂在节点上
ContentResolver.notifyChange(uri, observer, syncToNetwork)
  → ContentService.notifyChange
        → ObserverNode.dispatchChange：沿 URI 树匹配（notifyForDescendents 决定是「精确匹配」还是「前缀子树匹配」）
        → 逐个回调 IContentObserver.onChange（跨进程回到各客户端的 ContentObserver）
        → syncToNetwork=true 时还会通知网络同步框架（SyncManager）
```

| 关键点 | 说明 |
| --- | --- |
| 为什么要有 ContentService | 观察者是**跨进程**的（A 进程监听 B 进程 Provider 的数据变化），必须有一个中枢保存注册表；把它放 system_server 而不是各个 Provider 进程，是为了**Provider 进程死了通知表还在**，且统一做权限与 user 隔离 |
| 8.2.4 深入探讨（p393） | 讨论 `notifyChange` 的开销（跨进程回调风暴）、`syncToNetwork` 的副作用、以及「观察者泄漏」（注册后不注销会一直被回调，且持有客户端 Binder 引用） |

#### 8.3 AccountManagerService（p395）

| 要点 | 说明 |
| --- | --- |
| 8.3.1 初识（p396） | `IAccountManager` 的 aidl 服务；数据存在 `/data/system/accounts.db`（`AccountManagerService.AccountsDb`）；**AMS 本身不认识任何具体账号类型**，真正的认证逻辑由各 App 提供的 `AbstractAccountAuthenticator` 实现 |
| 8.3.2 `addAccount`（p402） | 客户端 `AccountManager.addAccount` → `IAccountManager.addAccount` → AMS 根据 `accountType` 找到对应 App 的 `AuthenticatorDescription`（由 PKMS 扫描 `android.accounts.AccountAuthenticator` 这个 intent-filter 得到）→ **bind 该 App 的 Authenticator Service**，拿到 `IAccountAuthenticator` → 调 `addAccount` 让它弹自己的 UI → 认证完成后把 `Account` + `authToken` 写回 accounts.db |
| 权限 | `GET_ACCOUNTS` 读取、`MANAGE_ACCOUNTS`/`USE_CREDENTIALS` 修改；AMS 对 uid 做严格校验，防止任意 App 拿到别人的 token |

#### 8.4 数据同步 SyncManager（p415）

| 要点 | 说明 |
| --- | --- |
| 8.4.1 初识（p415） | `SyncManager` 由 ContentService 所在的 system_server 创建；同步能力由 App 提供 `AbstractThreadedSyncAdapter`（通过 `android.content.SyncAdapter` 的 intent-filter 被发现） |
| 8.4.2 `requestSync`（p424） | `ContentResolver.requestSync(account, authority, extras)` → `SyncManager.scheduleSyncOperation` → `SyncOperation` 入队 → 检查网络状态（`ConnectivityManager`）、是否 `SYNC_EXTRAS_MANUAL`、是否在省电限制中 → bind 目标 App 的 SyncService → 调 `ISyncAdapter.startSync` → 通过 `SyncResult` 回报结果 |
| 存储 | `SyncStorageEngine` 把同步状态、周期、pending 操作存在 `/data/system/sync/` 与 accounts.db 的 extras 表里（4.0 是 `syncmanager.xml`） |
| 意义 | 这是 Android「**账户 + 后台数据同步**」（联系人、日历、邮件）的统一调度框架，也是后来 `JobScheduler`/`WorkManager` 的思想前身 |

## 四、精华提炼

1. **Java Binder 是 native Binder 的镜像**：`Binder`↔`BBinder`，`BinderProxy`↔`BpBinder`，`Parcel` 同构；`BinderInternal.getContextObject()` 是拿 handle=0 的入口。
2. **MessageQueue 心系两界**：它是 Java 消息队列 + native epoll 循环的统一载体；input 事件走 `Looper::addFd` 挂在同一个 epoll 上，不进 Message 队列。
3. **SystemServer 启动服务是有依赖顺序的**：Entropy → Power → AMS → PKMS → WMS → 其他 → ContentService/AccountManager。
4. **PKMS 三段式构造**：前期准备（Settings/Installer/权限表）→ 扫目录（`/system/framework`、`/system/app`、`/data/app`、`/vendor/app`）→ 扫尾写 `packages.xml`。
5. **PMS 不碰文件系统**：所有 `/data` 操作交给 `installd`（socket `/dev/socket/installd`），PMS 只做策略与元数据管理。
6. **WakeLock 有引用计数**：默认 counted，第一次 acquire 才真正下发、最后一次 release 才释放；`PARTIAL_WAKE_LOCK` 只保 CPU 不亮屏。
7. **AMS 只负责「打分」，不负责「杀进程」**：`updateOomAdjLocked` 把 adj 写进 `/proc/<pid>/oom_score_adj`，动刀的是内核 lmk/LMK 驱动。
8. **`startActivity` 的三个决策点**：`launchMode`（复用还是新建）、`taskAffinity`（归哪个栈）、`FLAG_ACTIVITY_*`（清栈还是叠加）。
9. **广播两条队列**：动态注册走 parallel（并行），静态注册与有序广播走 ordered（串行，按 priority）；**前台 10s、后台 60s 超时 ANR**。
10. **ContentProvider 是「按需拉起」的组件**：`acquireProvider` 时发现进程不存在会直接 `startProcessLocked`，这也是为什么「查一次联系人会拉起一个进程」。
11. **Cursor 是分页的**：查询结果填进 `CursorWindow`（ashmem），`fillWindow` 按需填充，不 close 会泄漏共享内存与 sqlite statement。
12. **Binder 能传文件描述符**：`openAssetFileDescriptor` 靠驱动 `dup` fd 到目标进程，实现零拷贝的文件共享。

## 五、知识点扩展（超出原书，延伸到当下）

> 标注：**【原书】** = Android 4.0 时代书中内容；**【扩展】** = 现代 AOSP 的演进。

### Java Binder 与 MessageQueue【原书 Ch2】

| 扩展点 | 说明 |
| --- | --- |
| `Binder.allowBlocking` / `setWarnOnBlocking`（Android 9+） | 调用阻塞式 Binder 前必须先 `allowBlocking(binder)`，否则在 `setWarnOnBlocking(true)` 时会打警告。目的是**避免在主线程做阻塞式 IPC** |
| `ShellCommand` / `Binder` 调试 | `adb shell dumpsys`、`service call`、`cmd` 命令走 `Binder.onShellCommand` |
| `Looper` 的 fd 机制改为 eventfd | 4.0 是 pipe，现代 AOSP 用 **eventfd**，唤醒开销更小 |
| `MessageQueue` 与同步屏障 | Android 4.1 引入 `postSyncBarrier` + `Message.isAsynchronous`（Choreographer 的 VSync 消息就是异步消息，用于保证 UI 优先渲染），配套 `Choreographer.postFrameCallback` |
| Handler 的替代 | Kotlin 协程 + `Dispatchers.Main`、Jetpack `lifecycleScope`；但底层仍是同一个 `Looper` |
| `Looper` 性能诊断 | Android 9+ 提供 **`Looper.setMessageLogging` + `BlockCanary` 类方案**、`perfetto` 的 `Looper.dispatch` trace、`FrameMetricsAggregator` 测慢消息 |

### SystemServer【原书 Ch3】

- **【扩展】** Android 7+ 引入 `SystemServiceManager.startService` 与**生命周期阶段**（`PHASE_WAIT_FOR_DEFAULT_DISPLAY` → `PHASE_LOCK_SETTINGS` → `PHASE_SYSTEM_SERVICES_READY` → `PHASE_ACTIVITY_MANAGER_READY` → `PHASE_THIRD_PARTY_APPS_CAN_START` → `PHASE_BOOT_COMPLETED`），服务按阶段启动，替代 4.0 时代的「顺序硬编码」。
- **【扩展】** Android 9+ 支持 `startBootstrapServices` / `startCoreServices` / `startOtherServices` 三段；Android 12 起大量服务可被标记为**可并行启动**（`ParallelizeSystemServerInit`）。
- **【扩展】** `DropBoxManagerService` 现代版有 `dropbox_quota_percent` 等更精细的配额；Android 8+ 还新增了 `stats` 与 `incident` 体系（`IncidentManager` + `DropBoxManager`）。
- **【扩展】** `ClipboardService` 在 Android 10 加入**剪贴板访问通知**（Toast「XXX 已复制」），Android 13 起对剪贴板历史与敏感内容（密码）做脱敏与自动清理。

### PackageManagerService【原书 Ch4】

| 扩展点 | 说明 |
| --- | --- |
| `packages.xml` → `PackageManager` 的现代形态 | 现代版本用 `Settings` + `packages.xml` + `package-restrictions.xml` + `runtime-permissions.xml`；Android 10+ 引入 **`PackagesSnapshot` 与 apex 模块管理** |
| 安装器演进 | `PackageInstaller`（Android 5+）取代老的 `InstallAppProgress`，支持**分阶段安装（Session）**、`adopt` 外部存储、Instant Apps |
| `installd` → `PackageManager` 的 dexopt | 现代走 `installd` 的 `dexopt` → `dex2oat`；Android 7 起**混合编译**（interpreter + JIT + profile-guided compilation），安装时只做 quicken/verify，热方法靠 profile 后台优化（`.art` / `.oat` / `app_primary_art`）。**这就是热修复崩溃的根源之一**（见热修复 md） |
| 签名方案 | v1(JAR) → v2(APK Signing Block, 7.0) → v3(密钥轮转, 9.0) → v3.1/4(ADB 增量, 11+)。`PackageParser.collectCertificates` 现代走 `ApkSignatureVerifier` |
| 权限模型 | Android 6.0 起**运行时权限**（`PermissionManagerService`、`AppOpsManager`）；Android 13 细分通知/媒体权限 |
| 扫描加速 | 现代 PMS 对 `/system` 分区用 **cached system apps（`system_package_cache`）** 与并行扫描，缩短开机时间 |
| `intent` 匹配 | `IntentResolver` 结构保留，但新增 `queryIntentActivitiesInternal` 的 flag 过滤（如 `MATCH_DIRECT_BOOT_AWARE`、`MATCH_UNINSTALLED_PACKAGES`）与 `ResolveInfo` 的 `isInstantAppAvailable` |

### PowerManagerService【原书 Ch5】

- **【扩展】** `WakeLock` 的 `/sys/power/wake_lock` 节点在 Android 10+ 被 **`PowerManager` 的 `WakeLock` + `SuspendBlocker` + `suspend_control`** 抽象取代，进一步收紧。
- **【扩展】** Android 6 起 **Doze（device idle）** + **App Standby**（7.0 的 `Doze on the go`），Android 9 引入 **App Standby Buckets（ACTIVE/WORKING_SET/FREQUENT/RARE/RESTRICTED）**，Android 12 引入 **后台电池限制与 `RESTRICTED` bucket**。WakeLock 不再是「保活」的可靠手段。
- **【扩展】** Android 8 起后台服务限制（`startForegroundService` 必须 5 秒内 `startForeground`），Android 12 起后台启动 Activity 被严格限制。
- **【扩展】** `BatteryStatsService` 的数据现在以 `batterystats` 的 `BatteryStatsHistory`（二进制 buffer）存储，`dumpsys batterystats` 与 `Battery Historian` 是标准分析手段；还有 `BatteryManager` 的 `getRemainingEnergy`。
- **【扩展】** 耗电归因现代更依赖 `PowerProfile`（`power_profile.xml`）与 `BatteryStats` 的 `UidProcState`；`BugReport` 是最终手段。

### ActivityManagerService【原书 Ch6】

| 扩展点 | 说明 |
| --- | --- |
| 栈结构重构 | 4.0 是 `mHistory` 单列表；**Android 4.4 引入 `ActivityStackSupervisor`**（多 stack）；**Android 7 引入多窗口（docked/freeform stack）**；**Android 10 引入 `ActivityTaskManagerService`（ATMS）**，从 AMS 里把 Activity/Task/Window 管理拆出去，AMS 只剩进程/服务/广播；Android 12 引入 `WindowContainer`/`Transition`/`TaskFragment` |
| `startActivity` 的现代化 | Android 9+ 引入 **`ActivityStartController` / `ActivityStarter`**（把 230 页长的 `startActivityLocked` 拆成 `ActivityStarter.execute()` 的一系列 `compute*` 步骤）；Android 12 引入 `ActivityLaunchInterceptor` |
| 进程管理 | 内核 OOM killer 被 **LMKD（用户态 Low Memory Killer Daemon）** 取代（Android 9+ 强制）：`lmkd` 通过 **PSI（Pressure Stall Information）** 感知内存压力，按 adj 分级收割，还支持 `kill_one_process` 与 `update_props` 的阈值动态配置 |
| ANR 机制 | 现代 ANR 触发点更多：Service（`ActiveServices` 的 `serviceTimeout`，前台 20s/后台 200s）、Broadcast（前台 10s/后台 60s）、ContentProvider（`CONTENT_PROVIDER_PUBLISH_TIMEOUT` 10s）、InputDispatcher（5s 内无响应窗口）、`Job` 与 `ForegroundService` 也有超时 |
| Crash 处理 | `ActivityManager: handleApplicationCrash` → `AppErrors` → `DropBox` + `ApplicationErrorReport`；现代还有 `UnsafeIntentOperations` 与 `StrictMode` 的检测 |
| 后台限制 | Android 8 起 `backgroundServiceStart` 限制、Android 9 起 `AppOps` 后台定位限制、Android 12 起 `PendingIntent` 必须显式 `FLAG_IMMUTABLE`/`FLAG_MUTABLE` |
| 调试 | `dumpsys activity`、`dumpsys activity processes`、`am start -W`（打印 ThisTime/TotalTime）、`perfetto` 的 `am`/`wm` trace |

### ContentProvider【原书 Ch7】

- **【扩展】** `ContentProvider` 的**启动现在是异步且可被阻断的**：Android 10+ 的 `ContentProvider` 在应用启动时由 `ActivityThread.installContentProviders` 在 `Application.onCreate` 之前安装（`initZygote` 阶段），因此 **Provider 的 `onCreate` 慢会直接拖慢 App 冷启动**，这是启动优化的高频治理点。
- **【扩展】** `CursorWindow` 默认大小从 2MB 调整为可配置；Android 8+ 有 `CursorWindow` 的 `mmap` 优化与 `Cursor.joinOrCreate`。
- **【扩展】** 现代跨进程大数据推荐用 **`SharedMemory`（ashmem 的公共 API，Android 8+）** 或 `MemoryFile`；`ContentProvider` 传 fd 仍是标准做法但要注意 `fd` 泄漏（`StrictMode` 可检测）。
- **【扩展】** `androidx` 的 `Room` / `SQLiteOpenHelper` 替代方案成为主流，`SQLite` 层被 `androidx.sqlite` 与 `SQLiteConnection` 的连接池化改造。

### ContentService / AccountManagerService / SyncManager【原书 Ch8】

- **【扩展】** `AccountManager` 现在受 `android.permission.GET_ACCOUNTS_PRIVILEGED` 与 **Account 可见性限制（Android 8+）** 约束：三方 App 默认不能枚举设备上的所有账户。
- **【扩展】** `SyncManager` 的历史地位被 **`JobScheduler`（Android 5+）→ `WorkManager`（Jetpack）** 取代：现在后台同步/任务统一走 `JobScheduler`，它对接 `Doze` 的白名单、网络约束、电量约束，比 `SyncAdapter` 更通用且更省电。
- **【扩展】** `ContentObserver` 的替代：现代架构推荐用 `Flow`/`LiveData` + `Room` 的 invalidation tracker（内部仍基于 `ContentObserver` + `RoomTrackingLiveData`，原理没变）。

## 六、关键代码 / 数据结构速查

### 6.1 Java Binder 的「往返链」（addService 关键路径）

```java
// 客户端：android.os.ServiceManager
public static void addService(String name, IBinder service) {
    getIServiceManager().addService(name, service, false);
}
// getIServiceManager() 内部：
//   BinderInternal.getContextObject()   → native: ProcessState::getContextObject(NULL)
//                                       → BpBinder(0) → javaObjectForIBinder → BinderProxy
//   ServiceManagerNative.asInterface(obj) → ServiceManagerProxy(BinderProxy)

// 序列化：Parcel.writeStrongBinder(service)
//   → native android_os_Parcel_writeStrongBinder
//   → 若 service 是 Java 的 Binder 对象，取出/创建 JavaBBinderHolder → JavaBBinder
//   → Parcel::writeStrongBinder(BBinder) → flatten_binder → flat_binder_object(type=BINDER)

// 传输：BinderProxy.transact → android_os_BinderProxy_transact → BpBinder::transact
//   → IPCThreadState::transact → ioctl(BINDER_WRITE_READ)

// 服务端：IPCThreadState 收到 BR_TRANSACTION → JavaBBinder::onTransact
//   → JNI 调用 Java 的 Binder.execTransact(code, dataObj, replyObj, flags)
//   → Binder.execTransact → onTransact(code, data, reply, flags)  ← 业务实现在这里
```

### 6.2 `MessageQueue` 的 native 侧骨架

```cpp
// frameworks/base/core/jni/android_os_MessageQueue.cpp
static void android_os_MessageQueue_nativePollOnce(JNIEnv* env, jobject obj,
        jlong ptr, jint timeoutMillis) {
    NativeMessageQueue* nativeMessageQueue = reinterpret_cast<NativeMessageQueue*>(ptr);
    nativeMessageQueue->pollOnce(env, obj, timeoutMillis);
}

void NativeMessageQueue::pollOnce(JNIEnv* env, jobject obj, int timeoutMillis) {
    mInCallback = true;
    // 关键：先跑 native 层注册的 fd 回调（如 InputEventReceiver），再返回 Java 取 Message
    mLooper->pollOnce(timeoutMillis);      // → epoll_wait(mEpollFd, ...)
    mInCallback = false;
    if (exceptionObj) env->Throw(...);     // native 回调里抛的异常带回 Java
}

// Looper::pollInner 的核心
int Looper::pollInner(int timeoutMillis) {
    int result = epoll_wait(mEpollFd, eventItems, EPOLL_MAX_EVENTS, timeoutMillis);
    for (int i = 0; i < eventCount; i++) {
        int fd = eventItems[i].data.fd;
        if (fd == mWakeEventFd) {
            awoken();                       // 消费唤醒事件（eventfd 读掉 8 字节）
        } else {
            // 这是 addFd 注册的外部 fd（input、DisplayEventReceiver、sensor...）
            pushResponse(events, mRequests.valueAt(i));
        }
    }
    for (size_t i = 0; i < mResponses.size(); i++) {
        Response& response = mResponses.editItemAt(i);
        if (response.request.ident == POLL_CALLBACK) {
            response.request.callback->handleEvent(fd, events, data);  // 回调到 Java/native
        }
    }
}
```

### 6.3 APK 安装的状态机（PackageHandler）

```java
// PackageManagerService 内部 Handler 的消息流转（简化）
void doHandleMessage(Message msg) {
    switch (msg.what) {
        case INIT_COPY:
            // 绑定 DefaultContainerService，等 MCS_BOUND 才能开始复制
            if (!mBound) { connectToService(); mPendingInstalls.add(...); }
            else mHandler.sendEmptyMessage(MCS_BOUND);
            break;
        case MCS_BOUND:
            // 拿到 IMediaContainerService，真正开始 COPY
            startCopy(...);   // → 复制 APK → handleStartCopy → handleReturnCode
            break;
        case POST_INSTALL:
            // 安装完成：发 PACKAGE_ADDED 广播、通知 observer、处理 replace 的重启
            break;
        case CHECK_PENDING_VERIFICATION:
            // 安装验证超时处理
            break;
    }
}
// installd 侧（简化命令）：
//   dexopt apkPath uid isPublic  → dex2oat 生成 odex
//   remove packageName           → 卸载清理
//   mkuserdata packageName uid userId
```

### 6.4 AMS 的 adj 计算与写入

```java
// ActivityManagerService.updateOomAdjLocked（简化骨架，Android 4.0）
final void updateOomAdjLocked() {
    // 1) 遍历所有 ProcessRecord，根据组件状态初步计算 adj
    for (int i = mLruProcesses.size() - 1; i >= 0; i--) {
        ProcessRecord app = mLruProcesses.get(i);
        app.curAdj = computeOomAdjLocked(app, ...);   // 有前台 Activity → 0；有可见 → 1；有 Service → 5 ...
        app.curSchedGroup = computeSchedGroup(app);   // 前台/后台/后台受限（影响 cgroup）
    }
    // 2) 把 adj 应用到内核
    for (int i = mLruProcesses.size() - 1; i >= 0; i--) {
        ProcessRecord app = mLruProcesses.get(i);
        if (app.curAdj != app.setAdj) {
            ProcessList.setOomAdj(app.pid, app.info.uid, app.curAdj);  // 写 /proc/pid/oom_score_adj
            app.setAdj = app.curAdj;
        }
    }
    // 3) 内核 lmk / 用户态 lmkd 按 adj 分级收割（AMS 不直接 kill）
}

// ProcessList 里的关键常量（面试常考）
// FOREGROUND_APP_ADJ = 0; VISIBLE_APP_ADJ = 1; PERCEPTIBLE_APP_ADJ = 2;
// SERVICE_ADJ = 5; HOME_APP_ADJ = 6; PREVIOUS_APP_ADJ = 7;
// SERVICE_B_ADJ = 8; HIDDEN_APP_MIN_ADJ = 7; HIDDEN_APP_MAX_ADJ = 15;
```

### 6.5 ContentProvider 的按需启动链

```java
// 客户端：ContentResolver.query
IContentProvider provider = acquireProvider(uri);   // 关键
    // → ActivityThread.acquireProvider
    //   → 本地已有？直接返回
    //   → 否则 ActivityManagerNative.getDefault().getContentProvider(appThread, name, userId, stable)
if (provider == null) return null;                  // 拉起失败（进程崩溃/被杀）
Cursor c = provider.query(mPackageName, uri, projection, selection, ...);

// AMS 侧（简化）
ContentProviderHolder getContentProviderImpl(IApplicationThread caller, String name, ...) {
    ContentProviderRecord cpr = mProviderMap.getProviderByName(name, userId);
    if (cpr == null) {
        // Provider 还没起来：先找到它属于哪个 App
        ProviderInfo pi = AppGlobals.getPackageManager().resolveContentProvider(name, ...);
        ProcessRecord proc = startProcessLocked(pi.processName, ...);   // ← 拉起目标进程
        // 循环等待目标进程 installProvider 并 publishContentProviders 回来
        synchronized (cpr) { cpr.wait(ContentProviderRecord.TIMEOUT); }  // 10s 超时 → ANR
    }
    return cpr.newHolder(null);
}

// 目标进程：ActivityThread.installProvider
IActivityManager.ContentProviderHolder installProvider(Context context, ProviderInfo info, ...) {
    ContentProvider localProvider = (ContentProvider) cl.loadClass(info.name).newInstance();
    localProvider.attachInfo(context, info);            // 触发 ContentProvider.onCreate()
    pr = new ContentProviderRecord(...);
    // 注册回 AMS：ActivityManagerNative.getDefault().publishContentProviders(...)
}
```

### 6.6 CursorWindow 的分页填充

```java
// SQLiteCursor.fillWindow(int requiredPos)：不是一次性读出所有行
private void fillWindow(int requiredPos) {
    clearOrCreateLocalWindow(mWindowSizeBytes);      // CursorWindow 是一块 ashmem
    mCount = mQuery.fillWindow(mWindow, mPos, requiredPos, false);  // native: sqlite3_step 逐行填充
    if (mCount == NO_COUNT) { /* 未知行数，需要再查一次 count */ }
}

// native 侧（简化）：android_database_SQLiteQuery.cpp
static jint nativeFillWindow(JNIEnv* env, jclass, jlong statementPtr,
        jobject windowObj, jint startPos, jint requiredPos) {
    // 1) sqlite3_step 逐行走，直到 CursorWindow 装满或结果集结束
    // 2) 每行按列类型写入 CursorWindow（FIELD_TYPE_INTEGER/FLOAT/STRING/BLOB/NULL）
    // 3) 返回实际填充的行数（这也是 getCount() 有时返回"当前已填充行数"的原因）
}

// 跨进程时 Cursor 怎么传：BulkCursorDescriptor
//   服务端：CursorToBulkCursorAdaptor（持有真实的 SQLiteCursor）
//   客户端：BulkCursorToCursorAdaptor（代理，onMove 时通过 IBulkCursor.getWindow(n) 拿新的 CursorWindow）
//   → 客户端拿到的 CursorWindow 与服务端是**同一块共享内存**，零拷贝
```

## 七、面试宝典

**Q1：Java 层的 Binder 架构由哪些类组成？和 native 层怎么对应？**

A：Java 层有 `IBinder`（接口）、`Binder`（服务端实体，对应 native `BBinder`）、`BinderProxy`（客户端代理，对应 native `BpBinder`）、`BinderInternal`（框架内部类，含 `GcWatcher` 处理 Binder 的 GC 协调）、`Parcel`（数据容器，持有 native `Parcel*`）。对应关系通过 JNI 建立：`Binder` 被写入 Parcel 时会被包装成 `JavaBBinder`（`android_util_Binder.cpp` 里 `ibinderForJavaObject`），`JavaBBinder::onTransact` 反过来调 Java 的 `Binder.execTransact` → `onTransact`；`BinderProxy` 内部 `mObject` 存的是 `BpBinder*`。所以 Java Binder 是 native Binder 的**镜像**，真实的 ioctl 仍在 native 完成。

**Q2：`BinderInternal.getContextObject()` 是干什么的？**

A：它是拿到 **ServiceManager 代理**的入口：native 实现走 `ProcessState::self()->getContextObject(NULL)` → `getStrongProxyForHandle(0)` → 得到 handle=0 的 `BpBinder` → `javaObjectForIBinder` 包装成 `BinderProxy` → Java 侧 `ServiceManagerNative.asInterface` 包成 `ServiceManagerProxy`。所有 `ServiceManager.getService/addService` 都是从这一个对象出发的。

**Q3：Android 主线程的 Looper 为什么不会空转？input 事件是怎么进来的？**

A：`MessageQueue.next()` 在没有消息时调 `nativePollOnce`，底层 `Looper::pollInner` 走 **`epoll_wait`** 阻塞，线程挂起不占 CPU；`enqueueMessage` 时若有需要立刻唤醒则调 `nativeWake` 写 eventfd（4.0 是 pipe）打断 epoll。input 事件**不走 Message 队列**：`InputEventReceiver`（ViewRootImpl 里）通过 native `Looper::addFd` 把 input 的 fd 注册到**同一个 epoll** 上，事件到来时作为 `POLL_CALLBACK` 回调直接处理。所以一个 epoll 循环同时驱动了「Handler 消息」「触摸事件」「VSync（DisplayEventReceiver）」三类来源。

**Q4：SystemServer 启动服务的顺序为什么有讲究？**

A：因为服务之间有依赖：`EntropyService` 最早（提供随机数）；`PowerManagerService` 要在 AMS 之前（AMS 要用 WakeLock）；`ActivityManagerService` 要在 `PackageManagerService` 之前被创建但 AMS 的 `installSystemProviders` 又依赖 PKMS 就绪；`WindowManagerService` 要在 AMS 之后；`ContentService`/`AccountManagerService` 等服务在 `systemReady` 阶段才启动。现代版本把这个顺序显式化为 `SystemServiceManager` 的 **PHASE**（BOOT 阶段），服务声明自己依赖哪个 phase。

**Q5：PackageManagerService 的构造函数分哪几步？扫哪些目录？**

A：三段式：① **前期准备**——创建 `Settings`（读 `/data/system/packages.xml`）、创建 `Installer`（连接 `installd`）、读 `/system/etc/permissions/*.xml` 的 feature 与权限映射、建立 `SharedUserSetting`；② **扫描 Package**——`scanDirLI` 依次扫 `/system/framework`、`/system/app`、`/system/priv-app`、`/data/app`、`/vendor/app`，对每个 APK 走 `scanPackageLI`（`PackageParser` 解析 Manifest、校验签名、分配 uid、生成 `Package`/`PackageSetting`）；③ **扫尾**——`updatePermissionsLPw` 收敛权限、写回 `packages.xml`/`packages.list`、清理不存在的包。

**Q6：`installd` 是干什么的？为什么 PMS 不自己操作文件？**

A：`installd` 是一个独立的 native 守护进程（`/system/bin/installd`），通过 socket `/dev/socket/installd` 接收命令：`dexopt`、`movedex`、`rmdex`、`remove`、`rename`、`fixuid`、`mkuserdata`、`free_cache` 等。PMS 走它是因为：① **权限分离**——`/data/app`、`/data/data` 的创建与 chown 需要 root 且要处理 SELinux 上下文，把这些高风险操作隔离到一个小进程里；② **崩溃隔离**——installd 挂了不会拖垮 system_server；③ **历史包袱**——早期 dexopt 是 native 工具链干的。

**Q7：APK 安装的完整流程是什么？**

A：`installPackageWithVerification` → `PackageHandler` 发 `INIT_COPY` → 绑定 `DefaultContainerService`（拿到 `IMediaContainerService`）→ `MCS_BOUND` → `START_COPY`：把 APK 复制到 `/data/app`（或 sdcard 的 ASec）、检查空间 → `PackageParser` 解析 `AndroidManifest.xml` 并 `collectCertificates` 校验签名 → `scanPackageLI` 生成 `Package` 并加入 `mPackages` → `installd` 做 **dexopt** → `updateSettingsLI` 更新 `Settings` 并写 `packages.xml` → 发 `ACTION_PACKAGE_ADDED` 广播 + 回调 observer `INSTALL_SUCCEEDED`。若启用了安装验证（`verification`），还要等 `PackageVerificationState` 的验证结果。

**Q8：`WakeLock` 的引用计数是怎么回事？`PARTIAL_WAKE_LOCK` 和屏幕锁有什么区别？**

A：`PowerManager.WakeLock` 默认 `setReferenceCounted(true)`：内部 `mCount` 计数，**第一次 acquire 才真正下发到 PMS，最后一次 release 才真正释放**；`setReferenceCounted(false)` 后每次 acquire 都算一次独立持有。`PARTIAL_WAKE_LOCK`（CPU 锁）只保证 **CPU 不休眠**（写 `/sys/power/wake_lock`），屏幕和键盘灯可以灭；`SCREEN_DIM/BRIGHT/FULL_WAKE_LOCK`（屏幕锁，现代已被 `FLAG_KEEP_SCREEN_ON` 与 `SCREEN_BRIGHT_WAKE_LOCK` 部分废弃）会同时影响屏幕状态机。附加 flag：`ACQUIRE_CAUSES_WAKEUP`（acquire 时立刻亮屏）、`ON_AFTER_RELEASE`（释放后短暂延长亮屏，避免用户按电源后立刻黑）。

**Q9：AMS 是怎么管理进程生命周期的？它直接杀进程吗？**

A：AMS **不直接杀进程**，它只负责**打分**：`updateOomAdjLocked` 遍历所有 `ProcessRecord`，根据「有无前台 Activity / 可见 / 有 Service / 有 Provider 客户端 / 是否 Home / 是否上一个应用」算出 adj（0 前台 → 1 可见 → 2 可感知 → 5 Service → 6 Home → 7 previous → 7~15 后台 cache），通过 `ProcessList.setOomAdj` 写进 `/proc/<pid>/oom_score_adj`，同时设置 cgroup（`curSchedGroup`）。真正的收割由内核 **LowMemoryKiller 驱动**（现代是用户态 **LMKD**）在内存低于阈值时按 adj 从高到低杀。所以 AMS 是「评分员」，lmk/lmkd 是「刽子手」。

**Q10：Activity 启动的完整链路是怎样的？**

A：`startActivity` → `Instrumentation.execStartActivity` → `ActivityManagerNative.getDefault().startActivity`（Binder 到 AMS）→ `ActivityStack.startActivityMayWait`（先 `resolveIntent` 问 PKMS 确定目标组件）→ `startActivityLocked`（权限校验、`launchMode` 处理、`FLAG_ACTIVITY_*` 处理、`taskAffinity` 找/建 Task、构造 `ActivityRecord` 入 `mHistory`）→ `resumeTopActivityLocked` → 若进程已存在 `realStartActivityLocked` → `IApplicationThread.scheduleLaunchActivity`；若不存在 `startSpecificActivityLocked` → `AMS.startProcessLocked` → `Process.start` → **zygote fork** → 新进程 `ActivityThread.main` → `attach` → `AMS.attachApplication` → `bindApplication` → `realStartActivityLocked` → `handleLaunchActivity` → `performLaunchActivity`（ClassLoader 加载、`ContextImpl` 创建、`Instrumentation.newActivity` 反射构造、`Activity.attach` 建 Window、`callActivityOnCreate`）→ `handleResumeActivity` → `onResume` → `makeVisible`（经 WMS 真正显示）。

**Q11：`launchMode`、`taskAffinity`、`FLAG_ACTIVITY_NEW_TASK` 分别在哪个环节起作用？**

A：三者都在 `ActivityStack.startActivityLocked` 阶段决策，但职责不同：**`launchMode`**（standard/singleTop/singleTask/singleInstance）决定「是否在已有实例上复用」——singleTop 要求栈顶就是目标，singleTask 要求栈内存在且会清掉其上所有 Activity，singleInstance 独占一个栈；**`taskAffinity`** 决定「这个 Activity 应该归属哪个 Task」（默认继承 Application 的 taskAffinity，即包名）；**`FLAG_ACTIVITY_NEW_TASK`** 决定「是否要另起一个 Task」（从非 Activity 上下文启动必须加）。另外 `startActivityForResult` 与目标 `NEW_TASK` 互斥（用了就拿不到 result）。

**Q12：广播是怎么分发的？ANR 时间是多少？**

A：`registerReceiver` 时 App 侧把 `LoadedApk.ReceiverDispatcher.InnerReceiver`（一个 `IIntentReceiver.Stub`）连同 `IntentFilter` 注册给 AMS（AMS 存 `mRegisteredReceivers` 与 `mReceiverResolver`）。`sendBroadcast` → `broadcastIntentLocked`：**动态注册（已注册的）进 `mParallelBroadcasts` 并行分发**；**静态注册（Manifest 声明）与有序广播进 `mOrderedBroadcasts` 串行分发**（按 priority 排序）。`scheduleBroadcastsLocked` 发 `BROADCAST_INTENT_MSG`，`processNextBroadcast` 逐个投递，通过 `IApplicationThread.scheduleRegisteredReceiver` 到达客户端的 `onReceive`。**超时：前台队列 10s，后台队列 60s**，超时触发 `BroadcastQueue.broadcastTimeoutLocked` → `appNotResponding`（ANR）。有序广播接受者必须 `finish()` 才能继续传给下一个。

**Q13：ContentProvider 的启动时机和 Activity/Service 有什么不同？**

A：Provider 是**按需拉起**的：客户端 `ContentResolver.query` → `acquireProvider` → `AMS.getContentProviderImpl` → 若目标进程不存在，AMS 直接 `startProcessLocked` 拉起，并阻塞等待目标进程 `installProvider` + `publishContentProviders` 回传（**10s 超时会 ANR**）。这在四大组件里是独特的：Activity/Service/Broadcast 都是「显式请求启动」，只有 Provider 是「访问数据被动拉起」。另外现代（Android 10+）应用进程启动时，`ActivityThread` 会在 **`Application.onCreate` 之前**就 `installContentProviders` 安装本进程的 Provider，所以 Provider 的 `onCreate` 慢会直接拖慢冷启动。

**Q14：Cursor 的数据是怎么跨进程传的？为什么必须 close？**

A：查询结果先填进服务端的 `CursorWindow`（一块 **ashmem 共享内存**，默认 2MB），跨进程时通过 `BulkCursorDescriptor` 传给客户端 `BulkCursorToCursorAdaptor`；客户端 `moveToPosition` 越界时通过 `IBulkCursor.getWindow(n)` 拿到新的 `CursorWindow`——因为共享内存是**同一块物理页**，数据零拷贝。必须 `close` 的原因：`CursorWindow` 占 ashmem 且服务端持有 `SQLiteStatement`/`SQLiteQuery`；不关闭会同时泄漏共享内存与 sqlite 资源。`Cursor` 有 `finalize` 兜底，但依赖 GC 时机不可靠，AOSP 用 `CloseGuard` 在泄漏时打 `A SQLite object was leaked`。

**Q15：`notifyChange` 是怎么通知到跨进程的观察者的？**

A：`ContentResolver.registerContentObserver` 把 `IContentObserver` 注册到 **`ContentService`**（system_server 里的服务），ContentService 内部用 `ObserverNode` **按 URI 的 path 段建树**，观察者挂在对应节点上。Provider 数据变化时调 `ContentResolver.notifyChange(uri, observer, syncToNetwork)` → Binder 到 ContentService → `ObserverNode.dispatchChange` 沿树匹配（`notifyForDescendents` 决定是否匹配整棵子树）→ 逐个 `IContentObserver.onChange` 跨进程回调。放在 system_server 而非 Provider 进程的好处：Provider 进程死了通知表还在，且可统一做权限与多用户隔离。

**Q16：`AccountManagerService` 为什么不自己实现账号认证？**

A：因为账号类型千差万别（Google、微信、Exchange...），AMS 只做**注册表与凭据仓库**：数据存 `/data/system/accounts.db`，认证能力由各 App 通过 `AbstractAccountAuthenticator`（声明 `android.accounts.AccountAuthenticator` 的 intent-filter，由 PKMS 扫描发现）提供。`addAccount` 时 AMS 通过 `accountType` 找到对应 App，`bindService` 拿到 `IAccountAuthenticator`，调它的 `addAccount` 让它弹自己的 UI，完成后把 `Account` 与 `authToken` 写回数据库。AMS 还严格校验 uid 与权限（`GET_ACCOUNTS`/`MANAGE_ACCOUNTS`），防止任意 App 拿到别人的 token。

**Q17：`DropBoxManagerService` 和 `BatteryStatsService` 分别是干什么的？**

A：`DropBoxManagerService` 是系统的**崩溃/异常黑匣子**：把 crash、ANR、wtf、低存储等事件以文本或二进制形式写入 `/data/system/dropbox`，按 tag 分类（`data_app_crash`、`system_app_anr`、`wtf`），用 Settings 里的配额（`dropbox_age_seconds`、`dropbox_max_files`、`dropbox_quota_kb`/percent）做老化清理，可用 `dumpsys dropbox` 读取。
`BatteryStatsService` 是**耗电统计**：记录每个 uid 的 WakeLock 持有时长、CPU 时间（`/proc/uid_stat/<uid>/utime`）、网络收发、sensor/GPS/WiFi 用量、进程状态时长，持久化到 `batterystats.bin`，供「设置-电池」排行、`dumpsys batterystats` 与 `Battery Historian` 使用。

**Q18：`startActivity` 跨进程时，`ApplicationThread` 扮演什么角色？**

A：`ApplicationThread` 是 App 进程里的一个 **Binder 实体**（`ActivityThread.ApplicationThread extends ApplicationThreadNative`），在 `Activity.attach` 时通过 `AMS.attachApplication(appThread)` 交给 AMS。此后 AMS 要调度 App 做任何事（启动 Activity、发广播、bind Service、kill、trim memory），都是**通过 `IApplicationThread` 反向调用**到 App 进程的 `ApplicationThread`，再由它 `sendMessage` 到主线程 `H` Handler 执行。所以 AMS↔App 是**双向 Binder**：App → AMS 用 `IActivityManager`，AMS → App 用 `IApplicationThread`。

**Q19：Android 4.0 之后 AMS 有哪些重大重构？**

A：① **4.4 `ActivityStackSupervisor`**：从单 `mHistory` 列表演进为多 stack 管理；② **7.0 多窗口**：docked/freeform stack；③ **9.0 `ActivityStarter`**：把超长的 `startActivityLocked` 拆成 `ActivityStarter.execute()` 的一系列 `compute*` 步骤；④ **10.0 `ActivityTaskManagerService`（ATMS）**：把 Activity/Task/Window 管理从 AMS 拆出，AMS 只剩进程/Service/Broadcast/Provider；⑤ **12+ `WindowContainer`/`Transition`/`TaskFragment`**：UI 容器模型统一。所以看现代源码时要先确认版本，4.0 的 `mHistory` 已经完全不存在了。

**Q20：`SyncManager` 和现代的 `JobScheduler`/`WorkManager` 是什么关系？**

A：`SyncManager` 是 4.0 时代「账户 + 后台数据同步」的专用框架：由 App 提供 `AbstractThreadedSyncAdapter`，`ContentResolver.requestSync` 触发 `SyncOperation`，`SyncManager` 检查网络与电源约束后 bind 到 SyncService 执行。Android 5 起 **`JobScheduler`** 提供了更通用的「约束型后台任务」框架（网络类型、充电、空闲、周期性、持久化），并且原生对接 Doze 白名单与省电策略；Jetpack 的 **`WorkManager`** 在其上做了一层兼容封装（低版本回落到 `AlarmManager`+`BroadcastReceiver`）。所以 `SyncAdapter` 现在只用于联系人/日历这类账户同步场景，通用后台任务应该用 `WorkManager`。

## 八、篇幅评估与去留建议

| 项目 | 评估 |
| --- | --- |
| 原文篇幅 | 正文 440 页（PDF 453 页），8 章，其中第 6 章 AMS 独占 130 页（184-315），第 4 章 PMS 65 页，第 7 章 CP 70 页 |
| 内容密度 | **高**（Ch4/PMS、Ch6/AMS、Ch7/CP 是全书最硬的三块）；Ch1 环境搭建（Eclipse 调试）已完全过时 |
| 有效内容占比 | 约 65%。Ch2（Java Binder + MessageQueue）至今 100% 有效；Ch4/Ch6/Ch7 的**机制与思想**有效但**代码细节已大幅重构**（AMS 拆出 ATMS、PMS 三段式改成 SystemServiceManager + Mainline 模块化、CP 启动时机变化） |

**对扫描版 PDF 的建议：建议删除原 PDF，保留本 md。**

真实判断理由：
1. **无书签 = 无索引**：453 页扫描件连目录都要靠外部检索才能拼出来，翻到「`startActivityLocked` 在哪一页」根本没有可能。而这本书的价值 100% 在于「按方法名定位源码路径」。
2. **代码细节的现代偏差比卷 I 更大**：卷 I 讲的是相对稳定的机制（Binder 驱动、共享内存、引用计数），卷 II 讲的是**变化最快的 Java Framework**——AMS 已经在 Android 10 被拆成 AMS + ATMS，PKMS 在 Android 10+ 被 Mainline 化并重写了扫描逻辑，`installd` 的 dexopt 被 `dex2oat` + profile-guided 取代。照着 4.0 的代码去理解 Android 13/14 的行为，**错误率比卷 I 高得多**，扫描件在这里反而是负担而非资产。
3. **作者已全文公开**：邓凡平本人已在网络公开卷 II 全文（可检索、可复制），比扫描件好用得多。
4. **现代替代更准确**：`cs.android.com` 可以直接按分支（android-14.0.0_r1）看源码，还能看每个类的变更历史，比 2012 年的解读更贴近实际。
5. **唯一保留价值**：作者的**分析套路**（如何调 system_process、如何精简流程、如何画类家族图）。这部分是方法论，本 md 已在各章开头做了提炼。

**结论**：删 PDF，留 md。真要深挖 AMS/PMS，直接看 `cs.android.com` 的 `ActivityTaskManagerService` / `PackageManagerService`，配合 `dumpsys` 实测；把本 md 当作**「知识点索引 + 面试题库」**使用即可。

---

## 面试追问补充：Android 深入理解卷二

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Android 深入理解卷二 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：系统服务、窗口、渲染与调试。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

