原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483715&idx=1&sn=0b9d8e36e3d96c7827af92e2cb27c74a&chksm=f40bf1b8c37c78aeb6c98f8408e9f073fc9322a42f8ab2df6e34e414b10fa0ef147648c7630d

# Android面试笔记6：Android WMS·面试专题

公众号：Q先生的奇思妙想 | 作者：Q先生的感恩 | 发布时间：2026-10-21 16:04

![封面图](Android面试笔记6：Android_WMS·面试专题_img_01.jpg)


WMS 核心架构与窗口管理

基于 Android 12~14（AOSP 主线）。WMS 在 Android 10 之后与 ATMS 深度整合，

很多机制已从「纯窗口管理」变为「窗口 + 任务 + 转场」的统一树形管理，本文按新架构讲并标注版本演进。

## 目录

1.面试官在考什么

2.一句话定位与口述模板

3.整体架构分层

4.核心数据结构：WindowContainer 树

5.窗口层级与 Z-order

6.三大核心流程

7.Insets 与输入分发

8.核心面试题 20 问

9.加分关键词清单

10.避坑清单

## 一、面试官在考什么

| 考察维度 | 想听到的 |
| --- | --- |
| 边界感 | WMS / App / SurfaceFlinger 的职责划分（WMS 不画像素） |
| 数据结构 | WindowContainer 树、WindowState、WindowToken 的关系 |
| 跨进程 | IWindowSession / IWindow 双向 Binder、SurfaceControl 共享句柄 |
| 流程 | addWindow / relayout / remove 三件事分别做了什么 |
| 痛点 | 大锁与 ANR、窗口泄漏、Insets、输入法、焦点 |
| 版本演进 | Insets 重构（11）、Shell Transitions（12）、BLAST（11） |

核心原则：先把「职责边界」说清楚，再展开流程。 大多数候选人失败在把 WMS 和 SurfaceFlinger 混为一谈。

## 二、一句话定位与口述模板

### 2.1 定位

「WMS 跑在 system_server，是窗口的管理者与仲裁者，但它不负责绘制——绘制由 App 的 ViewRootImpl 完成，合成送显由 SurfaceFlinger 完成。

具体分工是：WMS 决定窗口的大小、位置、层级、焦点和可触摸区域，用 SurfaceControl 这个跨进程句柄来描述；App 负责往 Surface 里生产像素；SurfaceFlinger 负责分配 buffer、合成、送显。WMS 从头到尾不碰一个像素。

架构上，Android 10 把 WMS 的窗口树和 ATMS 的 Activity 栈树统一成了一棵 WindowContainer 树，并且共用一把大锁 mGlobalLock——这也解释了为什么 WMS 卡顿会直接引发 AMS 的 ANR。」

### 2.2 展开版

「我自己会把它拆成四层：App 侧是 ViewRootImpl，它持两个 Binder——mWindowSession（调 WMS）和 mWindow（接 WMS 回调）；system_server 侧是 WMS，维护 WindowContainer 树，核心实体是 WindowState（单个窗口）和 WindowToken（窗口身份分组）；调度侧是 WindowSurfacePlacer 做布局、InputMonitor 同步给 InputDispatcher、InsetsStateController 管系统栏和输入法区域；合成侧是 SurfaceFlinger。

流程上就三件事：addWindow 登记窗口并建 SurfaceSession、relayoutWindow 首次创建 SurfaceControl 并算好 frame、removeWindow 播完退场动画再销毁。」

## 三、整体架构分层

┌───────────────────────── App 进程 ─────────────────────────┐

│ Activity/Fragment                                          │

│   └ Window (PhoneWindow) ─ DecorView                       │

│        └ ViewRootImpl  ─┬─ mWindowSession (IWindowSession) │

│                         ├─ mWindow (W extends IWindow.Stub)│

│                         └─ mSurfaceControl / mSurface      │

└────────────────────────────────────────────────────────────┘

▲ Binder                    │ Binder

│ addWindow/relayout        ▼ resized/windowFocusChanged

┌─────────────────────── system_server ───────────────────────┐

│ WindowManagerService（持有 mGlobalLock）                    │

│   ├ RootWindowContainer ── DisplayContent ── WindowContainer树│

│   ├ Session（每个 App 一个 IWindowSession.Stub）            │

│   ├ WindowState / WindowToken / WindowStateAnimator         │

│   ├ WindowSurfacePlacer（布局调度）                         │

│   ├ InputMonitor（向 InputDispatcher 同步窗口）             │

│   ├ InsetsStateController / DisplayPolicy（状态栏/刘海/IME）│

│   └ SurfaceAnimator / WindowOrganizerController             │

│ 关联：ATMS、InputManagerService、DisplayManagerService      │

└────────────────────────────────────────────────────────────┘

│ SurfaceControl.Transaction

▼

┌──────────────────── SurfaceFlinger 进程 ────────────────────┐

│ Layer 树 / BufferQueue / BLASTBufferQueue / HWComposer       │

└────────────────────────────────────────────────────────────┘

启动入口：

// SystemServer.startOtherServices()

wm = WindowManagerService.main(context, inputManager, !mFirstBoot, mOnlyCore,

new PhoneWindowManager(), mActivityManagerService.mActivityTaskManager);

ServiceManager.addService(Context.WINDOW_SERVICE, wm, ...);

## 四、核心数据结构：WindowContainer 树

Android 10 最大重构：把 WMS 窗口树与 ATMS Activity 栈树统一成一棵 WindowContainer 树。这是理解现代 WMS 的地基，必须能画出来。

RootWindowContainer                       (根，管理所有 Display)

└ DisplayContent                        (一个屏幕/虚拟显示)

├ DisplayArea.Dimmable             (各层级区域容器)

├ DisplayArea.Tokens               (非 Activity 的窗口 token 区，如 IME/壁纸)

└ TaskDisplayArea                  (任务显示区)

├ Task                        (对应一个任务/栈)

│   ├ Task (子任务/分屏 Stage)

│   └ ActivityRecord          (一个 Activity，继承自 WindowToken)

│       └ WindowState         (主窗口)

│           ├ WindowState     (子窗口：PopupWindow/Dialog/Media)

│           └ WindowState     (StartingWindow / SplashScreen)

└ Task (HOME / RECENTS / PiP)

| 类 | 说明 |
| --- | --- |
| WindowContainer | 抽象基类，提供 addChild、getParent、层级、动画、Surface 能力 |
| DisplayContent | 一个逻辑屏；含 DisplayFrames、InsetsStateController、窗口列表 |
| WindowToken | 窗口的身份凭证，把语义相关的一组窗口归到一起（Activity、IME、壁纸、Toast） |
| ActivityRecord | 继承 WindowToken，既是 ATMS 的 Activity 记录，也是 WMS 树上的节点 |
| WindowState | 单个窗口，WMS 最细粒度实体。保存 attrs、frame、可见性、绘制状态 |
| WindowStateAnimator | 与 WindowState 一一对应，管理 Surface 与动画层 |
| Session | 每个 App 进程一个（IWindowSession.Stub），持有 SurfaceSession |
| WindowSurfacePlacer | 布局调度器，合并多次布局请求，走 performSurfacePlacement() |
| DisplayPolicy | 系统栏、刘海、Keyguard、屏幕圆角装饰策略，产出 DisplayFrames |
| InsetsStateController | Android 11+ 的 Insets（状态栏/导航栏/IME）统一控制器 |

### 为什么必须有 WindowToken？

1.成组管理 + 成组销毁：App 进程死亡时，整组窗口一起清掉

2.限制"谁能挂窗口"：子窗口必须依附父窗口，防止伪造

3.安全模型：区分应用窗口与系统窗口的身份

## 五、窗口层级与 Z-order

### 5.1 基础层（由窗口类型决定）

mBaseLayer = mPolicy.getWindowLayerLw(this) * TYPE_LAYER_MULTIPLIER  // 10000

+ TYPE_LAYER_OFFSET;                                    // 1000

PhoneWindowManager.getWindowLayerLw() 返回 0~36 的基础序号：

TYPE_WALLPAPER=1、TYPE_APPLICATION=2、TYPE_STATUS_BAR=17、TYPE_NAVIGATION_BAR=18、TYPE_INPUT_METHOD=20 等。

### 5.2 子窗口层（相对父窗口偏移）

mSubLayer = mPolicy.getSubWindowLayerFromTypeLw(type);

| 子窗口类型 | subLayer |
| --- | --- |
| TYPE_APPLICATION_MEDIA | -2（在父窗口之下，SurfaceView 挖洞原理） |
| TYPE_APPLICATION_MEDIA_OVERLAY | -1 |
| TYPE_APPLICATION_PANEL / ATTACHED_DIALOG | 1 |
| TYPE_APPLICATION_SUB_PANEL | 2 |
| TYPE_APPLICATION_ABOVE_SUB_PANEL | 3 |

### 5.3 兄弟顺序

同层级窗口由 WindowContainer.assignChildLayers() 通过 SurfaceControl.Transaction.setRelativeLayer() 按 children 索引排序（索引越大越靠上）。

### 5.4 动画偏移（Leash）

动画期间不直接改原窗口的 layer，而是套一层 leash SurfaceControl，只动 leash 的 layer / matrix / alpha，避免污染真实层级。

## 六、三大核心流程

### 6.1 addWindow —— 登记窗口

App 侧：

WindowManagerGlobal.addView(view, params, display, parentWindow)

├ 参数校验与修正（adjustLayoutParamsForSubWindow：子窗口 token = 父窗口的 IWindow）

├ root = new ViewRootImpl(view.getContext(), display)

├ mViews/mRoots/mParams 三数组登记

└ root.setView(view, wparams, panelParentView)

├ requestLayout() → scheduleTraversals()

├ mWindowSession.addToDisplayAsUser(...)   // ★ Binder → WMS

└ 回调后创建 WindowInputEventReceiver(mInputChannel)

system_server 侧：

WMS.addWindow(Session session, IWindow client, LayoutParams attrs, ...) {

synchronized (mGlobalLock) {

// 1. 权限校验（PhoneWindowManager.checkAddPermission）

//    SYSTEM_ALERT_WINDOW / INTERNAL_SYSTEM_WINDOW；校验 uid、displayId

// 2. 定位 DisplayContent

// 3. 校验重复添加（同一 IWindow 不能加两次）

// 4. 子窗口：必须有父窗口且父窗口未销毁

// 5. 获取/创建 WindowToken（attrs.token 为空则用 client 自己建）

// 6. ★ 创建 WindowState

// 7. mPolicy.adjustWindowParamsLw() / prepareAddWindowLw()

// 8. win.attach()  → session.windowAddedLocked() → new SurfaceSession()

//    mWindowMap.put(client.asBinder(), win)

//    win.mToken.addWindow(win)   // 挂入 WindowToken 树

// 9. updateFocusedWindowLocked() + performSurfacePlacement()

}

}

要点：

•SurfaceSession（native SurfaceComposerClient，即与 SurfaceFlinger 的连接）在该进程第一个窗口attach() 时创建，全进程共享

•addWindow只是登记，此时还没有 Surface

### 6.2 relayoutWindow —— Surface 诞生

// ViewRootImpl.performTraversals()

mWindowSession.relayout(mWindow, ..., mSurfaceControl, ...)

system_server 侧：

WMS.relayoutWindow()

├ 更新 LayoutParams / 可见性

├ 若窗口可见且无 Surface → winAnimator.createSurfaceLocked()

│    (SurfaceControl.Builder：name / format / 是否 container layer / 父节点)

├ 计算窗口 frame（可能触发一次 layout）

├ SurfaceControl.Transaction 组装：layer / position / crop / matrix / alpha

├ 更新 Insets（InsetsState / InsetsSourceControl）

└ Transaction.apply() 提交给 SurfaceFlinger

App 侧：mSurface.copyFrom(mSurfaceControl)

#### 绘制状态机 WindowState.mDrawState

NO_SURFACE → DRAW_PENDING → COMMIT_DRAW_PENDING → READY_TO_SHOW → HAS_DRAWN

App 画完一帧通过 finishDrawingWindow() 通知 WMS，WMS 据此决定何时真正显示窗口（配转场动画，避免闪白）。

#### Android 11+ BLASTBufferQueue

•旧模型：App Surface → BufferQueue（在 SF 侧）

•BLAST：WMS 在 system_server 建 BLASTBufferQueue，App 的 Surface 直接拿 producer，buffer 直连 SurfaceFlinger。好处：窗口尺寸变化不阻塞 App 主线程，转场更顺滑。

### 6.3 布局计算

WindowSurfacePlacer.requestTraversal()

→ performSurfacePlacementLoop()

→ RootWindowContainer.performSurfacePlacement()

→ DisplayContent.performLayout()

├ DisplayPolicy.beginLayoutLw()  // 屏幕区域、稳定区、刘海 DisplayCutout、系统栏

└ 遍历 WindowState：win.computeFrameLw(mDisplayFrames)

→ 结合 gravity/width/height/flags 算出 WindowFrames

→ DisplayContent.applySurfaceChangesTransaction()

布局结果通过 IWindow.resized() 回调 App，App 再用新尺寸重跑 performTraversals。

### 6.4 removeWindow —— 移除

WMS.removeWindow() → win.removeIfPossible()

├ 若正在动画中或还没画完 → 延迟销毁（mRemoveOnExit），先播退场动画

└ 否则 removeWindowInnerLocked()

├ disposeInputChannel()（关闭 InputChannel 并通知 InputDispatcher）

├ mWindowMap.remove()

├ win.mToken.removeWindow(win)（token 空了则销毁 token）

├ updateFocusedWindowLocked() 重找焦点

└ Transaction 移除 Layer

典型坑：Activity 已 finish 但窗口被系统保活到动画结束——onDestroy 不等于窗口消失。

## 七、Insets 与输入分发

### 7.1 Insets（Android 11+ 重构）

•InsetsState：一屏所有 Insets 源的集合（statusBars、navigationBars、captionBar、ime、systemGestures、mandatorySystemGestures、tappableElement、displayCutout）

•InsetsSource / InsetsSourceControl：WMS 侧控制源；App 侧 InsetsController 消费

•下发：WMS.relayoutWindow → InsetsState → ViewRootImpl → InsetsController → View.onApplyWindowInsets → WindowInsets

•App API：WindowInsetsControllerCompat、setOnApplyWindowInsetsListener、WindowCompat.setDecorFitsSystemWindows

•旧方案（View.setSystemUiVisibility、mStableInsets）已废弃

### 7.2 输入分发

InputManagerService (Java) → native InputManager

├ InputReader  (读 /dev/input/event*)

└ InputDispatcher (分发)

↑

WMS.InputMonitor.updateInputWindows()

1.addWindow 时创建 InputChannel 对：一个 fd 给 App（WindowInputEventReceiver），一个注册到 InputDispatcher

2.InputMonitor.updateInputWindows()：把窗口的 InputWindowHandle（frame、touchableRegion、flags、layer、focusable）打包传给 InputDispatcher.setInputWindows()

3.焦点窗口：mCurrentFocus / mFocusedApp；WindowState.canReceiveKeys() 决定资格

4.触摸区域裁剪：touchableRegion（受 FLAG_NOT_TOUCH_MODAL 等影响）防止点透

5.ANR：无焦点窗口 / 事件 5 秒未响应 → AMS.inputDispatchingTimedOut → ANR 弹窗

## 八、核心面试题 20 问

### Q1：WMS 和 SurfaceFlinger 的分工是什么？

WMS 决定「窗口在哪、多大、谁在上面、谁能收事件」，用 SurfaceControl 描述；SurfaceFlinger 负责「分配 buffer、合成、送显」。

WMS 不碰一个像素，SF 不关心业务层级含义。 两者通过 SurfaceControl（跨进程轻量 Layer 句柄）+ SurfaceControl.Transaction 协作。

### Q2：Activity、Window、View 三者关系？

- Activity 是四大组件，持有 PhoneWindow

- Window（PhoneWindow）是窗口抽象，持有 DecorView，在 Activity.attach() 中创建

- DecorView 是顶层 View，在 setContentView() 时创建

一个 Activity 对应一个 PhoneWindow，对应一个 DecorView，对应一个 ViewRootImpl，对应一个 WindowState（WMS 侧）。

### Q3：ViewRootImpl 在架构里的位置？

它是 App 侧窗口的「驻 System 代办」：

- 向上：mWindowSession（IWindowSession）调 WMS

- 向下：mWindow（W extends IWindow.Stub）接 WMS 回调（resized、windowFocusChanged、dispatchAppVisibility）

- 向下：setView() / performTraversals() 驱动 View 树 measure/layout/draw

- 侧向：WindowInputEventReceiver 收输入事件

一个窗口对应一个 ViewRootImpl，这也是「子线程不能更新 UI」的校验执行者（checkThread()）。

### Q4：Surface 什么时候创建？

addWindow只登记 WindowState。真正的 SurfaceControl 在首次 relayoutWindow() 时由 WindowStateAnimator.createSurfaceLocked() 创建，App 侧 mSurface.copyFrom(mSurfaceControl) 拿到。

与 SurfaceFlinger 的连接（SurfaceSession）则在该进程第一个窗口 attach() 时建立。

### Q5：WindowToken 是干嘛的？为什么必须有？

窗口的身份分组凭证。ActivityRecord extends WindowToken，IME/壁纸各有独立 token。

作用：① 成组管理与成组销毁（进程死了整棵子树一起清）；② 限制谁能挂窗口（子窗口必须依附父窗口）；③ 安全模型，防止 App 伪造系统窗口身份。

### Q6：PopupWindow / Dialog 为什么必须用 Activity 的 Context？

子窗口的 attrs.token必须取父窗口的 IWindow，WMS 在 addWindow 时会校验父窗口存在。Application Context 没有关联窗口，拿不到 token，会抛 BadTokenException。

延伸（WindowLeaked）：Activity 销毁时整棵 WindowState 子树一起移除，如果 Dialog 没 dismiss，就会报 Activity has leaked window ... that was originally added here。

### Q7：窗口的 layer 是怎么算出来的？

① mBaseLayer = 类型基础序号 × 10000 + 1000

② 子窗口再加 mSubLayer（-3 ~ +3）

③ 同级兄弟用 setRelativeLayer() 按 children 索引排序

④ 动画层用 leash 单独隔离，不污染真实层级

### Q8：为什么 WMS 卡顿会导致 AMS 的 ANR？

Android 10 起 WMS 与 ATMS 共用 mGlobalLock（WindowManagerGlobalLock）。WMS 持锁时间过长会阻塞 ATMS 的所有 Activity 调度，进而触发输入/广播超时 ANR。

这也是 Android 12 把转场逻辑外移到 SystemUI（Shell）的动机之一——减少 system_server 负担与持锁时间。

### Q9：SurfaceView 为什么能"挖洞"显示视频？

SurfaceView 的子窗口类型是 TYPE_APPLICATION_MEDIA，mSubLayer = -2，位于父窗口之下。WMS 会在父窗口上挖一个透明洞（ViewRootImpl 通知父窗口该区域不做绘制 / 设置 punch hole），让下面的独立 Surface 露出来。

因此 SurfaceView 拥有独立的 Surface 和独立的渲染线程，不走 View 树的绘制流程，性能更好但无法做变换动画（Android 12 引入 SurfaceControlViewHost 缓解）。

### Q10：Toast 是窗口吗？为什么 Application Context 也能弹？

是。Toast 由 NotificationManagerService 通过 ToastPresenter 添加到 WMS，使用系统内部窗口类型，token 由系统持有，不依赖 App 的 Activity。

也正因如此，Toast 的显示受系统管控（Android 11+ 后台 App 的自定义 Toast 被限制，只能显示文本 Toast）。

### Q11：IME 怎么知道弹给哪个窗口？

WindowManagerInternal.updateInputMethodTargetWindow()：WMS 选出 mInputMethodTarget（当前焦点 App 的窗口），IME 的 WindowToken 与之关联。

InsetsState 里把 IME 作为 InsetsSource（type = ime）下发给目标窗口，App 侧 InsetsController 据此做输入法动画（WindowInsetsAnimation，Android 11+ 可做到跟手）。

### Q12：输入事件是怎么到 View 的？

InputReader 读 /dev/input → InputDispatcher

→ 根据 WMS 同步的窗口列表 + 焦点 + touchableRegion 选中目标窗口

→ 通过 InputChannel 的 fd 发给 App

→ WindowInputEventReceiver.onInputEvent()

→ ViewRootImpl.deliverInputEvent()

→ View.dispatchTouchEvent() → 沿 View 树分发

→ 无人消费 → Activity.onTouchEvent()

### Q13：WMS 里的焦点窗口是什么？ANR 怎么触发？

- mCurrentFocus：能接收按键事件的窗口，WindowState.canReceiveKeys() 决定资格

- mFocusedApp：当前聚焦的 App

ANR 路径：InputDispatcher 发现无焦点窗口或事件 5 秒内未被消费 → 回调 AMS.inputDispatchingTimedOut() → 弹 ANR 对话框。所以「WMS 大锁卡住」→「窗口无法响应」→「ANR」是一条完整因果链。

### Q14：窗口动画的 leash 机制是什么？为什么这么设计？

SurfaceAnimator 在动画开始时创建一层 SurfaceControl（leash，皮带），把原窗口 Surface reparent 到 leash 下，动画只改 leash 的 layer / matrix / alpha / crop；动画结束再 reparent 回原父节点并销毁 leash。

好处：动画期间窗口"暂时脱离"真实层级树，不影响其他窗口的 layer 计算，也避免动画中途窗口增删导致层级错乱。

### Q15：Android 12 的 Shell Transitions 是什么？为什么要搬到 SystemUI？

| 版本 | 机制 |
| --- | --- |
| ≤ Android 11 | AppTransition 在 system_server 内跑，与 WMS 共用大锁 |
| Android 12+ | Shell Transitions：转场编排移到 SystemUI（Shell 进程），通过 WindowContainerTransaction 批量提交给 WMS |

原因：① 减少 system_server 负担与 mGlobalLock 持锁时间；② WindowContainerTransaction 提供批量、原子的窗口树变更；③ 让远程动画（RemoteAnimation）成为一等公民；④ 分屏/自由窗口等多窗口形态需要统一的编排层。

### Q16：多窗口（分屏 / PiP / 自由窗口）是怎么实现的？

由 WindowOrganizerController + WindowContainerTransaction 驱动：SystemUI（Shell）作为"组织者"，批量提交窗口树变更，WMS 在 mGlobalLock 内一次性 apply。

- 分屏：Shell 的 StageCoordinator，把两个 Task reparent 到左右 Stage

- PiP：PinnedTaskController，Task 进入 pinned 模式

- 自由窗口：FreeformTaskTransitionHandler

- 桌面窗口化（大屏）：Android 13+ DesktopMode

### Q17：addWindow 和 relayoutWindow 各做了什么？区别？

|  | addWindow | relayoutWindow |
| --- | --- | --- |
| 时机 | 窗口首次添加（setView） | 每次尺寸/可见性变化、performTraversals |
| 职责 | 校验权限、建 WindowToken/WindowState、attach() 建 SurfaceSession、挂树 | 创建/更新 SurfaceControl、算 frame、下发 layer 属性、更新 Insets |
| Surface | 不创建 | 首次在此创建 |

### Q18：Android 11 的 Insets 重构改了什么？为什么？

旧方案问题：View.setSystemUiVisibility() 是一个全局 flag，语义混乱；mStableInsets 等只描述了"稳定区域"，无法表达键盘/手势区域，也无法支持输入法跟手动画。

新方案：

•InsetsState / InsetsSource：把每个系统栏/IME/手势区抽象为独立的 Inset 源，可分别显示/隐藏/动画

•InsetsController（App 侧）/ InsetsStateController（WMS 侧）：双向控制

•WindowInsetsAnimation：支持输入法等 Inset 的跟手动画（Android 11+）

### Q19：系统窗口（悬浮窗）需要什么权限？版本有什么变化？

•应用要显示系统级悬浮窗需 SYSTEM_ALERT_WINDOW（需用户手动授权，"显示在其他应用上层"）

•系统进程/SystemUI 需 INTERNAL_SYSTEM_WINDOW

•Android O 起：TYPE_PHONE、TYPE_SYSTEM_ALERT、TYPE_TOAST 等被废弃，统一改用 TYPE_APPLICATION_OVERLAY

•Android Q/11 起：TYPE_TOAST 受限，Toast 改由系统 ToastPresenter 托管

### Q20：Activity 启动过程中 WMS 参与了哪些环节？

1.realStartActivityLocked 前：ATMS 需要 WindowProcessController 判断进程状态

2.StartingWindow / SplashScreen（Android 12+）：StartingSurfaceController 通过 WMS 添加一个系统绘制的启动窗口，在 App 首帧就绪前遮住空白

3.handleResumeActivity → wm.addView()：第一次真正 addWindow，WMS 建 WindowState 与 SurfaceSession

4.relayoutWindow：首次创建 SurfaceControl，App 才能画像素

5.InputMonitor.updateInputWindows()：把新窗口同步给 InputDispatcher，窗口开始接收触摸

6.首帧绘制完成 → finishDrawingWindow() → WMS 决定切换显示（配转场动画）

## 九、加分关键词清单

•WindowContainer 统一树（Android 10 重构）

•mGlobalLock 与 ATMS 共用 → ANR 因果链

•WindowToken / ActivityRecord extends WindowToken

•SurfaceControl 作为跨进程 Layer 句柄

•leash 动画机制（SurfaceAnimator）

•BLASTBufferQueue（Android 11+）

•InsetsState / InsetsSource / InsetsStateController（Android 11+）

•WindowContainerTransaction + WindowOrganizerController（Android 12+ Shell Transitions）

•DisplayPolicy / DisplayCutout / DisplayFrames

•punch hole（SurfaceView 挖洞）

## 十、避坑清单

| ❌ 错误说法 | ✅ 正确 |
| --- | --- |
| 「WMS 负责绘制窗口」 | WMS 只管几何与层级，像素由 App 画、SF 合成 |
| 「addWindow 时就创建了 Surface」 | Surface 在首次 relayoutWindow 才创建 |
| 「ActivityRecord 只是 ATMS 的」 | 它继承 WindowToken，同时挂在 WMS 的树上 |
| 「PhoneWindow 在 setContentView 创建」 | PhoneWindow 在 Activity.attach()，DecorView 在 setContentView() |
| 「onDestroy 后窗口就没了」 | 退场动画期间窗口被保活，可能晚于 onDestroy 销毁 |
| 「WMS 和 ATMS 各自加锁」 | 共用 mGlobalLock |
| 「ApplicationThread 是主线程」 | 是 Binder 服务端，执行在 Binder 线程，再切主线程 |
| 「子窗口 layer 比父窗口高」 | 取决于 mSubLayer，TYPE_APPLICATION_MEDIA 是 -2（更低） |

### 附：可深挖的三个方向（挑一个准备成 5 分钟专题）

1.Insets 与输入法动画：InsetsStateController → InsetsController → WindowInsetsAnimation 完整链路

2.Shell Transitions：WindowContainerTransaction 如何批量原子地变更窗口树

3.输入分发与 ANR：从 InputReader 到 checkThread，以及 WMS 大锁导致 ANR 的完整因果链