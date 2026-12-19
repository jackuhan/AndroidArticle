# 《Android内核剖析》柯元旦 著 —— 深度总结与面试指南

> 基于完整提取文本版（612 页，约 84 万字符）逐章精读整理。目标：可复述、可背诵、可推导。

## 一、书籍速览

| 项 | 内容 |
| --- | --- |
| 书名 | 《Android内核剖析》 |
| 作者 | 柯元旦 |
| 成书年代 | 2013 年前后，基于 Android 2.3 / 4.x（书中代码大量出现 `ZygoteInit`、`HistoryRecord`、`ViewRoot`、`KeyQ` 等 4.0 之前的类名） |
| 定位 | Framework 层源码级剖析，而不是应用开发教程。讲的是"为什么这么设计"，不是"怎么用 API" |
| 适合谁读 | 有 1 年以上 Android 应用开发经验、想往下钻 Framework 的人；准备 Android 系统/Framework 方向面试的人；ROM / 插件化 / 性能优化方向工程师 |
| 阅读门槛 | 需要懂 Java、Linux 基础（进程/fd/socket/fork）、Makefile、git。第 1、3、4 章就是给你补这些的 |
| 篇幅结构 | 5 个部分共 20 章：基础篇（1-4）、内核篇（5-14）、系统篇（15-17）、编译篇（18-19）、硬件驱动篇（20） |
| 一句话价值 | **它是国内第一本把 AmS / WmS / View 三大件从源码层面"拆开给你看"的书**；今天类名虽已变，但**分层思想、异步调度思想、优先启动再停止思想**完全没过时 |

**阅读建议（给面试复习用）**：第 5、6、7、8、9、10、13、14 章是必须精读的"八章核心"；第 11、15、16、17 章按需选读；第 1-4、18-20 章可跳过或速览。

## 二、全书结构与知识地图

### 2.1 Android 系统分层与本书覆盖位置（ASCII 分层图）

```
┌────────────────────────────────────────────────────────────────────┐
│  应用层  Application / APK                                         │
│    Activity · Service · BroadcastReceiver · ContentProvider        │
│    ── 书中第 7 章(Context) / 第 10 章(AmS 客户端侧) ──             │
├────────────────────────────────────────────────────────────────────┤
│  Framework Java 层  (system_server 进程 + 应用进程)                │
│    ActivityManagerService  ← 第 10 章                              │
│    WindowManagerService    ← 第 14 章                              │
│    PackageManagerService   ← 第 16 章                              │
│    InputMethodManagerService ← 第 17 章                            │
│    View 系统(measure/layout/draw) ← 第 13 章                       │
│    Context / PhoneWindow / DecorView / ViewRoot ← 第 7、8 章       │
│    资源访问 Resources / AssetManager ← 第 15 章                    │
├────────────────────────────────────────────────────────────────────┤
│  Framework JNI / Native 层                                         │
│    Binder(libbinder) ← 第 5 章                                     │
│    Surface / Canvas / Skia ← 第 12 章                              │
│    InputReader / InputDispatcher / InputTransport ← 第 11 章       │
│    AndroidRuntime / dalvikvm / app_process ← 第 9 章               │
├────────────────────────────────────────────────────────────────────┤
│  HAL / 硬件抽象（本书基本未覆盖，现代 Android 的关键增量）         │
├────────────────────────────────────────────────────────────────────┤
│  Linux Kernel 层                                                   │
│    Binder Driver(ioctl/mmap) ← 第 5 章                             │
│    SurfaceFlinger(实际是用户态进程) + 帧缓冲 ← 第 12 章            │
│    fork / copy-on-write / socket / pipe ← 第 9、11 章              │
│    OOM Killer / oom_adj ← 第 10.2 节                               │
│    ── 第 20 章：TI OMAP 开发板驱动移植 ──                          │
└────────────────────────────────────────────────────────────────────┘

进程视角：
  init ──fork──> zygote(app_process) ──fork──> SystemServer ─┬─ AmS
                        │                                    ├─ WmS
                        │                                    ├─ PmS
                        └──fork──> 应用进程(ActivityThread)  └─ ...
  所有应用进程都是 zygote 的子进程 → 共享 preload-classes + preload-resources
```

### 2.2 篇章 · 核心议题 · 关键结论

| 篇章 | 核心议题 | 关键结论 |
| --- | --- | --- |
| 第 1 章 Linux 基础 | 文件系统、启动过程、Shell、Make | 铺垫；知道 init 读 init.rc 启动各服务即可 |
| 第 2 章 Java 基础 | DexClassLoader / JNI / 异步消息处理线程 | Handler 三件事：消息队列、无限循环、外部可投递；`ThreadLocal` 保证一个线程一个 Looper |
| 第 3-4 章 环境/git | 源码下载、Eclipse 调试、git | 可跳过 |
| 第 5 章 Binder | 三模块架构、aidl、ServiceManager、Manager | Binder = 服务端 Binder 对象 + 驱动中 mRemote + 客户端；aidl 只解决"包裹顺序"和"code 约定" |
| 第 6 章 Framework 概述 | 服务端/客户端/驱动三大块 | APK 入口是 `ActivityThread.main()`；一个带 Activity 的进程至少 3 个线程 |
| 第 7 章 Context | Context 是什么、有几个 | **Context 个数 = Activity 数 + Service 数 + 1**；多个 ContextImpl 共享同一个 PackageInfo |
| 第 8 章 创建窗口 | 三类窗口、token、addView 11 步 | 应用窗口/子窗口/系统窗口 = 1-99 / 1000-1999 / 2000-2999；真正的窗口是 View 不是 Window 类 |
| 第 9 章 Framework 启动 | dalvikvm / dvz / app_process、zygote、SystemServer | zygote = Socket 服务端 + 预加载类与资源；fork + copy-on-write 是省内存的关键 |
| 第 10 章 AmS | Activity 调度、内存管理 | **优先启动、其次停止**；oom_adj 0~15；后台进程不退出只为下次启动快 |
| 第 11 章 输入消息 | InputReader / InputDispatcher / InputChannel | 2.3 起改用 Pipe 而非 Binder 传递输入事件；每个窗口一对 InputChannel |
| 第 12 章 屏幕绘图基础 | Surface / Canvas / Skia | Surface 是显存句柄，Canvas 是绘制上下文 |
| 第 13 章 View 工作原理 | 消息派发、invalidate/requestLayout、measure/layout/draw | 三大流程入口都在 `ViewRoot.performTraversals()`；measure 是"三方民主" |
| 第 14 章 WmS | 窗口定义、创建删除、大小计算、切换 | 窗口 = `WindowState` + `Surface`；Android 用独立进程 + Binder 的窗口管理架构 |
| 第 15 章 资源访问 | APK 结构、styleable/theme、AttributeSet/TypedArray | `resources.arsc` 是 id→资源索引表；theme 只对 Activity/Application 生效 |
| 第 16 章 PmS | packages.xml、安装卸载、intent 匹配 | `/data/system/packages.xml` 是包管理的持久化数据库；每 APK 一个 Linux uid（从 10000 起） |
| 第 17 章 输入法框架 | 三个 Binder 对象、启动/切换/显示 | `InputConnection` 是编辑框暴露给输入法的接口；每个编辑框一个实例 |
| 第 18-19 章 编译/ROM | make 体系、APK 编译 11 步、Image | `aapt → aidl → javac → dx → 打包 → 签名 → zipalign` |
| 第 20 章 硬件驱动 | TI OMAP 开发板 | 与面试基本无关，可跳过 |

## 三、核心干货（按章节）

### 3.1 Binder —— 第 5 章

**三模块架构**

| 模块 | 实体 | 关键行为 |
| --- | --- | --- |
| 服务端 | `Binder` 子类对象 | 创建时内部启动一个隐藏线程，收驱动消息 → `onTransact(code, data, reply, flags)` |
| Binder 驱动 | 内核态，同时在驱动里创建 `mRemote`（也是 Binder 类型） | 挂起客户端线程、投递参数、接收 notify、唤醒客户端 |
| 客户端 | 持有 `mRemote` 引用 | `transact(code, data, reply, flags)` → 进入驱动 → 阻塞 → 返回 |

`transact()` 的 `flags`：**0 = 双向**（有返回值），**1 = 单向（oneway，不返回）**。

**Parcel 使用约定**

- 包裹不是 `new` 出来的，必须 `Parcel.obtain()`（邮局信封），用完 `recycle()`。
- `writeInterfaceToken(DESCRIPTOR)` ↔ `enforceInterface(DESCRIPTOR)` 配对，做接口校验。
- 包裹内参数**有序**，读写顺序必须双方事先约定。
- 可写入的类型只有三类：Java 原子类型（int/long/String…）、Binder 引用、实现 `Parcelable` 的对象。

**手工写 Binder 的两个痛点与各自的解法**

| 痛点 | 解法 | 机制 |
| --- | --- | --- |
| 客户端怎么拿到 `mRemote`？ | `Service` + `bindService()` | AmS 启动 Service → 回调 `ActivityThread.ApplicationThread.scheduleBindService()` → 客户端 `onServiceConnected(ComponentName, IBinder)` 拿到 Binder |
| 包裹顺序与 code 约定？ | `aidl` 工具 | 自动生成 Stub / Proxy / TRANSACTION_ 常量 |

**AIDL 生成的三件事（一个文件里的三个角色）**

| 角色 | 类 | 作用 |
| --- | --- | --- |
| 接口 | `IMusicPlayerService extends IInterface` | 声明服务方法，需要 `asBinder()` |
| 服务端 | `public static abstract class Stub extends Binder implements I...` | 构造函数里 `attachInterface(this, DESCRIPTOR)`；重载 `onTransact()` 按固定顺序读包裹 |
| 客户端 | `private static class Proxy implements I...` | 持有 `IBinder mRemote`，按固定顺序写包裹后 `mRemote.transact(...)` |

- `DESCRIPTOR` = 接口全限定名字符串。
- `TRANSACTION_xxx = IBinder.FIRST_CALL_TRANSACTION + N`（从 1 开始递增）。
- `asInterface(IBinder obj)`：先 `obj.queryLocalInterface(DESCRIPTOR)`，命中说明是**同进程**直接返回 Stub 本体（不经过 IPC），未命中才 `new Stub.Proxy(obj)`。
- **结论：AIDL 生成的代码完全可以手写**，AIDL 只是省事。

**ServiceManager —— 全局"总机"**

```
BinderInternal.getContextObject()          // 唯一的全局 Binder 引用，无需参数
   → ServiceManagerNative.asInterface(b)   // 得到 IServiceManager
   → ServiceManager.getService(name)       // 先查 sCache，miss 才走 IPC
   → IXXXManager.Stub.asInterface(b)       // 得到具体服务的本地代理
   → new XXXManager(remoteBinder, looper)  // 包装成 Manager
```

- 其他系统服务在 **SystemServer 启动时**通过 `ServiceManager.addService()` 注册。
- **Manager = 经纪人**：客户端不直接拿 Binder 访问服务，而是由 Manager 包装一层，好处是"屏蔽远程服务、提供可控 API、封装数据结构"（如 `ActivityManager` 提供 `RecentTaskInfo`、`MemoryInfo`）。

### 3.2 Framework 总览 —— 第 6 章

**服务端**：`WindowManagerService`（分配/叠放/显隐窗口）+ `ActivityManagerService`（管理 Activity）+ `KeyQ`（读设备消息到 `QueueEvent`）+ `InputDispatcherThread`（过滤并派发）。

**客户端关键类**

| 类 | 一句话 |
| --- | --- |
| `ActivityThread` | 应用主线程类，程序入口是它的 `static main()`，每个 APK 只有一个 |
| `Activity` | 最小运行单元，被 ActivityThread 调度 |
| `PhoneWindow` | `Window` 的唯一实际实现，内部持有 `DecorView` |
| `Window` | abstract，一组通用窗口操作 API，**不是 WmS 管理的窗口** |
| `DecorView` | `FrameLayout` 子类，PhoneWindow 的内部类，加了 TitleBar 等"修饰" |
| `ViewRoot` | 继承 `Handler`，接收 WmS 通知；每个窗口一个 |
| `W` | `ViewRoot` 的内部类，继承 `Binder`，是给 WmS 用的 IPC 接口 |
| `WindowManager` | 客户端与 WmS 打交道的"部门经理" |

**APK 运行过程（背诵链）**

```
ActivityThread.main()
  → Looper.prepareMainLooper()            // 建 UI 线程消息队列
  → new ActivityThread()                  // 内部建 H(Handler) + ApplicationThread(Binder)
  → Looper.loop()                         // 进入无限循环
  → AmS 通过 Binder 调 ApplicationThread → H 发消息 → 主线程处理
  → 创建 Activity → PhoneWindow → DecorView → View/ViewGroup
  → WindowManager → new ViewRoot + W → sWindowSession.add() → WmS 添加窗口并显示
```

**一个带 Activity 的进程至少 3 个线程**：`main`（UI）+ `Binder Thread #1`（`ViewRoot.W`）+ `Binder Thread #2`（`ApplicationThread`）。自定义 `Thread` 与 UI 线程的区别就是**有没有 Looper/MessageQueue**，所以不能直接在裸线程里 new Handler。

**Activity 之间传数据**：Activity 只是普通 Java 类，拿不到对方引用。可行方案：`getApplication()` 拿全局 Application、Intent、Preference/文件/DB、或设计成 Service/Thread。

### 3.3 Context —— 第 7 章

**继承链**：`Context(abstract)` → `ContextWrapper`（包装类，靠 `attachBaseContext()` 注入真身）→ `ContextThemeWrapper`（带主题，只有 Activity 需要）→ `Activity`；`Service` 直接继承 `ContextWrapper`（无界面不需要主题）；`ContextImpl` 才是真正实现所有函数的类。

**ContextImpl 创建的 7 处**：`PackageInfo.makeApplication()`、`performLaunchActivity()`、`handleCreateBackupAgent()`、`handleCreateService()`、`handleBindApplication()`（×2）、`attach()`（仅 system_server）。

**核心公式**：**Context 对象个数 = Activity 个数 + Service 个数 + 1**（最后的 1 是 Application）。

**关键结构**：多个 `ContextImpl` 内部的 `mPackageInfo` 指向**同一个 PackageInfo 对象** → ContextImpl 是轻量类，PackageInfo 是重量类（持有 ClassLoader、Resources、Application 等）。

| 场景 | AmS 传来的远程数据类 | 客户端本地数据类 | 赋值方式 |
| --- | --- | --- | --- |
| Application | `ApplicationInfo` | `AppBindData` | `getPackageInfoNoCheck()` |
| Activity | `ActivityInfo` | `ActivityRecord`（客户端侧） | `getPackageInfo()` |
| Service | `ServiceInfo` | `CreateServiceData` | `getPackageInfoNoCheck()` |

### 3.4 创建窗口 —— 第 8 章

**三类窗口（int 值即层值，越大越靠上，z-order 由 WmS 动态调整）**

| 类型 | 区间 | 典型 |
| --- | --- | --- |
| 应用窗口 | 1-99 | `TYPE_APPLICATION=2`、`TYPE_APPLICATION_STARTING=3` |
| 子窗口 | 1000-1999 | `TYPE_APPLICATION_PANEL=1000`（PopupWindow 默认）、`TYPE_APPLICATION_ATTACHED_DIALOG=1003`（Menu 默认） |
| 系统窗口 | 2000-2999 | `TYPE_STATUS_BAR`、`TYPE_INPUT_METHOD`、`TYPE_TOAST`、`TYPE_WALLPAPER`、`TYPE_PHONE` |

**token 全家桶**（类型都是 IBinder）

| 位置 | 值 |
| --- | --- |
| `Activity.mToken` | AmS 中该 Activity 的 `HistoryRecord` |
| `Window.mAppToken` | 同上（Window 不属于 Activity 时为 null） |
| `LayoutParams.token` | 应用窗口 = mAppToken；子窗口 = **父窗口的 W**；系统窗口 = null |
| `AttachInfo.mWindowToken` | 本窗口的 `W` |
| `AttachInfo.mPanelParentWindowToken` | 父窗口的 `W`（与 mWindowToken 互斥） |

**创建应用窗口 11 步（背诵）**

1. `ClassLoader` 装载目标 Activity 类
2. `activity.attach(appContext, activityThread, r.token, r.parent, ...)` —— 赋 BaseContext
3. `PolicyManager.makeNewWindow()` → 实际就是 `new PhoneWindow()`；`mWindow.setCallback(this)`（这就是按键能传到 Activity 的原因）
4. `mWindow.setWindowManager(null, mAppToken)` → 创建 `LocalWindowManager` 壳
5. `performLaunchActivity()` → `callActivityOnCreate()` → `onCreate()`
6. `PhoneWindow.setContentView()` → `installDecor()`：`generateDecor()` 建 DecorView → `generateLayout()` 按 feature/theme 选窗口修饰（`screen_simple`/`screen_title`/`dialog_title`…）→ `mContentParent = findViewById(ID_ANDROID_CONTENT)`（即 `android.R.id.content` 那个 FrameLayout）→ `mLayoutInflater.inflate(layoutResID, mContentParent)`
7. `Activity.makeVisible()`
8. `wm.addView(mDecor, getWindow().getAttributes())` —— 先过 `LocalWindowManager` 的"关卡"（补 token）
9. `WindowManagerImpl.addView()`：维护 `mViews[]` / `mRoots[]` / `mParams[]` 三个数组（+1 复制）
10. `new ViewRoot` → `setView(view, attrs, panelParentView)`
11. `ViewRoot.setView()`：赋值 mView/mWindowAttributes/mAttachInfo → `requestLayout()` → **`sWindowSession.add()`** 通知 WmS

**为什么不能绕过 WindowManager 加窗口**：`ViewRoot.sWindowSession` 是**包内可见的静态变量**，且 `IWindowManager` 被 `@hide`，SDK 里根本没有这个类。

**Dialog / PopupWindow 对比**

| | Dialog | PopupWindow |
| --- | --- | --- |
| 是否创建 Window 对象 | 是（PhoneWindow） | **否**，纯粹窗口 |
| 默认类型 | 应用窗口（不是子窗口！） | 子窗口 `TYPE_APPLICATION_PANEL` |
| token | 创建它的 Activity 的 mAppToken | 父窗口的 token（`parent.getWindowToken()`） |
| 能否处理 Home/Back | 能（有 Window 壳） | 不能，全部交给 mContentView |

### 3.5 Framework 启动 / Zygote / SystemServer —— 第 9 章

**三个 Dalvik 可执行程序**

| 程序 | 源码路径 | 作用 |
| --- | --- | --- |
| `dalvikvm` | `dalvik/dalvikvm` | 创建 VM 并执行指定类：`JNI_CreateJavaVM()` → `FindClass()` → `GetStaticMethodID("main")` → `CallStaticVoidMethod()` |
| `dvz` | `dalvik/dvz` | 从 zygote 孵化新进程（调试用，不是 APK 真正的入口） |
| `app_process` | `frameworks/base/cmds/app_process` | 本质就是"用 dalvikvm 启动 `ZygoteInit`"，`AppRuntime extends AndroidRuntime` |

**init.rc 配置（背诵）**

```
service zygote /system/bin/app_process -Xzygote /system/bin --zygote --start-system-server
    socket zygote stream 666
    onrestart write /sys/android_power/request_state wake
    onrestart write /sys/power/state on
    onrestart restart media
    onrestart restart netd
```

四个参数：`-Xzygote`（VM 参数）、`/system/bin`（虚拟机目录）、`--zygote`（入口类为 ZygoteInit）、`--start-system-server`（孵化完第一个进程）。

**ZygoteInit.main() 五件事**

1. `registerZygoteSocket()`：`System.getenv(ANDROID_SOCKET_ENV)` 拿 fd → `createFileDescriptor()` → `new LocalServerSocket(fd)`，用 **select 非阻塞**读
2. `preloadClasses()`：逐行读 `preload-classes`（打包进 framework.jar，约 **1664 个类**）→ `Class.forName()`
3. `preloadResources()`：`preloaded_drawables` + `preloaded_color_state_lists`，存进全局 `mResources`
4. `runSelectLoopMode()`：`selectReadable()` → `acceptCommandPeer()` → `ZygoteConnection.runOnce()` → **`Zygote.forkAndSpecialize()`**
5. 子进程：`handleChildProc()` → `closeServerSocket()`（必须关，否则多个进程抢 Socket）→ `ZygoteInit.invokeStaticMain()` → `ActivityThread.main()`

**fork 与 copy-on-write**

- `fork()` 返回 >0 是父进程，==0 是子进程，-1 出错。
- 两个进程先共享物理内存，**只有写入时才复制目标页**（copy-on-write），这是 zygote 省内存的本质。
- 书里的比喻很好记：zygote 是"先订机票、带相机、坐飞机到澳大利亚"的精灵进程，看考拉/看袋鼠是两个从它复制出来的子进程。

**SystemServer 启动**

```
ZygoteInit.startSystemServer()
  → args: --setuid=1000 --setgid=1000 --setgroups=... --capabilities=... --nice-name=system_server
          com.android.server.SystemServer
  → Zygote.forkSystemServer()
  → handleSystemServerProcess(): 关 Socket + commonInit()/zygoteInitNative() + SystemServer.main()
  → main() → init1()(native) → init2() → new ServerThread("android.server.ServerThread").start()
```

服务启动三种模式：**1** = 构造函数里起线程；**2** = `getInstance()` 单例；**3** = `main()`。后缀 `.1` 什么都不做、`.2` 调 `init()`、`.3` 调 `systemReady()`。AmS 是自定义模式：`main()` → `setSystemProcess()` → `installProviders()` → `systemReady()`。

**第一个 Activity**：AmS `systemReady()` 末尾调 `resumeTopActivityLocked(null)` → `mMainStack` 为空 → `startHomeActivityLocked()` → 发一个带 `Intent.CATEGORY_HOME` 的 intent。**任何声明能响应 CATEGORY_HOME 的应用都可以是 Home**，系统不给任何程序特权。

### 3.6 AmS 内部原理 —— 第 10 章（全书最重的一章）

**三大数据类**

| 类 | 本质 | 关键字段 |
| --- | --- | --- |
| `ProcessRecord` | 进程档案 | `ApplicationInfo info` / `processName` / `pkgList`；`maxAdj` `curAdj` `hiddenAdj`；`activities` `services` |
| `HistoryRecord`（后来的 ActivityRecord） | Activity 档案，本身是 Binder（基于 `IApplicationToken.Stub`），供 WmS 做 IPC | 环境信息（包名/进程名/路径/主题）+ 运行状态（idle / stop / finishing） |
| `TaskRecord` | 任务 | `taskId` / `intent` / `numActivities`；**不含 Activity 列表**，要遍历 mHistory 反查 |

**关键常量（面试常问数值）**

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `MAX_ACTIVITIES` | 20 | 后台缓存 Activity 上限，超了强杀低优先级 |
| `MAX_RECENT_TASKS` | 20 | 最近任务记录上限 |
| `PAUSE_TIMEOUT` | 500 ms | 暂停超时，所以 `onPause()` 里不能干重活 |
| `LAUNCH_TIMEOUT` | 10 s | 启动超时 |
| `PROC_START_TIMEOUT` | 10 s | 进程启动后必须在此时间内报告 AmS |
| `IDLE_TIMEOUT` | 10 s | 空闲超时，触发 `activityIdleInternal()` |
| `MAX_HIDDEN_APPS` | 15（一般） | 隐藏进程上限，超了直接 kill |
| `MAX_SERVICE_INACTIVITY` | 30 min | Service 超过此时间无活动则降级 |

**五个等待/状态队列**

- `mHistory`：正在运行的 Activity（finishing=false）
- `mLRUActivities`：所有启动过的 Activity（LRU）
- `mPendingActivityLaunches`：AmS 还没准备好时的暂存请求
- `mStoppingActivities`：已暂停、等下一个启动后再 stop 的
- `mFinishingActivities`：已 finish、还没回收的

状态变量：`mPausingActivity` / `mResumedActivity` / `mFocusedActivity` / `mLastPausedActivity`。

**startActivity 全链路（必背）**

```
Activity.startActivity()
  → startActivityForResult(intent, -1)
  → Instrumentation.execStartActivity()
  → [Binder 同步] AmS.startActivity()            // 很快返回
      → startActivityLocked(caller, intent, ...)  // 9 步环境检查
      → startActivityUncheckedLocked()            // 处理 launchFlags / 找或建 Task
      → resumeTopActivityLocked()
          → 有 mResumedActivity → startPausingLocked() → [等客户端]
              → 客户端 performPauseActivity(): onSaveInstanceState() → onPause()
              → 报告 AmS.activityPaused() → completePausedLocked()
          → 目标进程不存在 → startSpecificActivityLocked()
              → startProcessLocked() → Process.start("android.app.ActivityThread")
                  → 走 Socket 告诉 zygote → forkAndSpecialize()
              → 新进程 ActivityThread.main() → attachApplication() 报告 AmS
                  → thread.bindApplication(...)  → handleBindApplication()
                  → thread.scheduleLaunchActivity() → handleLaunchActivity()
                      → performLaunchActivity(): newActivity → attach → setTheme → onCreate/onStart
                      → handleResumeActivity(): onResume → wm.addView(DecorView) → makeVisible()
                      → Looper.myQueue().addIdleHandler(new Idler())
```

- `Instrumentation` = 应用进程的"管家/测量员"，负责统计开销，单元测试框架就是靠自定义 Instrumentation 实现的。
- **异步是 AmS 的灵魂**：AmS 发完命令就去"睡觉"，客户端干完活再回调。

**启动模式三类归纳（书里最好的一段归纳）**

| 类别 | 手段 |
| --- | --- |
| Task 之间切换 | `FLAG_ACTIVITY_NEW_TASK`；被调者自己要求独立 → `launchMode=singleTask/singleInstance` |
| 同 Task 内调序 | `CLEAR_TOP`（清空上方）、`REORDER_TO_FRONT`（提到顶部）、`NO_HISTORY`（不入栈）、`SINGLE_TOP` |
| 切 Task 时被调方自动重排 | `FLAG_ACTIVITY_RESET_TASK_IF_NEEDED` + manifest 的 `clearTaskOnLaunch` / `finishOnTaskLaunch` |

**原则**：跨 Task 切换时，调用者**无权**更改被调 Task 内部的 Activity 顺序，除非被调者自己声明了属性。

**"优先启动、其次停止"**

启动 B 时只 pause A（不 stop）。新 Activity resume 后添加 `Idler`（IdleHandler），主线程空闲时回调 AmS `activityIdle()` → `activityIdleInternal()`，这时才处理 `mStoppingActivities` → `stopActivityLocked()` → 客户端 `handleStopActivity()`（`onStop()` + `mDecor.setVisibility(false)`）→ `activityStopped()` → `trimApplications()`。

`activityIdleInternal()` 的四种触发源：① Idler（resume 后）② `HistoryRecord.windowVisible()`（WmS 通知窗口可见）③ `completePausedLocked()` 中 `mStoppingActivities.size() > 3` ④ `IDLE_TIMEOUT_MSG`（10 s 超时）。

**Back / Home / 长按 Home**

- **Back**：不是系统按键，可在 `onKey()` 拦截 → `onBackPressed()` → `finish()` → AmS `finishActivity()`。
- **Home**：`PhoneWindowManager.interceptKeyTi()` 拦截，WmS **不派发给应用**，所以应用拦不到 → `launchHomeFromHotKey()` → `startDockOrHome()` → `ContextImpl.startActivity()`。
- **注意**：`ContextImpl.startActivity()` 会检查 Intent 必须带 `FLAG_ACTIVITY_NEW_TASK`，否则抛 `AndroidRuntimeException`（经典面试题）。
- **长按 Home**：`mHomeLongPress` 线程 → `performHapticFeedback()` → 关闭系统窗口 → `showRecentDialog()` → `RecentApplicationsDialog` → AmS `getRecentTasks()` → `RecentTaskInfo`。

**生命周期回调顺序表**

| 场合 | 回调顺序 |
| --- | --- |
| 创建并启动 | `onCreate` → `onStart` → `onRestoreInstanceState` → `onPostCreate` → `onResume` |
| 已存在继续执行 | `onStart` → `onResume` |
| 满足 onNewIntent 条件 | `onNewIntent` → `onStart` → `onResume` |
| `startPausingLocked()` | `onSaveInstanceState` → `onPause` |
| 空闲时 stop | （未暂停则先 save+pause）→ `onCreateDescription` → `onStop` |
| 空闲时 destroy | （未暂停先 save+pause，未 stop 先 stop）→ `onDestroy` |

**内存管理（10.2 节，重中之重）**

- **"关闭而不退出"**：`Looper.loop()` 里 `queue.next()` 无消息就让线程 sleep（ddms 里看是 `wait`，`ps` 看是 `S`）。Linux 调度下 sleep 线程不占 CPU 时间片，所以 100 个后台进程和运行 1 个速度一样 → **"任务杀手能提速"是谎言**。
- `queue.next()` 被唤醒的三种来源：**定时器中断**、**用户按键消息**（WmS → `ViewRoot.W` → Handler）、**Binder 中断**（Binder 线程 → Handler）。
- Android **没有磁盘虚拟内存**，"内存低" = 物理内存所剩无几。
- **OOM Killer**：一个独立进程，启动时向内核注册为 OOM Killer；AmS 通过 `Process.setOomAdj(pid, adj)` 把每个应用的优先级告诉它，内核内存低时通知它，它按优先级强杀。

**oom_adj 取值（init.rc 里的 property，Android 只用 0~15，越小越难被杀）**

| 常量 | 值 | 场景 |
| --- | --- | --- |
| `FOREGROUND_APP_ADJ` | 0 | 前台 Activity / 正在执行 Service 回调 / 正在执行 Receiver / instrumentation / persistent Activity |
| `VISIBLE_APP_ADJ` | 1 | 可见但不可交互；`forcingToForeground`；`foregroundServices` |
| `SECONDARY_SERVER_ADJ` | 2 | 后台 Service（startRequested 且 30 min 内有活动） |
| `BACKUP_APP_ADJ` | 2 | 备份目标进程 |
| `HOME_APP_ADJ` | 4 | Home 进程（非前台时） |
| `HIDDEN_APP_MIN_ADJ` | 7 | 隐藏进程下界，>7 即认为可隐藏 |
| `CONTENT_PROVIDER_ADJ` | 14 | 只有 ContentProvider 的进程 |
| `EMPTY_APP_ADJ` | 15 | 空进程 |

`ProcessRecord` 中与 OOM 相关的变量：`curAdj`（最终值）/ `setAdj`（上次设置值）/ `curRawAdj` / `setRawAdj`（未受限制的估算值）/ `curSchedGroup` / `setSchedGroup` / `hiddenAdj`（系统当前的隐藏边界）。

**`updateOomAdjLocked()` 两大步**：① `computeOomAdjLocked()` 估算 adj（10 个子判断，最后还要被 `app.maxAdj` 夹住）② 比对前后台切换 → `scheduleAppGcLocked()` 让客户端主动 GC；adj 变了 → `Process.setOomAdj()`；schedGroup 变了 → `Process.setProcessGroup()`。再判断 `curAdj > HIDDEN_APP_MIN_ADJ` 且 `numHidden > MAX_HIDDEN_APPS` → `Process.killProcess()` 并把 `killedBackground = true`。

**五档进程优先级（官方说法）**：前台进程 → 可视进程 → 服务进程 → 后台进程 → 空进程。

**释放内存的三个地点**：① AmS 内部（`trimApplications()`）② OOM Killer（内核触发）③ 应用进程自身（`scheduleLowMemory()` / `processInBackground()`）。

### 3.7 输入消息 —— 第 11 章

**Android 2.2 vs 2.3 的重大重构**

| | 2.2 及以前 | 2.3 及以后 |
| --- | --- | --- |
| 读消息 | `KeyQ`（Java 线程）读设备 → `QueueEvent` | `InputReader`（C++ 线程） |
| 派发 | `InputDispatcherThread` 经 **Binder** 调 `ViewRoot.W` | `InputDispatcher` 经 **Pipe** 直投客户窗口 |
| 消息加工 | Java 侧完成，延迟大 | 全部 C++，延迟小 |

**关键类**

- `InputReader` / `InputDispatcher` 都运行在 system_server，由 WmS 构造 `InputManager` 时创建（`nativeInit()` → `NativeInputManager` → `InputManager` → `InputReaderThread` + `InputDispatcherThread`）。
- `InputWindow`（**信息类**，给 InputDispatcher 判断派发给谁：大小/位置/层/可见性） vs `WindowState`（**功能类**，给 WmS 用）。
- `InputMonitor.updateInputWindowLw()` 是 WmS → InputDispatcher 同步窗口信息的唯一入口；调用点：`removeWindowInnerLocked`、`relayoutWindow`、`removeWindowToken`、`setTokenVisibilityLocked`、`setInputFocusLw`、`pauseDispatchingLw`、`resumeDispatchingLw`、`performLayoutLockedInner`。
- **InputChannel**：封装 Linux `pipe()` 的一对 fd。`openInputChannelPair()` 一次创建两个；服务端 `serverChannel`（InputDispatcher 端）和客户端 `clientChannel`。因为管道单向，实际是**两条管道**：一条派发消息，一条回报执行结果。
- 客户端 Looper 可以监听 InputChannel 的 fd，配合 `InputHandler`（`handleKey` / `handleMotion`）；`MessageQueue.next()` 会先读 native 队列。

**按键消息的两级处理**：若是系统按键（Home、电话键），InputDispatcher 先回调 WmS（→ `PhoneWindowManager`），WmS 处理了就返回，不再给客户窗口；触摸消息直接投给客户窗口。

### 3.8 View 工作原理 —— 第 13 章

**两类消息**：`KeyEvent`（DOWN/UP，`getKeyCode`/`getScanCode`/`getRepeatCount`/`isShiftPressed`）与 `MotionEvent`（`ACTION_DOWN`/`ACTION_POINTER_DOWN`/`ACTION_MOVE`/`ACTION_POINTER_UP`/`ACTION_UP`）。

**两个"长按"必须分清**

| | 定义 | 位置 | 响应方式 |
| --- | --- | --- | --- |
| 生理长按 | 连续两个 DOWN 之间的间隔（第一次 DOWN 后刻意延迟，消除人手抖动） | C++ 消息前端 | 重载 `onKeyLongPress()`，且 `onKeyDown()` 首次 DOWN 必须返回 true |
| Java 长按 | `LONG_PRESS_TIMEOUT = 500 ms` | `View.postCheckForLongClick(0)` → `CheckForLongPress` Runnable → `performLongClick()` → `onLongClick()` | `setOnLongClickListener()`；仅对 `DPAD_CENTER`/`ENTER` 且 `CLICKABLE|LONG_CLICKABLE` 生效 |

**按键派发链**：`InputHandler.handleKey()` → `ViewRoot.dispatchKey()` → 异步 `DISPATCH_KEY` → `deliverKeyEvent()` → ① `mView.dispatchKeyEventPreIme()`（输入法之前抢处理）② 派发给输入法 ③ `deliverKeyEventToViewHierarchy()` → `mView.dispatchKeyEvent()` → 若没人处理则走焦点切换（`findFocus()` → `focusSearch(dir)` → `getFocusedRect()` → `offsetDescendantRectToMyCoords()` → `offsetRectIntoDescendantRectCoords()`）。

**导致 View 树重新遍历的三类入口**，最终都汇聚到 `ViewRoot.scheduleTraversals()` → `performTraversals()`：

| 入口 | 触发场景 |
| --- | --- |
| `invalidate()` | `setVisibility()` / `setSelected()` / `setEnabled()` —— 只需重绘 |
| `requestLayout()` | `setVisibility()` 到 GONE、直接或间接调用 —— 需要重新布局 |
| `requestFocus()` | 方向键或程序直接调用 |

**invalidate 的两件事**：① 给所有需重绘的 View 打 `DIRTY` / `DIRTY_OPAQUE` 标记（循环 `parent.invalidateChildInParent()` 直到 ViewRoot）② 逐级 `offset()` + `intersect()` 求矩形交集，得到真正需要重绘的 dirty 区，存进 `ViewRoot.mDirty`。`mTraversalScheduled` 防止同一帧重复发消息。

**requestLayout 的三件事**：打 `FORCE_LAYOUT` → 递归调 `mParent.requestLayout()` → 到 `ViewRoot.requestLayout()`：`checkThread()`（必须在 UI 线程）→ `mLayoutRequested = true` → `scheduleTraversals()`。

**setVisibility 的差异（高频考点）**

| 变化 | requestLayout | invalidate | clearFocus | 其他 |
| --- | --- | --- | --- | --- |
| → VISIBLE | 否（靠加 `DRAWN` 标识间接触发） | 间接 | 否 | `focusableViewAvailable()` |
| → INVISIBLE | 否 | 是 | 是 | — |
| → GONE | **是** | 是 | 是 | `destroyDrawingCache()` |

**performTraversals() 三大步 + 十小步**

1. `mFirst` 时初始化 `mAttachInfo` 并 `host.dispatchAttachedToWindow()`
2. 若 `mLayoutRequested`：`getRootMeasureSpec()` 算出 `childWidthMeasureSpec` / `childHeightMeasureSpec` → `host.measure(wSpec, hSpec)`（**要 layout 必须先 measure**）
3. `host.dispatchCollectViewAttributes(0)` 收集 visibility
4. 修正 `softInputMode`
5. `relayoutWindow()` → `sWindowSession.relayout(..., mSurface)`，由 WmS 为 Surface 分配真正显存；回填 `mPendingContentInsets` / `mPendingVisibleInsets`
6. `host.layout()`
7. `mFirst` 时 `mView.requestFocus()`
8. 输入法 `imm.onWindowFocus()`
9. `draw()`：`cancelDraw`（来自 `TreeObserver.dispatchPreDraw()`）和 `newSurface` 都会导致跳过/重来
10. `mFirst` 时 `sWindowSession.finishDrawing()`

**measure：三方民主**

- `MeasureSpec` 是一个 int：**高 2 位 mode + 低 30 位 size**（原书表述为高/低 16 位，常量值一致：`EXACTLY = 0x40000000`、`AT_MOST = 0x80000000`）。三种 mode：`EXACTLY`（确定）/ `AT_MOST`（最多）/ `UNSPECIFIED`（不限）。
- `measure()` 是 **final**，不可重载；`onMeasure()` 才由子类实现；`setMeasuredDimension()` 拍板最终大小。
- `ViewGroup` 提供 `measureChildren()` / `measureChild()` / `measureChildWithMargins()`（差别只在是否把 margin/padding 算进去）。
- `getChildMeasureSpec(parentSpec, padding, childDimension)` 的映射表：

| parentSpec | lp.height | childSpec |
| --- | --- | --- |
| EXACTLY + size | 具体值 | EXACTLY + childDimension |
| EXACTLY + size | `WRAP_CONTENT` | AT_MOST + size |
| EXACTLY + size | `MATCH_PARENT` | EXACTLY + size |
| AT_MOST + size | 具体值 | EXACTLY + size |
| AT_MOST + size | `WRAP_CONTENT` | AT_MOST + size |
| AT_MOST + size | `MATCH_PARENT` | AT_MOST + size |
| UNSPECIFIED | 具体值 | EXACTLY + childDimension |
| UNSPECIFIED | `WRAP_CONTENT` / `MATCH_PARENT` | UNSPECIFIED + 0 |

- LinearLayout `measureVertical()` 三步：① 第一个 for 计算所有 `height != 0` 的子视图高度累加到 `mTotalLength`，**跳过 `weight > 0` 的**；② 处理 `useLargestChild`（基本不走）；③ 用 `resolveSize()` 得到可用高度，算 delta，把剩余/亏损按 weight 分摊给 `weight > 0` 的子视图并**重新 measure**。
- **经典坑**：父视图是 `EXACTLY + 100dip` 且被其他子视图占满时，`layout_height="0dip" + weight` 的视图可能**分不到空间而不显示**；只有父视图是 `AT_MOST`/`UNSPECIFIED` 时它才优先获得空间。

**layout**

- `View.layout(int l, int t, int r, int b)` 是 **final**：`setFrame()`（先比对新旧，**先 invalidate 旧区域**再赋值 mLeft/mTop/mRight/mBottom）→ `onLayout()`（`ViewGroup` 中改为 abstract，强制实现）→ 清 `LAYOUT_REQUIRED`。
- `LinearLayout.layoutVertical()`：先算可用宽度（垂直布局也可能需要水平居中）→ 按父 gravity（TOP / CENTER_VERTICAL / BOTTOM）定起始位置 → for 循环按子视图的 `layout_gravity`（LEFT / CENTER_HORIZONTAL / RIGHT）算水平起点 → `setChildFrame()` → `child.layout()`。

**android:gravity vs android:layout_gravity（必考）**

- `android:gravity` 是 View **自己的内部属性**（TextView 在 `onDraw()` 里用它决定文字画哪）。
- `android:layout_gravity` 才是写进 `LayoutParams.gravity` 的，由**父视图的 `generateLayoutParams(attrs)`** 读取。
- 推论：`inflate(xml, null)` 时根节点的 `layout_width/layout_height` **没有意义**，因为没人给它生成 LayoutParams；`setContentView()` 时 root 是内部的 FrameLayout，所以有意义。

**draw**

- 四个可绘制元素：**背景**（`mBGDrawable`，StateListDrawable 按状态选图）、**自身内容**（`onDraw()`）、**渐变边框 FadingEdge**、**滚动条 ScrollBar**。应用一般只重载 `onDraw()`。
- 链路：`ViewRoot.draw()` → `mView.draw()`（DecorView）→ `View.draw()` → `onDraw()` → `dispatchDraw()`（ViewGroup 重载）→ for 循环 `drawChild()` → `child.draw()` 递归。
- Canvas 下发时每层先做一次 **clip**，所以子视图看起来总是从画布 (0,0) 开始绘制。

### 3.9 WmS 工作原理 —— 第 14 章

**窗口 = `WindowState`（描述类） + `Surface`（屏幕上的界面）**。Surface 只负责"画"，与消息派发无关。

**窗口管理两种架构**：独立进程方式（X-Window 用 Socket）vs 共享库方式（Windows 用共享库，快但一个客户端崩全崩）。**Android 属于独立进程方式（system_server）+ Binder**。

**四个核心问题**：① 窗口如何布局（Android 用层叠式）② 窗口尺寸受制于哪些因素（状态栏、输入法窗口）③ 如何寻找焦点窗口（系统按键优先、跨窗口操作）④ 窗口切换动画策略（手机屏幕被独占，新窗口启动动画同时伴随老窗口关闭动画）。

**核心变量五类**

| 类别 | 代表变量 |
| --- | --- |
| 窗口管理 | `mSessions`、`mWindowMap`(IBinder→WindowState)、`mWindows`(Z-ordered)、`mTokenMap`、`mTokenList`、`mAppTokens`、`mPendingRemove`、`mDestroySurface`、`mForceRemoves` |
| 窗口动画 | `mExitingTokens`、`mExitingAppTokens`、`mFinishedStarting`、`mOpeningApps`/`mClosingApps`/`mToTopApps`/`mToBottomApps`、`mNextAppTransition`、`mAppTransitionReady/Running/Timeout`、`mWindowAnimationScale`、`mTransitionAnimationScale` |
| 输入法 | `mInputMethodTarget`、`mUpcomingInputMethodTarget`、`mInputMethodWindow`、`mInputMethodDialogs`、`mResizingWindows` |
| 墙纸 | `mWallpaperTarget`、`mLowerWallpaperTarget`、`mUpperWallpaperTarget`、`WALLPAPER_TIMEOUT = 150ms`、`WALLPAPER_TIMEOUT_RECOVERY = 10000ms` |
| 焦点 | `mFocusedWindow`、`mFocusedApp`、`mCurrentFocus` |

**关键流程**：`addWindow()` → `assignLayersLocked()`（分配层值）→ `addWindowToListInOrderLocked()`（按 Z 序插入）；删除走 `removeWindowInnerLocked()`；统一重排走 `performLayoutAndPlaceSurfacesLockedInner()`，三大步：**① 计算窗口大小 ② 计算窗口可视状态 ③ 通知 SurfaceFlinger 重绘**。

**Session**：WmS 为**每个应用进程**分配一个 `Session`（`IWindowSession`），是客户端与 WmS 的会话句柄。

### 3.10 资源访问 —— 第 15 章

**APK 解包后的内容**：`AndroidManifest.xml`（二进制 XML，可用 AXMLPrinter 反解）、`META-INF`、`res/`（layout 是二进制 XML、drawable 未二次压缩）、`classes.dex`、`resources.arsc`（**id → 资源值/资源路径的索引表**）。

**安装后的目录**

| 目录 | 内容 |
| --- | --- |
| `/data/app`（系统应用 `/system/app`） | 原始 APK，运行时资源仍从这里读 |
| `/data/dalvik-cache` | 解压出的 dex，命名 `data@app@com.xxx-1.apk@classes.dex`；odex 也在这（**任何程序可读写 → 插件化动态加载的基础**） |
| `/data/data/<包名>` | 应用私有数据 |

**styleable / style / attr / theme 的真相**

- **`styleable` 和 `style` 没有任何关系**。`<declare-styleable>` 的唯一作用是在 `R.java` 里生成一个 `int[]`，内容是所包含 attr 的 id 集合，纯粹是为了"一次取出一批相关属性"。
- `attr` 全局唯一：带 `format` 的是**声明**（只能一次），不带的是**引用**（可多次）。
- `style` 是"属性+值"的模块化组合，用 `style="@style/xxx"` 引用（**不加 android 命名空间**）。
- `theme` 三件事：① attrs.xml 里有个名为 `Theme` 的 styleable ② attrs_manifest.xml 里声明了 `attr name="theme" format="reference"` ③ themes.xml 里定义了一组名为 Theme 的 style。**theme 只对 Activity / Application 生效**（因为只有 Activity 有 `setTheme()`，TextView 不会读这个属性）。
- `AttributeSet`：XML 属性名 → attrs.xml 中定义的 attr 之间的桥梁，作为 View 构造函数参数传入。
- `TypedArray`：`context.obtainStyledAttributes(attrs, R.styleable.XXX, defStyle, 0)` → 用完 `recycle()`。

### 3.11 包管理 PmS —— 第 16 章

**`/data/system/packages.xml` 是包管理的持久化数据库**

| 标签 | 内容 |
| --- | --- |
| `last-platform-version` | 内部/外部存储上次的系统版本，用于系统升级后重建权限 |
| `permissions` | 全系统权限列表；`item` 有 `name` / `package` / `protection`（普通/危险/签名/签名或系统 4 级） |
| `package` | `name` / `codePath` / `nativeLibraryPath` / `flags`(FLAG_SYSTEM 等) / `it`(安装时间) / `ut`(更新时间) / `ft` / `version` / `userId` / `sharedUserId` / `installer`；子标签 `sigs` + `perms` |
| `sigs` / `cert` | 签名与证书；`cert` 有 `index` 和 `key`(2390 个 16 进制值) |
| `shared-user` | 共享 uid 对应的签名和权限 |
| `disabled-components` / `prefered-activities` / `cleaning-package` | 禁用组件 / 用户"总是用此应用打开"的偏好 / 已删但数据未清 |

**安全提示（书里明说）**：修改 `packages.xml` 中 `package` 下的 `cert` 值可以伪造应用签名，使其获得系统能力——这就是为什么这个文件必须 root 才能改。

**PmS 启动**：`PackageManagerService.main()` → `new PackageManagerService()` → `ServiceManager.addService("package")`。构造过程：`readPermissions()` → `mSettings.readLP()` → `scanPackageLI()` 扫描各目录 APK → `mSettings.writeLP()`。

**两个 mPackages 必须区分**：`Settings.mPackages`（`PackageSetting`，来自 packages.xml）vs `PmS.mPackages`（`PackageParser.Package`，来自扫描 APK 目录）。`mDisabledSysPackages` 保存"被非标准方式删掉、记录还在"的包。

**uid 分配**：native 进程（shell/log/phone 等）从 **1000** 起，Java 应用从 **10000** 起。`sharedUserId` 让多个 APK 共享同一个 Linux uid（但**不一定**跑在同一进程）。

**packages.list**：每行 `包名 uid debuggable 数据目录`，如 `com.android.haiii.debugjar 10032 1 /data/data/com.android.haiii.debugjar`。

### 3.12 输入法框架 —— 第 17 章

**三个（其实是四个）Binder 对象**

| 对象 | 方向 | 作用 |
| --- | --- | --- |
| `IInputMethodManager` | 客户端 ↔ IMMS（system_server） | 输入法管理服务 |
| `IInputMethodClient` | IMMS → 客户端 | IMMS 反向控制客户端 |
| `IInputMethod` | IMMS → IMS（输入法进程） | 控制具体输入法 |
| `IInputMethodSession` | 客户端 ↔ IMS | 会话通道 |
| `InputConnection` | 编辑框 → IMS | 编辑框暴露给输入法的读写接口（`commitText`、`setComposingText`、`getTextBeforeCursor`…） |

- `InputConnection` 是纯 interface，Binder 侧由 `IInputConnectionWrapper` 包装；焦点视图通过 `onCreateInputConnection()` 创建，**每个编辑框一个独立实例**。
- 输入法窗口是系统窗口（`TYPE_INPUT_METHOD`），它的出现会改变应用窗口可用尺寸 → 触发应用窗口 relayout。

### 3.13 编译与 ROM —— 第 18-19 章

**APK 编译 11 步**：`aapt` 生成 `R.java` → 编译 aidl → 包含 Java 静态库 → `javac` 打 jar → `dx` 转 dex → `aapt` 编译资源打 APK → dex 加进 APK → 加 so → `signapk` 签名 → `zipalign` 对齐。

**Image 文件**：`boot.img`（kernel + ramdisk）、`system.img`、`userdata.img`、`recovery.img`；用 `fastboot` 烧写。

### 3.14 基础篇要点 —— 第 2 章（Handler 的真正出处）

- 异步消息处理线程的三个要件：**一个 MessageQueue、`while(true)` 无限循环、外部可投递**。
- `Looper.prepare()` → `sThreadLocal.set(new Looper())`；`ThreadLocal` = 线程局部存储，保证**一个线程一个 Looper**；重复 prepare 抛 `"Only one Looper may be created per thread"`。
- `Looper.loop()`：`myLooper()` → `while(true)` → `queue.next()`（**可能阻塞**）→ `msg.target.dispatchMessage()` → `msg.recycle()`。
- `MessageQueue.next()` 三步：`nativePollOnce(mPtr, timeout)`（真正的队列在 native 的 `NativeMessageQueue`，没消息就挂起）→ synchronized 判断执行时间是否到了 → 若 `mMessages` 为空则执行 `mPendingIdleHandlers` 里的**空闲回调（IdleHandler）**。
- `enqueueMessage()` 两步：挂到 `mMessages` 链表 → `nativeWake(mPtr)` 唤醒。
- Handler 构造时会 `Looper.myLooper()`，为空则抛 `"Can't create handler inside thread that has not called Looper.prepare()"`。**一个线程可以有多个 Handler**。
- 变量作用域层级（书里的好表）：函数成员 → 类成员 → TLS（线程内一致）→ 静态（进程内一致）→ IPC/Binder（跨进程一致）。

## 四、精华提炼（15 条，面试能脱口而出的那种）

1. **Binder 的本质是两个 Binder 对象 + 一次线程挂起唤醒**：服务端一个 Binder 对象（带隐藏线程），驱动里一个 `mRemote`；客户端 `transact()` 后被挂起，服务端执行完 notify 才唤醒。
2. **AIDL 什么都没发明，它只是解决了"包裹内参数顺序"和"int code 约定"这两个约定问题**，生成代码完全可以手写。
3. **ServiceManager 是系统中唯一暴露的全局 Binder**，其余系统服务都藏在它后面；这种"总机-分机"设计是为了扩展性与权限检查。
4. **Manager 是经纪人不是经理**：客户端永不直接碰远程 Binder，而是由 Manager 包装，好处是可控 API + 数据结构封装。
5. **Context 个数 = Activity 数 + Service 数 + 1**；多个 ContextImpl 共享同一个重量级 PackageInfo，所以 ContextImpl 是轻量壳。
6. **WmS 眼中的窗口是 View（DecorView），不是 Window 类**；`Window` 只是交互抽象，`W` 才是给 WmS 用的 Binder 接口。
7. **zygote 的全部意义 = 预加载 + fork + copy-on-write**：预加载的类与资源在所有应用进程间共享物理内存，新进程只需加载自己的 dex。
8. **fork 后第一件事是关掉继承来的 Socket 服务端**，否则系统中会出现多个进程抢着收孵化命令。
9. **AmS 的调度哲学是"优先启动、其次停止"**：启动 B 时只 pause A，等 B 起来、主线程空闲（IdleHandler）后才 stop A。
10. **Android 允许后台进程不退出，是因为无消息时主线程在 `queue.next()` 里 sleep，不占 CPU 时间片**——所以"杀进程提速"是伪命题。
11. **oom_adj 0~15，越小越难被杀**：前台 0、可见 1、后台服务 2、Home 4、隐藏下界 7、空进程 15；`>7` 且隐藏数超过 15 个就直接 kill。
12. **要 layout 必须先 measure**；measure 的本质是把 `WRAP_CONTENT` / `MATCH_PARENT` 这类相对值换算成具体像素值。
13. **measure 是"三方民主"**：父视图给 spec、程序员给 `layout_height`、子视图用 `setMeasuredDimension()` 最终拍板。
14. **`invalidate()` 只打 DIRTY 标记并求 dirty 矩形交集；`requestLayout()` 才触发重新 measure + layout**。前者只重绘，后者要重排。
15. **`android:gravity` 是给自己用的，`android:layout_gravity` 才是给父视图用的**——因为 LayoutParams 由父视图的 `generateLayoutParams()` 生成，所以 `inflate(xml, null)` 时根节点的 layout_width/height 无效。

## 五、知识点扩展（超出原书，延伸到当下）

> 标注规则：**【原书】** = 柯元旦书中内容；**【扩展】** = 基于 Android 8-16 的演进与现代工程实践补充。

### 5.1 Binder

- 【原书】三模块架构、`transact`/`onTransact`、AIDL 生成 Stub/Proxy、ServiceManager。
- 【扩展】**内核侧真正的一次拷贝**：`binder_mmap()` 在内核态分配一块缓冲区，并把它**同时映射**到内核虚拟地址空间和**接收进程的用户虚拟地址空间**（两份 vma 指向同一批物理页）。发送方 `binder_ioctl(BINDER_WRITE_READ)` 时，驱动用 `copy_from_user()` 把发送方用户态的数据**一次**拷进这块内核/接收方共享的缓冲区；接收方由于已映射，无需再 `copy_to_user()`。所以传统 IPC（管道/Socket/消息队列）的"用户→内核→用户"两次拷贝被压缩成一次。
- 【扩展】**事务大小上限**：单个 Binder 事务缓冲区上限约 **1 MB**（`Binder transaction buffer`，实际略小于 1MB），异步（oneway）事务约 **512 KB**（`Intent` 传大图/大 List 抛 `TransactionTooLargeException` 就是这里）。
- 【扩展】**线程池上限**：`ProcessState::setThreadPoolMaxThreadCount()`，默认 `DEFAULT_MAX_BINDER_THREADS = 15`（含主线程共 16 个可响应的 Binder 线程）；`IPCThreadState::joinThreadPool()` 里驱动下发 `BR_SPAWN_LOOPER` 才会新建。系统服务进程常调大。
- 【扩展】**为什么选 Binder 而不是管道/Socket**：① 性能：一次拷贝（Socket/管道两次）② 安全：驱动能拿到可靠的 `PID/UID`（`getCallingUid()`），Socket 的凭据传递易被伪造 ③ 面向对象：自带引用计数、死亡通知 `linkToDeath()` ④ 稳定性：同步调用语义，天然支持返回值。
- 【扩展】**binderfs（Android 8+）**：`/dev/binder`、`/dev/hwbinder`、`/dev/vndbinder` 三个独立设备，可多实例挂载，为容器/Treble 打基础。
- 【扩展】**libbinder_ndk（Android 10+）+ AIDL for HAL（Android 11+）**：HIDL 逐步退场，HAL 直接用 AIDL 描述接口，Native 侧统一走 `libbinder_ndk`，减少一套中间语言。

### 5.2 Treble / 分区

- 【扩展】**Project Treble（Android 8）**：把 `system` 与 `vendor` 严格分离，中间用 **VNDK** + **HIDL（后为 AIDL）** 定义稳定接口；`servicemanager` 拆出 `hwservicemanager` / `vndservicemanager`。好处：Framework 可独立 OTA。
- 【扩展】**Android 10+ 分区进一步细化**：`system_ext`、`product`、`odm`；**Android 11+ 引入 GKI（Generic Kernel Image）**，内核模块与内核镜像解耦，内核也能独立升级。
- 【扩展】**APEX / Mainline（Android 10+）**：部分系统组件（如 `com.android.art`、`com.android.media`）以 APEX 容器形式通过 Play 商店更新。

### 5.3 Zygote

- 【原书】`app_process` + `ZygoteInit` + Socket + `forkAndSpecialize()` + preload-classes。
- 【扩展】**USAP（Unspecialized App Process，Android 10+）**：zygote 预先 fork 出一个"未特化进程池"，应用启动时直接取一个做 specialize，省掉 fork 本身的耗时（fork 大进程页表复制很贵）。Android 12+ 默认开启，可用 `usap_pool_enabled` 控制。
- 【扩展】**多 Zygote**：`zygote`(32位) / `zygote64` / `zygote_secondary`，按应用 ABI 选择；Android 9+ 还引入了 **WebView Zygote**（隔离渲染进程）。
- 【扩展】**Zygote 的 socket 通信**：早期是 `LocalServerSocket` + `select`（原书所写），现代改为更严格的命令协议与 seccomp 过滤；Android 12+ 有 `Zygote` 的 **lazy preload**（按需延迟加载部分类以加快开机）。
- 【扩展】现代 fork 流程：`Zygote.forkAndSpecialize()` → 子进程 `specializeCommon()`：设置 uid/gid/selinux context（`selinux_android_setcontext()`）、挂载命名空间、关闭打开的 fd、设 `SELinux` 域 → `ActivityThread.main()`。

### 5.4 虚拟机：Dalvik → ART

- 【原书】全是 Dalvik：`dalvikvm`、`dvz`、`dx`、`odex`、`/data/dalvik-cache`。
- 【扩展】**Android 5.0 ART 取代 Dalvik**，安装时 `dex2oat` 全量 AOT；**Android 7.0 改为 JIT + AOT + Profile-guided 混合编译**（首次解释/JIT 运行，热点方法 Profile 记录，空闲充电时后台 `dex2oat` 编译），产物是 `.oat` / `.art` / `.vdex`。
- 【扩展】**Android 9+ 引入 Profile 的 Cloud 分发**，**Android 12/13 的 Baseline Profile + Macrobenchmark** 成为启动优化的标配：把热路径预先编译，冷启动可提升 20-40%。
- 【扩展】**dex 布局优化**：`dexlayout`、启动类重排（Startup Profile）减少缺页。

### 5.5 内存回收：LowMemoryKiller → lmkd → PSI

- 【原书】OOM Killer 进程 + `oom_adj`（0~15）+ `Process.setOomAdj()`，由内核内存低事件驱动。
- 【扩展】**Android 9 起 `lmkd`（userspace low memory killer）成为默认**，内核 LMK 驱动被移除。理由：内核策略难定制、无法感知用户态语义。
- 【扩展】**Android 10+ 的 PSI（Pressure Stall Information）**：lmkd 不再只看"空闲内存水位"，而是订阅内核的 `/proc/pressure/memory` 的 **stall 时间比例**（some / full），能更早发现内存压力抖动，避免"抖动-杀进程-再抖动"的循环。同时结合 **memcg**、**swap（ZRAM）**。
- 【扩展】**`oom_adj` → `oom_score_adj` 的换算**：现代直接维护 `-1000 ~ +1000` 的 `oom_score_adj`（-1000 = 不可杀）。常见档位：`NATIVE_ADJ = -1000`、`SYSTEM_ADJ = -900`、`PERSISTENT_PROC_ADJ = -800`、`FOREGROUND_APP_ADJ = 0`、`VISIBLE_APP_ADJ = 100`、`PERCEPTIBLE_APP_ADJ = 200`、`SERVICE_ADJ = 500`、`HOME_APP_ADJ = 600`、`PREVIOUS_APP_ADJ = 700`、`CACHED_APP_MIN_ADJ = 900`、`CACHED_APP_MAX_ADJ = 999`。
- 【扩展】**Android 12+ 的 CachedAppOptimizer**：对 cached 进程做 **freeze（cgroup freezer）** 和 **compaction（内存压缩）**，而不是简单杀掉，兼顾启动速度与内存。

### 5.6 共享内存：Ashmem → memfd

- 【原书】未涉及 ashmem（书中没有专门章节）。
- 【扩展】**Ashmem**（Android 特有，`/dev/ashmem`，支持 `unpin` 逐页回收）长期用于 `SharedMemory`、CursorWindow、Bitmap 大块传输。**Android 10+ 推荐改用 `memfd_create()`**（Linux 标准、`memfd` + `mmap`），因为 Ashmem 不是上游内核特性、维护成本高。Android 11/12 逐步把 `SharedMemory` 迁到 memfd。
- 【扩展】**ION → dma-buf / dma-heap**：图形缓冲的分配器也完成了"专有 → 上游"的迁移。

### 5.7 Handler / MessageQueue

- 【原书】`ThreadLocal` + `Looper` + `MessageQueue.next()` + `nativePollOnce` + IdleHandler。
- 【扩展】**`nativePollOnce` 的底层从 pipe+select 改成 epoll + eventfd**：Looper 在 native 层用 `epoll_wait()` 监听多个 fd（输入事件、显示 VSYNC、自定义 fd 等），超时参数即为下一条消息的延迟。这也是"主线程死循环却不卡死"的直接答案——**`epoll_wait` 会让线程真正休眠，不占 CPU**。
- 【扩展】**同步屏障（SyncBarrier，`MessageQueue.postSyncBarrier()`，Android 4.1+）**：插入一个 `target == null` 的消息， Barrier 之后的同步消息被挡住，只放行异步消息（`Message.setAsynchronous(true)`）。`Choreographer` 在等 VSYNC 时就用它保证 UI 刷新消息优先执行。
- 【扩展】**Choreographer + VSYNC（Project Butter，Android 4.1+）**：`performTraversals()` 不再由 `invalidate()` 直接驱动，而是统一由 VSYNC 信号在 `Choreographer.Callback` 中触发；掉帧检测（`Choreographer.FrameCallback`）、`FrameMetricsAggregator` 都基于此。
- 【扩展】**IdleHandler 的现代用法**：延迟初始化、启动任务打散（`onIdle` 才做非首屏必需工作）、`Activity` 的 `reportFullyDrawn()`。注意：IdleHandler 若 `queueIdle()` 返回 true 会保留，容易泄漏。

### 5.8 View / WmS 的现代化

- 【原书】`ViewRoot` + `WindowManagerImpl` 的三数组 + `performTraversals()`。
- 【扩展】**`ViewRoot` → `ViewRootImpl`**，`WindowManagerImpl` 的三数组搬到了 **`WindowManagerGlobal`**（进程级单例，持有 `mViews` / `mRoots` / `mParams` / `mDyingViews`）。
- 【扩展】**硬件加速与 RenderThread（Android 5+）**：`View` 的 draw 不再直接画到 Canvas，而是录制成 **DisplayList / RenderNode**，交给 RenderThread 用 `hwui`（Skia + Vulkan/GL）渲染。主线程只负责"录制"，所以**复杂绘制不再阻塞主线程**（但 measure/layout 仍在主线程）。
- 【扩展】**invalidate 的现代路径**：`invalidate()` → 标记 damage 区域 → `ViewRootImpl.scheduleTraversals()` → `Choreographer.postCallback(TRAVERSAL)` → VSYNC 到来 → `performTraversals()`（measure → layout → draw）。
- 【扩展】**WmS 的大重构（Android 8-12）**：`WindowState` 之上引入 **`WindowContainer` 树**（`RootWindowContainer` → `DisplayContent` → `TaskDisplayArea` → `Task` → `ActivityRecord` → `WindowState`），把原来分散的 `mWindows` / `mAppTokens` 统一成层级容器；动画也从 `AppWindowAnimator` 迁移到 `SurfaceAnimator` / `WindowAnimationSpec`。
- 【扩展】**多窗口 / 折叠屏**：`SplitScreen`、`Freeform`、`ActivityEmbedding`、`WindowMetrics` 取代 `getRealMetrics()`。

### 5.9 进程与后台限制（现代工程实践必知）

- 【扩展】**Android 8.0 后台服务限制**：`startService()` 在后台被禁（抛 `IllegalStateException`），必须 `startForegroundService()` 并在 5s 内显示通知；隐式广播大部分被禁，需动态注册。
- 【扩展】**Android 12**：`PendingIntent` 必须声明 `FLAG_IMMUTABLE` 或 `FLAG_MUTABLE`；`android:exported` 必须显式声明。
- 【扩展】**Android 6 运行时权限**、**Android 8 未知来源安装权限**、**Android 10 Scoped Storage**、**Android 11 包可见性 `<queries>`**、**Android 13 POST_NOTIFICATIONS 与照片选择器**、**Android 14 后台启动限制收紧**。

### 5.10 稳定性与性能治理（把书中机制用到工程里）

- 【扩展】**ANR 阈值**：主线程输入事件 **5s** 无响应、前台 Broadcast **10s**（后台 60s）、Service 生命周期 **20s**、ContentProvider 发布 **10s**。本质是 `AmS` 埋延迟消息（`SERVICE_TIMEOUT_MSG` 等），超时未移除就 dump。
- 【扩展】**ANR 治理手段**：`Looper.setMessageLogging()` 插桩统计每条消息耗时、阻塞消息采样、`BlockCanary`/`matrix` 的 `LooperMonitor`、Watchdog 线程 dump `/proc/<pid>/stack` 与 `/data/anr/traces.txt`、`dropbox` 上传。
- 【扩展】**Binder 治理**：`Binder.setProxyTransactListener()` / `Binder.setWorkSourceProvider()` 统计调用耗时与调用方 uid；`BinderInternal` 的 `IBinder` 阻塞检测；`TransactionTooLargeException` 监控（Android 15 起才有官方 API，之前靠 hook）。
- 【扩展】**内存治理**：`ActivityManager.getMemoryInfo()` 判断低内存、`onTrimMemory()` / `ComponentCallbacks2` 分级释放、`onLowMemory()`；线上用 `KOOM` / `Probe` / `LeakCanary` 抓 Java 泄漏与 native 泄漏；`Debug.getNativeHeapSize()` 监控。
- 【扩展】**启动优化**：冷启动链路即为本书第 9-10 章那张图（zygote fork → Application.attachBaseContext → ContentProvider 初始化 → Application.onCreate → Activity 生命周期 → 首帧）。常用手段：`App Startup` 收敛 ContentProvider、延迟 IdleHandler 任务、Baseline Profile、抑制 GC、减少类加载（对应 zygote preload 的思路）。

## 六、关键代码 / 数据结构速查

### 6.1 AIDL 生成代码骨架（一次看懂 Stub/Proxy）

```java
public interface IMusicPlayerService extends android.os.IInterface {
    // ① 服务端：abstract，真正服务方法留给业务实现
    public static abstract class Stub extends android.os.Binder
            implements IMusicPlayerService {
        private static final java.lang.String DESCRIPTOR =
                "com.haiii.client.IMusicPlayerService";
        static final int TRANSACTION_start = IBinder.FIRST_CALL_TRANSACTION + 0; // 1
        static final int TRANSACTION_stop  = IBinder.FIRST_CALL_TRANSACTION + 1; // 2

        public Stub() { this.attachInterface(this, DESCRIPTOR); }

        // 关键：同进程直接返回本体，跨进程才包 Proxy
        public static IMusicPlayerService asInterface(android.os.IBinder obj) {
            if (obj == null) return null;
            android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
            if (iin != null && iin instanceof IMusicPlayerService)
                return (IMusicPlayerService) iin;
            return new IMusicPlayerService.Stub.Proxy(obj);
        }

        @Override public boolean onTransact(int code, Parcel data, Parcel reply, int flags) {
            switch (code) {
                case TRANSACTION_start: {
                    data.enforceInterface(DESCRIPTOR);   // 校验描述符
                    String _arg0 = data.readString();     // 顺序必须与 Proxy 写入一致
                    boolean _result = this.start(_arg0);
                    reply.writeNoException();
                    reply.writeInt(_result ? 1 : 0);
                    return true;
                }
            }
            return super.onTransact(code, data, reply, flags);
        }

        // ② 客户端：只负责按序写包裹 + transact
        private static class Proxy implements IMusicPlayerService {
            private android.os.IBinder mRemote;
            Proxy(android.os.IBinder remote) { mRemote = remote; }
            public boolean start(String filePath) throws RemoteException {
                Parcel _data = Parcel.obtain(), _reply = Parcel.obtain();
                try {
                    _data.writeInterfaceToken(DESCRIPTOR);
                    _data.writeString(filePath);
                    mRemote.transact(Stub.TRANSACTION_start, _data, _reply, 0); // 0=双向
                    _reply.readException();
                    return 0 != _reply.readInt();
                } finally { _reply.recycle(); _data.recycle(); }
            }
        }
    }
    boolean start(String filePath) throws RemoteException;
    void stop() throws RemoteException;
}
```

### 6.2 Binder 一次拷贝示意（内核视角）

```
发送进程用户态           内核态/共享缓冲区              接收进程用户态
   data ──── copy_from_user ────> [ binder_mmap 分配的缓冲区 ]
                                        │
                                        │  同一批物理页被同时映射到
                                        │  接收进程的用户地址空间（第二次 mmap）
                                        v
   (发送方 1 次拷贝)     <── 接收方直接读，无需 copy_to_user ──  读到 data

伪代码：
  fd = open("/dev/binder");
  mmap(NULL, mapsize, PROT_READ, MAP_PRIVATE, fd, 0);   // 接收方：一次映射，拿到共享缓冲
  ioctl(fd, BINDER_WRITE_READ, &bwr);                   // 发送/接收事务
  ioctl(fd, BINDER_SET_CONTEXT_MGR_EXT, &obj);          // ServiceManager 注册（Android 8+）
  ioctl(fd, BINDER_SET_MAX_THREADS, &maxThreads);       // 线程池上限，默认 15
```

### 6.3 Handler / Looper 消息循环骨架

```java
// ① 建队列：一个线程只能一次
public static final void prepare() {
    if (sThreadLocal.get() != null)
        throw new RuntimeException("Only one Looper may be created per thread");
    sThreadLocal.set(new Looper());          // ThreadLocal = 线程局部存储
}
private Looper() { mQueue = new MessageQueue(); mRun = true; mThread = Thread.currentThread(); }

// ② 无限循环
public static final void loop() {
    final Looper me = myLooper();
    final MessageQueue queue = me.mQueue;
    while (true) {
        Message msg = queue.next();          // 可能阻塞：epoll_wait / 无消息则挂起
        if (msg != null) {
            if (msg.target == null) return;  // quit 的哨兵消息
            msg.target.dispatchMessage(msg); // msg.target 就是 Handler
            msg.recycle();                   // 回到对象池复用
        }
    }
}

// ③ MessageQueue.next()：先 native poll，再判时间，最后跑 IdleHandler
Message next() {
    nativePollOnce(mPtr, nextPollTimeoutMillis);   // native 队列空 → 线程真正休眠
    synchronized (this) {
        // 按 when 判断是否到点执行；未到点则计算下一个 timeout
    }
    // mMessages == null 时执行 mPendingIdleHandlers 里的 IdleHandler
}
```

### 6.4 Zygote fork 流程

```c
/* init.rc */
service zygote /system/bin/app_process -Xzygote /system/bin --zygote --start-system-server
    socket zygote stream 666

/* app_process / app_main.cpp */
AppRuntime runtime;                       // extends AndroidRuntime
runtime.start("com.android.internal.os.ZygoteInit", startSystemServer);
/* AndroidRuntime::start() → startVm(): JNI_CreateJavaVM() → FindClass() → main() */

/* ZygoteInit.main() */
registerZygoteSocket();      // getenv(ANDROID_SOCKET_ENV) → fd → LocalServerSocket
preloadClasses();            // 逐行 Class.forName()，约 1664 个类
preloadResources();          // preloaded_drawables / preloaded_color_state_lists
if (startSystemServer) startSystemServer();   // → Zygote.forkSystemServer()
runSelectLoopMode();         // select → ZygoteConnection.runOnce()

/* runOnce() 核心 */
pid = Zygote.forkAndSpecialize(uid, gid, gids, debugFlags, rlimits);
if (pid == 0) {                       // 子进程
    ZygoteInit.closeServerSocket();   // 必须关，否则多进程抢 Socket
    ZygoteInit.invokeStaticMain(classLoader, "android.app.ActivityThread", mainArgs);
    // → ActivityThread.main() → Looper.prepareMainLooper() + Looper.loop()
}

/* fork 语义 */
pid = fork();
// pid > 0 → 父进程；pid == 0 → 子进程；-1 → 失败
// 共享物理内存，写入时才复制页（copy-on-write）
```

### 6.5 View 三大流程入口（performTraversals 骨架）

```java
// ViewRootImpl(ViewRoot).performTraversals()，约 600 行，主体三大步
private void performTraversals() {
    // ① mFirst：初始化 mAttachInfo，host.dispatchAttachedToWindow(info)

    // ② measure：先算出根视图的 MeasureSpec
    int childWidthMeasureSpec  = getRootMeasureSpec(desiredWindowWidth,  lp.width);
    int childHeightMeasureSpec = getRootMeasureSpec(desiredWindowHeight, lp.height);
    host.measure(childWidthMeasureSpec, childHeightMeasureSpec);
    //   View.measure() 是 final → onMeasure() → setMeasuredDimension() 拍板
    //   ViewGroup.measureChildWithMargins(child, parentSpec, wUsed, parentSpec, hUsed)
    //     → getChildMeasureSpec(parentSpec, padding, lp.height) → child.measure()

    // ③ relayout：向 WmS 申请真正的显存
    int relayoutResult = sWindowSession.relayout(mWindow, params,
            (int)(mView.getMeasuredWidth() * appScale + 0.5f),
            (int)(mView.getMeasuredHeight() * appScale + 0.5f),
            viewVisibility, insetsPending, mWinFrame, mPendingContentInsets,
            mPendingVisibleInsets, mPendingConfiguration, mSurface);

    // ④ layout
    host.layout(0, 0, host.getMeasuredWidth(), host.getMeasuredHeight());
    //   View.layout() 是 final → setFrame(l,t,r,b)（先 invalidate 旧区）→ onLayout()

    // ⑤ draw
    draw(fullRedrawNeeded);     // → mView.draw(canvas) → onDraw → dispatchDraw → drawChild
    if (mFirst) sWindowSession.finishDrawing();
}

// MeasureSpec：int，高 2 位 mode + 低 30 位 size
int spec = MeasureSpec.makeMeasureSpec(size, MeasureSpec.EXACTLY);   // 0x40000000
int mode = MeasureSpec.getMode(spec);  int size = MeasureSpec.getSize(spec);
```

### 6.6 窗口添加关键代码（客户端侧）

```java
// Activity.makeVisible()
void makeVisible() {
    if (!mWindowAdded) {
        ViewManager wm = getWindowManager();     // 实际是 Window.LocalWindowManager
        wm.addView(mDecor, getWindow().getAttributes());   // mDecor 就是"窗口"
        mWindowAdded = true;
    }
    mDecor.setVisibility(View.VISIBLE);
}

// WindowManagerImpl.addView()：三个并行数组 + 一个 ViewRoot
private View[] mViews;  private ViewRoot[] mRoots;  private WindowManager.LayoutParams[] mParams;
// 添加时新建长度 +1 的数组复制，再 append

// ViewRoot.setView() 的三件事
mView = view;
mWindowAttributes.copyFrom(attrs);
mAttachInfo.mRootView = view;
requestLayout();                       // 发异步重绘请求
res = sWindowSession.add(mWindow, ..., mWindowAttributes,
                         getHostVisibility(), mAttachInfo, mContentInsets);
// sWindowSession 是包内可见的静态变量；IWindowManager 被 @hide → 应用无法绕过
```

## 七、面试宝典

**Q1：Android 为什么选 Binder 而不是管道 / Socket / 共享内存做 IPC？**

A：四个理由。① **性能**：Binder 只需**一次拷贝**。驱动 `binder_mmap()` 在内核分配缓冲，并同时映射到内核空间与接收进程用户空间（两份 vma 指同一批物理页），发送方用 `copy_from_user()` 拷进去后接收方直接读，省掉了"用户→内核→用户"的第二次拷贝；管道/Socket/消息队列都是两次。② **安全**：Binder 驱动在内核态能拿到可靠的调用方 `PID/UID`（`Binder.getCallingUid()` / `getCallingPid()`），无法伪造；Socket 凭据需要额外机制且易被绕过，这是 Android 权限模型能落地的基础。③ **面向对象与易用**：自带引用计数、`linkToDeath()` 死亡通知、同步调用带返回值，AIDL 直接生成 Stub/Proxy，开发体验接近本地调用。④ **稳定性**：同步阻塞语义便于做超时与线程管理。补充：共享内存虽然零拷贝，但没有同步/安全/引用语义，只适合大块数据（现代用 `memfd` / `SharedMemory`），控制面还是 Binder。

**Q2：Binder 的"一次拷贝"到底怎么实现？**

A：关键在 `mmap`。进程打开 `/dev/binder` 后调用 `mmap()`，驱动 `binder_mmap()` 会：① 在内核分配一块缓冲区；② 为**同一批物理页**建立两份映射——一份给内核虚拟地址，一份给该进程的用户虚拟地址（`vm_area_struct`）。于是"内核缓冲区"与"接收方用户空间"是同一块物理内存。发事务时驱动用 `copy_from_user()` 把发送方用户态 `Parcel` 数据**一次**拷入这块缓冲区（这是唯一一次拷贝）；接收方由于已经映射，直接读即可，**不需要 `copy_to_user()`**。对比传统 IPC：管道/Socket 都是"用户态→内核缓冲→用户态"两次拷贝。

**Q3：Binder 线程池上限是多少？超过会怎样？**

A：Native 层 `ProcessState` 的 `mMaxThread` 默认 `DEFAULT_MAX_BINDER_THREADS = 15`（加上主线程，一个进程通常最多 16 个 Binder 线程），可用 `ProcessState::setThreadPoolMaxThreadCount()` 调整，系统服务进程（如 system_server）会调大。驱动侧在还有未处理事务且线程不够时，会向用户态下发 `BR_SPAWN_LOOPER` 命令，用户态 `IPCThreadState::joinThreadPool()` 收到后 `spawnPooledThread()` 新建线程。超过上限后新的调用请求会**排队阻塞**，表现为 Binder 调用变慢，严重时会触发对端的 ANR 或 `TransactionTooLargeException`/阻塞。这也解释了为什么不要在 Binder 调用里做耗时操作——会占用线程池。

**Q4：Binder 一次能传多大数据？为什么 Intent 传大图会崩？**

A：Binder 事务缓冲区上限约 **1 MB**（实际略小于 1 MB，是整个进程共享的、所有并发事务加起来的总预算，不是单次独占）；异步（oneway）事务上限约 **512 KB**。`Intent` 的 extras、`Bundle` 最终都序列化进 `Parcel` 走 Binder，所以传大 Bitmap / 大 List 会抛 `TransactionTooLargeException`（`BinderProxy.transact()` 返回 `FAILED_TRANSACTION` 时转换而来）。解决：用 `SharedMemory` / `memfd` / Ashmem 传大块数据、用文件 + `content://` URI 传、或先落盘只传路径。

**Q5：AIDL 干了什么？手写可以吗？**

A：AIDL 只解决两件事：**包裹内参数的读写顺序**和**方法对应的 int code 约定**（`TRANSACTION_xxx = IBinder.FIRST_CALL_TRANSACTION + N`）。它生成三样东西：① `interface IXXX extends IInterface`（声明方法 + `asBinder()`）② `abstract class Stub extends Binder implements IXXX`（服务端，`attachInterface(this, DESCRIPTOR)`，重载 `onTransact()` 按序读包裹）③ `class Stub.Proxy implements IXXX`（客户端，持有 `mRemote`，按序写包裹后 `transact()`）。完全可以手写——书里明说"aidl 工具不是必需的"。`asInterface()` 里先用 `queryLocalInterface(DESCRIPTOR)` 判断：命中说明是同进程调用，直接返回 Stub 本体（不走 IPC），未命中才 `new Proxy(obj)`。

**Q6：主线程 Looper 死循环为什么不会卡死（ANR / 占满 CPU）？**

A：三个层面。① **不会占 CPU**：`Looper.loop()` 里 `queue.next()` 在没有消息时会调用 native 的 `nativePollOnce()`，底层是 **`epoll_wait()`**（早期是 pipe + `select`），这会让线程**真正休眠**（进入可中断睡眠），让出 CPU，Linux 调度器不会给它时间片。所以"死循环"是"有活就干、没活就睡"。② **不会 ANR**：ANR 的原因是**某一条消息处理超过阈值**（输入 5s、前台广播 10s、Service 20s），而不是 loop 本身；只要每条消息都能及时返回，loop 永远在正常工作。③ **不会退出**：`quit()` 会往队列插一个 `target == null` 的哨兵消息，`next()` 收到后返回 null，`loop()` 才跳出。主线程的 Looper 不允许 quit（否则 App 就没法响应任何事件了）。另外，`queue.next()` 能被三种来源唤醒：定时器、输入事件（WmS → `ViewRoot.W` → Handler）、Binder 调用（Binder 线程 → Handler）。

**Q7：IdleHandler 是什么？有什么用？会不会泄漏？**

A：`MessageQueue` 里 `mPendingIdleHandlers` 保存的一组回调，当 `next()` 发现当前**没有可立即执行的消息**时（即线程即将空闲）被调用。原书里的经典用法是 AmS：Activity resume 后添加 `Idler`，空闲时回调 AmS `activityIdle()` → 触发 stop 上一个 Activity 与 `trimApplications()` 内存回收。现代用法：延迟初始化、启动任务打散（非首屏必需的工作放到 idle 做）、`Activity.reportFullyDrawn()`。注意：`queueIdle()` 返回 **true 表示保留**该 IdleHandler 下次继续用，返回 false 表示执行一次就移除——忘记移除或一直返回 true 会造成重复执行甚至泄漏。还要注意 IdleHandler 只在队列"暂时空闲"时触发，如果主线程一直有消息（比如频繁 post），它可能长时间得不到执行。

**Q8：Zygote 为什么用 fork 而不是直接 exec 启动新进程？**

A：直接启动要走完整的三步：创建进程结构 → 程序装载器读 dex/资源 → 跳转入口执行。一个 Android 应用需要的 Framework 类（约 1664 个 preload-classes）和系统资源，如果每个应用都重新加载一遍，启动慢且内存浪费（每个进程一份）。Zygote 的做法是：先启动一个已经**加载好共享类与共享资源、并持有 Socket 服务端**的"精灵进程"，之后所有应用进程都从它 `fork()` 出来。**fork + copy-on-write** 是关键：子进程与父进程先共享同一批物理页，**只有写入时才复制被写的那一页**，所以 Framework 的只读类与资源在所有应用间几乎是零额外成本地共享；子进程只需加载自己 APK 的 dex。书里的比喻：zygote 是"订好机票、带好相机、飞到澳大利亚"的那个进程，看考拉和看袋鼠是复制出来的两个进程。

**Q9：fork 之后子进程要做什么？copy-on-write 的作用是什么？**

A：fork 后子进程必须做几件"善后"：`pid == 0` 分支里先 **`ZygoteInit.closeServerSocket()`** —— 关闭从 zygote 继承来的 Socket 服务端，否则系统里会有多个进程抢着收孵化命令；然后设置 uid/gid/groups、SELinux context、挂载命名空间、关闭不该继承的 fd；最后 `ZygoteInit.invokeStaticMain()` 反射执行 `ActivityThread.main()`。COW 的作用：让父子进程共享同一批物理页，直到任一方写入才复制那一页。它保证了 zygote 预加载的大量只读类/资源**不产生额外内存开销**，同时新进程又能自由修改自己的堆。若没有 COW，fork 一份几百 MB 的进程内存是不可接受的。

**Q10：SystemServer 是怎么起来的？第一个 Activity 是谁决定的？**

A：Zygote 启动时带 `--start-system-server`，`ZygoteInit.startSystemServer()` 用 `Zygote.forkSystemServer()`（而非 `forkAndSpecialize()`）孵出第一个子进程，参数含 `--setuid=1000 --setgid=1000 --nice-name=system_server com.android.server.SystemServer`。子进程 `handleSystemServerProcess()` 关掉 Socket、跑 `commonInit()` / `zygoteInitNative()`，然后 `SystemServer.main()` → `init1()`（native）→ `init2()` → `new ServerThread().start()`，在其中按三种模式启动几十个服务（PowerManagerService、AmS、PmS、WmS、BatteryService…）。AmS 最后执行 `systemReady()`，末尾调 `resumeTopActivityLocked(null)`，此时 `mMainStack` 为空 → `startHomeActivityLocked()` → 发出带 **`Intent.CATEGORY_HOME`** 的 intent。**任何声明能响应 CATEGORY_HOME 的应用都可以成为 Launcher**，系统不给任何程序"Home 特权"，多个时弹框让用户选并可记住选择。

**Q11：从点击图标到 Activity 显示，完整链路是什么？**

A：`Launcher.onClick` → `Activity.startActivity()` → `startActivityForResult(intent, -1)` → `Instrumentation.execStartActivity()` → Binder 同步调 `AmS.startActivity()`（很快返回）→ AmS `startActivityLocked()` 做 9 步环境检查（查 Component、处理 FORWARD_RESULT、检查 caller 存活、权限、创建临时 HistoryRecord、是否可切换…）→ `startActivityUncheckedLocked()` 处理 launchFlags、找或建 Task → `resumeTopActivityLocked()` → 若已有前台 Activity 则 `startPausingLocked()`，客户端 `performPauseActivity()`（`onSaveInstanceState` → `onPause`）→ 回调 `AmS.activityPaused()` → `completePausedLocked()` → 再 `resumeTopActivityLocked()`；若目标进程不存在 → `startSpecificActivityLocked()` → `startProcessLocked()` → `Process.start("android.app.ActivityThread")` → 通过 Socket 通知 zygote → `forkAndSpecialize()` → 新进程 `ActivityThread.main()` → `attachApplication()` 报告 AmS → AmS 调 `bindApplication()` 和 `scheduleLaunchActivity()` → 客户端 `handleBindApplication()`（建 Application、启动 Provider、`Application.onCreate()`）→ `handleLaunchActivity()` → `performLaunchActivity()`（new Activity、attach、setTheme、onCreate/onStart）→ `handleResumeActivity()`（`onResume` → `wm.addView(mDecor)` → `makeVisible()`）→ 添加 `Idler` → 空闲时 stop 上一个 Activity。

**Q12：Activity 启动为什么先 pause 再 stop？stop 什么时候发生？**

A：这是 AmS 的核心哲学——**优先启动、其次停止**。启动 B 时只 pause A，因为 pause 很轻（只回调 `onSaveInstanceState` + `onPause`，Activity 数据和窗口都还在，只是被 WmS 剥夺了接收用户消息的权利）。只有 B 真正起来、主线程**空闲**之后，`handleResumeActivity()` 里添加的 `Idler`（IdleHandler）才会回调 AmS `activityIdle()` → `activityIdleInternal()`，这时才处理 `mStoppingActivities` → `stopActivityLocked()` → 客户端 `handleStopActivity()`（`onStop()` + `mDecor.setVisibility(false)`）→ `activityStopped()` → `trimApplications()` 做内存回收。这么做是为了让用户**最快看到新界面**。`activityIdleInternal()` 有四个触发源：Idler、`HistoryRecord.windowVisible()`（WmS 通知窗口可见）、`completePausedLocked()` 中 `mStoppingActivities.size() > 3`、`IDLE_TIMEOUT_MSG`（10s 超时）。

**Q13：oom_adj / 进程优先级是怎么定的？lmkd 怎么杀进程？**

A：AmS 在 `updateOomAdjLocked()` 里对每个进程调 `computeOomAdjLocked()` 估算 adj，再 `Process.setOomAdj(pid, adj)` 告诉 OOM 模块。书中（Android 4.x）adj 范围 -16~15，实际用 0~15：**前台 0**（前台 Activity / 正在执行 Service 回调 / 正在执行 Receiver）、**可见 1**（可见但不可交互、`foregroundServices`）、**后台服务 2**（`SECONDARY_SERVER_ADJ`，`startRequested` 且 30min 内有活动）、**备份 2**、**Home 4**、**隐藏下界 7**（`HIDDEN_APP_MIN_ADJ`）、**ContentProvider 14**、**空进程 15**。值越小越难被杀，最后还要被 `app.maxAdj` 夹住。若 `curAdj > HIDDEN_APP_MIN_ADJ` 且隐藏进程数超过 `MAX_HIDDEN_APPS`（一般 15），直接 `Process.killProcess()` 并置 `killedBackground = true`。另外 `MAX_ACTIVITIES = 20`，后台 Activity 超过就销毁低优先级的。**演进**：Android 9+ 内核 LMK 被移除，改用用户态 **lmkd**；Android 10+ 基于 **PSI（Pressure Stall Information）** 与 memcg 判断内存压力，并改用 `-1000 ~ 1000` 的 `oom_score_adj`（前台 0、可见 100、可感知 200、服务 500、Home 600、上一个应用 700、cached 900-999）；Android 12+ 对 cached 进程做 **freeze/compaction** 而非直接杀。

**Q14：Android 为什么让后台进程"关闭而不退出"？会不会拖慢系统？**

A：为了**下次启动快**（省掉 fork + 类加载 + 资源加载）。不会拖慢：每个应用的 `ActivityThread` 最终都停在 `Looper.loop()` 的 `queue.next()` 上，**没有消息时线程进入 sleep**，ddms 里看是 `wait`、`ps` 看状态是 `S`；Linux 调度下 sleep 线程不占 CPU 时间片。所以运行 1 个进程和 100 个（99 个在睡）速度一样。这也说明"任务杀手能提速"是伪命题。`next()` 只在三种情况下被唤醒：定时器中断、用户按键消息（WmS → `ViewRoot.W` → Handler）、Binder 中断（Binder 线程 → Handler）。**例外**：如果后台跑的是持续占用 CPU 的服务，那就真的会拖慢——所以 Android 8+ 才加了后台服务限制。

**Q15：一个应用有几个 Context？它们之间什么关系？**

A：**Context 个数 = Activity 数 + Service 数 + 1**（最后那个 1 是 Application）。继承关系是 `Context(abstract)` → `ContextWrapper`（壳，靠 `attachBaseContext()` 注入真身）→ `ContextThemeWrapper`（带主题，只有 Activity 需要）→ `Activity`；`Service` 直接继承 `ContextWrapper`；真正干活的是 **`ContextImpl`**。关键结构：所有 `ContextImpl` 内部的 `mPackageInfo` 都指向**同一个 PackageInfo（LoadedApk）对象**，所以 ContextImpl 是轻量壳，PackageInfo 才是重量类（持有 ClassLoader、Resources、ApplicationInfo）。这也解释了为什么从任何 Activity 调 `getResources()` 拿到的都是同一个对象。创建时机：Application 在 `handleBindApplication()` → `makeApplication()`；Activity 在 `performLaunchActivity()`；Service 在 `handleCreateService()`。

**Q16：窗口添加的流程？Window / ViewRoot / W / DecorView 到底是什么关系？**

A：**WmS 眼中的"窗口"是 View（一般是 DecorView），不是 Window 类**。关系是：`Activity` 持有 `PhoneWindow`；`PhoneWindow` 持有 `DecorView`（`FrameLayout` 子类，加了 TitleBar 等修饰，内部有个 `android.R.id.content` 的 FrameLayout 承载 `setContentView` 的内容）；每个窗口对应一个 `ViewRoot`（继承 Handler，接收 WmS 通知）；`ViewRoot` 有个内部类 `W` 继承 Binder，是给 WmS 用的 IPC 接口；`WindowManager` 是客户端与 WmS 打交道的门面。流程：`Activity.attach()` → `PolicyManager.makeNewWindow()` 建 PhoneWindow → `setCallback(activity)` → `setWindowManager(null, mAppToken)` 建 LocalWindowManager → `onCreate()` 里 `setContentView()` → `installDecor()` 建 DecorView + 选窗口修饰 + inflate 内容 → `makeVisible()` → `wm.addView(mDecor, attrs)`（LocalWindowManager 补 token）→ `WindowManagerImpl.addView()`（维护 `mViews`/`mRoots`/`mParams` 三数组）→ `new ViewRoot().setView()` → `requestLayout()` + **`sWindowSession.add()`** 通知 WmS。为什么不能绕过：`ViewRoot.sWindowSession` 是**包内可见**静态变量，且 `IWindowManager` 被 `@hide`，SDK 里根本没有。

**Q17：三类窗口和 token 分别是什么？**

A：窗口类型用 int 表示层值（越大越靠上）：**应用窗口 1-99**（`TYPE_APPLICATION = 2`）、**子窗口 1000-1999**（`TYPE_APPLICATION_PANEL = 1000`，PopupWindow 默认）、**系统窗口 2000-2999**（`TYPE_STATUS_BAR`、`TYPE_INPUT_METHOD`、`TYPE_TOAST`、`TYPE_WALLPAPER`）。token 都是 IBinder：`Activity.mToken` / `Window.mAppToken` 指向 AmS 中该 Activity 的 `HistoryRecord`；`LayoutParams.token` 对应用窗口 = `mAppToken`，对子窗口 = **父窗口的 W**，对系统窗口 = **null**；`AttachInfo.mWindowToken` = 本窗口的 W，`mPanelParentWindowToken` = 父窗口的 W（两者互斥）。token 的作用是让 WmS 能反查/反控客户端（WmS 拿到 token 才知道这个窗口属于哪个 Activity、能对它做 IPC）。

**Q18：invalidate() 和 requestLayout() 有什么区别？**

A：`invalidate()` 表示**内容变了、只需重绘**：给 View 打 `DIRTY` / `DIRTY_OPAQUE` 标记，然后循环调用 `parent.invalidateChildInParent()` 一路向上到 ViewRoot，每一级都对 dirty 矩形做 `offset()` + `intersect()` 求交集，最终把真正需要重绘的矩形存进 `ViewRoot.mDirty`，再 `scheduleTraversals()`。**不走 measure/layout**。`requestLayout()` 表示**尺寸/位置可能变了、需要重排**：给 View 打 `FORCE_LAYOUT`，递归调 `mParent.requestLayout()` 直到 `ViewRoot.requestLayout()`（`checkThread()` 必须在 UI 线程 → `mLayoutRequested = true` → `scheduleTraversals()`），后续 `performTraversals()` 中会**先 measure 再 layout 再 draw**。因为"要 layout 必须先 measure"。触发场景区别：`setVisibility()` 到 **GONE** 会同时调 `requestLayout()` + `invalidate()`（因为其他兄弟视图位置要变）；到 **INVISIBLE** 只调 `invalidate()`（位置不变，只是不画）；到 **VISIBLE** 通过加 `DRAWN` 标识间接触发 invalidate。另外，两者最终都汇聚到 `scheduleTraversals()`，并由 `mTraversalScheduled` 保证同一帧不重复发。

**Q19：measure / layout / draw 的顺序与各自入口？能否只走其中一个？**

A：顺序固定 **measure → layout → draw**，统一由 `ViewRootImpl.performTraversals()` 驱动（现代由 Choreographer 的 VSYNC 回调触发）。① **measure**：`host.measure(wSpec, hSpec)`，`View.measure()` 是 **final** 不可重载，内部回调 `onMeasure()`，由 `setMeasuredDimension()` 拍板。本质是把 `WRAP_CONTENT` / `MATCH_PARENT` 换算成具体像素。`MeasureSpec` 是 int：**高 2 位 mode + 低 30 位 size**，mode 有 `EXACTLY`(0x40000000) / `AT_MOST`(0x80000000) / `UNSPECIFIED`。② **layout**：`View.layout(l,t,r,b)` 也是 **final**，内部 `setFrame()`（比对新旧，**先 invalidate 旧区域再赋值** mLeft/mTop/mRight/mBottom）→ `onLayout()`（`ViewGroup` 中改成 abstract 强制实现）→ 清 `LAYOUT_REQUIRED`。③ **draw**：`ViewRoot.draw()` → `mView.draw(canvas)` → 依次画背景、自身内容（`onDraw()`）、`dispatchDraw()`（ViewGroup 重载，for 循环 `drawChild()` 递归子视图）、滚动条。可以只走部分：`invalidate()` 只触发 draw；`requestLayout()` 触发 measure+layout+draw。

**Q20：measure 中"父视图/程序员/子视图"三方是怎么博弈的？**

A：`measureChildWithMargins()` 的三步就是这场博弈：① 拿子视图的 `LayoutParams`（注意 xml 里的 `layout_xxx` 是由**父视图的 `generateLayoutParams(attrs)`** 生成的，所以自定义 ViewGroup 不重载它就拿不到 margin）② `getChildMeasureSpec(parentSpec, padding, lp.height)` —— 父视图提供的可用尺寸减去已用的 padding/margin/heightUsed，再结合子视图声明的 `lp.height`，算出子视图的 spec（`EXACTLY+具体值` → EXACTLY；`WRAP_CONTENT` → AT_MOST+剩余；`MATCH_PARENT` → 父 mode 同尺寸）③ `child.measure()` —— **最终大小由子视图的 `setMeasuredDimension()` 拍板**。所以父视图给的是"我能提供的"，程序员写的是"我期望的"，子视图说的是"我实际的"。良好的自定义 View 应该尊重 spec。极端情况：父视图限制 400dip，程序员写 `layout_height="1000dip"`，最终就是 1000dip，会超出父视图可视区。

**Q21：android:gravity 和 android:layout_gravity 有什么区别？为什么 inflate(xml, null) 时 layout_width 失效？**

A：`android:gravity` 是 View **自己的内部属性**，由 View 自己读取（如 TextView 在 `onDraw()` 里据此决定文字画在哪个位置）；`android:layout_gravity` 才会被父视图的 `generateLayoutParams(attrs)` 读出来写进 `LayoutParams.gravity`，用于父视图给子视图定位。**根因**：XML 标签只描述视图本身，不描述 LayoutParams——LayoutParams 必须等视图被 add 到某个父视图时，由**父视图**的 `generateLayoutParams()` 生成。所以 `inflate(xml, null)`（root 为 null）时，根节点的 `layout_width/layout_height` 没人读，**完全无效**；之后手动 addView 时必须自己构造 LayoutParams。而 `setContentView()` 内部 inflate 时 root 是那个 `android.R.id.content` 的 FrameLayout，所以根节点的 layout 参数有效。

**Q22：Home 键为什么拦截不到？和 Back 键有什么不同？**

A：**Home 是系统按键**，WmS 在派发前由 `PhoneWindowManager.interceptKeyTi()` 拦截并交给 `launchHomeFromHotKey()` → `startDockOrHome()`，**根本不派发给应用**，所以 `onKeyDown()` 拦不到（这是产品理念：任何时候用户都能回桌面）。**Back 不是系统按键**，它有默认处理但会正常派发，所以 Activity 的 `onKey()` 能拦截并自己处理（游戏/视频常用）。Back 的默认路径是 `onBackPressed()` → `finish()` → AmS `finishActivity()`，和程序员主动调 `finish()` 完全等价。另外：`ContextImpl.startActivity()`（非 Activity 上下文启动）会检查 intent 必须带 `FLAG_ACTIVITY_NEW_TASK`，否则抛 `AndroidRuntimeException:"Calling startActivity() from outside of an Activity context requires the FLAG_ACTIVITY_NEW_TASK flag"`——Home/Dialog/Service 启动 Activity 都会遇到这个，是经典坑。

**Q23：书中第 10 章那些超时常量是多少？对应什么坑？**

A：`PAUSE_TIMEOUT = 500ms`（暂停超时，所以 **`onPause()` 里不能做耗时操作**，否则 AmS 会强制推进）、`LAUNCH_TIMEOUT = 10s`（启动超时）、`PROC_START_TIMEOUT = 10s`（进程 fork 出来后必须在此时间内 `attachApplication()` 报告 AmS，否则认为进程不存在）、`IDLE_TIMEOUT = 10s`（resume 后 10s 还没 idle 也会触发 `activityIdleInternal()` 回收）、`MAX_ACTIVITIES = 20`（后台缓存 Activity 上限）、`MAX_RECENT_TASKS = 20`、`MAX_HIDDEN_APPS = 15`、`MAX_SERVICE_INACTIVITY = 30min`（Service 超过 30 分钟无活动则 adj 降级）、`LONG_PRESS_TIMEOUT = 500ms`（View 长按判定）。

**Q24：第 11 章说 Android 2.3 把输入消息从 Binder 改成 Pipe，为什么？**

A：2.2 及以前的架构是 `KeyQ`（Java 线程）读设备 → 塞进 `QueueEvent`，`InputDispatcherThread` 再**通过 Binder 调客户端 `ViewRoot.W`** 派发。两个问题被诟病：① 所有原始消息加工都在 Java 侧完成，延迟大；② Binder 传递输入事件有额外开销与延迟，用户感觉"滑动跟不上手"。2.3 重构：① 消息读取与加工全部下沉到 C++（`InputReader` / `InputDispatcher`，都跑在 system_server）；② 派发改用 **Linux pipe**：WmS 创建一对 `InputChannel`（`openInputChannelPair()`），服务端通道给 InputDispatcher，客户端通道给应用窗口；因为管道单向，实际是**两条**（一条派发、一条回报执行结果）。客户端 Looper 可以直接监听这个 fd（`InputHandler.handleKey/handleMotion`），`MessageQueue.next()` 会先读 native 队列，绕过一次 Java 层跳转。

## 八、与原书的关系说明

- **底本**：《Android内核剖析》完整提取文本版，**612 页，约 84 万字符（31,248 行）**，本次精读实际覆盖约 **9,500 行**，横跨全部 20 章。
- **逐章精读（大篇幅覆盖）**：第 5 章 Binder、第 6 章 Framework 概述、第 7 章 Context、第 8 章 创建窗口、第 9 章 Framework 启动、第 10 章 AmS（含 10.2 内存管理全节）、第 11 章 输入消息、第 13 章 View 工作原理（消息派发 / invalidate / requestLayout / measure / layout / draw 全节）、第 14 章 WmS、第 15 章 资源、第 16 章 PmS。
- **抽样覆盖（抓主干）**：第 2 章（DexClassLoader / JNI / Handler-Looper）、第 17 章 输入法、第 18-19 章 编译与 ROM、第 12 章 绘图基础。
- **压缩/略过**：第 1 章 Linux/Shell/Make 基础、第 3 章 环境配置、第 4 章 git 用法、第 20 章 TI OMAP 开发板——这些与 Android Framework 面试关联度低，仅在第 2 节表格中给出结论。第 13 章的动画（13.11）、第 14 章的窗口动画与屏幕旋转细节、第 17 章输入法窗口内部布局（17.4）做了压缩。
- **书中内容 vs 本文扩展**：第三、六、七章中未标注的部分均为**原书内容**；第五章全部、第七章中标注"演进"的部分，以及第四章中超出原书范围的条目，均为**基于 Android 8-16 的扩展补充**，已用【原书】/【扩展】显式区分。
- **术语映射提醒**（原书 → 现代 AOSP 命名，面试时两套都听得懂最稳）：`ViewRoot` → `ViewRootImpl`；`HistoryRecord` → `ActivityRecord`；`PackageInfo` → `LoadedApk`；`KeyQ`/`InputDispatcherThread`(Java) → `InputReader`/`InputDispatcher`(native)；`mHistory` → `ActivityTaskSupervisor` + `Task`/`ActivityRecord` 层级容器；`WindowManagerImpl` 的三数组 → `WindowManagerGlobal`；`dalvikvm`/`dx`/`odex` → `ART`/`dex2oat`/`.oat`+`.art`。

---

## 面试追问补充：Android 内核

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Android 内核 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：Binder、Ashmem、进程/线程、调度与安全边界。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

