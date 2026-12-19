原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483710&idx=1&sn=dce4edacfae31bcf246e52709cc2c12f&chksm=f40bf1c5c37c78d3ab2671ea19501c40445aabbea24c4882ce932ceeb4185ba57451cd2a3480

# Android面试笔记5：Activity 启动流程

公众号：Q先生的奇思妙想 | 作者：Q先生 | 发布时间：2026-10-21 12:36

![封面图](Android面试笔记5：Activity_启动流程_img_01.jpg)


Activity 启动流程

基于 Android 12~14（AOSP 主线），标注了关键版本演进点。

## 目录

1.面试官在考什么

2.口述模板

3.全流程源码链路速查

4.核心面试题 20 问

5.加分关键词清单

6.避坑清单（说错直接扣分）

7.答题技巧总结

## 一、面试官在考什么

| 考察维度 | 他想听到的 |
| --- | --- |
| 跨进程通信 | Binder 在哪几处、system_server 承担什么角色 |
| 进程模型 | Zygote fork、多进程协作 |
| 生命周期 | 顺序「为什么是这样」，而不是单纯背 7 个回调 |
| 主线程模型 | Handler / Looper 在哪一步做线程切换 |
| 深度 | 能否说出 ActivityStarter、ClientTransaction、mToken 等源码级关键词 |
| 落地能力 | 知不知道怎么量化启动耗时、怎么优化 |

核心原则：先给主干，再展示深度。

## 二、口述模板

### 2.1 30 秒版（开场，必须脱口而出）

「Activity 启动是跨三个进程协作的过程：发起方进程、system_server、以及被启动的 App 进程。

第一步，发起方通过 Instrumentation Binder 调用到 system_server 的 ATMS，ATMS 用 ActivityStarter 解析 Intent、做权限校验，再根据 launchMode 和 Intent Flag 决定任务栈怎么放。

第二步，系统会先把栈顶的旧 Activity 暂停，然后检查目标进程在不在；不在就让 Zygote fork 一个新进程，新进程跑 ActivityThread.main()，起好主线程 Looper，把自己的 ApplicationThread Binder 句柄交给 AMS，AMS 再回调回来创建 Application。

第三步，system_server 通过 ApplicationThread 下发一个 ClientTransaction，App 侧主线程收到后执行 performLaunchActivity——反射创建 Activity 实例、attach() 时创建 PhoneWindow 和 token、然后回调 onCreate。之后再补 onStart、onResume，最后 WindowManager.addView 交给 ViewRootImpl，等 VSYNC 走 measure/layout/draw，首帧上屏。

所以顺序是：旧 A 的 onPause 最早，新 B 的 onResume 之后，旧 A 才会在主线程空闲时 onStop。」

说完就停，等追问。 这段话主动抛出了 5~6 个可深挖的钩子。

### 2.2 2~3 分钟展开版（他说「详细说说」时用）

按 「三段式 + 每段一个细节」 展开，不要平铺流水账。

#### 第一段：应用进程 → system_server

Activity.startActivity

→ startActivityForResult

→ Instrumentation.execStartActivity

→ ActivityTaskManager.getService().startActivity(...)   // Binder

•加分点：Android 10 之前是 ActivityManager.getService()（AMS），Android 10 起 Activity 相关职责从 AMS 拆到 ATMS（ActivityTaskManagerService）。说出这个分界点，说明你读过新旧两套源码。

#### 第二段：system_server 内部决策

ATMS.startActivity → startActivityAsUser

→ ActivityStarter.execute()

→ executeRequest()     // PMS 解析 Intent → ActivityInfo；权限/exported/后台启动限制校验

→ startActivityInner() // getReusableIntentActivity() 处理 launchMode + Intent Flag

// 决定：新建 ActivityRecord / 复用（onNewIntent）/ 仅带回前台

→ RootWindowContainer.resumeFocusedTasksTopActivities()

→ Task.resumeTopActivityInnerLocked()

→ startPausingLocked()        // ★ 先暂停旧的

→ ActivityStackSupervisor.startSpecificActivity()

•加分点：ActivityRecord 是系统侧的 Activity 记录；ActivityStack/Task 管理返回栈；Android 10 起这些与 WMS 共用一棵 WindowContainer 树。

#### 第三段：进程创建 + 生命周期回调

进程不存在：

ProcessList.startProcess → ZygoteProcess（Socket / USAP）→ Zygote fork

→ ZygoteInit.zygoteInit() → RuntimeInit.applicationInit()

→ 反射调用 ActivityThread.main()

→ Looper.prepareMainLooper()

→ thread.attach(false, startSeq)  // 把 ApplicationThread 交给 AMS

→ AMS.attachApplicationLocked()

→ thread.bindApplication(...)   // Binder 回调 App

→ H.BIND_APPLICATION → handleBindApplication()

→ 创建 Instrumentation / LoadedApk / ContextImpl

→ LoadedApk.makeApplication() → Application 实例

→ installContentProviders()  // ★ ContentProvider.onCreate

→ callApplicationOnCreate()  // ★ Application.onCreate

→ ATMS.attachApplication(wpc)

→ realStartActivityLocked()

realStartActivityLocked：

ClientTransaction.obtain(appThread, token)

.addCallback(LaunchActivityItem)

.setLifecycleStateRequest(ResumeActivityItem)

→ ClientLifecycleManager.scheduleTransaction()

→ ApplicationThread.scheduleTransaction()      // Binder(oneway)

→ H.EXECUTE_TRANSACTION

→ TransactionExecutor.execute()

→ LaunchActivityItem.execute() → client.handleLaunchActivity()

→ performLaunchActivity()

├ createBaseContextForActivity()      // ContextImpl

├ mInstrumentation.newActivity(...)   // ★ 反射 newInstance

├ activity.attach(...)                // ★ PhoneWindow + mToken

├ activity.setTheme(theme)

└ mInstrumentation.callActivityOnCreate() → onCreate()

→ executeLifecycleState() → cycleToPath()   // 补齐 ON_START → ON_RESUME

→ handleStartActivity() → onStart()

→ handleResumeActivity() → onResume()

→ wm.addView(decor, l) → ViewRootImpl.setView() → requestLayout()

→ Choreographer 等 VSYNC → performTraversals() → 首帧

→ Looper.myQueue().addIdleHandler(new Idler())   // ★ 旧 A 的 onStop

#### 收尾一句（说明你懂线程模型）

「整个过程的线程模型是：system_server 的调用都在 Binder 线程，ApplicationThread 收到后通过 Handler H 切回 App 主线程执行真正的生命周期，所以所有生命周期回调都在主线程。」

## 三、全流程源码链路速查

| 阶段 | 关键类/方法 | 所在进程 |
| --- | --- | --- |
| 发起 | Activity.startActivity → Instrumentation.execStartActivity | 发起方 App |
| 跨进程 | IActivityTaskManager.startActivity | → system_server |
| 解析校验 | ActivityStarter.executeRequest()（PMS resolveIntent、权限） | system_server |
| 栈决策 | ActivityStarter.startActivityInner() / getReusableIntentActivity() | system_server |
| 焦点转移 | Task.resumeTopActivityInnerLocked()、startPausingLocked() | system_server |
| 进程判定 | ActivityStackSupervisor.startSpecificActivity() | system_server |
| fork | ProcessList.startProcess → ZygoteProcess → Zygote.forkAndSpecialize | system_server → zygote |
| 进程入口 | ZygoteInit.zygoteInit → RuntimeInit.applicationInit → ActivityThread.main | 新 App |
| 绑定 | AMS.attachApplicationLocked → ApplicationThread.bindApplication | system_server → App |
| Application | handleBindApplication → LoadedApk.makeApplication → Application.onCreate | App |
| 下发事务 | realStartActivityLocked → ClientTransaction | system_server |
| 执行事务 | TransactionExecutor.execute → LaunchActivityItem → performLaunchActivity | App |
| 绘制 | handleResumeActivity → WindowManager.addView → ViewRootImpl.performTraversals | App + SF |
| 收尾 | Idler → activityIdle → StopActivityItem | system_server |

### 三种启动类型

| 类型 | 特征 | 触发场景 |
| --- | --- | --- |
| 冷启动 | 进程不存在，需 Zygote fork + 创建 Application | 首次启动 / 进程被杀 |
| 温启动 | 进程存在，Activity 需重建 | 进程活着但 Activity 已销毁 |
| 热启动 | Activity 已在栈中，带回前台 | 切回后台 App（onNewIntent/onResume） |

## 四、核心面试题 20 问

### Q1：A 启动 B，生命周期顺序是什么？为什么？

答：

A.onPause → B.onCreate → B.onStart → B.onResume →（主线程空闲）→ A.onStop

原因：

1.系统必须确保旧页面先失去焦点，再创建新页面。resumeTopActivityInnerLocked() 里会先调 startPausingLocked()，等旧 Activity 的 pause 真正完成（activityPaused() 回调）才会继续启动 B。

2.A.onStop 被 Idler（MessageQueue.IdleHandler）延后到主线程消息队列空闲时执行——因为用户可能马上切回来，延迟 stop 可以避免频繁的 stop/start 抖动。

### Q2：为什么 onCreate() 里 view.getWidth() 是 0？怎么解决？

答：onCreate 时只是 setContentView 创建了 DecorView（在 PhoneWindow 里），但还没 addView 到 WindowManager：

•ViewRootImpl 尚未创建（它是在 handleResumeActivity 里 wm.addView() 时 new 出来的）

•performTraversals() 没跑，measure/layout/draw 三板斧都没执行

解决方案（按推荐度）：

1.view.doOnPreDraw { }（KTX，最简洁）

2.ViewTreeObserver.OnPreDrawListener

3.view.post { } —— 投递到队列尾，通常已在首帧之后

4.onWindowFocusChanged(true) —— 真正可见

### Q3：Application 什么时候创建？ContentProvider 和 Application.onCreate 谁先？

答：进程起来后的 bindApplication 阶段创建，早于任何 Activity。顺序：

Application.attachBaseContext()

→ ContentProvider.onCreate()      // installContentProviders()

→ Application.onCreate()

关键点：ContentProvider 夹在 attachBaseContext 和 Application.onCreate 之间，因此可以用它做无侵入初始化收口——这正是 androidx.startup（App Startup） 的原理。

### Q4：Zygote 为什么用 Socket 而不用 Binder 通信？

答（三点）：

1.时序问题：Zygote 启动时 Binder 机制尚未完全就绪。

2.fork 安全（核心）：fork() 只复制调用线程。若父进程有多个线程持有 Binder 锁/其他互斥量，子进程会继承一个不一致的锁状态，极易死锁。Zygote 刻意保持单线程。

3.简单可控：fork 后立刻关闭无关 fd，Socket 语义比 Binder 更直观。

追问：Zygote 的价值？

预加载 Framework 类、系统资源、共享虚拟机堆（Copy-on-Write），让 fork 出的 App 进程"生下来就会跑 Java"，大幅缩短冷启动时间。

### Q5：ActivityThread 是线程吗？

答：不是。ActivityThread 没有继承 Thread，它是运行在主线程的一个普通 Java 类，负责：

•创建并持有主线程 Looper（Looper.prepareMainLooper()）

•通过 Handler H 调度四大组件的生命周期

•持有 ApplicationThread（真正的 Binder 服务端）

真正的主线程就是它 main() 所在、且 Looper.getMainLooper() 绑定的那个线程。

### Q6：四种启动模式在系统侧是怎么实现的？

答：核心在 ActivityStarter.startActivityInner() → getReusableIntentActivity()：

| launchMode | 系统行为 |
| --- | --- |
| standard | 每次新建 ActivityRecord 压入 Task |
| singleTop | 仅当栈顶就是目标时复用 → onNewIntent()；否则新建 |
| singleTask | 在整个 Task 栈中查找，命中则 clearTop（把它上面的全 finish）后复用 |
| singleInstance | 独占一个 Task，且该 Task 只放它一个 Activity |

配合的 Intent Flag：FLAG_ACTIVITY_NEW_TASK、CLEAR_TOP、CLEAR_TASK、SINGLE_TOP、taskAffinity。

复用路径走的是 NewIntentItem 事务（不走 onCreate）。

### Q7：onNewIntent() 什么时候触发？有什么坑？

答：复用已有实例时触发（singleTop 命中栈顶 / singleTask 命中栈中 / FLAG_ACTIVITY_CLEAR_TOP）。此时不走 onCreate，走：

onNewIntent() → onResume()

坑：getIntent() 返回的仍是旧 Intent。必须手动 setIntent(intent) 才能拿到新数据。

### Q8：Android 9 为什么要把生命周期改成 ClientTransaction 机制？

答：

•旧版（≤8.1）：每种生命周期一个独立 Binder 调用（scheduleLaunchActivity、scheduleResumeActivity、scheduleStopActivity…），IPC 次数多，且执行顺序无法严格保证（pause/stop 可能乱序）。

•新版（9+）：把一组生命周期打包成一个 ClientTransaction 下发，TransactionExecutor 按目标状态 cycleToPath()补齐中间态，顺序可控、IPC 次数少。

ClientTransaction = LaunchActivityItem(callback) + ResumeActivityItem(endState)

TransactionExecutor.execute()

→ executeCallbacks()        // 顺序执行所有 callback

→ executeLifecycleState()   // cycleToPath 补齐到终态

### Q9：mToken（IBinder）有什么用？

答：它是 system_server 侧 ActivityRecord 的 Binder 句柄，在 Activity.attach() 时传入。用途：

1.WMS 定位窗口：窗口归属到哪个 ActivityRecord，输入法焦点、窗口层级全靠它

2.AMS 定位 Activity：ActivityClientRecord 用它作 key 存入 mActivities ArrayMap

3.跨进程标识：ActivityRecord.Token 是 IApplicationToken.Stub

面试延伸：这也是为什么 Dialog/PopupWindow 必须用 Activity 的 Context——子窗口的 attrs.token 取自父窗口，Application Context 没有 token，会抛 BadTokenException。

### Q10：Instrumentation 是什么？为什么要有它？

答：App 进程中的生命周期总代理（全进程唯一，在 handleBindApplication 中创建）。它负责：

•newActivity()：反射创建 Activity 实例

•newApplication()：反射创建 Application

•callActivityOnCreate/Start/Resume/Pause/Stop/Destroy()：所有生命周期回调的中转

设计意义：把"创建 + 调用"抽出来，便于监控与插桩（测试框架 ActivityInstrumentationTestCase、以及插件化框架 hook 的主要切入点）。

### Q11：整个启动过程中 Binder 用在哪？线程怎么切换？

答：三处关键 Binder：

| 方向 | 接口 |
| --- | --- |
| 内容 | App → system_server |
| IActivityTaskManager / IActivityManager | startActivity、attachApplication |
| system_server → App | IApplicationThread |
| bindApplication、scheduleTransaction | App → PMS（system_server） |
| IPackageManager | 解析 Intent 得到 ActivityInfo |

线程切换：ApplicationThread 的所有方法都在 Binder 线程池执行，方法体内只做一件事——sendMessage(H.xxx) 把请求投递到主线程消息队列。真正的生命周期在 Handler H 的 handleMessage() 中执行。

### Q12：冷启动优化怎么做？（落地题）

答（分层给，展示体系化）：

| 阶段 | 手段 |
| --- | --- |
| 视觉 | windowDisablePreview / Android 12 SplashScreen（系统进程绘制，不等 App 就绪） |
| Application | 三方 SDK 懒加载；非首屏必需的初始化丢 IdleHandler |
| ContentProvider | 用 androidx.startup 收口，避免每个 SDK 各自一个 Provider |
| 布局 | AsyncLayoutInflater、ViewStub 懒加载、减少层级 |
| 类加载 | MultiDex 优化、减少启动时反射 |
| 量化 | adb shell am start -W（TotalTime）、ReportFullyDrawn()、Perfetto 看 procStart→首帧 |

加分：Android 12 的 SplashScreen 由系统进程根据 Theme.SplashScreen 直接绘制，App 进程还没就绪就能显示，显著降低白屏感知。

### Q13：为什么不能在子线程更新 UI？

答：ViewRootImpl.checkThread() 校验 mThread == Thread.currentThread()。mThread 是创建 ViewRootImpl 的线程（主线程）。

追问：为什么 onCreate 里在子线程改 View 有时不崩？

那时 ViewRootImpl 还没创建（addView 才创建），走不到 checkThread()。但一旦触发 requestLayout() 就会抛 CalledFromWrongThreadException。所以"不崩"只是巧合，不是允许。

### Q14：ActivityRecord、ActivityClientRecord、token 三者关系？

答：

•ActivityRecord：system_server 侧的记录（继承 WindowToken），属于 WindowContainer 树，含 ActivityInfo、Task、进程、状态。

•ActivityClientRecord：App 侧的记录，存在 ActivityThread.mActivities（key 为 token），持有 Activity 实例、LoadedApk、Intent、Window。

•token：连接两边的 Binder 句柄。

### Q15：AMS 和 ATMS 有什么区别？

答：Android 10（API 29）把 Activity 与窗口相关的职责从 AMS 拆分到 ATMS：

•AMS：进程管理、Application 管理、Service/Provider/Broadcast、内存与 OOM

•ATMS：Activity 调度、ActivityStarter、ActivityRecord、Task/Stack

重要：两者共用 mGlobalLock（WindowManagerGlobalLock）——这也是 WMS 卡顿会引发 ANR 的原因。

### Q16：后台能启动 Activity 吗？（后台启动限制）

答：

•Android 10（Q）：引入后台 Activity 启动限制。App 处于后台时 startActivity 通常不会立即生效（或延迟到前台）。豁免场景：有前台 Service、有可见窗口、被前台 App 通过 PendingIntent/Binder 调用（需 ActivityOptions.setPendingIntentBackgroundActivityStartMode）、设备策略所有者等。

•Android 12+：限制更细，引入 PendingIntent 后台启动模式显式声明。

### Q17：首帧是怎么绘制出来的？

答：

handleResumeActivity

→ decor = r.window.getDecorView()

→ wm.addView(decor, l)                        // WindowManagerImpl → Global

→ new ViewRootImpl()

→ root.setView(view, wparams, panelParent)

→ requestLayout() → scheduleTraversals()

→ Choreographer.postCallback(TRAVERSAL) // 等 VSYNC

→ doTraversal() → performTraversals()

├ mWindowSession.relayout(...)      // Binder 到 WMS，拿 Surface

├ performMeasure()  → onMeasure

├ performLayout()   → onLayout

└ performDraw()     → onDraw（走 RenderThread / HWUI）

→ SurfaceFlinger 合成 → 送显

### Q18：旧的 Activity 什么时候 onStop？为什么要延迟？

答：在 handleResumeActivity() 末尾注册了 Idler（MessageQueue.IdleHandler）。等主线程消息队列空闲时：

Idler.queueIdle()

→ AMS.activityIdle(token)

→ ActivityStackSupervisor.activityIdleInternalLocked()

→ stopActivityLocked(r)  // 下发 StopActivityItem

原因：① 避免用户快速切回导致频繁 stop/start；② 保证新页面先完整显示，交互不中断。

### Q19：startActivity 后目标 Activity 一定在前台吗？

答：不一定。

1.进程刚 fork：Application 还没建完，Activity 还没起来，中间有几百毫秒空白（靠 SplashScreen/StartingWindow 遮挡）

2.后台启动限制：发起方在后台，可能被系统拦截或延迟

3.目标进程被杀：走冷启动全流程

4.启动过程中用户按 Home：Activity 起来后立即进入 Stopped

### Q20：Activity 实例是怎么创建的？这对插件化意味着什么？

答：

// Instrumentation.newActivity

Activity activity = (Activity) cl.loadClass(className).newInstance();

由 LoadedApk 持有的 PathClassLoader 从 DexPath 加载并反射实例化。

插件化意义：这是核心 hook 点——

•hook Instrumentation（替换 mInstrumentation）→ 拦截 newActivity，用插件 ClassLoader 加载未安装 APK 里的类（宿占坑 Activity 方案）

•hook IActivityTaskManager 代理 → 在 startActivity 时把目标 Activity 替换成已在 Manifest 注册的占坑 Activity（Hook AMS 方案）

## 五、加分关键词清单

自然带出这些，面试官会认为你真读过源码（不要硬背，挑熟悉的说）：

•ActivityTaskManagerService / ActivityStarter / ActivityStackSupervisor

•ActivityRecord vs ActivityClientRecord

•ClientTransaction + LaunchActivityItem + ResumeActivityItem + TransactionExecutor

•mToken（IApplicationToken）

•PhoneWindow 在 attach() 创建，DecorView 在 setContentView() 创建

•LoadedApk / ContextImpl / Instrumentation

•USAP（Unspecialized App Process，Zygote 预 fork 池）

•ReportFullyDrawn() / am start -W

## 六、避坑清单（说错直接扣分）

| ❌ 错误说法 | ✅ 正确 |
| --- | --- |
| 「startActivity 就是 AMS 处理的」 | Android 10 起是 ATMS（旧版才是 AMS） |
| 「ApplicationThread 是主线程」 | 它是 Binder 服务端，收到指令后切主线程执行 |
| 只背 7 个生命周期回调 | 那只是结果的 1/10，必须讲清进程/跨进程/线程切换 |
| 「startActivity 直接启动 Activity」 | 中间隔着 system_server 的解析、校验、栈决策、暂停旧的 |
| 「PhoneWindow 在 setContentView 创建」 | PhoneWindow 在 attach()，DecorView 在 setContentView() |
| 「Application.onCreate 最早」 | attachBaseContext 更早，ContentProvider.onCreate 夹在中间 |
| 「singleTask 只在栈顶复用」 | 那是 singleTop；singleTask 在整个 Task 栈找 |

## 七、答题技巧总结

1.先主干后细节：30 秒说完三段式主干，停下来等追问，再按需展开。

2.主动抛钩子：在开场里自然提到 ClientTransaction、mToken、Idler 等词，把追问引导到你熟悉的领域。

3.说版本号：「Android 10 起……」「Android 9 之后改成……」——这是读过源码最直接的证据。

4.给量化手段：结尾加一句「用 am start -W 或 ReportFullyDrawn() 量化，Perfetto 看 timeline」——说明你不止懂原理，还落过地。

5.讲「为什么」而非「是什么」：onStop 为什么延迟、onPause 为什么最早、Zygote 为什么用 Socket——这才是区分度所在。

### 附：可深挖的三个方向（挑一个准备成 5 分钟专题）

1.启动模式与任务栈：ActivityStarter.startActivityInner() 的完整 flag 计算

2.绘制链路：从 ViewRootImpl 到 SurfaceFlinger 的 ViewRootImpl → WMS → SurfaceControl → SF 闭环

3.冷启动优化实战：从 procStart 到首帧的完整 timeline 与优化手段