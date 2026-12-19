# Android 四大组件与 Context 深度解析


## 相关文档

- [[04-Android系统启动与进程]]
- [[05-Binder与IPC机制]]
- [[06-Handler与消息机制]]
- [[19-Framework源码散点与冷门机制]]
- [[18-Fragment全链路专题]]

---

> 本文是四大组件（Activity / Service / BroadcastReceiver / ContentProvider）与 Context 体系的**唯一权威位置**：启动链路、生命周期边界、启动模式、状态保存、Context 装饰者模式全部在此讲透。
> 基于 Framework 源码（Android 10/11/12 主线）梳理。**Fragment 的完整状态机、事务链路、commit/状态保存详见 [[18-Fragment全链路专题]]**，本文不展开。

---

## 一、四大组件总览与 AMS 定位

### 1.1 角色分类与注册要求

Android 四大组件除了 BroadcastReceiver 可以完全不注册（纯动态注册），其余三大组件都必须在 AndroidManifest.xml 中声明；调用方式上除了 ContentProvider 不需要 Intent，其余三个都由 Intent 驱动。

| 组件 | 定位 | 是否强制 Manifest 注册 | 是否由 Intent 驱动 | 用户可感知 | 运行线程 |
| --- | --- | --- | --- | --- | --- |
| Activity | 展示型组件，承载 UI 与交互 | 是 | 是（显式/隐式） | 是 | 主线程 |
| Service | 计算型组件，后台执行任务 | 是 | 是（推荐显式） | 否 | 默认主线程（宿主进程） |
| BroadcastReceiver | 消息型组件，跨组件/跨应用传递消息 | 否（可纯动态） | 是 | 否 | 主线程（onReceive） |
| ContentProvider | 数据共享型组件，对外暴露 CRUD | 是 | 否（URI + Binder） | 否 | Binder 线程池 |

关键点：ContentProvider 的 `query/insert/update/delete` 全部运行在 **Binder 线程池**中，必须自行做同步；它虽然常用来包装 SQLite，但并不限于数据库，也可以包装文件、内存缓存、网络数据源。

### 1.2 系统架构分层（ASCII）

```
+-------------------------+        +-------------------------+        +------------------+
|   应用进程 (App)         |        |   system_server 进程     |        |   zygote 进程    |
|                         |        |                         |        |                  |
|  ActivityThread         |        |  ActivityManagerService  |        |  ZygoteServer    |
|   +- ApplicationThread  |<------>|   +- ActivityStarter     |        |  (LocalSocket)   |
|   |  (IApplicationThread|  Binder|   +- ActivityStackSuperv.|        |                  |
|   |   的 Binder 服务端)  |        |   +- ActiveServices      |        |  fork()          |
|   +- Instrumentation    |        |   +- BroadcastQueue      |<-------+                  |
|   +- ContextImpl        |        |   +- ContentProviderHelpe| socket |                  |
|   +- LoadedApk          |        |                         |        |                  |
|                         |        |  WindowManagerService    |        |                  |
|  Activity / Service /   |<------>|  PackageManagerService   |        |                  |
|  Receiver / Provider    | Binder |                         |        |                  |
+-------------------------+        +-------------------------+        +------------------+
         |                                     ^
         |  IWindowSession / IWindow           |  binder 回调
         v                                     |
+-------------------------+                    |
|  SurfaceFlinger / 显示   |                    |
+-------------------------+--------------------+
```

核心 IPC 关系：
- 应用 → AMS：`IActivityManager`（客户端句柄由 `ActivityManager.getService()` 返回，单例缓存）
- AMS → 应用：`IApplicationThread`，服务端实现为 `ActivityThread.ApplicationThread`
- AMS ↔ zygote：`LocalSocket`（不是 Binder），`ZygoteProcess.ZygoteState.connect()`
- 应用 ↔ WMS：`IWindowSession`（每进程一个 Session），`IWindow`（ViewRootImpl.W）

### 1.3 AMS 中的核心数据结构

| 类 | 层级 | 含义 |
| --- | --- | --- |
| `ActivityRecord` | 单实例 | 栈中的一个 Activity 条目，同一 Activity 类因启动模式可有多个 Record |
| `TaskRecord`（Android 10+ 逐步演进为 `Task`） | 任务栈 | 一组相关的 ActivityRecord，affinity 由根 Activity 决定 |
| `ActivityStack` | 栈容器 | 内部 `ArrayList<TaskRecord> mTaskHistory`，由 `ActivityStackSupervisor` 创建管理 |
| `ActivityStackSupervisor` | 调度器 | 管理所有 ActivityStack，负责 `realStartActivityLocked`、pause/resume 编排 |
| `RootActivityContainer` / `RootWindowContainer` | 顶层容器 | Android 10 新增（11 起改名为 RootWindowContainer），统一 Activity 容器与 Window 容器结构 |
| `ProcessRecord` | 进程 | 持有 `IApplicationThread thread`、`ApplicationInfo`、组件列表 |
| `ServiceRecord` / `BroadcastRecord` / `ContentProviderRecord` | 组件记录 | 分别由 ActiveServices / BroadcastQueue / ContentProviderHelper 管理 |

`ActivityRecord` 关键字段：

```java
ActivityInfo info            // Manifest 中声明的 Activity 信息
ApplicationInfo appInfo
int launchedFromPid          // 发起者 pid
int launchedFromUid          // 发起者 uid
ActivityRecord resultTo      // 启动它的那个 Record，用于回传 onActivityResult
int requestCode
int launchMode
TaskRecord task              // 所处的任务栈
ActivityStackSupervisor mStackSupervisor
```

`ActivityStack` 内部定义的 Activity 状态枚举，是理解 AMS 调度顺序的关键：

```java
enum ActivityState {
    INITIALIZING, RESUMED, PAUSING, PAUSED,
    STOPPING, STOPPED,
    FINISHING, DESTROYING, DESTROYED,
    RESTARTING_PROCESS
}
```

---

## 二、Activity 启动全链路（AMS 跨进程）

### 2.1 全链路时序图（ASCII）

```
调用方进程 (A)                      system_server (AMS)                      目标进程 (B)
     |                                      |                                      |
     | startActivity(intent)                |                                      |
     v                                      |                                      |
Activity.startActivityForResult             |                                      |
     |                                      |                                      |
     v                                      |                                      |
Instrumentation.execStartActivity           |                                      |
     |  (校验 startActivity 是否被允许/插件化 hook 点)                                 |
     v                                      |                                      |
ActivityTaskManager.getService()            |                                      |
  .startActivity(...)  --- Binder --------->|                                      |
     |                                      v                                      |
     |                          ActivityTaskManagerService.startActivity           |
     |                                      |                                      |
     |                                      v                                      |
     |                          ActivityStarter.execute()                          |
     |                            +- resolveIntent()  (PMS 解析)                   |
     |                            +- startActivityInner()                          |
     |                                 +- computeTargetTask()                      |
     |                                 +- getReusableIntentActivity()              |
     |                                 +- (复用则 onNewIntent 分支)                  |
     |                                 +- addOrReparentStartingActivity()          |
     |                                      |                                      |
     |                                      v                                      |
     |                          RootWindowContainer.resumeFocusedStacksTopActivities|
     |                                      |                                      |
     |                                      v                                      |
     |                          ActivityStack.resumeTopActivityUncheckedLocked     |
     |                            +- startPausingLocked()  -----> 旧 Activity 先 pause
     |                                      |                                      |
     |                                      v                                      |
     |                          ActivityStackSupervisor.realStartActivityLocked    |
     |                            +- 组装 ClientTransaction                         |
     |                            |    LaunchActivityItem + ResumeActivityItem     |
     |                            |    （前置可能还有 PauseActivityItem）            |
     |                                      |                                      |
     |                          app.thread.scheduleTransaction ---- Binder ------->|
     |                                      |                                      v
     |                                      |                        ApplicationThread
     |                                      |                          .scheduleTransaction
     |                                      |                                      |
     |                                      |                          -> ActivityThread
     |                                      |                            .scheduleTransaction
     |                                      |                          sendMessage(EXECUTE_TRANSACTION)
     |                                      |                                      v
     |                                      |                          TransactionExecutor.execute()
     |                                      |                            +- executeCallbacks()
     |                                      |                            +- executeLifecycleState()
     |                                      |                                      v
     |                                      |                          LaunchActivityItem.execute()
     |                                      |                            -> handleLaunchActivity
     |                                      |                            -> performLaunchActivity
     |                                      |                                 +- new ContextImpl
     |                                      |                                 +- newActivity (反射)
     |                                      |                                 +- activity.attach()
     |                                      |                                 +- callActivityOnCreate
     |                                      |                          ResumeActivityItem.execute()
     |                                      |                            -> handleResumeActivity
     |                                      |                            -> makeVisible / addView
     |<---------------------------------------------------------------------------|
```

### 2.2 版本差异：Android 9 之前的旧链路 vs ClientTransaction

Android 9（API 28）之前，AMS 与客户端之间的生命周期调度是一串**独立的方法调用**，每次都是一次 Binder 往返：

```
旧版 (<= Android 8.1)：
ActivityStackSupervisor.realStartActivityLocked()
    app.thread.scheduleLaunchActivity(...)     -> LAUNCH_ACTIVITY
    app.thread.scheduleResumeActivity(...)     -> RESUME_ACTIVITY
    app.thread.schedulePauseActivity(...)      -> PAUSE_ACTIVITY
    app.thread.scheduleStopActivity(...)       -> STOP_ACTIVITY
    ...
每条消息独立进入 MessageQueue，顺序由 Message 排序保证，存在状态不一致窗口
```

Android 9 起引入 `ClientTransaction` + `ClientTransactionItem`，把"一次生命周期事务"打包成一个对象整体发送：

| 维度 | 旧版（≤ 8.1） | 新版（≥ 9.0） |
| --- | --- | --- |
| 传输单元 | 多个独立 Binder 调用 + 多个 Message | 一个 `ClientTransaction` 对象（内含 callbacks + lifecycleStateRequest） |
| 客户端执行器 | `H` 直接 switch case 分发 | `TransactionExecutor` 统一 `execute()` → `executeCallbacks()` → `executeLifecycleState()` |
| 生命周期项 | 硬编码在 `H.handleMessage` | `LaunchActivityItem` / `ResumeActivityItem` / `PauseActivityItem` / `StopActivityItem` / `DestroyActivityItem` / `ActivityResultItem` / `NewIntentItem` / `ConfigurationChangeItem` |
| 事务编排 | 隐式、分散 | `ClientLifecycleManager.scheduleTransaction()` 显式编排，支持 `ActivityLifecycleItem.getTargetState()` 做状态收敛 |
| 优势 | — | 减少 Binder 次数、保证一组生命周期原子执行、便于插桩/测试 |

`TransactionExecutor` 的核心逻辑（`[补充]`）：

```java
public void execute(ClientTransaction transaction) {
    final IBinder token = transaction.getActivityToken();
    // 1. 先顺序执行 callbacks（如 ActivityResultItem / NewIntentItem）
    executeCallbacks(transaction);
    // 2. 再执行最终目标生命周期状态
    executeLifecycleState(transaction);
}

private void executeLifecycleState(ClientTransaction transaction) {
    final ActivityLifecycleItem lifecycleItem = transaction.getLifecycleStateRequest();
    // 先 cycleToPath：把当前状态一步步补齐到目标状态（缺 onStart 就补 onStart）
    cycleToPath(r, lifecycleItem.getTargetState(), true /* excludeLastState */, transaction);
    // 再执行目标项本身
    lifecycleItem.execute(mTransactionHandler, token, mPendingActions);
    lifecycleItem.postExecute(mTransactionHandler, token, mPendingActions);
}
```

### 2.3 关键源码片段

**入口：`Activity.startActivityForResult` → `Instrumentation`**

```java
// frameworks/base/core/java/android/app/Activity.java
public void startActivityForResult(@RequiresPermission Intent intent, int requestCode,
        @Nullable Bundle options) {
    if (mParent == null) {
        options = transferSpringboardActivityOptions(options);
        Instrumentation.ActivityResult ar =
            mInstrumentation.execStartActivity(
                this, mMainThread.getApplicationThread(), mToken, this,
                intent, requestCode, options);
        if (ar != null) {
            mMainThread.sendActivityResult(
                mToken, mEmbeddedID, requestCode, ar.getResultCode(), ar.getResultData());
        }
        ...
    }
    ...
}
```

要点：`mToken` 是 AMS 为该 Activity 创建的 `ActivityRecord` 的 Binder 引用，是整个生命周期回调的"身份证"。`execStartActivity` 的返回值非 null 表示被 Instrumentation 拦截（如单元测试/插桩），此时直接回传 result。

**`Instrumentation.execStartActivity`（插件化最常用的 hook 点）**

```java
public ActivityResult execStartActivity(Context who, IBinder contextThread, IBinder token,
        Activity target, Intent intent, int requestCode, Bundle options) {
    IApplicationThread whoThread = (IApplicationThread) contextThread;
    ...
    try {
        intent.migrateExtraStreamToClipData(who);
        intent.prepareToLeaveProcess(who);
        int result = ActivityTaskManager.getService().startActivity(whoThread,
                who.getBasePackageName(), who.getAttributionTag(), intent,
                intent.resolveTypeIfNeeded(who.getContentResolver()), token,
                target != null ? target.mEmbeddedID : null, requestCode, 0, null, options);
        checkStartActivityResult(result, intent);   // 把错误码翻译成异常
    } catch (RemoteException e) {
        throw new RuntimeException("Failure from system", e);
    }
    return null;
}
```

`checkStartActivityResult` 就是把常见的 `START_CLASS_NOT_FOUND`、`START_PERMISSION_DENIED` 翻译成 `ActivityNotFoundException` / `SecurityException` 的地方。

**AMS 侧调度（Android 10+，ActivityStarter）**

```java
// ActivityStarter.startActivityInner (简化)
// 1. 计算目标 Task
final Task targetTask = computeTargetTask();
// 2. 判断是否可复用已有 ActivityRecord
final ActivityRecord targetTaskTop = newTask ? null : targetTask.getTopNonFinishingActivity();
if (targetTaskTop != null) {
    // 走 onNewIntent 分支：deliverNewIntent
    ...
} else {
    // 3. 新建 ActivityRecord 并入栈
    mTargetStack.startActivityLocked(mStartActivity, topStack.getTopNonFinishingActivity(),
            newTask, mKeepCurTransition, mOptions);
}
// 4. resume 栈顶
mRootWindowContainer.resumeFocusedStacksTopActivities(mTargetStack, mStartActivity, mOptions);
```

**客户端落地：`ActivityThread.performLaunchActivity`**

```java
// frameworks/base/core/java/android/app/ActivityThread.java
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    ActivityInfo aInfo = r.activityInfo;
    // 1. 创建 ContextImpl（Activity 专属，带 activityToken 与 overrideConfig）
    ContextImpl appContext = createBaseContextForActivity(r);
    Activity activity = null;
    try {
        java.lang.ClassLoader cl = appContext.getClassLoader();
        // 2. 反射创建 Activity —— 它本质上就是一个普通 Java 对象
        activity = mInstrumentation.newActivity(cl, component.getClassName(), r.intent);
        StrictMode.incrementExpectedActivityCount(activity.getClass());
        r.intent.setExtrasClassLoader(cl);
        r.intent.prepareToEnterProcess();
        if (r.state != null) r.state.setClassLoader(cl);
    } catch (Exception e) { ... }

    try {
        Application app = r.packageInfo.makeApplication(false, mInstrumentation);
        if (activity != null) {
            appContext.setOuterContext(activity);
            // 3. attach：创建 PhoneWindow、绑定 token/Application/Instrumentation
            activity.attach(appContext, this, getInstrumentation(), r.token, r.ident, app,
                    r.intent, r.activityInfo, title, r.parent, r.embeddedID,
                    r.lastNonConfigurationInstances, config, r.referrer, r.voiceInteractor,
                    window, r.configCallback, r.assistToken);
            if (customIntent != null) activity.mIntent = customIntent;
            ...
            // 4. 回调 onCreate（区分 PersistableBundle 形态）
            if (r.isPersistable()) {
                mInstrumentation.callActivityOnCreate(activity, r.state, r.persistentState);
            } else {
                mInstrumentation.callActivityOnCreate(activity, r.state);
            }
            r.activity = activity;
        }
        r.setState(ON_CREATE);
    } catch (SuperNotCalledException e) {
        throw e;
    }
    return activity;
}
```

**冷启动的顺序性结论**（面试高频）：`创建 Activity 对象 → 准备 Application → 创建 ContextImpl → attach 上下文（PhoneWindow）→ 生命周期回调`。注意 Application 一定先于 Activity 创建（`makeApplication` 内部有单例判断），而 ContentProvider 又早于 Application.onCreate（见第八节）。

**`handleResumeActivity`：UI 真正可见的时机**

```java
public void handleResumeActivity(IBinder token, boolean finalStateRequest,
        boolean isForward, String reason) {
    // 1. onRestart -> onStart -> onResume（内部走 performResumeActivity）
    final ActivityClientRecord r = performResumeActivity(token, finalStateRequest, reason);
    ...
    if (r.window == null && !a.mFinished && willBeVisible) {
        r.window = r.activity.getWindow();
        View decor = r.window.getDecorView();
        decor.setVisibility(View.INVISIBLE);   // 先不可见
        ViewManager wm = a.getWindowManager();
        WindowManager.LayoutParams l = r.window.getAttributes();
        a.mDecor = decor;
        l.type = WindowManager.LayoutParams.TYPE_BASE_APPLICATION;
        ...
        if (a.mVisibleFromClient) {
            if (!a.mWindowAdded) {
                a.mWindowAdded = true;
                wm.addView(decor, l);          // 这里创建 ViewRootImpl，向 WMS addToDisplay
            }
        }
    }
    // 2. 通知 AMS 该 Activity 已进入 RESUMED，以便 AMS 去 stop 上一个 Activity
    ActivityTaskManager.getService().activityResumed(token);
}
```

`makeVisible()` 把 `mDecor.setVisibility(View.VISIBLE)`，这才是用户真正看到界面的时刻。因此**在 `onResume` 里拿不到 View 的宽高**——此时 View 树尚未完成首次遍历，需要 `View.post()` 或 `OnPreDrawListener`。

### 2.4 窗口创建与显示（ASCII）

```
Activity.attach()
  +- mWindow = new PhoneWindow(this)
  +- mWindow.setWindowManager(wm, mToken, ...)   // mAppToken = ActivityRecord 的 IBinder
  +- mWindow.setCallback(this)                   // 事件回调回到 Activity
onCreate -> setContentView(resId)
  +- PhoneWindow.installDecor()
  |    +- generateDecor()   -> new DecorView
  |    +- generateLayout()  -> 依据 windowStyle/requestFeature 选布局修饰
  |                            内含 id = android.R.id.content 的 FrameLayout
  +- mLayoutInflater.inflate(layoutResID, mContentParent)
handleResumeActivity
  +- wm.addView(decor, l)
       +- WindowManagerImpl.addView -> new ViewRootImpl(view.getContext())
       +- ViewRootImpl.setView()
            +- requestLayout()  -> scheduleTraversals -> Choreographer (Vsync)
            +- mWindowSession.addToDisplay(mWindow, ...) --- Binder ---> WMS.addView()
```

Token 的三层含义（`窗口创建过程.md` 明确）：
- `Activity.mToken`：指向 AMS 中的 `ActivityRecord`，生命周期交互用
- `Window.mAppToken`：与 `Activity.mToken` 同一对象，用于标识应用窗口
- `View.AttachInfo.mWindowToken`：指向 `ViewRootImpl.W`（`IWindow.Stub`），是 WMS 回调 View 的通道

Dialog 用 Application Context 会崩 `BadTokenException`，根因正是 Dialog 内部 `Window` 的 `mAppToken` 为 null，而 `TYPE_APPLICATION` 窗口被 WMS 校验必须携带合法的 app token。

---

## 三、Activity 生命周期边界

### 3.1 生命周期全景（ASCII）

```
                   +-----------------------------------------------+
                   |                   Running                     |
                   +-----------------------------------------------+
 启动                |                                      ^
                   v                                      |
 onCreate -> onStart -> onResume ----------------------->  (running)
   |            |          |                                 |
   |            |          | 另一个 Activity 来到前台            |
   |            |          v                                 |
   |            |       onPause  (必须快！下一个 Activity 在等它)  |
   |            |          |                                 |
   |            |          v                                 |
   |            |       onStop   (完全不可见)                   |
   |            |          |                                 |
   |            |          v                                 |
   |            |    onSaveInstanceState (onStop 前，非必然)     |
   |            |          |                                 |
   |            |          v                                 |
   |            +---- onRestart -> onStart                    |
   |                       |                                 |
   |                       v                                 |
   |                   onDestroy                             |
   v
 回收 / finish
```
```

### 3.1.1 完整回调顺序状态机

书里把不同场合的回调顺序列成表，是"谁先谁后"类问题的标准答案：

| 场合 | 回调顺序 |
| --- | --- |
| 首次创建并启动 | `onCreate` → `onStart` → `onRestoreInstanceState` → `onPostCreate` → `onResume` |
| 已存在、重新可见 | `onRestart` → `onStart` → `onResume` |
| 满足 onNewIntent 条件 | `onNewIntent` → `onRestart`(若已 stop) → `onStart` → `onResume` |
| 被暂停（切到下一个） | `onSaveInstanceState` → `onPause` |
| 空闲时被 stop | （若未 pause 先 save+pause）→ `onStop` |
| 销毁 | （未 pause 先 save+pause，未 stop 先 stop）→ `onDestroy` |

Activity 列完整回调（lifecycle 对照图，自上而下，标条件）：

| # | 回调 | 条件 / 语义 |
|---|---|---|
| 1 | `onCreate()` | 一次性初始化：setContentView、绑 ViewModel |
| 2 | `onAttachFragment()` | 早于 onStart，感知 Fragment 挂载 |
| 3 | `onContentChanged()` | setContentView 填充后 |
| 4 | `onStart()` | 可见 |
| 5 | `onRestoreInstanceState()` | **条件**：存在待恢复状态时才调（onCreate 也拿到同一个 Bundle） |
| 6 | `onPostCreate()` | 状态完全恢复，适合依赖恢复结果的初始化 |
| 7 | `onResume()` | 前台可交互 |
| 8 | `onPostResume()` | Fragment 的 dispatchResume 就在此时点附近 |
| 9 | `onAttachedToWindow()` | View 已挂到 Window，可做绘制相关初始化 |
| 10 | `onPreparePanel()` | Scope：内部依次 `onCreateOptionsMenu()` + `onPrepareOptionsMenu()` |
| 11 | `onUserInteraction()` | **条件**：用户交互时，适合取消"无操作超时"计时器 |
| 12 | `onUserLeaveHint()` | **条件**：仅在 onUserInteraction 后，区分"用户主动离开"与"被来电打断" |
| 13 | `onPause()` | **必须极快**；半透明页面覆盖时 onStop 不调 |
| 14 | `onSaveInstanceState()` | 保存瞬时状态 |
| 15 | `onStop()` | 不可见，可释放重量级资源 |
| 16 | `onDestroy()` | 最终清理 |
| 17 | `onRetainNonConfigurationInstance()` | **条件**：配置变更时，现代由 ViewModel 接管 |

**配置变更与对象保留（lifecycle 图核心洞察）**：`onRetainNonConfigurationInstance()` 位于 `onDestroy` 之后，是配置变更专用的对象保留通道；`setRetainInstance(true)` 走的正是这条。其语义是"**能保住数据，保不住视图**"——配置变更中对象存活、`onCreate` 不重走，但 `onCreateView`/`onDestroyView` 照走；再加上它容易把 Context 泄漏进被保留对象，Android 团队最终用 **ViewModel + SavedStateHandle** 取代了它。恢复入口：Activity `onRestoreInstanceState` / `onPostCreate`。

### 3.1.2 状态机图例语义：为什么"这段代码有时跑、有时不跑"

生命周期把回调按执行确定性分成四类，排查"偶发性不执行"时先看它属于哪一类：

| 图例 | 语义 | 典型回调 |
| --- | --- | --- |
| Common（常规） | 每次生命周期都必然发生 | `onCreate` / `onStart` / `onResume` / `onPause` / `onStop` / `onDestroy` |
| Conditional（条件） | **视情况可能不发生**——这是"代码时跑时不跑"的第一现场 | `onRestoreInstanceState`、`onSaveInstanceState`、`onUserInteraction`、`onUserLeaveHint`、`onRetainNonConfigurationInstance`；（Fragment 的）`onCreate` 仅在 `retainInstance` 时 |
| Uncommon（不常见） | 特殊路径才走 | 进程被杀分支、配置变更保留分支 |
| Scope of Execution（执行范围） | 同一个调用点内**依次**执行的多个回调 | `onPreparePanel()` 内部依次走 `onCreateOptionsMenu()` + `onPrepareOptionsMenu()` |

两个最容易踩的条件回调细节：

- **`onRestoreInstanceState()` 只在"存在待恢复状态"时才调用**（即 `savedInstanceState != null`）。`onCreate` 的 `savedInstanceState` 拿到的是同一个 Bundle；时序上 `onRestoreInstanceState` 在 `onStart()` 之后、`onPostCreate()` 之前。想"等状态恢复完再做依赖恢复结果的初始化"，放 `onRestoreInstanceState` 或 `onPostCreate` 比放 `onCreate` 更安全——`onCreate` 里读到的 `savedInstanceState` 尚未经过 `onRestoreInstanceState` 的统一恢复流程。
- **`onUserInteraction()` 与 `onUserLeaveHint()` 成对出现**：前者在用户与 Activity 发生任何交互（点击、按键、触摸屏幕）时调用，适合重置"无操作超时"计时器；后者表示用户即将离开本 Activity，且**只在 `onUserInteraction()` 被调用之后**才可能触发——即"用户自己操作着离开了"。这是区分「用户主动按 Home / 切后台」与「被来电、通知、其他 App 拉起被动打断」的唯一手段：前者适合自动切画中画（PiP），后者不应切。

### 3.2 onStart/onStop 与 onResume/onPause 的本质区别

| 维度 | onStart / onStop | onResume / onPause |
| --- | --- | --- |
| 语义 | **可见性**（Visible）边界 | **前台可交互**（Foreground / Focus）边界 |
| 触发典型场景 | 首次启动、回到前台、被完全遮挡 | 被 Dialog 风格 Activity/透明 Activity 部分遮挡、锁屏、下拉通知栏 |
| 与窗口的关系 | DecorView 加入 WMS；onStop 时窗口仍存在但被隐藏 | onResume 后才真正 `makeVisible()` 并获取焦点 |
| 是否阻塞后续 | onStop 在下一个 Activity 已 resume 后异步发生 | onPause 是**同步阻塞**的，直接卡住下一个 Activity 的启动 |
| 适合做什么 | 注册/注销监听、开始/停止动画、刷新数据 | 获取/释放独占资源（相机、传感器、音频焦点） |

### 3.3 为什么 onPause 不能做重活

AMS 的调度是**严格串行**的：`ActivityStack.resumeTopActivityInnerLocked` 会先 `startPausingLocked()` 让当前栈顶 Activity 走完 `onPause`，AMS 必须等到客户端 `activityPaused(token)` 的 Binder 回调到达，才会继续 `realStartActivityLocked` 启动下一个 Activity。

```
AMS                              当前 Activity(客户端)
 |-- scheduleTransaction(PauseActivityItem) -->|
 |                                             | onPause() 执行（若耗时 500ms）
 |<----------- activityPaused(token) ----------|   （500ms 后才回）
 |-- realStartActivityLocked(下一个 Activity) -->|
```

结论：`onPause` 里的每一毫秒都会 1:1 叠加到下一个 Activity 的启动耗时上。正确做法是把数据持久化、网络回包处理等重活移到 `onStop`，或者干脆异步化（但要注意异步任务在进程被杀时的完整性）。

### 3.4 横竖屏切换的完整生命周期（未配置 configChanges）

```
onPause -> onSaveInstanceState -> onStop -> onDestroy
-> onCreate -> onStart -> onRestoreInstanceState -> onResume
```

配置 `android:configChanges="orientation|screenSize|keyboardHidden"` 后只走 `onConfigurationChanged()`，不重建。注意：**从 Android 3.2（API 13）起，屏幕旋转必须同时声明 `screenSize`，否则仍会重建**，这是最常见的坑。

---

## 四、启动模式与任务栈

### 4.1 四种启动模式对比

| 模式 | 是否每次新建实例 | 是否复用并调 onNewIntent | 所在 Task | 典型场景 | 备注 |
| --- | --- | --- | --- | --- | --- |
| standard | 是 | 否 | 启动它的那个 Activity 所在的 Task | 绝大多数普通页面 | 用 Application/Service Context 启动需加 `FLAG_ACTIVITY_NEW_TASK`，否则抛 `AndroidRuntimeException` |
| singleTop | 仅当**不在栈顶**时新建 | 位于栈顶时复用 | 同 standard | 通知栏点击进入的详情页、搜索结果页 | 防止连续点击打开多个相同页面 |
| singleTask | 栈内不存在才新建 | 存在则复用并**清空其上所有 Activity** | `taskAffinity` 指定的 Task | App 主页、浏览器主页、登录页 | 复用时会走 `onNewIntent`，其上的 Activity 全部出栈 |
| singleInstance | 全局唯一实例 | 是 | 独占一个 Task，该 Task 内只有它一个 Activity | 闹钟提醒页、来电界面、独立栈场景 | 无法用 Intent Flag 指定，只能在 Manifest 声明 |

### 4.2 taskAffinity 与 allowTaskReparenting

- `taskAffinity` 标识一个 Activity"更愿意"待在哪个任务栈，默认值为**应用包名**。
- **一个 Task 的 affinity 由它的根 Activity 决定**。
- `taskAffinity` 对 `standard` 和 `singleTop` **完全无效**，除非配合 `FLAG_ACTIVITY_NEW_TASK`。
- 只有在「指定了不同的 taskAffinity」+「singleTask 或 FLAG_ACTIVITY_NEW_TASK」时才会在新 Task 中创建。
- `allowTaskReparenting = true`：Activity 可以从启动它的 Task 迁移到与其 affinity 相同的 Task（当那个 Task 被切到前台时）。

典型 Task 结构示意（ASCII）：

```
场景：App 内 singleTask 主页 + standard 子页
+-------------------------------------------------+
| Task (affinity = com.demo.app)                   |
|                                                  |
|  [MainActivity]  <- root, singleTask             |
|  [ListActivity]  <- standard                      |
|  [DetailActivity] <- standard, 栈顶               |
+-------------------------------------------------+

再次用 singleTask 启动 MainActivity 后：
+-------------------------------------------------+
| Task (affinity = com.demo.app)                   |
|                                                  |
|  [MainActivity]  <- 复用，onNewIntent()           |
+-------------------------------------------------+
   (ListActivity / DetailActivity 被清空出栈)

场景：singleInstance 独立栈
+-------------------------+    +---------------------------+
| Task A (affinity=app)   |    | Task B (独占)              |
|  [VideoActivity]        |    |  [AlarmActivity]           |
|  [OtherActivity]        |    |   singleInstance           |
+-------------------------+    +---------------------------+
```

### 4.3 Intent Flag 与 launchMode 的映射

| Intent Flag | 等价/近似的 launchMode | 说明 |
| --- | --- | --- |
| `FLAG_ACTIVITY_NEW_TASK` | 近似 singleTask（但不完全相同） | 寻找或创建与 taskAffinity 匹配的 Task；非 Activity Context 启动 Activity 必须加 |
| `FLAG_ACTIVITY_SINGLE_TOP` | singleTop | 栈顶复用 → `onNewIntent()` |
| `FLAG_ACTIVITY_CLEAR_TOP` | 无直接对应 | 目标已存在则清空其上所有 Activity；若目标为 standard 且未加 SINGLE_TOP，则目标本身也会销毁重建 |
| `FLAG_ACTIVITY_CLEAR_TASK` | 无 | 清空目标 Task 中所有已有 Activity，通常与 NEW_TASK 联用 |
| `FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS` | `android:excludeFromRecents` | 不出现在最近任务列表 |
| `FLAG_ACTIVITY_NO_HISTORY` | `android:noHistory` | 离开后不保留在栈中 |
| `FLAG_ACTIVITY_FORWARD_RESULT` | 无 | 把 result 的传递链向前移一级（A→B→C，C 的结果直接回 A） |
| `FLAG_ACTIVITY_RESET_TASK_IF_NEEDED` | 无 | 由系统（Launcher）在从桌面重启 Task 时使用，触发 reparenting 与 `clearTaskOnLaunch` |

优先级：**Intent Flag 的优先级高于 Manifest 中的 launchMode**；`singleInstance` 无法用 Flag 指定。

`FLAG_ACTIVITY_CLEAR_TOP` 的精确行为（常被问）：

```
Task: A -> B -> C -> D，D 启动 B 且带 CLEAR_TOP

B 是 standard 且无 SINGLE_TOP：
  C、D 出栈，B 销毁重建 -> onCreate(savedInstanceState)
  （注意：不会走 onNewIntent）

B 声明了任何非 standard 的 launchMode，或 Intent 加了 SINGLE_TOP：
  C、D 出栈，B 复用 -> onNewIntent(intent)
```

### 4.4 Task 相关 Manifest 属性

| 属性 | 作用 | 生效范围 |
| --- | --- | --- |
| `allowTaskReparenting` | 允许 Activity 迁移到同 affinity 的 Task | 单个 Activity |
| `clearTaskOnLaunch` | 从桌面重启 Task 时清除根 Activity 之上的所有 Activity | 仅根 Activity |
| `alwaysRetainTaskState` | 阻止系统在 Task 长时间后台后清理栈（默认 30 分钟后会清） | 仅根 Activity |
| `finishOnTaskLaunch` | 用户离开再返回时该 Activity 被 finish | 单个 Activity |
| `excludeFromRecents` | 整个 Task 不出现在最近任务 | 根 Activity |
| `autoRemoveFromRecents` | Task 中最后一个 Activity finish 后自动从最近任务移除 | 单个 Activity |

**启动模式的三类归纳**：

| 类别 | 手段 |
| --- | --- |
| Task 之间切换 | `FLAG_ACTIVITY_NEW_TASK`；被调者自己要求独立 → `launchMode=singleTask/singleInstance` |
| 同 Task 内调序 | `CLEAR_TOP`（清空上方）、`REORDER_TO_FRONT`（提到顶部）、`NO_HISTORY`（不入栈）、`SINGLE_TOP` |
| 切 Task 时被调方自动重排 | `FLAG_ACTIVITY_RESET_TASK_IF_NEEDED` + manifest 的 `clearTaskOnLaunch`/`finishOnTaskLaunch` |

原则：跨 Task 切换时，调用者**无权**更改被调 Task 内部的 Activity 顺序，除非被调者自己声明了属性。

**Back / Home / 长按 Home 的派发区别（冷门考点）**：
- **Back**：不是系统按键，可在 `onKeyDown/onBackPressed()` 拦截 → `finish()` → AMS `finishActivity()`。
- **Home**：由 `PhoneWindowManager.interceptKeyBeforeDispatching()` 拦截，**WMS 不派发给应用**，所以应用拦不到；随后 `launchHomeFromHotKey()` 发带 `CATEGORY_HOME` 的 Intent。**任何声明能响应 CATEGORY_HOME 的应用都能当 Home**，系统不给任何程序特权。
- **长按 Home**：走 `showRecentDialog()` → AMS `getRecentTasks()`。

### 4.5 Android 12 对后台启动 Activity 的限制 `[补充]`

- Android 10（API 29）起：应用在后台时启动 Activity 会受到限制（`BackgroundActivityStartCallback` 记录并阻止）。
- Android 12（API 31）：**限制大幅收紧**。除了少数豁免场景（如「用户可见的 PendingIntent」、「系统闹钟/通话」、「具备 `SYSTEM_ALERT_WINDOW` 权限」等），后台启动一律被阻断，Logcat 打 `Background activity start [callingPackage: ...]`。
- 直接后果：用 `ApplicationContext.startActivity()`、或在 `onReceive()` 里直接 `startActivity()`、或在后台回调里拉起页面，在 Android 12+ 上均会失败。
- 正确做法：一律改用 **通知 + `PendingIntent.getActivity()`**，让用户点击触发；通知的 `PendingIntent` 属于豁免路径。

### 4.6 调试手段

```bash
adb shell dumpsys activity activities          # 查看全部 Task / ActivityRecord / 状态
adb shell dumpsys activity top                 # 查看当前栈顶
adb shell dumpsys activity services            # Service 列表
adb shell dumpsys activity broadcasts          # 广播队列
adb shell dumpsys activity providers           # ContentProvider
```

---

## 五、Activity 重建与状态保存

### 5.1 不同销毁场景下各类数据的存活情况

| 情景 | Dialog | Activity / View / Fragment | Fragment(setRetainInstance(true)) | Loader | 静态变量 |
| --- | --- | --- | --- | --- | --- |
| 配置改变（Configuration Change） | 重置 | 保存/恢复 | **不变** | 不变 | 不变 |
| Activity 重建（不保留活动/内存不足） | 重置 | 保存/恢复 | 保存/恢复 | 重置 | 不变 |
| 进程重启（内存回收/崩溃） | 重置 | 保存/恢复 | 保存/恢复 | 重置 | **重置** |

### 5.2 onCreate 到 onSaveInstanceState 的时机

- Android 3.0（Honeycomb）**之前**：Activity 在 `onPause()` 之后即可被杀，因此 `onSaveInstanceState()` 保证在 `onPause()` 之前调用。
- Honeycomb **之后**：Activity 在 `onStop()` 之后才可被杀，因此 `onSaveInstanceState()` 保证在 `onStop()` 之前调用（具体在 `onPause` 与 `onStop` 之间，顺序不保证紧贴哪个）。
- `onRestoreInstanceState()` 在 `onStart()` 之后、`onResume()` 之前调用，且**只有 savedInstanceState 非 null 时才会被调用**；`onCreate` 里也可以直接读 `savedInstanceState`（更常用）。
- `onPostCreate()` 在 `onCreate` 与 `onRestoreInstanceState`（如果调用）之后被调用。

### 5.3 recreate() 的完整流程（源码）

```java
// Activity.java
public void recreate() {
    if (mParent != null) throw new IllegalStateException("Can only be called on top-level activity");
    if (Looper.myLooper() != mMainThread.getLooper())
        throw new IllegalStateException("Must be called from main thread");
    mMainThread.requestRelaunchActivity(mToken, null, null, 0, false, null, null, false);
}
```

`ActivityThread.handleRelaunchActivity` 的关键步骤：

```java
// 1. 标记是因为配置改变而重启
r.activity.mChangingConfigurations = true;
// 2. 先暂停
if (!r.paused) performPauseActivity(r.token, false, r.isPreHoneycomb());
// 3. 保存 Bundle 状态
if (r.state == null && !r.stopped && !r.isPreHoneycomb()) {
    callCallActivityOnSaveInstanceState(r);
}
// 4. 销毁，但 getNonConfigInstance = true，保留 NonConfigurationInstances
handleDestroyActivity(r.token, false, configChanges, true);
// 5. 清空引用后重新 launch
r.activity = null; r.window = null;
handleLaunchActivity(r, currentIntent);
```

其中 `performDestroyActivity` 中 `getNonConfigInstance = true` 时会调用：

```java
r.lastNonConfigurationInstances = r.activity.retainNonConfigurationInstances();
```

```java
// Activity.java
NonConfigurationInstances retainNonConfigurationInstances() {
    Object activity = onRetainNonConfigurationInstance();
    HashMap<String, Object> children = onRetainNonConfigurationChildInstances();
    List<Fragment> fragments = mFragments.retainNonConfig();          // setRetainInstance(true) 的
    ArrayMap<String, LoaderManager> loaders = mFragments.retainLoaderNonConfig();
    ...
    NonConfigurationInstances nci = new NonConfigurationInstances();
    nci.activity = activity; nci.children = children;
    nci.fragments = fragments; nci.loaders = loaders;
    return nci;
}
```

这个 `nci` 会通过 `activity.attach(..., r.lastNonConfigurationInstances, ...)` 重新注入新 Activity，在 `onCreate` 中被 Fragment 恢复逻辑消费：

```java
protected void onCreate(@Nullable Bundle savedInstanceState) {
    if (mLastNonConfigurationInstances != null) {
        mFragments.restoreLoaderNonConfig(mLastNonConfigurationInstances.loaders);
    }
    ...
    if (savedInstanceState != null) {
        Parcelable p = savedInstanceState.getParcelable(FRAGMENTS_TAG);
        mFragments.restoreAllState(p, mLastNonConfigurationInstances != null
                ? mLastNonConfigurationInstances.fragments : null);
    }
    mFragments.dispatchCreate();
}
```

**重要限制**：只有被 `relaunch` 的 Activity 在 destroy 时才会走 `retainNonConfig`；其他销毁路径（如进程回收后重建）**只能靠 `Bundle savedInstanceState`**，而 Bundle 是序列化存储，**对象无法保留**。所以 `setRetainInstance` 这种手段非常"薄弱"，不要过度依赖。

### 5.4 Bundle / ViewModel / onRetainNonConfigurationInstance 的分工

| 方案 | 存活范围 | 存储形态 | 大小限制 | 适用场景 |
| --- | --- | --- | --- | --- |
| `onSaveInstanceState` Bundle | 配置改变 + Activity 重建 + 进程死亡 | 序列化（Parcelable/Serializable） | 受 Binder 事务 1MB 限制（`TransactionTooLargeException`） | 轻量 UI 状态：滚动位置、输入草稿、选中项 |
| `onRetainNonConfigurationInstance` | 仅配置改变 / relaunch | 直接持有对象引用 | 无（但不能持有 View/Activity 引用） | 已废弃，被 ViewModel 取代 |
| `ViewModel` | 配置改变 + Activity 重建（进程死亡需配合 SavedStateHandle） | 对象引用 + `SavedStateHandle` 落 Bundle | 同上 | 页面级数据，网络结果、列表数据 |
| `SavedStateHandle` | ViewModel + 进程死亡 | Bundle | 同上 | ViewModel 内需要持久化的少量状态 |
| 静态变量 / 单例 | 进程存活期间 | 对象引用 | 无 | 全局缓存，但进程死亡即丢失，且泄漏风险高 |

分工原则：**轻量、可序列化、跨进程恢复的状态走 Bundle；体积大、不可序列化、只需跨配置改变的结果走 ViewModel；两者结合用 `SavedStateHandle`。**

### 5.5 onConfigurationChanged 与重建的取舍

```xml
<activity android:name=".MainActivity"
    android:configChanges="orientation|screenSize|keyboardHidden|smallestScreenSize|density|uiMode" />
```

| 方案 | 优点 | 缺点 |
| --- | --- | --- |
| 声明 configChanges 自己处理 | 不重建，性能好，View 状态自然保留 | 需要自己重新 inflate/适配资源，容易漏掉某些维度（如 `uiMode` 深色模式、`density`、`fontScale`、`locale`），且失去"自动加载正确资源目录"的能力 |
| 不声明，走重建 | 系统自动加载最匹配的资源（values-land、values-night 等），代码简单 | 重建成本高，必须完整实现状态保存恢复 |

现代建议：**优先走重建 + ViewModel**，除非是视频播放、游戏、地图等重建代价极高的页面。

---

## 六、Service

### 6.1 startService 全链路

```
ContextWrapper.startService()
  -> ContextImpl.startService() -> startServiceCommon(service, requireForeground=false)
     -> ActivityManager.getService().startService(appThread, ...)   [Binder]
        -> AMS.startService()
           -> ActiveServices.startServiceLocked()
              +- retrieveServiceLocked()  // PMS 解析，封装 ServiceRecord
              -> startServiceInnerLocked()
                 -> bringUpServiceLocked()
                    |-- 情况1: 进程和 Service 都已存在 -> sendServiceArgsLocked()
                    |-- 情况2: 进程在但 Service 未起 -> realStartServiceLocked()
                    |-- 情况3: 进程未起 -> AMS.startProcessLocked() + mPendingServices.add(r)
                                            -> 进程起来后 attachApplicationLocked()
                                               -> ActiveServices.attachApplicationLocked()
                                                  -> realStartServiceLocked() 逐个启动
  -> app.thread.scheduleCreateService(...)   [Binder 回客户端]
     -> H.CREATE_SERVICE -> handleCreateService()
        -> 反射 new Service -> ContextImpl.createAppContext -> service.attach()
        -> service.onCreate() -> mServices.put(token, service)
  -> sendServiceArgsLocked() -> app.thread.scheduleServiceArgs()
     -> H.SERVICE_ARGS -> handleServiceArgs()
        -> Service.onStartCommand(args, flags, startId)
```

关键源码：

```java
// ActiveServices.bringUpServiceLocked — 三种情况
private String bringUpServiceLocked(ServiceRecord r, int intentFlags, boolean execInFg, ...) {
    if (r.app != null && r.app.thread != null) {
        sendServiceArgsLocked(r, execInFg, false);      // 情况1：只发参数，触发 onStartCommand
        return null;
    }
    ProcessRecord app = mAm.getProcessRecordLocked(procName, r.appInfo.uid, false);
    if (app != null && app.thread != null) {
        realStartServiceLocked(r, app, execInFg);       // 情况2
        return null;
    }
    if (app == null && !permissionsReviewRequired) {
        app = mAm.startProcessLocked(...);              // 情况3：起进程
        if (!mPendingServices.contains(r)) {
            mPendingServices.add(r);                    // 挂起，等进程起来
        }
    }
    return null;
}
```

```java
private final void realStartServiceLocked(ServiceRecord r, ProcessRecord app, boolean execInFg)
        throws RemoteException {
    app.forceProcessStateUpTo(ActivityManager.PROCESS_STATE_SERVICE);
    app.thread.scheduleCreateService(r, r.serviceInfo,
            mAm.compatibilityInfoForPackage(r.serviceInfo.applicationInfo),
            app.getReportedProcState());
    sendServiceArgsLocked(r, execInFg, true);
}
```

```java
// ActivityThread.handleServiceArgs
private void handleServiceArgs(ServiceArgsData data) {
    Service s = mServices.get(data.token);
    if (s != null) {
        ...
        res = s.onStartCommand(data.args, data.flags, data.startId);
        ...
    }
}
```

### 6.2 bindService 全链路

```
ContextImpl.bindService(service, conn, flags)
  -> bindServiceCommon()
     +- mPackageInfo.getServiceDispatcher(conn, outerContext, handler, flags)
     |     -> LoadedApk.ServiceDispatcher (内部 InnerConnection extends IServiceConnection.Stub)
     |     -> 返回 sd.getIServiceConnection()   // 可跨进程的 Binder 对象
     -> ActivityManager.getService().bindIsolatedService(appThread, token, service, ..., sd, ...)
        -> AMS.bindIsolatedService() -> ActiveServices.bindServiceLocked()
           -> bringUpServiceLocked()  (同上，先保证 Service 存在)
           -> requestServiceBindingLocked() -> app.thread.scheduleBindService()
              -> H.BIND_SERVICE -> handleBindService()
                 -> Service.onBind(intent) 返回 IBinder
                 -> ActivityManager.getService().publishService(token, intent, binder)
                    -> AMS.publishServiceLocked()
                       -> IServiceConnection.connected(name, service)   [Binder 回客户端]
                          -> InnerConnection.connected()
                             -> ServiceDispatcher.connected()
                                -> mActivityThread.post(new RunConnection(...))  // 切主线程
                                   -> doConnected() -> ServiceConnection.onServiceConnected()
```

关键点源码：

```java
// ContextImpl.bindServiceCommon
IServiceConnection sd;
sd = mPackageInfo.getServiceDispatcher(conn, getOuterContext(), handler, flags);
int res = ActivityManager.getService().bindIsolatedService(
        mMainThread.getApplicationThread(), getActivityToken(), service,
        service.resolveTypeIfNeeded(getContentResolver()),
        sd, flags, instanceName, getOpPackageName(), user.getIdentifier());
```

```java
// LoadedApk.ServiceDispatcher.InnerConnection
private static class InnerConnection extends IServiceConnection.Stub {
    final WeakReference<LoadedApk.ServiceDispatcher> mDispatcher;   // 注意是弱引用
    public void connected(ComponentName name, IBinder service, boolean dead) {
        LoadedApk.ServiceDispatcher sd = mDispatcher.get();
        if (sd != null) sd.connected(name, service, dead);
    }
}
```

```java
// ServiceDispatcher.connected — 一定切回主线程
public void connected(ComponentName name, IBinder service, boolean dead) {
    if (mActivityExecutor != null) {
        mActivityExecutor.execute(new RunConnection(name, service, 0, dead));
    } else if (mActivityThread != null) {
        mActivityThread.post(new RunConnection(name, service, 0, dead));
    } else {
        doConnected(name, service, dead);
    }
}
```

**易错点（源文档明确的三条）**：
1. `startService` 会把 service 放入 pending 队列并触发 `onStartCommand`，`bindService` 不会。
2. `ServiceConnection.onServiceDisconnected()` **一般不会回调**，只有当 Service 所在进程被系统异常杀掉（crash / 被回收）才会走；正常 `unbindService` 不会触发它。
3. `IServiceConnection` 是由 **Context + ServiceConnection** 共同作为 key 缓存的，不同 Context 即便传入同一个 `ServiceConnection` 实例，得到的也是不同的 `ServiceDispatcher`。
4. `onRebind()` 的调用条件：Service 已启动、AMS 已持有其 Binder、上一个 binding 的 `onUnbind()` 返回了 `true`（`BIND_AUTO_CREATE` + 之前调用过 `startService`）。

### 6.3 startService vs bindService 对比

| 维度 | startService | bindService |
| --- | --- | --- |
| 生命周期 | `onCreate` → `onStartCommand`（多次）→ `onDestroy` | `onCreate` → `onBind`（只一次）→ `onUnbind` → `onDestroy` |
| 停止方式 | `stopService()` 或 `stopSelf()` | 所有客户端 `unbindService()` 后自动销毁 |
| 调用方退出后 | Service 继续运行 | Service 随之销毁（会打 `ServiceConnectionLeaked`） |
| 能否拿到 Binder | 不能 | 能，通过 `ServiceConnection` |
| 混合使用 | 先 `startService` 再 `bindService`；**未 unbind 前 `stopService` 无效**（`[补充]`：Android 8 之前如此，现在 stopService 会等所有 binding 解除） | |
| 多次调用 | 多次 `startService` 只触发多次 `onStartCommand`，`onCreate` 仅一次 | 多次 `bindService` 只触发一次 `onBind`，后续复用同一个 IBinder |
| 重复解绑 | — | 多次 `unbindService` 抛 `IllegalArgumentException: Service not registered` |
| 典型场景 | 音乐播放、下载、长驻后台任务 | 跨进程 AIDL 调用、需要交互能力 |

### 6.4 前台服务与后台限制

| 版本 | 限制 | 应对 |
| --- | --- | --- |
| Android 8.0（API 26） | 后台服务限制：`startService()` 在应用处于后台时抛 `IllegalStateException` | 改用 `Context.startForegroundService()` |
| Android 8.0 | `startForegroundService()` 后必须在 **5 秒内**调用 `Service.startForeground(id, notification)`，否则系统停止 Service 并抛 ANR（`Context.startForegroundService() did not then call Service.startForeground()`） | 在 `onCreate` 或 `onStartCommand` 首行就调用 `startForeground` |
| Android 9（API 28） | 前台服务必须声明 `FOREGROUND_SERVICE` 权限（普通权限，自动授予） | Manifest 加 `<uses-permission android:name="android.permission.FOREGROUND_SERVICE"/>` |
| Android 12（API 31） | **禁止从后台启动前台服务**，违者抛 `ForegroundServiceStartNotAllowedException`；豁免场景包括：用户可见的 PendingIntent、地理围栏/活动识别切换、高精度位置、`ACTION_BOOT_COMPLETED` 等 | 改用 `WorkManager` 的加急工作（`setExpedited`，Android 12 上以前台服务实现） |
| Android 13（API 33） | 前台服务通知可被用户下拉关闭；新增 `FOREGROUND_SERVICE` 运行时通知权限（通知权限） | 适配 POST_NOTIFICATIONS |
| Android 14（API 34） | 前台服务必须声明 `android:foregroundServiceType`（如 `camera`/`location`/`microphone`/`mediaPlayback` 等），且权限按类型细分 | 声明类型 + 对应权限 |

### 6.5 IntentService 为什么被弃用

`IntentService` 的实现本质（`[补充]`：Android 8 起标记 `@Deprecated`，官方建议用 `WorkManager` 或 `JobIntentService`）：

```java
public void onCreate() {
    super.onCreate();
    HandlerThread thread = new HandlerThread("IntentService[" + mName + "]");
    thread.start();
    mServiceLooper = thread.getLooper();
    mServiceHandler = new ServiceHandler(mServiceLooper);
}

public int onStartCommand(Intent intent, int flags, int startId) {
    onStart(intent, startId);
    return mRedelivery ? START_REDELIVER_INTENT : START_NOT_STICKY;
}

private final class ServiceHandler extends Handler {
    public void handleMessage(Message msg) {
        onHandleIntent((Intent) msg.obj);
        stopSelf(msg.arg1);   // 带 startId 的 stopSelf，会等队列处理完再停
    }
}
```

被弃用的三个原因：
1. **Android 8 后台服务限制**：`IntentService` 是"通过 `startService` 驱动的普通后台服务"，在后台被限制后根本起不来或很快被杀。
2. **不支持任务持久化与约束**：无法表达"仅充电时执行""仅联网时执行""进程被杀后重试"，而这正是 `WorkManager` / `JobScheduler` 的强项。
3. **串行 HandlerThread 模型粒度太粗**：无法取消单个任务、无法并行、无法感知进程生命周期。

替代方案对比：

| 场景 | 推荐 |
| --- | --- |
| 可延迟、需要约束的后台任务 | `WorkManager` |
| 需要立即执行、短时（< 几分钟）的加急任务 | Android 12+ `WorkManager.setExpedited()`；低版本用前台服务 |
| 前台长驻（音乐播放、定位） | 前台 Service |
| 只需要在当前页面存活的协程任务 | `viewModelScope` / `lifecycleScope` |

---

## 七、BroadcastReceiver

### 7.1 注册方式对比

| 维度 | 静态注册（Manifest） | 动态注册（代码） |
| --- | --- | --- |
| 注册时机 | 应用安装/系统启动时由 PMS 扫描解析完成 | 运行时 `Context.registerReceiver()`，走 AMS `registerReceiver` |
| 是否需要应用进程存活 | **否**，进程未起会被拉起 | 是，进程死了就收不到 |
| 生命周期 | 与整个应用/系统一致 | 与注册的 Context 一致，需手动 `unregisterReceiver()`，否则泄漏（会打 `Activity has leaked IntentReceiver`） |
| 分发方式 | **串行**（有序队列） | 按 Intent 类型：普通广播**并行**，有序广播串行 |
| 优先级 | 由 `android:priority` 决定 | 由 `IntentFilter.setPriority()` 决定 |
| 典型场景 | 开机启动、应用安装/卸载、静态拉起 | 页面内监听网络变化、电量、业务事件 |
| Android 8+ 限制 | **绝大多数隐式广播被禁止静态注册** | 不受影响 |

### 7.2 分发全链路（ASCII）

```
发送方
  ContextImpl.sendBroadcast(intent)
    -> ActivityManager.getService().broadcastIntent(...)   [Binder]
       -> AMS.broadcastIntentLocked()
          +- 收集 receivers：
          |    +- 动态：mReceiverResolver.queryIntent() -> BroadcastFilter（进 mParallelBroadcasts）
          |    +- 静态：PMS.queryIntentReceivers() -> ResolveInfo（进 mOrderedBroadcasts）
          +- enqueueBroadcastLocked() -> queue.scheduleBroadcastsLocked()
             -> mHandler.sendMessage(BROADCAST_INTENT_MSG)
                -> BroadcastQueue.processNextBroadcastLocked()
                   |
                   +- 阶段1：并行分发 mParallelBroadcasts（仅动态普通广播）
                   |    for each: deliverToRegisteredReceiverLocked(...)
                   |       -> performReceiveLocked(app, receiver, ...)
                   |          -> app.thread.scheduleRegisteredReceiver(...)  [Binder]
                   |             -> InnerReceiver.performReceive()
                   |                -> ReceiverDispatcher.performReceive()
                   |                   -> mActivityThread.post(args.getRunnable())
                   |                      -> BroadcastReceiver.onReceive()
                   |                      -> PendingResult.finish() -> am.finishReceiver()
                   |
                   +- 阶段2：串行分发 mOrderedBroadcasts
                        +- 若 mPendingBroadcast != null -> return（等进程起来）
                        +- 超时判定：now > dispatchTime + 2*TIMEOUT*numReceivers -> ANR
                        +- 动态 receiver -> deliverToRegisteredReceiverLocked()
                        +- 静态 receiver：
                             +- 进程已起 -> processCurBroadcastLocked()
                             |    -> app.thread.scheduleReceiver() -> H.RECEIVER
                             |       -> handleReceiver() -> 反射 new Receiver
                             |          -> receiver.onReceive(context, intent)
                             +- 进程未起 -> startProcessLocked() + mPendingBroadcast = r
                                  -> 进程起来 attachApplicationLocked()
                                     -> sendPendingBroadcastsLocked() 继续分发
```

### 7.3 广播类型对比

| 类型 | 发送方法 | 分发方式 | 是否有序 | 能否中断 | 能否传结果 | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| 普通广播（无序） | `sendBroadcast()` | 对**动态**接收者并行；静态仍然串行 | 否 | 否 | 否 | 效率最高 |
| 有序广播 | `sendOrderedBroadcast()` | 串行（按 priority 降序，同优先级动态优先于静态） | 是 | **能**，`abortBroadcast()` | 能，`setResultData/extras` | 可被前一个 receiver 篡改数据 |
| 粘性广播 | `sendStickyBroadcast()` | 滞留于系统，后注册者也能收到最后一条 | — | — | — | **已废弃**（API 21 起 deprecate），存在安全与内存问题 |
| 本地广播 | `LocalBroadcastManager` | 进程内 Handler，无 Binder | 否 | 否 | 能 | **已废弃**（`androidx.localbroadcastmanager` 1.1.0 后标记为 deprecated） |

`abortBroadcast()` 的实现原理：设置 `PendingResult.mAbortBroadcast = true`，在 `finishReceiver` 时通过 `am.finishReceiver(..., resultAbort, ...)` 传回 AMS，`BroadcastRecord.resultAbort` 被置位，`processNextBroadcastLocked` 检测到 `r.resultAbort` 就终止后续分发。**它只对有序广播有效**，对普通广播调用无效（Logcat 会警告）。

### 7.4 广播 ANR 与超时

- `BroadcastQueue` 对有序广播设有超时：`now > r.dispatchTime + (2 * mConstants.TIMEOUT * numReceivers)`，其中前台队列 `TIMEOUT = 10s`，后台队列 `TIMEOUT = 60s`。
- `onReceive()` 运行在**主线程**，超过 10 秒即可能触发 ANR（`Broadcast of Intent ...`）。
- `onReceive()` 的 Context 是 `ReceiverRestrictedContext`（对 `registerReceiver` 等有限制），且**BroadcastReceiver 不会创建自己的 ContextImpl**，静态广播使用的是 Application 的 base context。

```java
// ActivityThread.handleReceiver
app = packageInfo.makeApplication(false, mInstrumentation);
context = (ContextImpl) app.getBaseContext();     // 复用 Application 的 ContextImpl！
receiver = packageInfo.getAppFactory().instantiateReceiver(cl, data.info.name, data.intent);
receiver.onReceive(context.getReceiverRestrictedContext(), data.intent);
if (receiver.getPendingResult() != null) data.finish();
```

- `onReceive()` 的有生命周期约为 10 秒，超时后该 Receiver 所在进程可能被标记为可杀；需要在其中做长任务必须 `goAsync()`（返回 `PendingResult`，在子线程完成后 `finish()`）或转交给 `WorkManager`/前台服务。

### 7.5 Android 8+ 隐式广播限制 `[补充]`

- Android 8（API 26）起，**绝大多数隐式广播不允许静态注册**（清单中声明的 `<receiver>` 对隐式 Intent 不再生效）。
- 豁免名单（仍可静态注册）：`ACTION_BOOT_COMPLETED`、`ACTION_LOCKED_BOOT_COMPLETED`、`ACTION_MY_PACKAGE_REPLACED`、`ACTION_TIMEZONE_CHANGED`、`ACTION_LOCALE_CHANGED`、SMS/电话相关、LOGIN_ACCOUNTS_CHANGED 等。完整名单见 `frameworks/base/core/java/android/content/Intent.java` 的 `IMPLICIT_EXCEPTION_LIST`（`[补充]`）。
- 应对：改用动态注册；或改用 `JobScheduler` / `WorkManager`；或使用**显式广播**（`intent.setPackage()` 或 `setComponent()`）。

### 7.6 LocalBroadcast 的替代方案 `[补充]`

| 方案 | 适用场景 | 特点 |
| --- | --- | --- |
| `LiveData` / `StateFlow` / `SharedFlow` | 页面内、ViewModel 到 UI | 生命周期感知，自动取消订阅，最推荐 |
| `SharedFlow`(replay=1) | 一次性事件（Event Bus 替代） | 协程友好，无背坑 |
| `MutableSharedFlow` + `repeatOnLifecycle` | 全局事件总线 | 官方推荐的 EventBus 替代 |
| 显式 Intent + `setPackage` | 跨进程/跨组件 | 安全可控 |
| `LocalBroadcastManager` | — | 已废弃，Handler 实现，无跨进程能力，且不支持生命周期感知 |

---

## 八、ContentProvider

### 8.1 启动时机：比 Application 还早

这是面试中最容易答错的一点。`ActivityThread.handleBindApplication` 的顺序：

```java
private void handleBindApplication(AppBindData data) {
    // 1. 创建 LoadedApk
    data.info = getPackageInfoNoCheck(data.appInfo, data.compatInfo);
    // 2. 创建 Instrumentation（反射自 data.instrumentationName，默认 android.app.Instrumentation）
    ...
    // 3. 创建 Application
    Application app = data.info.makeApplication(data.restrictedBackupMode, null);
    mInitialApplication = app;
    // 4. ★ 安装 ContentProvider（在 Application.onCreate 之前！）
    if (!data.restrictedBackupMode) {
        if (!ArrayUtils.isEmpty(data.providers)) {
            installContentProviders(app, data.providers);
        }
    }
    // 5. 调用 Application.onCreate
    mInstrumentation.callApplicationOnCreate(app);
}
```

所以完整的冷启动顺序是：

```
ActivityThread.main()
  -> attach() -> AMS.attachApplication()
  -> AMS.bindApplication() [Binder 回客户端]
     -> handleBindApplication()
        -> LoadedApk / Instrumentation 创建
        -> makeApplication() -> Instrumentation.newApplication() -> Application.attach()
        -> installContentProviders()   ★ Provider.onCreate() 在此
        -> Instrumentation.callApplicationOnCreate()  -> Application.onCreate()
  -> AMS 继续回调启动 Activity / Service / Broadcast
```

**结论：`ContentProvider.onCreate()` 早于 `Application.onCreate()`。** 这正是各种"无侵入初始化"框架（如 `android-startup`、App Startup / `androidx.startup.InitializationProvider`）的原理——用一个 ContentProvider 作为初始化入口，无需开发者手动在 Application 中写注册代码。

### 8.2 跨进程 CRUD 链路

```
客户端
  context.getContentResolver().insert(uri, values)
    -> ContextImpl 返回 ApplicationContentResolver（ContextImpl 构造中 new）
    -> ContentResolver.insert()
       -> acquireProvider(url)  -> acquireUnstableProvider / acquireProvider
          -> ActivityThread.acquireProvider(c, auth, userId, stable)
             +- acquireExistingProvider()   // 本地 mProviderMap 命中则直接复用
             +- AMS.getContentProvider(appThread, auth, userId, stable)   [Binder]
             |    -> AMS.getContentProviderImpl()
             |       +- providerRunning：
             |            cpr.canRunHere(r)?  -> 是：holder.provider = null，让客户端自己实例化
             |                                -> 否：返回已有 Binder
             |       +- 未运行：启动目标进程（startProcessLocked）并等待 publishContentProviders
             |       +- 若 Binder 未发布：请求发布并等待
             +- installProvider(c, holder, info, noisy, noReleaseNeeded, stable)
                +- holder.provider == null：本地反射 new + attachInfo -> onCreate
                +- 否则：直接用 AMS 返回的 IContentProvider（远程代理）
       -> provider.insert(mPackageName, url, values)   [Binder 跨进程]
          -> ContentProvider.Transport.insert() -> Binder 线程池执行
             -> ContentProvider.insert()
```

关键源码：

```java
// ActivityThread.acquireProvider
public final IContentProvider acquireProvider(Context c, String auth, int userId, boolean stable) {
    final IContentProvider provider = acquireExistingProvider(c, auth, userId, stable);
    if (provider != null) return provider;
    ContentProviderHolder holder = null;
    holder = ActivityManager.getService().getContentProvider(
            getApplicationThread(), c.getOpPackageName(), auth, userId, stable);
    holder = installProvider(c, holder, holder.info, true, holder.noReleaseNeeded, stable);
    return holder.provider;
}
```

```java
// ContentProviderRecord.canRunHere — 决定是否"本地化"，省掉一次 Binder
public boolean canRunHere(ProcessRecord app) {
    return (info.multiprocess || info.processName.equals(app.processName))
            && uid == app.info.uid;
}
```

```java
// ActivityThread.installProvider（核心片段）
if (holder == null || holder.provider == null) {
    Context c = context.createPackageContext(ai.packageName, Context.CONTEXT_INCLUDE_CODE);
    final java.lang.ClassLoader cl = c.getClassLoader();
    localProvider = packageInfo.getAppFactory().instantiateProvider(cl, info.name);
    provider = localProvider.getIContentProvider();
    localProvider.attachInfo(c, info);      // 内部调用 onCreate()
} else {
    provider = holder.provider;             // 直接用远程 Binder
}
```

### 8.3 多实例与进程归属

| 配置 | 结果 |
| --- | --- |
| `android:process=":remote"` | Provider 跑在独立进程，客户端通过 Binder 跨进程访问 |
| `android:multiprocess="true"` | 允许在调用方进程创建一份实例（省 Binder），但**各实例状态不共享**，已废弃，不建议使用 |
| 默认（不指定 process） | 与主进程同进程；`canRunHere` 返回 true，客户端直接本地实例化，无 Binder 开销 |

因此"Provider 是单实例"这个说法不准确：**它在 AMS 侧只注册一个 `ContentProviderRecord`，但在各客户端进程可能会各自持有一份本地实例**。CRUD 方法运行在 Binder 线程池，多进程并发必须自行加锁。

### 8.4 ContentResolver / ContentProvider / ContentObserver 关系

```
+------------------------+         +----------------------+        +---------------------+
|   ContentResolver      | Binder  |   ContentProvider    |        |  ContentObserver    |
|  (客户端门面，持有        |-------> |  (服务端，Transport    |------->|  (监听 URI 变化)      |
|   IContentProvider)     |        |    extends IContent  | notify |                     |
|                        |        |    Provider.Stub)     |------->| onChange()          |
|  insert/query/update/  |        |  query/insert/...     |        |                     |
|  delete/notifyChange   |        |  getType/openFile     |        |                     |
+------------------------+        +----------------------+        +---------------------+
           |                                                                ^
           +---------------- registerContentObserver(uri, true, observer) ---+
```

- `ContentResolver` 是客户端入口，内部通过 `IContentProvider` 这个 Binder 接口与服务端通信。
- `ContentProvider` 的 `Transport` 内部类是 `IContentProvider.Stub` 的实现，负责跨进程转发。
- 数据变化用 `getContext().getContentResolver().notifyChange(uri, observer)` 通知，观察者通过 `registerContentObserver` 注册；跨进程时 `ContentService`（system_server）作为中转站。
- `notifyChange(uri, observer, true)` 的第三个参数 `syncToNetwork` 表示是否同步到网络。

### 8.5 Android 11 包可见性限制 `[补充]`

- Android 11（API 30）起，应用默认只能看到有限的一组包；`queryIntentActivities()`、`getPackageInfo()`、`ContentResolver` 访问其他应用的 Provider 都受包可见性限制。
- 需要在 Manifest 中声明：

```xml
<queries>
    <package android:name="com.example.other" />
    <provider android:authorities="com.example.other.provider" />
    <intent>
        <action android:name="android.intent.action.SEND" />
        <data android:mimeType="image/*" />
    </intent>
</queries>
```

- 若不声明，访问其他应用的 Provider 会抛 `PackageManager.NameNotFoundException`，表现为"明明装了对方 App 却访问失败"。
- `ContentProvider` 自身的访问控制仍靠 `android:exported`、`android:readPermission`、`android:writePermission`、`android:grantUriPermissions`。

---

## 九、Context 体系

### 9.1 继承体系（ASCII）

```
                        Context (abstract)
                              |
              +---------------+-------------------+
              |                                   |
       ContextWrapper                        ContextImpl
       (装饰者，持有 mBase)                    (真正实现，非 public)
              |
    +---------+---------+------------------+
    |                   |                  |
ContextThemeWrapper   Service         Application
    |           (extends ContextWrapper)  (extends ContextWrapper)
    |
 Activity
   (Activity.this 就是它自己)

其他：
  - ContextThemeWrapper 也称 "UI Context"，带 theme 相关能力
  - android.view.ContextThemeWrapper 的子类还有 android.inputmethodservice.InputMethodService 等
  - ContextImpl 的 mOuterContext 反向持有 Activity/Service/Application
  - BroadcastReceiver 没有自己的 ContextImpl，onReceive 的 context 是
    Application baseContext 的 ReceiverRestrictedContext
```

### 9.2 装饰者模式的实现

```java
public class ContextWrapper extends Context {
    Context mBase;
    public ContextWrapper(Context base) { mBase = base; }

    protected void attachBaseContext(Context base) {
        if (mBase != null) {
            throw new IllegalStateException("Base context already set");
        }
        mBase = base;
    }

    public Context getBaseContext() { return mBase; }

    @Override public AssetManager getAssets() { return mBase.getAssets(); }
    @Override public Resources getResources() { return mBase.getResources(); }
    @Override public PackageManager getPackageManager() { return mBase.getPackageManager(); }
    @Override public ContentResolver getContentResolver() { return mBase.getContentResolver(); }
    @Override public Looper getMainLooper() { return mBase.getMainLooper(); }
    @Override public Context getApplicationContext() { return mBase.getApplicationContext(); }
    @Override public void setTheme(int resid) { mBase.setTheme(resid); }
}
```

`attachBaseContext()` 只能调用一次，第二次会抛 `IllegalStateException("Base context already set")`。

### 9.3 三种 ContextImpl 的创建

| 组件 | 创建位置 | 创建方法 | 特点 |
| --- | --- | --- | --- |
| Application | `LoadedApk.makeApplication()` | `ContextImpl.createAppContext(mActivityThread, this)` | 进程内唯一，生命周期最长 |
| Activity | `ActivityThread.createBaseContextForActivity()` | `ContextImpl.createActivityContext(mainThread, packageInfo, activityInfo, token, displayId, overrideConfig)` | 带 `activityToken`、独立 `Resources`（支持 overrideConfig / 分屏多窗口） |
| Service | `ActivityThread.handleCreateService()` | `ContextImpl.createAppContext(this, packageInfo)` | 与 Application 同类型的 app context |
| BroadcastReceiver | 不创建 | — | 复用 Application 的 baseContext |

```java
// Application 的创建三步走
ContextImpl appContext = ContextImpl.createAppContext(mActivityThread, this);
app = mActivityThread.mInstrumentation.newApplication(cl, appClass, appContext);
appContext.setOuterContext(app);          // 让 ContextImpl 能反查 Application
instrumentation.callApplicationOnCreate(app);
```

```java
// Application.attach
final void attach(Context context) {
    attachBaseContext(context);
    mLoadedApk = ContextImpl.getImpl(context).mPackageInfo;
}
```

这就是为什么"使用 Application 的 Context 必须写在 `attachBaseContext()` 的 `super()` 之后"——super 之前 `mBase` 还是 null。

### 9.4 Context 数量

**Context 数量 = Activity 实例数 + Service 实例数 + 1（Application）**

BroadcastReceiver 和 ContentProvider **不计入**（Receiver 复用 Application 的 Context；Provider 的 Context 是 `createPackageContext` 得到的另一个 ContextImpl，但通常不计入这个经典结论，`[补充]`：严格来说每次 `installProvider` 会为跨 APK 的 Provider 额外创建 `ContextImpl`，但数量级不影响结论）。

注意：Activity 是**按实例**计数的，同一 Activity 类被启动 3 次就有 3 个 ContextImpl；屏幕旋转重建还会 +1。这正是"Activity Context 容易泄漏"的根源——每个 Activity Context 都持有完整的 View 树与 Resources。

**结构真相**：多个 `ContextImpl` 内部的 `mPackageInfo`（即 `LoadedApk`）指向**同一个 PackageInfo 对象**。所以 **ContextImpl 是轻量壳，PackageInfo 才是重量类**（持有 ClassLoader、Resources、Application 等）——这也是"Context 个数虽多，但共享一份重量级状态"的原因。`ContextImpl` 在整个进程里有 **7 处**创建点：`PackageInfo.makeApplication()`、`performLaunchActivity()`、`handleCreateBackupAgent()`、`handleCreateService()`、`handleBindApplication()`（×2）、`attach()`（仅 system_server）。

远程数据类 → 客户端本地数据类的赋值：Application(`ApplicationInfo`→`AppBindData`)、Activity(`ActivityInfo`→`ActivityRecord`)、Service(`ServiceInfo`→`CreateServiceData`)，都走 `getPackageInfoNoCheck()` / `getPackageInfo()`。

### 9.5 各类 Context 能做的事

| 功能 | Application | Service | Activity | 说明 |
| --- | --- | --- | --- | --- |
| Start an Activity | NO¹ | NO¹ | **YES** | NO¹：可以但需要 `FLAG_ACTIVITY_NEW_TASK`，否则抛 `AndroidRuntimeException` |
| Show a Dialog | NO | NO | **YES** | 需要 `TYPE_APPLICATION` 窗口的合法 appToken；用 Application Context 会 `BadTokenException` |
| Layout Inflation | YES | YES | **YES** | 但只有 Activity 的 Context 带正确 theme，用 Application 会丢主题 |
| Start a Service | YES | YES | YES | Android 8+ 后台受限 |
| Bind to a Service | YES | YES | YES | |
| Send a Broadcast | YES | YES | YES | |
| Register BroadcastReceiver | YES | YES | YES | |
| Load Resource Values | YES | YES | YES | |

典型异常文本：

```
android.util.AndroidRuntimeException: Calling startActivity() from outside of an Activity
context requires the FLAG_ACTIVITY_NEW_TASK flag. Is this really what you want?
```

### 9.6 getApplicationContext 与 Activity.this 的区别与泄漏

| 维度 | `Activity.this` / `getBaseContext()` 链 | `getApplicationContext()` |
| --- | --- | --- |
| 类型 | `Activity`（ContextThemeWrapper 子类） | `Application`（实际是 `ContextImpl.getApplicationContext()` → `LoadedApk.getApplication()`） |
| 生命周期 | 与 Activity 一致（配置改变即销毁） | 与进程一致 |
| 是否带主题 | 是 | 否（用 Application Context inflate 会丢 theme，AppCompat 需手动 `setTheme`） |
| 持有多大对象 | 整个 View 树 + Window + Resources | 仅 Application 级别的全局对象 |
| 泄漏风险 | **高**：被静态变量/长生命周期对象持有 → 整个 Activity + View 树无法回收 | 低（但仍会拖长对象寿命，不是"绝对安全"） |

使用原则：
1. 长生命周期对象（单例、静态缓存、线程池任务）→ 用 `getApplicationContext()`。
2. 涉及 UI（Dialog、Toast 之外的 inflate、startActivity、startActivityForResult、权限请求、注册依赖生命周期的监听）→ 用 `Activity.this`。
3. `Toast` 用 Application Context 即可（系统窗口，不需要 appToken）。
4. 不要因为"怕泄漏"就在所有地方用 Application Context，会导致主题丢失与窗口 token 异常。

`getApplication()` 与 `getApplicationContext()` 的区别：
- 对 Activity/Service 两者返回值完全相同（除非厂商改过）。
- **只有 Activity 和 Service 有 `getApplication()` 方法**（返回 `Application` 强类型）；`getApplicationContext()` 是 `Context` 的抽象方法，返回类型也是 `Context`。
- BroadcastReceiver 在 `onReceive` 中无法用 `getApplication()`，只能 `getBaseContext().getApplicationContext()`。
- ContentProvider 用 `getContext().getApplicationContext()`，但当同一进程存在多个 APK、且第二个 APK 是被 Provider 拉起时，其 Application 可能未初始化，返回可能为 **null**，需要判空。

---

## 十、Fragment

### 10.1 Fragment 状态机

```java
static final int INVALID_STATE   = -1;  // 无效/null
static final int INITIALIZING    =  0;  // 正在初始化
static final int CREATED         =  1;  // onAttach + onCreate 完成
static final int ACTIVITY_CREATED=  2;  // onCreateView/onViewCreated/onActivityCreated 完成
static final int STOPPED         =  3;  // 已创建但未 start
static final int STARTED         =  4;  // onStart 完成
static final int RESUMED         =  5;  // onResume 完成
```

`FragmentManager.moveToState(f, newState, ...)` 是一个**贯穿式 switch（无 break）**，从当前状态一路 fallthrough 执行到目标状态，保证生命周期既不遗漏也不重复：

```java
void moveToState(Fragment f, int newState, int transit, int transitionStyle, boolean keepActive) {
    // 未添加或已 detach 的 Fragment 最高只能到 CREATED
    if ((!f.mAdded || f.mDetached) && newState > Fragment.CREATED) newState = Fragment.CREATED;
    // 正在被移除的 Fragment 不能再升到更高状态
    if (f.mRemoving && newState > f.mState) {
        if (f.mState == Fragment.INITIALIZING && f.isInBackStack()) newState = Fragment.CREATED;
        else newState = f.mState;
    }
    // 延迟 start 的 Fragment 最高只能到 STOPPED
    if (f.mDeferStart && f.mState < Fragment.STARTED && newState > Fragment.STOPPED)
        newState = Fragment.STOPPED;

    if (f.mState <= newState) {
        switch (f.mState) {
            case Fragment.INITIALIZING:
                // onAttach -> onAttachFragment -> performCreate(onCreate)
            case Fragment.CREATED:
                // ensureInflatedFragmentView -> performCreateView(onCreateView)
                // -> onViewCreated -> performActivityCreated(onActivityCreated)
            case Fragment.ACTIVITY_CREATED:
                // mState = STOPPED
            case Fragment.STOPPED:
                // performStart(onStart)
            case Fragment.STARTED:
                // performResume(onResume)
        }
    } else {
        switch (f.mState) {
            case Fragment.RESUMED:    // performPause(onPause)
            case Fragment.STARTED:    // performStop(onStop)
            case Fragment.STOPPED:
            case Fragment.ACTIVITY_CREATED:
                // saveFragmentViewState -> performDestroyView(onDestroyView) -> removeView
            case Fragment.CREATED:
                // performDestroy(onDestroy) -> performDetach(onDetach)
        }
    }
}
```

### 10.2 Activity / Fragment 生命周期对照时序（ASCII）

```
首次启动（Fragment 通过事务添加）
================================================
Activity   : onCreate(before super)
Activity   : onCreate(after super)  -> super 中 mFragments.dispatchCreate() 触发 Fragment 恢复
Fragment   : onAttach
Fragment   : onCreate
Fragment   : onCreateView
Fragment   : onViewCreated
Fragment   : onActivityCreated
Activity   : onStart(before super)
Fragment   : onStart
Activity   : onStart(after super)
Activity   : onResume(before super)
Activity   : onResume(after super)
Fragment   : onResume

销毁
================================================
Activity   : onPause(before super)
Fragment   : onPause
Activity   : onPause(after super)
Activity   : onStop(before super)
Fragment   : onStop
Activity   : onStop(after super)
Activity   : onDestroy(before super)
Fragment   : onDestroyView
Fragment   : onDestroy
Fragment   : onDetach
Activity   : onDestroy(after super)

重建（配置改变）
================================================
Activity   : onCreate(before super)      <- Fragment 在 super.onCreate 中被恢复！
Fragment   : onAttach
Activity   : onCreate(after super)
Fragment   : onCreate
Fragment   : onCreateView
Fragment   : onViewCreated
Fragment   : onActivityCreated
Activity   : onStart
Fragment   : onStart
Activity   : onResume
Fragment   : onResume
```

**关键结论**：Activity 重建时，Fragment 的恢复发生在 `super.onCreate()` 内部（`mFragments.restoreAllState` + `dispatchCreate`）。因此如果 Fragment 在 `onCreate` 中依赖 Activity 提供的对象（如 Dagger Component），**必须在 `super.onCreate()` 之前完成初始化**，否则拿到 null：

```java
@Override
protected void onCreate(@Nullable Bundle savedInstanceState) {
    initialize(savedInstanceState);   // ★ 必须在 super 之前
    super.onCreate(savedInstanceState);
    int layoutId = layoutId();
    setContentView(layoutId);
    setupView(savedInstanceState);
}
```

### 10.3 事务链路

```
getSupportFragmentManager()
  -> FragmentActivity -> FragmentController -> HostCallbacks -> FragmentManagerImpl
beginTransaction()
  -> new BackStackRecord(fragmentManager)
add/remove/replace/hide/show/attach/detach
  -> doAddOp() -> addOp(new Op(cmd, fragment))  -> mOps 队列
commit()
  -> BackStackRecord.commitInternal(allowStateLoss=false)
     +- if (!allowStateLoss) checkStateLoss()   ★ 状态检查在这里
     -> mManager.enqueueAction(this, allowStateLoss)
        -> mPendingActions.add(action)
        -> mHost.getHandler().post(mExecCommit)   ★ 异步！不是立即执行
           -> execPendingActions()
              -> generateOpsForPendingActions(mTmpRecords, mTmpIsPop)
              -> removeRedundantOperationsAndExecute()
                 +- executePostponedTransaction()
                 +- 按 mReorderingAllowed 切分为若干批次
                 -> executeOpsTogether(records, isPop, start, end)
                    +- record.expandOps(...)      ★ 优化：replace 展开成 remove+add
                    +- FragmentTransition.startTransitions(...)
                    -> executeOps(records, ...)
                       -> BackStackRecord.executeOps()
                          -> mManager.addFragment/removeFragment/... 逐个分发
                          -> mManager.moveToState(mCurState, true)  ★ 状态同步
```

```java
// FragmentManager.enqueueAction
public void enqueueAction(OpGenerator action, boolean allowStateLoss) {
    if (!allowStateLoss) {
        checkStateLoss();       // ★ 抛 "Can not perform this action after onSaveInstanceState"
    }
    synchronized (this) {
        mPendingActions.add(action);
        scheduleCommit();
    }
}

private void scheduleCommit() {
    synchronized (this) {
        mHost.getHandler().removeCallbacks(mExecCommit);
        mHost.getHandler().post(mExecCommit);   // 主线程 Handler 异步执行
    }
}
```

**事务是异步的**：`commit()` 只是把事务 post 到主线程队列。所以经典的坑——"判断 `isAdded()` 后再 commit 仍然出问题"——就是因为 post 出去的消息还没执行。需要立即执行用 `commitNow()`（注意 `commitNow` 不能配合 `addToBackStack`）。

`expandOps` 的优化逻辑（replace 展开）：

```java
case OP_REPLACE: {
    // 遍历已添加列表，把所有占用同一 containerId 的 Fragment 标记为 OP_REMOVE
    // 若目标 Fragment 已在 added 中，则整个 replace op 直接删除（优化）
    // 否则把本 op 的 cmd 从 OP_REPLACE 改成 OP_ADD
}
```

### 10.4 commit vs commitAllowingStateLoss

| 方法 | 是否检查状态 | 是否立即执行 | 能否入回退栈 | 风险 |
| --- | --- | --- | --- | --- |
| `commit()` | **是**（`checkStateLoss`） | 否（异步 post） | 能 | `onSaveInstanceState` 后调用抛 `IllegalStateException` |
| `commitAllowingStateLoss()` | 否 | 否（异步 post） | 能 | **状态丢失**：Activity 被系统回收重建时，这次事务的 Fragment 不会被恢复 |
| `commitNow()` | 是 | **是**（同步） | **不能**（会抛异常） | 同上，但同步 |
| `commitNowAllowingStateLoss()` | 否 | 是 | 不能 | 状态丢失 |

### 10.5 "Can not perform this action after onSaveInstanceState" 根因

```
java.lang.IllegalStateException: Can not perform this action after onSaveInstanceState
    at android.support.v4.app.FragmentManagerImpl.checkStateLoss(FragmentManager.java:1341)
    at android.support.v4.app.FragmentManagerImpl.enqueueAction(FragmentManager.java:1352)
    at android.support.v4.app.BackStackRecord.commitInternal(BackStackRecord.java:595)
    at android.support.v4.app.BackStackRecord.commit(BackStackRecord.java:574)
```

根因：Fragment 的状态保存**依托于宿主 Activity 的 `onSaveInstanceState`**。一旦 `onSaveInstanceState` 已执行（即状态快照已生成），此后再提交的事务就不会被写进这份快照，重建后这部分 Fragment 状态永久丢失。Android 选择直接抛异常来暴露问题。

时序对照（support library 行为随系统版本调整）：

| | Honeycomb 之前 | Honeycomb 之后 |
| --- | --- | --- |
| `onPause()` 后能否被杀 | NO | NO |
| `onStop()` 后能否被杀 | **YES** | NO |
| `onSaveInstanceState()` 保证在哪个方法前 | `onPause()` | `onStop()` |

| | Honeycomb 之前 | Honeycomb 之后 |
| --- | --- | --- |
| `commit()` 在 `onPause()` 之前 | OK | OK |
| `commit()` 在 `onPause()` ~ `onStop()` 之间 | **STATE LOSS** | OK |
| `commit()` 在 `onStop()` 之后 | EXCEPTION | EXCEPTION |

解决办法（按推荐度排序）：
1. 在 `onCreate()` 中提交事务（但注意重建场景下 Fragment 已在 `super.onCreate()` 中恢复，别重复添加）。
2. 在 `FragmentActivity#onResumeFragments()` 或 `Activity#onPostResume()` 中提交——这两个回调在状态保存窗口之外。
3. 避免在异步回调（网络回包、RxJava 订阅）中直接 commit；改用 ViewModel + LiveData 驱动 UI，或在回调里只更新数据，由生命周期感知的观察者执行事务。
4. `onActivityResult()` 中提交需特别小心（Android 4.x 上 `onActivityResult` 可能在 `onSaveInstanceState` 之后），推荐模式：

```java
private boolean mReturningWithResult = false;

@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    super.onActivityResult(requestCode, resultCode, data);
    mReturningWithResult = true;
}

@Override
protected void onPostResume() {
    super.onPostResume();
    if (mReturningWithResult) {
        // 在这里安全提交事务
    }
    mReturningWithResult = false;
}
```

5. 万不得已用 `commitAllowingStateLoss()`；但要知道这是"接受状态丢失"，不是"修好问题"。

### 10.6 Fragment 的状态保存方式

| 方式 | 存活范围 | 现状 | 说明 |
| --- | --- | --- | --- |
| `onSaveInstanceState(Bundle)` | 配置改变 + Activity 重建 + 进程死亡 | 推荐（轻量 UI 状态） | Fragment 自身的 Bundle，由 FragmentManager 统一收集进 Activity 的 `FRAGMENTS_TAG` |
| View 自身的 `onSaveInstanceState` | 同上 | 自动 | 需要有 id 的 View；`mView.setSaveFromParentEnabled(false)` 之后由 FragmentManager 通过 `saveFragmentViewState` 单独存 `mSavedViewState` |
| `setRetainInstance(true)` | 配置改变（relaunch 路径） | **已废弃** | 通过 `FragmentManagerImpl.retainNonConfig()` 收集进 `NonConfigurationInstances.fragments`；会导致 Fragment 不执行 `onDestroy`，容易泄漏 Activity |
| `ViewModel` | 配置改变 + Activity 重建 | 推荐 | Fragment 作用域或 Activity 作用域共享；配 `SavedStateHandle` 可抗进程死亡 |
| `onRetainCustomNonConfigurationInstance` | — | 已废弃 | 同 setRetainInstance 的问题 |

`setRetainInstance` 被废弃的深层原因 `[补充]`：
1. 它跳过了 `onDestroy`，Fragment 实例跨越了两个 Activity 实例，**极易持有旧 Activity 引用导致泄漏**。
2. 与 `ViewModel` 功能重叠，而 ViewModel 有清晰的 `ViewModelStore` 生命周期语义。
3. 只覆盖"配置改变"一种场景，对"Activity 重建/进程死亡"无效，容易被误用。
4. 它破坏了 Fragment 生命周期的可预测性，官方在 AndroidX Fragment 1.3 起标记废弃（实际 deprecation 在更晚版本落实）。

### 10.7 Fragment 中 startActivityForResult 的 requestCode 编码

Fragment 没有自己的 result 分发机制，它需要借助宿主 Activity。AndroidX 的实现把「Fragment 索引」编码进 requestCode 的高 16 位：

```java
// FragmentActivity.startActivityFromFragment
int requestIndex = allocateRequestIndex(fragment);   // 0..0xFFFF，映射到 fragment.mWho
ActivityCompat.startActivityForResult(
        this, intent, ((requestIndex + 1) << 16) + (requestCode & 0xffff), options);
```

```java
// FragmentActivity.onActivityResult
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    mFragments.noteStateNotSaved();
    int requestIndex = requestCode >> 16;
    if (requestIndex != 0) {                  // 非 0 说明是 Fragment 发起的
        requestIndex--;                       // 因为发送时做了 (index + 1)
        String who = mPendingFragmentActivityResults.get(requestIndex);
        mPendingFragmentActivityResults.remove(requestIndex);
        Fragment targetFragment = mFragments.findFragmentByWho(who);
        if (targetFragment != null) {
            targetFragment.onActivityResult(requestCode & 0xffff, resultCode, data);  // 还原低 16 位
        }
        return;
    }
    super.onActivityResult(requestCode, resultCode, data);
}
```

推论：**Fragment 中使用的 requestCode 只能用低 16 位**，`checkForValidRequestCode` 会校验 `(requestCode & 0xffff0000) != 0` 就抛 `IllegalArgumentException: Can only use lower 16 bits for requestCode`。

现代替代：使用 `Activity Result API`（`registerForActivityResult`），它由 `ActivityResultRegistry` 管理，自动处理生命周期与重建，不再依赖 requestCode 编码技巧。嵌套 Fragment 也通过 `FragmentResultListener`（`setFragmentResultListener` / `setFragmentResult`）解耦通信。

### 10.8 AndroidX Fragment 1.x 的新状态管理器 `[补充]`

AndroidX Fragment 1.3.0 起引入了 `FragmentStateManager`（新状态管理器），通过 `FragmentManager.enableNewStateManager(true)`（1.5+ 已成为默认且 API 移除）切换：

| 维度 | 旧 FragmentManagerImpl | 新 FragmentStateManager |
| --- | --- | --- |
| 状态机实现 | `moveToState` 一个巨型 switch fallthrough，逻辑集中在 FragmentManager | 每个 Fragment 对应一个 `FragmentStateManager`，`moveToExpectedState()` 驱动各自状态 |
| 状态定义 | Fragment 内的 int 常量（INITIALIZING..RESUMED） | `FragmentStateManager` 内的 `FragmentState`（`ATTACHED/CREATED/VIEW_CREATED/AWAITING_EXIT_EFFECTS/ACTIVITY_CREATED/STARTED/RESUMED` 等），区分「Fragment 状态」与「View 状态」 |
| 视图生命周期 | 视图销毁与 Fragment 销毁耦合 | 引入 **`VIEW_CREATED` 与 Fragment 状态分离**，`onDestroyView` 后 Fragment 仍可保持 CREATED（View 销毁 ≠ Fragment 销毁） |
| 特殊效果（SpecialEffects） | 用 `animatingAway` + `setStateAfterAnimating` hack 处理动画期间的中间态 | 引入 `SpecialEffectsController`，把动画/转场作为"效果"编排，解决「动画期间状态不一致」的老 crash |
| 回退栈 | `BackStackRecord` 手动管理 | 回退栈改为 `FragmentTransaction` 列表，`popBackStack` 语义更清晰 |
| 好处 | — | 修复了大量 "Fragment 状态不同步" 相关 crash；支持 `setMaxLifecycle`、`postponed` 事务、`Fragment Result API` |

**核心变化一句话**：Fragment 的生命周期被拆成了「Fragment 自身状态」和「View 状态」两条线，`onDestroyView()` 之后 Fragment 对象仍然存在（保留 ViewModel、savedState），只是 View 被销毁。这也是为什么在 Fragment 中持有 binding 引用必须手动置 null 的原因（虽然 Fragment 还在，但 View 已经没了，继续持有会泄漏 View）。

### 10.9 回退栈与常见坑

| 坑 | 现象 | 解决 |
| --- | --- | --- |
| `commit()` 后 `isAdded()` 仍为 false | 事务是 post 到主线程队列的，还没执行 | 用 `commitNow()`，或把逻辑放到 `runOnCommit` 回调 |
| `Fragment not attached to Activity` | `getActivity()` 返回 null，或 `startActivityForResult` 时 `mHost == null` | 用 `requireContext()` 明确失败；在 `onAttach` 之后再操作；或用 `viewLifecycleOwner` 作用域 |
| `No view found for id ... for fragment` | `containerId` 找不到对应 ViewGroup | 检查布局 id 与 `setContentView` 是否匹配、是否在正确时机提交 |
| `commit already called` | 同一个 `BackStackRecord` 被 commit 两次 | 每次都重新 `beginTransaction()` |
| 重复添加（重建后 Fragment 重叠） | Activity 重建时 `super.onCreate()` 已恢复 Fragment，又在 `onCreate` 里 add 一次 | 用 `if (savedInstanceState == null)` 包裹首次添加逻辑 |
| `FragmentManager is already executing transactions` | 在 `onResume` 等执行中同步提交 | 用 `commitAllowingStateLoss` 或延后到 `onPostResume` |
| View 泄漏 | Fragment 重建但 binding 未清空 | `onDestroyView` 中 `_binding = null` |

---

## 十一、常见坑与排查手段

| 现象 | 根因 | 排查/解决 |
| --- | --- | --- |
| `TransactionTooLargeException` | Intent / Bundle / Binder 事务超过 **1MB**（事务缓冲区是整个进程共享的，不是单次 1MB；`[补充]` 上限为 `Binder` 的 1MB，实际并发会更低） | 大图走文件/ContentProvider 传 URI；分页；用 `ViewModel` 或单例暂存 |
| `BadTokenException: Unable to add window` | 用非 Activity Context 弹 Dialog；或 Activity 已 finish 后弹窗 | 用 Activity Context；弹窗前判断 `isFinishing()/isDestroyed()` |
| `Calling startActivity() from outside of an Activity context` | Application/Service Context 启动 Activity 未加 `FLAG_ACTIVITY_NEW_TASK` | 加 Flag；Android 10/12 还需注意后台启动限制 |
| Service 5 秒 ANR | `startForegroundService()` 后未及时 `startForeground()` | `onCreate` 首行就调用 |
| 广播收不到（Android 8+） | 隐式广播静态注册被禁 | 改动态注册 / 显式 Intent（setPackage） |
| `Can not perform this action after onSaveInstanceState` | `onSaveInstanceState` 后提交事务 | 见 10.5 |
| 静态变量"莫名变 null" | 进程被杀后重建，静态变量重置 | 用 Bundle / SavedStateHandle / 持久化 |
| Activity 泄漏 | 静态变量、单例、Handler 延迟消息、内部类持有 Activity Context | LeakCanary；`onDestroy` 解注册；用 `ApplicationContext` |
| `Activity has leaked IntentReceiver` | 动态广播未 `unregisterReceiver` | 在对称生命周期中解注册 |
| 屏幕旋转后 Fragment 重叠 | 见 10.9 | `savedInstanceState == null` 判断 |
| 多进程 Application 多次 onCreate | 每个进程一个 Application 实例 | 按进程名区分初始化 |

---

## 十二、基础原理补遗：Intent 六属性 / Service 返回值 / AIDL / AsyncTask

> 本节补全四大组件的入门级但仍成立的基础原理：Intent 的六个属性与隐式匹配规则、`onStartCommand` 四个返回值的语义、AIDL 的 Stub/Proxy 骨架、ContentProvider 的 UriMatcher 与 MIME，以及已废弃但面试仍会问的 AsyncTask 全貌。

### 12.1 Intent 的六个属性与隐式匹配规则

| 属性 | 作用 | 示例 |
| --- | --- | --- |
| Component | 指定目标组件（显式 Intent） | `new Intent(this, DetailActivity.class)` |
| Action | 要执行的动作（隐式 Intent 的核心） | `ACTION_VIEW`、`ACTION_SEND`、`ACTION_DIAL` |
| Category | 附加类别，通常必须含 `CATEGORY_DEFAULT` | `Intent.CATEGORY_DEFAULT` |
| Data | 操作的数据 URI | `Uri.parse("tel:10086")`、`"http://..."` |
| Type | 数据 MIME 类型 | `"image/*"`、`"text/plain"` |
| Flag | 启动行为标志（见 4.3） | `FLAG_ACTIVITY_NEW_TASK`、`FLAG_ACTIVITY_CLEAR_TOP` |

**隐式 Intent 匹配三要素**：Action、Category、Data/Type 三者必须**同时**匹配 `<intent-filter>` 才算命中。
- **Action**：Intent 的 Action 必须与 filter 中声明的某个 Action 相同；filter 若声明了 Action 而 Intent 没带，则匹配失败。
- **Category**：Intent 里的**每个** Category 都必须被 filter 包含（Intent 可以不带 Category；但 filter 若想被隐式匹配，通常必须声明 `CATEGORY_DEFAULT`，否则 `startActivity`/`startService` 不会命中）。
- **Data / Type**：URI 的 scheme/host/path 与 MIME 类型都要对得上；Data 与 Type 互相排斥（setType 会清掉 Data，setData 会清掉 Type，二者都设用 `setDataAndType`）。

一个 Activity 可挂多个 `<intent-filter>`；多个组件同时命中时系统弹选择器。启动前可用 `PackageManager.resolveActivity(intent, 0)` / `intent.resolveActivity(pm)` 先查有没有匹配目标，避免 `ActivityNotFoundException`。

```kotlin
// 显式：应用内部跳转
startActivity(Intent(this, DetailActivity::class.java).apply { putExtra("id", 1) })
// 隐式：让系统挑一个能看网页/打电话的 App
startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://example.com")))
startActivity(Intent(Intent.ACTION_DIAL, Uri.parse("tel:10086")))
```

### 12.2 `onStartCommand` 四个返回值的语义

启动式 Service 被杀后是否重建，由 `onStartCommand` 的返回值决定（这是入门书反复强调、但很多人记不全的点）：

| 返回值 | 被杀后行为 | 适用 |
| --- | --- | --- |
| `START_STICKY` | 重建 Service，但**不**重投最后那个 Intent（`intent` 参数为 null） | 自己跑着就行、不依赖Intent参数的长驻服务（音乐播放） |
| `START_NOT_STICKY` | **不**重建 | 任务可被丢弃、下次 `startService` 再来即可（主动触发的短任务） |
| `START_REDELIVER_INTENT` | 重建 Service，**并重投**最后那个 Intent（保证任务不漏） | 任务必须完成、不能丢（下载、上报） |
| `START_STICKY_COMPATIBILITY` | `START_STICKY` 的兼容版，不保证一定重建 | 一般不用 |

> 启动式与绑定式混用：既 `startService` 又 `bindService` 时，必须**同时** `stopService`/`stopSelf` 且**全部客户端解绑**，Service 才会销毁。`onUnbind` 返回 true 表示希望后续重新绑定时收到 `onRebind`。

### 12.3 AIDL 的 Stub / Proxy 骨架

跨进程通信的本质：定义 `.aidl` 接口 → 编译器生成抽象类 `Stub`（实现端，继承 `Binder` 并实现接口）与内部类 `Proxy`（客户端代理）。

```
  服务端                                    客户端
  ========================                  ========================
  onBind() 返回 =  new IMyAidl.Stub(){        bindService() 拿到 IBinder ibinder
      @Override public int add(int a,int b)      ↑ 其实是 Stub 的代理
      { return a+b; }                          
  }                                           IMyAidl.Stub.asInterface(ibinder)
                                               → 本地返回 Stub 本身；跨进程返回 Proxy
                                             .add(1,2)  → transact() 走 Binder 到服务端
```

- `Stub.asInterface(ibinder)`：若双方同进程直接返回 `Stub` 本身（无代理开销）；跨进程则包装成 `Proxy`。
- `Proxy.add()` 内部调 `mRemote.transact(Stub.TRANSACTION_add, data, reply, 0)`，同步阻塞等待服务端返回。
- 服务端 `Stub.onTransact()` 按 code 分发到真正的实现，再把结果写回 reply Parcel。
- 权限控制：`<service android:permission="...">` 限制只有声明对应权限的应用可绑定；细粒度可用 `checkCallingPermission()`。

> 本地（同进程）Service 通信不必走 AIDL：直接在 `onBind` 返回一个 `Binder` 子类，客户端在 `onServiceConnected` 里强转 `((MyBinder) service).getService()` 拿 Service 实例即可。

### 12.4 ContentProvider 最小骨架：UriMatcher + getType

```java
public class MyProvider extends ContentProvider {
    private static final int USER = 1, USER_ID = 2;
    private static final UriMatcher MATCHER = new UriMatcher(UriMatcher.NO_MATCH);
    static {
        MATCHER.addURI("com.example.demo.provider", "user",   USER);      // 集合
        MATCHER.addURI("com.example.demo.provider", "user/#", USER_ID);    // 单条（#=数字 id）
    }
    @Override public boolean onCreate() { return true; }
    @Override public Cursor query(Uri uri, String[] p, String s, String[] a, String o) {
        switch (MATCHER.match(uri)) {        // 用 UriMatcher 分发不同 URI
            case USER:   /* 查集合 */ break;
            case USER_ID:/* 查单条 */ break;
            default: throw new IllegalArgumentException("Unknown URI: " + uri);
        }
    }
    // getType 返回 MIME：集合用 vnd.android.cursor.dir/，单条用 vnd.android.cursor.item/
    @Override public String getType(Uri uri) {
        return MATCHER.match(uri) == USER
            ? "vnd.android.cursor.dir/vnd.demo.user"
            : "vnd.android.cursor.item/vnd.demo.user";
    }
}
```

- URI 形态固定为 `content://authority/path/id`；`authorities` 必须在 Manifest 全局唯一（通常用包名前缀）。
- 客户端永远不直接拿 Provider，一律经 `ContentResolver`（`getContentResolver().query/insert/update/delete`）。
- `getType()` 返回的 MIME 前缀规范：**集合** `vnd.android.cursor.dir/...`，**单条** `vnd.android.cursor.item/...`。

### 12.5 数据传递：Parcelable vs Serializable 与 Activity 间回传结果

**回传结果三件套**（`startActivityForResult` 时代的经典流程，现代已被 Activity Result API 取代，但原理要懂）：

```kotlin
// A 启动 B 并等结果
startActivityForResult(Intent(this, B::class.java).putExtra("req", 1), REQUEST_CODE)
// B 处理完后 setResult(RESULT_OK, data) 再 finish()
setResult(Activity.RESULT_OK, Intent().putExtra("result", "ok")); finish()
// A 在回调里按 requestCode/resultCode 分发
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    if (requestCode == REQUEST_CODE && resultCode == Activity.RESULT_OK) { /* data.getStringExtra(...) */ }
}
```

**复杂对象传递**：`Intent.putExtra` 只能放基本类型 / `Serializable` / `Parcelable`。

| 方式 | 本质 | 性能 | 适用 |
| --- | --- | --- | --- |
| `Serializable` | 反射序列化，整对象递归写盘 | 慢、产生大量临时对象、易 GC | 简单对象、跨语言/持久化 |
| `Parcelable` | 手动按序读写 Parcel（Android 专用内存序列化） | 快、无反射、专为 Binder 设计 | **Intent 传参首选** |

```kotlin
@Parcelize data class User(val id: Long, val name: String) : Parcelable
// putExtra("user", user)；取：intent.getParcelableExtra("user")
```

> 现代替代：`startActivityForResult`/`onActivityResult` 已废弃，用 `registerForActivityResult(ActivityResultContracts.StartActivityForResult()) { ... }`；Fragment 间用 `FragmentResult`。

### 12.6 AsyncTask 全解（已废弃，API 30 起，但面试仍会问为什么）

AsyncTask 是「后台线程做耗时、主线书更新 UI」的早期封装。

**三个泛型参数 + 四个回调**：

```
AsyncTask<Params, Progress, Result>
  onPreExecute()                      // 主线程：任务开始前（显示进度条）
  doInBackground(Params...): Result   // 后台线程：真正干活
  onProgressUpdate(Progress...)       // 主线程：publishProgress() 后回调，刷新进度
  onPostExecute(Result)               // 主线程：doInBackground 返回后回调
```

**三条硬性约束**：
1. 必须在**主线程**创建实例并调用 `execute()`；
2. 一个实例**只能 execute 一次**，第二次抛异常；
3. `execute()` 默认是**串行**的（`SERIAL_EXECUTOR`，任务排队一个接一个跑）；要并行必须 `executeOnExecutor(THREAD_POOL_EXECUTOR, params)`。

**三个硬伤（为什么废弃）**：
1. **不是生命周期感知**：非静态内部类隐式持有外部 Activity，`doInBackground` 执行期间 Activity 可能已因旋转销毁，`onPostExecute` 打回已销毁的 Activity → 内存泄漏 / 崩溃。
2. **行为反直觉**：`execute()` 串行而非并行，很多人误以为它默认并行。
3. **异常与取消语义薄弱**：`onCancelled` 与 `onPostExecute` 的竞争条件难推理。

**现代替代**：短期并发用 Kotlin 协程（`viewModelScope`/`lifecycleScope`，宿主销毁自动取消）；需保证执行的后台任务（上传、同步）用 `WorkManager`；纯 CPU 密集用 `ExecutorService`。

> 跨线程更新 UI 的四种老手段本质都一样：`runOnUiThread()`、`View.post()`、`Handler.sendMessage/post`、AsyncTask 的 `onPostExecute`——都是把切回主线程的动作投递到主线程 Looper 的消息队列。

---

## 面试宝典

### Q1：完整说一下从 `startActivity()` 到 `onCreate()` 的全流程。

**答**：分三阶段。

**（1）客户端发起**：`Activity.startActivityForResult()` → `Instrumentation.execStartActivity()`。Instrumentation 负责 `intent.prepareToLeaveProcess()`、调用 `ActivityTaskManager.getService().startActivity()`，并对返回的错误码做 `checkStartActivityResult` 翻译（如 `ActivityNotFoundException`）。

**（2）AMS 调度**：`ActivityTaskManagerService.startActivity()` → `ActivityStarter.execute()` → `startActivityInner()`。内部：①`computeTargetTask()` 决定目标 Task（结合 launchMode、taskAffinity、Intent Flag）；②`getReusableIntentActivity()` 判断是否复用，命中则走 `deliverNewIntent` → `onNewIntent`；③新建 `ActivityRecord` 并入栈；④`RootWindowContainer.resumeFocusedStacksTopActivities()`；⑤先 `startPausingLocked()` 暂停当前栈顶，**必须等客户端 `activityPaused()` 回调**才能继续；⑥`ActivityStackSupervisor.realStartActivityLocked()` 组装 `ClientTransaction` 发往客户端。

**（3）客户端落地**：`ApplicationThread.scheduleTransaction()` → `ActivityThread` 发 `EXECUTE_TRANSACTION` → `TransactionExecutor.execute()` → `executeCallbacks()` → `executeLifecycleState()` → `cycleToPath()` 补齐中间状态 → `LaunchActivityItem.execute()` → `handleLaunchActivity()` → `performLaunchActivity()`：创建 `ContextImpl`（`createBaseContextForActivity`）→ `Instrumentation.newActivity()` 反射创建 → `makeApplication()` 保证 Application 已存在 → `activity.attach()`（建 PhoneWindow、注入 token/Application/Instrumentation）→ `callActivityOnCreate()`。之后 `ResumeActivityItem` → `handleResumeActivity()` → `wm.addView(decor)` → 真正可见。

**版本差异**：Android 9 之前是 `scheduleLaunchActivity`/`scheduleResumeActivity`/`schedulePauseActivity` 等多个独立 Binder 调用，客户端由 `H.handleMessage` 分发；Android 9 起改为 `ClientTransaction` + `ClientTransactionItem`（`LaunchActivityItem` 等）+ `TransactionExecutor` 统一编排，减少 Binder 次数并保证一组生命周期的原子性。

### Q2：`onPause()` 为什么不能做耗时操作？

**答**：AMS 的调度是严格串行的。`ActivityStack.resumeTopActivityInnerLocked()` 会先调用 `startPausingLocked()` 让当前栈顶 Activity 暂停，AMS 必须收到客户端 `activityPaused(token)` 的 Binder 回调后，才会执行 `realStartActivityLocked()` 启动下一个 Activity。`onPause()` 的耗时 1:1 叠加到下一个 Activity 的启动耗时上，直接造成页面跳转卡顿。重活应该放到 `onStop()`（此时新页面已经显示），或者异步化。特别是在 Android 10 之前，`onSaveInstanceState` 可能在 `onPause` 前被调用，序列化大数据同样会卡住跳转。

### Q3：`onStart/onStop` 与 `onResume/onPause` 的本质区别是什么？

**答**：`onStart/onStop` 是**可见性**边界——`onStart` 时 DecorView 已被添加到 WMS、窗口存在但可能没有焦点；`onStop` 时 Activity 被完全遮挡（被全屏 Activity 覆盖、按 Home、锁屏后一段时间）。`onResume/onPause` 是**前台与焦点**边界——`onResume` 后 Activity 位于栈顶、可交互、获得输入焦点；被 Dialog 风格的 Activity、透明 Activity 部分遮挡，或下拉通知栏、来电悬浮窗时，只会走 `onPause` 不会走 `onStop`。实践上：`onStart/onStop` 适合注册/注销监听、启停动画与数据刷新；`onResume/onPause` 适合申请/释放独占资源（相机、传感器、音频焦点）。

### Q4：四种启动模式的区别与典型场景？`taskAffinity` 什么时候生效？

**答**：

- **standard**：每次新建实例，进入启动它的那个 Activity 所在的 Task。用 Application/Service Context 启动必须加 `FLAG_ACTIVITY_NEW_TASK`。场景：绝大多数普通页面。
- **singleTop**：仅当目标不在栈顶时新建；在栈顶则复用并回调 `onNewIntent()`。场景：通知栏点击进入详情页、搜索结果页，防止连点开多个。
- **singleTask**：栈内不存在才新建；存在则复用、回调 `onNewIntent()`，并**清空其上所有 Activity**。场景：App 首页、浏览器主页、登录页。
- **singleInstance**：全局唯一，独占一个 Task。场景：闹钟提醒、来电界面。

`taskAffinity` 生效条件：①对 `standard`/`singleTop` **完全无效**；②配合 `singleTask` 或 `FLAG_ACTIVITY_NEW_TASK` 时决定进入哪个 Task；③配合 `allowTaskReparenting=true` 时允许 Activity 在同 affinity 的 Task 之间迁移。注意：**一个 Task 的 affinity 由其根 Activity 决定**。

### Q5：`FLAG_ACTIVITY_CLEAR_TOP` 与 `FLAG_ACTIVITY_NEW_TASK` 配合时，目标 Activity 是复用还是重建？

**答**：取决于目标 Activity 的 launchMode 与是否同时加了 `FLAG_ACTIVITY_SINGLE_TOP`。若目标是 `standard` 且未加 `SINGLE_TOP`，则其上所有 Activity 出栈后，**目标自身也会被销毁重建**（走 `onCreate`，不走 `onNewIntent`）；若目标声明了非 standard 的 launchMode，或 Intent 里加了 `FLAG_ACTIVITY_SINGLE_TOP`，则目标复用并走 `onNewIntent()`。这是面试里最容易答错的一点。

### Q6：Android 12 对后台启动 Activity 有什么限制？如何正确实现"后台拉起页面"？

**答**：Android 10 起对后台启动 Activity 开始限制，Android 12（API 31）大幅收紧：除少数豁免场景外，应用在后台时启动 Activity 会被系统直接拦截，Logcat 打 `Background activity start [callingPackage: ...]`。豁免场景包括：通过通知的 `PendingIntent` 触发、系统闹钟/电话场景、具备 `SYSTEM_ALERT_WINDOW` 权限、部分系统角色的应用等。正确做法是**发通知 + `PendingIntent.getActivity()`**，由用户点击触发跳转。直接 `context.startActivity()`、或在 `onReceive()` 里 startActivity、或在后台回调里拉起页面，在 Android 12+ 都会失败。

### Q7：`ContentProvider.onCreate()` 与 `Application.onCreate()` 谁先执行？为什么？

**答**：`ContentProvider.onCreate()` 更早。在 `ActivityThread.handleBindApplication()` 中，顺序是：`LoadedApk` → `Instrumentation` → `makeApplication()`（创建 Application 对象并 `attach()`）→ **`installContentProviders(app, data.providers)`**（内部反射创建 Provider 并调用 `attachInfo()` → `onCreate()`）→ `Instrumentation.callApplicationOnCreate(app)`（即 `Application.onCreate()`）。这正是 App Startup（`androidx.startup.InitializationProvider`）能实现"无侵入初始化"的原理。推论：在 `ContentProvider.onCreate()` 里拿不到尚未初始化的 Application 全局状态，因为 `Application.onCreate()` 还没跑。

### Q8：`startService` 和 `bindService` 的生命周期与使用场景差异？混合使用怎么停？

**答**：

| | startService | bindService |
| --- | --- | --- |
| 生命周期 | `onCreate`→`onStartCommand`(多次)→`onDestroy` | `onCreate`→`onBind`(一次)→`onUnbind`→`onDestroy` |
| 停止 | `stopService()`/`stopSelf()` | 所有 client `unbindService()` |
| 调用方退出 | Service 继续跑 | Service 随之销毁 |
| 拿 Binder | 不能 | 能 |

混合使用（既 `startService` 又 `bindService`）时，必须**先 `unbindService` 再 `stopService`**，未解绑前 `stopService` 无法真正停止 Service。另外注意：多次 `bindService` 只会触发一次 `onBind`（后续复用同一 IBinder）；`unbindService` 重复调用会抛 `IllegalArgumentException: Service not registered`；`onServiceDisconnected()` 只在 Service 所在进程被异常杀掉时回调，正常解绑不会触发。

### Q9：`bindService` 是同步拿到 Binder 的吗？跨进程怎么传 `ServiceConnection`？

**答**：不是同步的。`ServiceConnection` 是普通 Java 接口，无法跨进程传递。客户端在 `ContextImpl.bindServiceCommon()` 中通过 `LoadedApk.getServiceDispatcher(conn, outerContext, handler, flags)` 把它包装成 `ServiceDispatcher`，再取其内部类 `InnerConnection`（`extends IServiceConnection.Stub`，内部用 `WeakReference` 持有 Dispatcher）作为 Binder 传给 AMS。AMS 在服务端 `publishService()` 后回调 `IServiceConnection.connected()`，客户端 `ServiceDispatcher.connected()` 再通过 `mActivityThread.post(new RunConnection(...))` 切回主线程，最终调用 `onServiceConnected()`。所以回调一定在主线程，且一定是异步的。

补充：`IServiceConnection` 的缓存 key 是 **Context + ServiceConnection**，不同 Context 传同一个 `ServiceConnection` 实例会得到不同的 Dispatcher。

### Q10：前台服务在 Android 8/12 上有哪些限制？5 秒限制是怎么回事？

**答**：

- Android 8（API 26）：后台服务限制，应用处于后台时 `startService()` 抛 `IllegalStateException`；改用 `startForegroundService()`。
- `startForegroundService()` 后必须在 **5 秒内**调用 `Service.startForeground(id, notification)`，否则系统强制停止 Service 并报 ANR。
- Android 9：前台服务需声明 `FOREGROUND_SERVICE` 权限（普通权限，自动授予）。
- Android 12（API 31）：禁止从后台启动前台服务，违者抛 `ForegroundServiceStartNotAllowedException`；豁免包括用户可见的 PendingIntent、地理围栏/活动识别、Boot completed 等。替代方案是 `WorkManager.setExpedited()`。
- Android 14（API 34）：必须声明 `android:foregroundServiceType` 并按类型申请权限。

### Q11：`IntentService` 为什么被弃用？替代方案是什么？

**答**：三个原因：① Android 8 的后台服务限制使"靠 `startService` 驱动的后台服务"在后台起不来或很快被杀；② 无法表达约束（仅充电、仅联网）与持久化重试；③ 基于 `HandlerThread` 的串行模型粒度太粗，无法取消单个任务、无法并行、无法感知进程生命周期。它的实现是 `onCreate` 里起一个 `HandlerThread`，`onStartCommand` 把 Intent 转成 Message 投递，`ServiceHandler.handleMessage` 里 `onHandleIntent()` 后 `stopSelf(msg.arg1)`（带 startId 的 stopSelf 会等队列清空才真正停止）。替代：可延迟/需约束的用 `WorkManager`；需立即执行的短任务用 `setExpedited()` 或前台服务；页面级任务用 `viewModelScope`/`lifecycleScope`。

### Q12：静态注册广播和动态注册广播的分发有什么区别？Android 8 有什么限制？

**答**：

| | 静态注册 | 动态注册 |
| --- | --- | --- |
| 注册时机 | 安装/系统启动时由 PMS 解析 | 运行时 `registerReceiver()` 走 AMS |
| 进程未启动 | 会被拉起 | 收不到 |
| 分发方式 | **一律串行** | 普通广播**并行**，有序广播串行 |
| 生命周期 | 随应用/系统 | 随注册 Context，需手动解注册 |

分发流程集中在 `BroadcastQueue.processNextBroadcastLocked()`：先并行分发 `mParallelBroadcasts`（只有动态普通广播），再串行分发 `mOrderedBroadcasts`。串行的关键在 `deliverToRegisteredReceiverLocked()` 里把 `BroadcastRecord.state` 置为 `CALL_DONE_RECEIVE`，客户端 `onReceive()` 结束后 `PendingResult.finish()` → `am.finishReceiver()` → `finishReceiverLocked()` 返回 true → 继续下一个。有序广播超时判定为 `now > dispatchTime + 2 * TIMEOUT * numReceivers`（前台队列 10s / 后台 60s），超时会触发 ANR 并强制推进。

Android 8 起**绝大多数隐式广播禁止静态注册**（豁免：BOOT_COMPLETED、MY_PACKAGE_REPLACED、TIMEZONE_CHANGED、LOCALE_CHANGED、SMS/电话等）。应对：动态注册，或发送时 `intent.setPackage()` 变成显式广播。

### Q13：`abortBroadcast()` 的原理？对普通广播有效吗？

**答**：`abortBroadcast()` 会设置 `BroadcastReceiver.PendingResult.mAbortBroadcast = true`。`onReceive()` 结束后 `finish()` → `sendFinished(mgr)` → `AMS.finishReceiver(..., resultAbort, ...)`，AMS 把 `BroadcastRecord.resultAbort` 置位；下一次 `processNextBroadcastLocked()` 检测到 `r.resultAbort` 就终止后续分发。**它只对有序广播有效**——因为只有有序广播是串行分发的，才有"后续接收者"这个概念；对普通（并行）广播调用无效，Logcat 会给出警告。

### Q14：Context 的继承体系？一个应用有多少个 Context？为什么 Dialog 必须用 Activity 的 Context？

**答**：

- `Context` 是抽象类，实现分两支：`ContextImpl`（真正实现，非 public）与 `ContextWrapper`（装饰者，持有 `mBase`）。`ContextWrapper` 的子类有 `Application`、`Service`、`ContextThemeWrapper`；`Activity` 继承 `ContextThemeWrapper`（因为有主题/UI 需求）。`mBase` 通过 `attachBaseContext()` 注入，只能调用一次，第二次抛 `IllegalStateException("Base context already set")`。
- **Context 数量 = Activity 实例数 + Service 实例数 + 1（Application）**。Receiver 不创建 ContextImpl（复用 Application 的 base context 的 `ReceiverRestrictedContext`）。
- Dialog 需要 `TYPE_APPLICATION` 类型的窗口，WMS 校验 `WindowManager.LayoutParams.token` 必须是合法的 appToken（即 `ActivityRecord` 的 IBinder）。Application/Service 的 `Window.mAppToken` 为 null，因此抛 `BadTokenException: Unable to add window -- token null is not valid`。

### Q15：`getApplication()` 与 `getApplicationContext()` 的区别？为什么 Application Context 会导致内存泄漏？

**答**：对 Activity/Service 两者返回值是同一个 `Application` 对象；区别在**方法归属与返回类型**：`getApplication()` 只在 Activity/Service 中存在、返回 `Application` 强类型；`getApplicationContext()` 是 `Context` 的抽象方法、返回 `Context`。BroadcastReceiver 里只能用 `getBaseContext().getApplicationContext()`；ContentProvider 用 `getContext().getApplicationContext()`，但多 APK 场景下可能返回 null，需要判空。

泄漏原因：Activity 的 Context 持有整棵 View 树、PhoneWindow、Resources 以及 `ActivityRecord` 引用链。若被静态变量、单例、线程、Handler 延迟消息等长生命周期对象持有，Activity 销毁后整条引用链都无法回收，一次泄漏就是几 MB。Application Context 生命周期与进程一致，不会因配置改变而"过期"，所以适合被长生命周期对象持有。但注意它也不是绝对安全——它同样会拖长对象寿命，且**丢失主题**，涉及 UI 的地方不能滥用。

### Q16：`onSaveInstanceState` 与 ViewModel 的分工？进程被杀后 ViewModel 还在吗？

**答**：

- `onSaveInstanceState`：把状态**序列化**进 Bundle，能覆盖配置改变、Activity 重建、进程死亡三种场景，但受 Binder 1MB 事务限制，且只能存 Parcelable/Serializable。适合轻量 UI 状态（滚动位置、输入草稿、选中项）。
- ViewModel：直接**持有对象引用**，能覆盖配置改变与 Activity 重建，无大小限制，但**默认不抗进程死亡**。
- `SavedStateHandle`：ViewModel 内需要跨进程死亡保存的少量状态写进它，最终落到 `FragmentManager`/`Activity` 的 Bundle 中。

所以进程被杀后：**普通 ViewModel 不在**，只有写入 `SavedStateHandle` 的部分能恢复，其余靠 Bundle 与持久化存储。这也是为什么不能把"必须恢复的业务数据"只放在 ViewModel 里。

### Q17：`onSaveInstanceState` 的调用时机？Honeycomb 前后有什么变化？

**答**：Honeycomb（Android 3.0）之前，Activity 在 `onPause()` 之后即可被系统杀掉，因此 `onSaveInstanceState()` 保证在 `onPause()` 之前调用。Honeycomb 之后，Activity 只在 `onStop()` 之后才可被杀，`onSaveInstanceState()` 保证在 `onStop()` 之前调用（实际在 `onPause` 与 `onStop` 之间，不保证紧贴哪个）。`onRestoreInstanceState()` 在 `onStart()` 之后、`onResume()` 之前调用，且只有 `savedInstanceState != null` 时才触发。这也解释了 support library 在不同系统版本上 `commit()` 允许窗口的差异（Honeycomb 前 `onPause~onStop` 之间 commit 会丢状态）。

### Q18："Can not perform this action after onSaveInstanceState" 的根因与解决方案？

**答**：Fragment 的状态保存依赖宿主 Activity 的 `onSaveInstanceState()`。一旦该快照生成，之后提交的事务就不会被写入快照，重建时这部分 Fragment 状态永久丢失。Android 选择在 `FragmentManager.enqueueAction()` 中调用 `checkStateLoss()` 直接抛 `IllegalStateException` 暴露问题。解决方案按推荐度：①在 `onCreate()` 中提交（注意重建场景用 `savedInstanceState == null` 判断是否首次）；②在 `FragmentActivity.onResumeFragments()` 或 `Activity.onPostResume()` 中提交；③避免在异步回调中直接 commit，改为更新 ViewModel/LiveData，由生命周期感知的观察者驱动；④`onActivityResult()` 中提交用"延迟到 `onPostResume()`"的经典模式；⑤万不得已 `commitAllowingStateLoss()`——但要清楚这是**接受状态丢失**，不是修好问题。

### Q19：`commit()` 是同步执行的吗？`commitNow()`、`commitAllowingStateLoss()` 有什么区别？

**答**：`commit()` **不是同步的**。`commitInternal()` 只是把 `BackStackRecord` 放进 `mPendingActions`，然后通过 `mHost.getHandler().post(mExecCommit)` 投递到主线程队列，后续才由 `execPendingActions()` → `removeRedundantOperationsAndExecute()` → `executeOpsTogether()` → `executeOps()` → `moveToState()` 真正执行。这正是"判断 `isAdded()` 后再 commit 仍出问题"的根因。

区别：

| 方法 | 状态检查 | 立即执行 | 能否 `addToBackStack` |
| --- | --- | --- | --- |
| `commit()` | 是 | 否 | 能 |
| `commitAllowingStateLoss()` | 否 | 否 | 能 |
| `commitNow()` | 是 | **是** | **不能**（会抛异常） |
| `commitNowAllowingStateLoss()` | 否 | 是 | 不能 |

### Q20：Fragment 里 `startActivityForResult` 是怎么把结果分发回具体 Fragment 的？requestCode 有什么限制？

**答**：Fragment 借助宿主 Activity 中转，把「Fragment 索引」编码进 requestCode 的高 16 位。`FragmentActivity.startActivityFromFragment()` 先 `allocateRequestIndex(fragment)` 分配一个 0..0xFFFF 的索引并映射到 `fragment.mWho` 存入 `mPendingFragmentActivityResults`，然后调用 `startActivityForResult(this, intent, ((requestIndex + 1) << 16) + (requestCode & 0xffff), options)`。返回时 `onActivityResult()` 里 `requestIndex = requestCode >> 16`，非 0 表示是 Fragment 发起的，减 1 后查 `mPendingFragmentActivityResults` 得到 `who`，`findFragmentByWho()` 找到 Fragment，再用 `requestCode & 0xffff` 还原原始 requestCode 分发。因此 **Fragment 中 requestCode 只能用低 16 位**（`checkForValidRequestCode` 校验高 16 位必须为 0）。现代写法用 `Activity Result API` 的 `registerForActivityResult()`，不再依赖这套编码技巧。

### Q21：`setRetainInstance(true)` 为什么被废弃？现在应该怎么做？

**答**：它通过 `FragmentManagerImpl.retainNonConfig()` 把 Fragment 实例收集进 `Activity.NonConfigurationInstances.fragments`，在 `relaunch` 路径下跳过 `onDestroy`，实现"跨配置改变保留对象"。废弃原因：①Fragment 实例跨越两个 Activity 实例，极易持有旧 Activity 引用导致泄漏；②只覆盖配置改变，对 Activity 重建/进程死亡无效，容易被误用；③与 ViewModel 功能重叠而 ViewModel 语义更清晰。现在应该：轻量可序列化 UI 状态用 `onSaveInstanceState`，业务数据用 `ViewModel`（需要抗进程死亡时配 `SavedStateHandle`）。

另外要注意：`retainNonConfigurationInstances` 只在被 **relaunch** 的 Activity 上被调用；其他销毁路径（如进程回收后重建）根本没有这个机会，只能靠 Bundle——而 Bundle 是序列化的，**对象无法保留**。

### Q22：Android 9 之后 Activity 启动链路最大的变化是什么？

**答**：引入 `ClientTransaction` / `ClientTransactionItem` / `TransactionExecutor` 取代原来一堆 `scheduleXxxActivity` 的独立 Binder 调用。AMS 侧由 `ClientLifecycleManager.scheduleTransaction()` 组装事务（包含 `callbacks` 列表如 `ActivityResultItem`/`NewIntentItem`，以及 `lifecycleStateRequest` 如 `LaunchActivityItem`/`ResumeActivityItem`/`PauseActivityItem`），客户端 `TransactionExecutor.execute()` 先 `executeCallbacks()` 再 `executeLifecycleState()`，后者通过 `cycleToPath()` 把当前状态一步步补齐到目标状态再执行目标项。好处：减少 Binder 往返、保证一组生命周期原子执行、状态收敛可预期、便于插桩测试。同时 `ActivityTaskManagerService`（ATMS）从 AMS 中拆分出来专门管理 Activity 与窗口容器（Android 10 起），`ActivityStackSupervisor` 的职责也逐步被 `RootWindowContainer` 与 `ActivityTaskSupervisor` 接管。

### Q23：`ContentProvider` 一定是单实例吗？CRUD 运行在哪个线程？

**答**：不一定。AMS 侧只有一个 `ContentProviderRecord`，但客户端 `ActivityThread.installProvider()` 时，若 `ContentProviderRecord.canRunHere(app)` 返回 true（即 `info.multiprocess` 为 true，或 `info.processName.equals(app.processName)` 且 uid 相同），AMS 会把 `holder.provider` 置 null，让客户端**自己反射创建一个本地实例**。此时访问不涉及 Binder。所以"单实例"只在服务端进程成立，多进程下各客户端可能各有一份。`android:multiprocess` 已废弃，不建议使用。

CRUD 方法运行在服务端的 **Binder 线程池**，不是主线程；同一个 Provider 可能被多个 Binder 线程并发调用，必须自行做同步（`onCreate` 只在主线程跑一次）。

### Q24：`LocalBroadcastManager` 为什么被弃用？替代方案是什么？

**答**：它是进程内基于 Handler 的实现（利用 `IntentFilter.match()` 做匹配），优点是效率高、安全、无跨进程开销，缺点是没有生命周期感知、无法跨进程、且无法防止"页面销毁后仍然收到事件"。AndroidX `localbroadcastmanager` 1.1.0 起标记 deprecated。替代方案：页面内用 `LiveData` / `StateFlow`；一次性事件用 `SharedFlow(replay=0)` 配合 `repeatOnLifecycle`；跨进程仍需系统广播但要用显式 Intent（`setPackage`）并加权限保护。

### Q25：Activity 重建时，为什么 Fragment 依赖的 Activity 级对象会拿到 null？

**答**：Activity 重建时，Fragment 的恢复发生在 `super.onCreate()` 内部——`mFragments.restoreAllState(savedInstanceState.getParcelable(FRAGMENTS_TAG), lastNonConfigurationInstances.fragments)` + `mFragments.dispatchCreate()`。也就是说 `super.onCreate()` 一返回，Fragment 的 `onAttach/onCreate` 就已经跑完了。如果依赖（如 Dagger Component、Presenter）在 `super.onCreate()` **之后**才初始化，Fragment 在 `onCreate` 中 `getActivity()` 拿到的就是尚未初始化的 Activity。解决办法：把依赖初始化移到 `super.onCreate()` 之前：

```java
protected void onCreate(@Nullable Bundle savedInstanceState) {
    initialize(savedInstanceState);   // ★ 先初始化
    super.onCreate(savedInstanceState);
    setContentView(layoutId());
    setupView(savedInstanceState);
}
```

另一种更根本的做法：用 `ActivityLifecycleCallbacks` + `FragmentLifecycleCallbacks` 做无侵入注入，或在 Fragment 的 `onAttach` 中只保存引用、到 `onViewCreated` 之后再使用。

---

### 附录：常用调试命令速查

```bash
adb shell dumpsys activity activities     # Task / ActivityRecord / 状态机
adb shell dumpsys activity top            # 当前栈顶
adb shell dumpsys activity services       # Service 列表与绑定情况
adb shell dumpsys activity broadcasts     # 广播队列与 pending
adb shell dumpsys activity providers      # ContentProvider 与引用计数
adb shell dumpsys window windows          # 窗口层级与 token
adb shell am start -W pkg/.Activity       # 启动耗时（WaitTime/TotalTime）
adb shell am force-stop pkg               # 模拟进程被杀
adb shell settings put global always_finish_activities 1   # 模拟"不保留活动"
```

---

## 面试追问补充：07-四大组件与Context

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：07-四大组件与Context 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：原理、边界条件、工程实践与可验证性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

