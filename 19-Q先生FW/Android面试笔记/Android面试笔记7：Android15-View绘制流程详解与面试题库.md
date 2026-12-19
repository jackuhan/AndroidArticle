原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483737&idx=1&sn=321404fcc21e532402f2a62bc7e92900&chksm=f40bf1a2c37c78b496038f3b72f2acde27235ec0a5516d08f10111fe6725a59718ded72c7a5c

# Android面试笔记7：Android15-View绘制流程详解与面试题库

公众号：Q先生的奇思妙想 | 作者：Q先生 | 发布时间：2026-11-05 10:55

![封面图](Android面试笔记7：Android15-View绘制流程详解与面试题库_img_01.jpg)


从 setContentView 到 SurfaceFlinger 的完整链路

measure / layout / draw  ·  同步屏障  ·  RenderNode  ·  BLAST 合成

配套 24 道高频面试题

标准答案  ·  加分点  ·  常见陷阱  ·  考前速查表

适用版本：Android 15（API 35）

整理日期：2026 年 11 月 5 日

文档版本：v1.0

目　录

第一部分　原理详解

1  整体链路总览

2  触发阶段：从 requestLayout 到 scheduleTraversals

3  执行阶段：performTraversals 骨架与 relayoutWindow

4  Measure：约束协商与缓存机制

5  Layout：坐标确定与布局失效

6  Draw：绘制顺序、RenderNode 与提交流水线

7  Android 15 上真正值得注意的变化

8  源码阅读顺序与关键类

9  排障与优化清单

第二部分　面试题库

一  答题方法论：三段式结构与时间分配

二  基础必答（Q1 – Q8）

三  源码进阶（Q9 – Q15）

四  Android 15 专项（Q16 – Q19）

五  场景与设计（Q20 – Q24）

六  考前速查表

附录

A  术语表

说明：本文所有源码位置基于 AOSP 15（Android 15 / API 35），方法名与调用顺序与 Android 8.0 以来的主线保持一致，差异点在第七章单独标注。

PART 01

原理详解

把一帧拆开看：谁触发、谁调度、谁测量、谁绘制、谁上屏。

1  整体链路总览

先把结论摆出来：Android 15 的 View 绘制仍然是 measure（测量）→ layout（布局）→ draw（绘制）三阶段，由 ViewRootImpl.performTraversals() 统一调度；第 15 版真正变化的是“帧的驱动方式”“缓冲区提交方式”和“窗口与 Insets 的规则”，而不是这三阶段的语义。

1.1 一帧的完整生命周期

setContentView()                 // 构建 View 树，尚未测量

|

WindowManager.addView()

|

ViewRootImpl.setView()           // 一个窗口对应一个 ViewRootImpl

|  requestLayout() / invalidate()

v

scheduleTraversals()             // (1) 插入同步屏障

|                          // (2) Choreographer.postCallback(TRAVERSAL)

(Vsync 到来)

|

Choreographer.doFrame() -> CALLBACK_TRAVERSAL -> mTraversalRunnable

|

doTraversal()                    // (3) 移除同步屏障

v

performTraversals()              // (4) 核心骨架，一帧的总入口

|-- relayoutWindow()        //     向 WMS 申请/更新 Surface

|-- performMeasure()        //     测量

|-- performLayout()         //     布局

|-- performDraw()           //     绘制 + 提交

|     |-- ThreadedRenderer.draw()   (硬件加速，默认)

|     '-- drawSoftware()             (软件绘制)

v

RenderThread -> GPU -> BLASTBufferQueue -> SurfaceFlinger -> HWC

注意最后一行：应用进程只负责“生产一帧”，真正让像素出现在屏幕上的是 SurfaceFlinger 与硬件合成器（HWC）。面试中能把“生产”和“合成”分开讲，层次立刻不一样。

1.2 三层调度模型

理解整条链路，最好先分清三个层次的职责：

| 层次 | 职责 | 关键类 / 组件 |
| --- | --- | --- |
| 应用进程 | 生产一帧：测量、布局、录制绘制指令 | Choreographer、ViewRootImpl、ThreadedRenderer |
| 跨进程传递 | 把缓冲区与窗口状态原子地交给系统 | SurfaceControl.Transaction、BLASTBufferQueue |
| 系统服务 | 合成一帧：图层混合、送显 | SurfaceFlinger、HWC、Display |

三者通过 Vsync 对齐：应用的 doFrame 与 SF 的合成都挂在同一个 vsync 时间轴上，这也是“掉帧”能被精确定位到某一侧的原因。

1.3 三个最常见的误解

▪误解一：measure 一定执行 onMeasure。实际上 measure() 有三层短路：spec 未变且未强制布局时直接返回；ViewGroup 还有 mMeasureCache 命中即复用。

▪误解二：invalidate 只重绘自己。脏区会沿父链合并上报，硬件加速下以 RenderNode 为单位重录，父节点不重录但脏区范围会影响合成。

▪误解三：performTraversals 只跑一次。首帧、窗口尺寸变化、软键盘弹出、动画、内容变更都会触发新一轮遍历，一次 setContentView 往往对应多次 performTraversals。

记忆锚点：同步屏障 + Choreographer 等 Vsync → performTraversals 三阶段 → RenderNode 录制 → RenderThread 提交 → BLAST → SurfaceFlinger 合成。

2  触发阶段：从 requestLayout 到 scheduleTraversals

2.1 setContentView 到底做了什么

▪Activity.setContentView() 委托给 PhoneWindow.setContentView()，由 LayoutInflater 把 XML 解析成 View 树。

▪解析结果被 addView 到 DecorView 中 id 为 android.R.id.content 的 FrameLayout 上；此时 View 只有层级关系，没有任何尺寸。

▪ActivityThread.handleResumeActivity() 调用 WindowManager.addView(decorView, lp)，最终创建 ViewRootImpl 并执行 setView()。

▪setView() 内部 requestLayout()，真正把这一帧排进调度队列；Surface 在随后的 relayoutWindow() 中才被创建或更新。

2.2 调度：同步屏障 + Choreographer

scheduleTraversals() 是整条链路的“发令枪”，Android 15 的实现与旧版一致：

void scheduleTraversals() {

if (!mTraversalScheduled) {

mTraversalScheduled = true;

// 1) 同步屏障：Vsync 之前不处理普通消息

mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();

// 2) 注册到下一个 Vsync 的 CALLBACK_TRAVERSAL

mChoreographer.postCallback(

Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null);

notifyRendererOfFramePending();

}

}

两个细节值得展开：

▪同步屏障（Sync Barrier）：插入一条 target 为 null 的屏障消息，之后消息队列只返回异步消息（setAsynchronous(true)），普通 Handler 消息被挡在后面。Choreographer 投递的正是异步消息，因此能越过屏障优先生效；doTraversal() 的第一件事就是 removeSyncBarrier()。目的是保证“Vsync 一到，遍历立刻执行”，不被队列里堆积的点击、广播、post 任务拖后。

▪Choreographer：帧的唯一时间基准。它把输入、动画、Insets 动画、遍历、提交五类回调绑定在同一个 vsync 上，顺序为 INPUT → ANIMATION → INSETS_ANIMATION → TRAVERSAL → COMMIT。同一帧内多次 invalidate 只会产生一次遍历，靠的就是 mTraversalScheduled 这个布尔位。

▪Vsync 来源：DisplayEventReceiver 通过 requestNextVsync() 向 SurfaceFlinger 注册，SF 在下一个 vsync 通过 sendEvents 回调到 FrameDisplayEventReceiver.onVsync() → doFrame()。

2.3 requestLayout / invalidate / postInvalidate

| 方法 | 作用范围 | 触发的阶段 | 线程约束 |
| --- | --- | --- | --- |
| requestLayout() | 自身向上冒泡，置 PFLAG_FORCE_LAYOUT | measure + layout（可能伴随 draw） | 主线程 |
| invalidate() | 自身脏区，沿父链合并上报 | 仅 draw | 主线程 |
| postInvalidate() | 同上 | 仅 draw | 任意线程（内部 post 回主线程） |

两个容易失分的点：

▪requestLayout() 之后不一定重绘；若布局结果没有变化，draw 可能被跳过。

▪invalidate() 不会触发测量。如果 View 尺寸依赖内容（例如 wrap_content 的 TextView 文案变长），只 invalidate 会导致内容被裁切，必须 requestLayout()。

3  执行阶段：performTraversals 骨架与 relayoutWindow

performTraversals() 是 Android 中最长的方法之一（上千行），但主干可以压成下面几行：

private void performTraversals() {

getRunQueue().executeActions();        // 处理 pending 的 HandlerAction

relayoutWindow(params, ...);           // 关键：向 WMS 申请窗口与 Surface

// 得到 mSurfaceControl / mSurface，以及最新 Insets、尺寸、缩放

performMeasure(childWidthSpec, childHeightSpec);

performLayout(lp, mWidth, mHeight);

performDraw();

// 帧尾：处理残留脏区、下一帧回调

}

3.1 relayoutWindow 为什么重要

▪它是一次跨进程调用（IWindowSession.relayout），返回窗口的可见区域、Insets、Surface 尺寸与格式。

▪根 MeasureSpec 的尺寸就来自这里，而不是“屏幕分辨率”；分屏、折叠屏、悬浮窗、多窗口中三者都可能不同。

▪Android 15 强制 edge-to-edge 后，状态栏与导航栏不再“扣掉”窗口区域，Insets 变成需要应用自行消费的信息，这一步的返回值语义变化直接影响布局结果。

▪SurfaceControl.Transaction 在这里被填充几何、裁剪、帧率等参数，与应用缓冲区一起原子提交。

3.2 根 MeasureSpec 的生成规则

private int getRootMeasureSpec(int windowSize, int measurement) {

switch (measurement) {

case MATCH_PARENT:

return MeasureSpec.makeMeasureSpec(windowSize, MeasureSpec.EXACTLY);

case WRAP_CONTENT:

return MeasureSpec.makeMeasureSpec(windowSize, MeasureSpec.AT_MOST);

default:

return MeasureSpec.makeMeasureSpec(measurement, MeasureSpec.EXACTLY);

}

}

所以 DecorView 的测量输入永远是“窗口尺寸 + EXACTLY/AT_MOST”，自定义 View 拿到的约束是父容器层层传递下来的结果。

4  Measure：约束协商与缓存机制

4.1 MeasureSpec 的结构

MeasureSpec 把一个 32 位 int 拆成“高 2 位模式 + 低 30 位尺寸”，目的是避免测量过程中产生大量对象：

| 模式 | 含义 | 典型产生场景 |
| --- | --- | --- |
| EXACTLY | 尺寸已确定，子 View 必须遵守 | 父容器给 match_parent 或固定 dp |
| AT_MOST | 不得超过给定值（上限） | 父容器给 wrap_content |
| UNSPECIFIED | 无约束，由子 View 自行决定 | ScrollView 测量子 View、ListView 测量 item |

关键认知：MeasureSpec 不是 View 的属性，而是父 → 子传递的参数。同一个 View 放进不同的父容器，完全可能得到不同的测量结果。

4.2 子 MeasureSpec 的合成规则

ViewGroup.getChildMeasureSpec(parentSpec, padding + margins, childDimension) 的完整规则如下，建议直接背下来：

| 子 LayoutParams | 父 EXACTLY | 父 AT_MOST | 父 UNSPECIFIED |
| --- | --- | --- | --- |
| 固定值（>= 0） | EXACTLY 该值 | EXACTLY 该值 | EXACTLY 该值 |
| match_parent | EXACTLY 父可用尺寸 | AT_MOST 父可用尺寸 | UNSPECIFIED 0 |
| wrap_content | AT_MOST 父可用尺寸 | AT_MOST 父可用尺寸 | UNSPECIFIED 0 |

表中“父可用尺寸”= 父 specSize − padding − 子 margin。这解释了一个经典现象：把 wrap_content 的 View 放进 ScrollView，高度会变成 UNSPECIFIED，从而可以无限延伸。

4.3 分发：measure 的三层短路

public final void measure(int widthSpec, int heightSpec) {

// (1) 输入缓存：spec 未变且没有强制布局 -> 直接返回

if ((mPrivateFlags & PFLAG_FORCE_LAYOUT) == PFLAG_FORCE_LAYOUT

|| widthSpec != mOldWidthMeasureSpec

|| heightSpec != mOldHeightMeasureSpec) {

...

onMeasure(widthSpec, heightSpec);

// (2) 输出校验：必须调用 setMeasuredDimension

if ((mPrivateFlags & PFLAG_MEASURED_DIMENSION_SET)

!= PFLAG_MEASURED_DIMENSION_SET) {

throw new IllegalStateException("onMeasure() did not set the"

+ " measured dimension by calling setMeasuredDimension()");

}

}

mOldWidthMeasureSpec = widthSpec;

mOldHeightMeasureSpec = heightSpec;

}

第三层在 ViewGroup：measureChildWithMargins() 内部使用 mMeasureCache（LongSparseLongArray），key 由两个 spec 组合而成，命中则直接复用上次的测量尺寸。这三层机制意味着：自定义 View 必须以“纯函数”的方式实现 onMeasure —— 相同 spec 必须得到相同结果，否则缓存会给出错误尺寸。

4.4 自定义 View 的正确写法

@Override

protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {

int desiredW = (int) (dp(120) + getPaddingLeft() + getPaddingRight());

int desiredH = (int) (dp(80)  + getPaddingTop()  + getPaddingBottom());

setMeasuredDimension(

resolveSize(desiredW, widthMeasureSpec),

resolveSize(desiredH, heightMeasureSpec));

}

resolveSize() 会按模式取“内容尺寸”和“上限”的较小值；如果还要把“超过上限”这个状态传给父容器（例如 TextView 的省略号逻辑依赖它），用 resolveSizeAndState() 并把结果与 MEASURED_STATE_TOO_SMALL 合并。

5  Layout：坐标确定与布局失效

5.1 入口与执行顺序

private void performLayout(WindowManager.LayoutParams lp,

int desiredWindowWidth, int desiredWindowHeight) {

host.layout(0, 0, host.getMeasuredWidth(), host.getMeasuredHeight());

}

// View.layout -> setFrame(l, t, r, b) -> onLayout(changed, l, t, r, b)

▪layout() 先用 setFrame() 写入 mLeft/mTop/mRight/mBottom，四个边界发生变化时会触发自身的 invalidate。

▪ViewGroup.onLayout() 是抽象方法，由具体容器决定子 View 的坐标，例如 LinearLayout 沿主轴累加、RelativeLayout 做两轮依赖求解。

▪Layout 阶段不产生任何像素，但会改变几何，从而改变 RenderNode 的位置与脏区，是“屏幕闪烁/重影”类问题的常见来源。

5.2 为什么布局比绘制更“贵”

布局是从根节点向下的一次完整遍历，且无法像绘制那样只重录局部——一个 requestLayout 可能让整条子树重新测量。因此工程上的基本原则是：能只改绘制属性（颜色、透明度、位移用 translationX/Y）就不要改布局属性（width、margin、padding）。

6  Draw：绘制顺序、RenderNode 与提交流水线

6.1 View.draw 的固定顺序

public void draw(Canvas canvas) {

// 1. 背景

drawBackground(canvas);

// 2. 自身内容（ViewGroup 一般不实现）

onDraw(canvas);

// 3. 子 View

dispatchDraw(canvas);

// 4. 前景、滚动条、overlay

onDrawForeground(canvas);

// 5. 默认焦点高亮

drawDefaultFocusHighlight(canvas);

}

记成五个字：背 → 自 → 子 → 前 → 焦。自定义 ViewGroup 只应重写 dispatchDraw；若要把装饰画在子 View 之上，在 dispatchDraw 之后再画，或重写 onDrawForeground。

6.2 硬件加速：DisplayList 与 RenderNode

开启硬件加速后，draw 的产物不是像素，而是绘制指令树。每个 View 持有一个 RenderNode，录制过程如下：

// View.updateDisplayListIfDirty()

if (!renderNode.hasDisplayList()

|| (mPrivateFlags & PFLAG_DRAWING_CACHE_VALID) == 0) {

renderNode.beginRecording(width, height);

draw(canvas);           // 只记录 drawRect / drawText / save-restore...

renderNode.endRecording();   // 生成 DisplayList

}

▪invalidate() 只清掉自身的 PFLAG_DRAWING_CACHE_VALID，父节点保留对子 RenderNode 的引用，不重新录制。

▪RenderThread 合成时复用未变化的节点，只对脏节点重新栅格化，脏区由 damage 矩形限定。

▪因此“列表滚动 100 个 item”并不等于“重绘 100 个 item”：只有进入视口的 item 会被录制，这也是 RecyclerView 相比手写 LinearLayout 堆叠的核心优势。

▪自定义 onDraw 里应避免创建对象（Paint、Rect、Path 用成员变量），因为每帧录制都会执行这些代码。

6.3 软件绘制与硬件绘制的差别

| 维度 | 软件绘制 | 硬件绘制（默认） |
| --- | --- | --- |
| 入口 | drawSoftware() | ThreadedRenderer.draw() |
| 绘制目标 | Surface.lockCanvas() 的 CPU Canvas | RenderNode 录制 → RenderThread |
| 光栅化 | UI 线程 CPU 直接画 | RenderThread + GPU（Skia） |
| 提交 | unlockCanvasAndPost() | queueBuffer → BLASTBufferQueue |
| 局部刷新 | 依赖 dirty rect，仍整块处理 | RenderNode 树复用，代价约等于脏子树 |
| 典型瓶颈 | 复杂路径、阴影、大图缩放 | 首帧录制、纹理上传、过度绘制 |

6.4 交付与合成

ThreadedRenderer.draw()

|-- updateRootDisplayList(view, callbacks)   // UI 线程：同步 RenderNode 树

|-- mProxy.setRenderCallback(...)            // 交给 RenderThread

'-- RenderThread: CanvasContext.draw()

-> SkiaPipeline / SkSurface(GPU)

-> GPU 光栅化 -> EGL Surface -> queueBuffer

-> BLASTBufferQueue -> SurfaceFlinger 合成 -> HWC 上屏

这条流水线带来两个直接结论：其一，UI 线程只负责“录制”，像素生成在 RenderThread，因此 UI 线程卡顿不一定立即表现为花屏，而会推迟下一帧录制；其二，真正决定“什么时候看到画面”的是 SurfaceFlinger 的合成节奏，应用侧只能尽量按时交付。

7  Android 15 上真正值得注意的变化

这一章是区分“背过八股”与“真的跟进过版本”的地方。Android 15 没有重写绘制流程，但下列五点会实实在在影响业务代码：

7.1 强制 edge-to-edge（targetSdk 35）

▪Window.setDecorFitsSystemWindows(true) 的语义失效，内容默认延伸到状态栏与导航栏下方。

▪relayoutWindow() 返回的 Insets 从“窗口被扣掉的区域”变成“应用需要自行避让的区域”，根 MeasureSpec 的可用尺寸相应变大。

▪布局需要显式消费 WindowInsets（ViewCompat.setOnApplyWindowInsetsListener），fitsSystemWindows 已不推荐。

▪绘制管线不变，但背景图/背景色会被系统栏覆盖，需要处理对比度、手势区域与输入法遮挡。

7.2 逐 View 的帧率控制（API 35 新增）

▪新增 View.setRequestedFrameRate(float) / getRequestedFrameRate()，以及 addOnFrameRateChangeCallback(View.OnFrameRateChangeListener)。

▪链路：View 请求 → ViewRootImpl 汇总（取子树中的有效请求）→ SurfaceControl.Transaction#setFrameRate → SurfaceFlinger 决策 → 影响 Choreographer 的 vsync 节奏。

▪它改变的是“多久画一次”，不是“怎么画”。视频播放（24/30fps 内容）降频省电、手写笔与游戏提帧，都靠这套 API。

▪与 WindowManager.LayoutParams.preferredRefreshRate 的区别：粒度从窗口细化到 View。

7.3 BLASTBufferQueue 成为绝对主流

BLAST = BufferQueue + Transaction 的原子提交。传统路径中，缓冲区提交与窗口几何（位置、裁剪、变换、z 序）分两步到达 SurfaceFlinger，中间可能被合成，出现“新帧配旧几何”的撕裂或闪烁。BLAST 把 setBuffer 与 setGeometry/setTransform/setFrameRate 放进同一个 SurfaceControl.Transaction，一次 apply，保证像素与窗口状态严格对应。

7.4 FrameTimeline 与 JankStats 更完善

Choreographer.FrameData#getFrameTimelines() 可以拿到 expectedPresentTime、gpuDeadline、startTime 等数据，把一帧拆成“应用生产”和“系统合成”两段，卡顿归因从“感觉卡”变成“哪一段超时”。配合 androidx.metrics 的 JankStats，还能自动关联当前页面状态（如“列表滚动中”）。

7.5 渲染后端持续统一

硬件路径统一为 HardwareRenderer → CanvasContext → SkiaPipeline，RenderNode 的能力（RenderEffect 模糊、着色器）持续增强。但这些都属于“怎么画”的优化，三阶段骨架、View.draw 的五步顺序、MeasureSpec 语义均未改变。

一句话总结：Android 15 的“绘制流程”没重写，“绘制之外的一切”（窗口、帧率、提交、合成）在持续演进。

8  源码阅读顺序与关键类

按下面的顺序读，比从 View.java 第一行开始硬啃高效得多：

frameworks/base/core/java/android/view/

ViewRootImpl.java      setView / scheduleTraversals / doTraversal

performTraversals / performMeasure|Layout|Draw

relayoutWindow / drawSoftware

View.java              measure / layout / draw / onDraw

invalidateInternal / damageInParent

updateDisplayListIfDirty

ViewGroup.java         measureChildren / getChildMeasureSpec / dispatchDraw

ThreadedRenderer.java  draw / updateRootDisplayList

Choreographer.java     postCallback / doFrame / CALLBACK_TRAVERSAL

DisplayEventReceiver.java   Vsync 请求

libs/hwui/renderthread/         CanvasContext / SkiaPipeline

frameworks/native/libs/gui/     BLASTBufferQueue.cpp

frameworks/native/services/surfaceflinger/

9  排障与优化清单

| 现象 | 常见根因 | 定位手段 |
| --- | --- | --- |
| 掉帧、滑动卡顿 | onDraw/onMeasure 中有耗时逻辑；频繁 requestLayout | FrameTimeline、Systrace 的 Choreographer#doFrame |
| 过度绘制、发热 | 多层背景叠加、无裁剪的大图绘制 | 开发者选项 → 调试 GPU 过度绘制 |
| 局部刷新失效 | 未按脏区绘制，或调用了无参 invalidate | 改用 invalidate(l, t, r, b)，检查 clipRect |
| 首帧慢 | setContentView 前后做重活、布局层级过深 | Displayed 日志、WMS relayout 耗时 |
| 花屏、闪烁 | 手动 lockCanvas 与渲染线程竞争 | SurfaceView/TextureView 生命周期回调 |

PART 02

面试题库

24 道高频题：标准答案 + 加分点 + 常见陷阱。

一  答题方法论：三段式结构与时间分配

同一道题，初级答“是什么”，高级答“为什么这样设计”。建议固定用三段式组织语言：

▪结论先行：一句话给出判断，例如“绘制流程分三阶段，由 performTraversals 统一调度”。

▪源码依据：给出类名、方法名、关键字段（如 mTraversalScheduled、postSyncBarrier、PFLAG_DRAWING_CACHE_VALID），证明不是背结论。

▪工程实践：落到一次真实的性能优化或问题排查，说明你知道这些机制在业务里的价值。

时间分配：基础题 1~2 分钟讲清即可，不要恋战；源码题 3~5 分钟，重点讲“为什么这样设计”；场景题可以主动画链路图，把面试官带入你的分析框架。

使用建议：先遮住答案自己口述一遍，再对照“加分点”补差异；只背结论的题，面试官追问一层就会露馅。

二  基础必答（Q1 – Q8）

Q1  说一下 View 的绘制流程？

标准答案

核心是三大阶段：measure（测量）→ layout（布局）→ draw（绘制），由 ViewRootImpl.performTraversals() 统一调度。完整链路是：

setContentView 构建 View 树

-> WindowManager.addView

-> ViewRootImpl.setView

-> requestLayout / invalidate

-> scheduleTraversals：postSyncBarrier + postCallback(TRAVERSAL)

-> Vsync -> doTraversal -> performTraversals

relayoutWindow -> performMeasure -> performLayout -> performDraw

-> RenderThread 提交 -> BLAST -> SurfaceFlinger -> HWC

其中 measure 决定尺寸，layout 决定位置，draw 产生绘制指令并提交。

加分点

▪补充“performTraversals 在一帧内通常只执行一次，一次 setContentView 往往对应多次遍历（首帧、relayout、动画）”。

▪能说出 relayoutWindow 的存在，说明知道“Surface 是向 WMS 申请来的”，而不是凭空就有。

陷阱：只答“measure、layout、draw 三个词”，说不出 ViewRootImpl 与 Choreographer，通常只能按初级定级。

Q2  MeasureSpec 是什么？三种模式分别什么含义？

标准答案

MeasureSpec 是把父容器的约束编码进一个 32 位 int：高 2 位是模式，低 30 位是尺寸，避免测量过程中大量创建对象。

| 模式 | 含义 | 典型场景 | EXACTLY |
| --- | --- | --- | --- |
| 尺寸已确定，必须遵守 | match_parent 或固定 dp | AT_MOST | 不得超过给定上限 |
| wrap_content | UNSPECIFIED | 无约束，自行决定 | ScrollView 测量子 View |

合成由 ViewGroup.getChildMeasureSpec(parentSpec, padding + margins, childDimension) 完成，本质是“父约束 + 自身 LayoutParams”求交。

加分点

▪指出 MeasureSpec 是父 → 子传递的参数，不是 View 的属性，同一 View 在不同父容器中结果不同。

▪能说出固定值/margin 参与计算的细节：可用尺寸 = 父 specSize − padding − 子 margin。

Q3  为什么自定义 View 只重写 onDraw，wrap_content 会失效？

标准答案

View.onMeasure() 的默认实现调用 getDefaultSize(getSuggestedMinimumWidth(), widthSpec)，而 getDefaultSize 对 AT_MOST 和 EXACTLY 做了相同处理——直接返回 specSize。也就是说 wrap_content 被当成 match_parent，吃掉了父容器给的全部上限。

public static int getDefaultSize(int size, int measureSpec) {

int specMode = MeasureSpec.getMode(measureSpec);

int specSize = MeasureSpec.getSize(measureSpec);

switch (specMode) {

case MeasureSpec.AT_MOST:      // 与 EXACTLY 合并处理

case MeasureSpec.EXACTLY:      return specSize;

case MeasureSpec.UNSPECIFIED:  return size;

}

}

正确做法是重写 onMeasure，用 resolveSize() 把“内容期望尺寸”与“父约束”求交后调用 setMeasuredDimension。

加分点

▪提到 setMeasuredDimension 未调用会抛 IllegalStateException（PFLAG_MEASURED_DIMENSION_SET 校验）。

▪提到 resolveSizeAndState() 用于把“空间不够”的状态回传给父容器（TextView 省略号依赖它）。

Q4  requestLayout()、invalidate()、postInvalidate() 的区别？

标准答案

| 方法 | 作用 | 走哪些阶段 | 线程 |
| --- | --- | --- | --- |
| requestLayout() | 置 PFLAG_FORCE_LAYOUT 并向上冒泡 | measure + layout | 主线程 |
| invalidate() | 标记脏区，沿父链合并 | 仅 draw | 主线程 |
| postInvalidate() | 内部 post 到主线程再 invalidate | 仅 draw | 任意线程 |

三者最终都会走到 ViewRootImpl.scheduleTraversals()，被 mTraversalScheduled 合并，因此一帧内多次调用只遍历一次。

加分点

▪requestLayout 后不一定重绘；布局结果没变时 draw 可能被跳过。

▪invalidate 不触发测量，wrap_content 的 View 内容变化必须 requestLayout，否则会被裁切。

陷阱：说“invalidate 只重绘自己”。脏区会在父链上合并，硬件加速下以 RenderNode 为单位重录。

Q5  描述 View.draw() 的执行顺序。

标准答案

固定五步：drawBackground（背景）→ onDraw（自身内容）→ dispatchDraw（子 View）→ onDrawForeground（前景、滚动条）→ drawDefaultFocusHighlight（焦点高亮）。口诀：背 → 自 → 子 → 前 → 焦。

加分点

▪自定义 ViewGroup 只重写 dispatchDraw，不要重写 draw，否则会破坏背景/前景的绘制契约。

▪要画在子 View 之上，可在 dispatchDraw 之后绘制或重写 onDrawForeground。

▪硬件加速下 draw 的产物是 DisplayList 指令，不是像素。

Q6  getWidth() 和 getMeasuredWidth() 有什么区别？

标准答案

getMeasuredWidth() 是 measure 阶段由 setMeasuredDimension 决定的期望尺寸；getWidth() 是 layout 阶段 setFrame() 之后的实际宽度（mRight − mLeft），受父容器布局影响。

大多数情况两者相等，但父容器在布局时强行改变子 View 尺寸、或 UNSPECIFIED 场景下会出现差异。

加分点

▪getMeasuredWidth 在 onMeasure 之后有效，getWidth 在 onLayout 之后有效——这正是“setContentView 后立刻取宽高为 0”的根因。

Q7  为什么 setContentView 之后 getWidth() 是 0？有几种正确获取方式？

标准答案

此时只完成了 View 树构建，还没有 relayoutWindow，也没有 measure/layout，mLeft/mRight 都是 0。常用四种方式：

// 1. ViewTreeObserver（最稳）

view.getViewTreeObserver().addOnGlobalLayoutListener(

new ViewTreeObserver.OnGlobalLayoutListener() {

@Override public void onGlobalLayout() {

view.getViewTreeObserver().removeOnGlobalLayoutListener(this);

int w = view.getWidth();

}

});

// 2. View.post：traversal 结束后执行

view.post(() -> { int w = view.getWidth(); });

// 3. addOnLayoutChangeListener

// 4. 手动 measure（离线布局场景）

加分点

▪解释 View.post 为什么有效：ViewRootImpl 在 performTraversals 末尾才执行 getRunQueue().executeActions()，此时 layout 已完成。

▪指出 View.post 在未 attach 时依赖 ViewRootImpl 的 RunQueue，attach 之前调用会被缓存，attach 后统一执行。

Q8  为什么子线程不能更新 UI？CalledFromWrongThreadException 从哪抛的？

标准答案

ViewRootImpl.checkThread() 在 invalidateChildInParent、requestLayout 等入口做线程断言，当前线程不是创建 View 树的线程就抛异常。它只是“最后一道断言”，并非真正的线程安全保护。

void checkThread() {

if (mThread != Thread.currentThread()) {

throw new CalledFromWrongThreadException(

"Only the original thread that created a view hierarchy can touch its views.");

}

}

加分点

▪View 的属性方法本身没有加锁，多线程并发修改仍会错乱，checkThread 只是提高问题暴露率。

▪首次 draw 之前（尚未 attach 到 ViewRootImpl）子线程改 View 不会抛异常，但属于未定义行为。

▪官方跨线程刷新入口是 postInvalidate()。

三  源码进阶（Q9 – Q15）

Q9  什么是同步屏障？遍历为什么需要它？

标准答案

MessageQueue.postSyncBarrier() 插入一条 target == null 的屏障消息，之后 next() 只返回异步消息（isAsynchronous() 为 true），普通同步消息被阻塞，直到 removeSyncBarrier()。

Choreographer 投递的是异步消息，因此能越过屏障优先执行；doTraversal() 第一件事就是移除屏障。目的是保证 Vsync 一到，遍历立刻执行，不被队列中堆积的点击、广播、Handler.post 拖延。

加分点

▪能说出屏障消息的特征是 target 为 null，且屏障可以嵌套（用 token 匹配移除）。

▪提到 Choreographer 的输入、动画、Insets 动画回调同样走异步消息，它们与 traversal 共享同一 vsync。

Q10  Choreographer 的作用是什么？Vsync 从哪来？

标准答案

Choreographer 是帧的统一调度器，把 CALLBACK_INPUT → CALLBACK_ANIMATION → CALLBACK_INSETS_ANIMATION → CALLBACK_TRAVERSAL → CALLBACK_COMMIT 五类回调绑定到同一个 vsync 上，保证“动画改值 → 遍历录制 → 提交”的顺序正确。

Vsync 来源：DisplayEventReceiver（native）通过 requestNextVsync() 向 SurfaceFlinger 注册，SF 在下一个 vsync 通过 sendEvents 回调 → FrameDisplayEventReceiver.onVsync() → doFrame(frameTimeNanos)。

加分点

▪一帧只处理一次 vsync，这是“多次 invalidate 合并为一次遍历”的根本原因。

▪postFrameCallback 常用于测量掉帧；Android 12+ 的 FrameTimeline 可拿到 app 与 SF 两段耗时。

Q11  硬件加速下 invalidate() 的局部刷新是怎么实现的？

标准答案

每个 View 持有 RenderNode，绘制时不是画像素，而是录制 DisplayList；invalidate() 只清除自身的 PFLAG_DRAWING_CACHE_VALID，父节点保留对子 RenderNode 的引用、不重新录制。RenderThread 合成时只对脏节点重新栅格化，脏区由 damage 矩形限定。

if (!renderNode.hasDisplayList()

|| (mPrivateFlags & PFLAG_DRAWING_CACHE_VALID) == 0) {

renderNode.beginRecording(width, height);

draw(canvas);

renderNode.endRecording();

}

加分点

▪所以“ListView 滚动 100 个 item”不等于“重绘 100 个 item”，只有进入视口的会被录制。

▪这也解释了为什么 onDraw 中创建对象代价高：每帧录制都会执行该代码。

Q12  软件绘制和硬件绘制的流程差别？

标准答案

软件绘制走 drawSoftware()：Surface.lockCanvas() 拿到 CPU Canvas，UI 线程直接用 Skia 光栅化，再 unlockCanvasAndPost() 提交。

硬件绘制走 ThreadedRenderer.draw()：UI 线程把 RenderNode 树同步成 DisplayList，交给 RenderThread，由 GPU 光栅化后通过 BLASTBufferQueue 提交给 SurfaceFlinger。

加分点

▪硬件加速下 UI 线程耗时与“像素多少”弱相关，与“指令数量/节点数量”强相关。

▪LAYER_TYPE_SOFTWARE 或关闭硬件加速会退回软件路径，复杂路径与阴影会显著变慢。

Q13  measure 有哪些缓存与短路？为什么 onMeasure 里 requestLayout 很危险？

标准答案

三层保护：第一层是输入缓存 mOldWidthMeasureSpec/mOldHeightMeasureSpec，spec 未变且没有强制布局就直接返回；第二层是输出校验 PFLAG_MEASURED_DIMENSION_SET，未调用 setMeasuredDimension 视为无效；第三层是 ViewGroup 的 mMeasureCache，key 由两个 spec 组合，命中即复用。

在 onMeasure 中调用 requestLayout 会重新置位 PFLAG_FORCE_LAYOUT 并向上冒泡，使当前这轮测量作废、下一帧再测，严重时形成“测量 → requestLayout → 再测量”的循环，表现为持续掉帧甚至 ANR。

加分点

▪正确做法是只通过 setMeasuredDimension 改变自身结果；确需父容器重排时放到 post 里，等布局完成后再请求。

▪三层机制要求 onMeasure 是“纯函数”：相同 spec 必须得到相同尺寸，否则缓存会给出错误结果。

Q14  自定义 ViewGroup 如何正确测量子 View？

标准答案

不要自己拼 spec，使用 measureChildWithMargins()，它内部会调用 getChildMeasureSpec 把父约束、padding、子 margin 与子 LayoutParams 合成正确的子 spec。

@Override

protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {

int width = 0, height = 0;

for (int i = 0; i < getChildCount(); i++) {

View child = getChildAt(i);

MarginLayoutParams lp = (MarginLayoutParams) child.getLayoutParams();

measureChildWithMargins(child, widthMeasureSpec, 0,

heightMeasureSpec, 0);

width  = Math.max(width,  child.getMeasuredWidth()

+ lp.leftMargin + lp.rightMargin);

height = Math.max(height, child.getMeasuredHeight()

+ lp.topMargin  + lp.bottomMargin);

}

setMeasuredDimension(

resolveSize(width  + getPaddingLeft() + getPaddingRight(), widthMeasureSpec),

resolveSize(height + getPaddingTop()  + getPaddingBottom(), heightMeasureSpec));

}

加分点

▪必须重写 generateLayoutParams() 返回 MarginLayoutParams 子类，否则拿不到 margin。

▪AT_MOST 下若需要“宽度定稿后重测子 View”，要避免无限递归；ConstraintLayout 的多轮求解就是典型例子。

Q15  一帧内 performTraversals 会执行几次？多个刷新源如何合并？

标准答案

通常一次。合并靠 mTraversalScheduled 布尔位：scheduleTraversals() 中若已为 true 直接返回，只有 doTraversal() 末尾才置回 false。因此同一帧内 N 次 invalidate/requestLayout 只产生一次遍历，脏区在 mDirty 与 RenderNode damage 中累加合并。

跨帧刷新（如 ValueAnimator）由 Choreographer 每帧触发一次 CALLBACK_ANIMATION，动画先改属性、再 invalidate，最后同帧 traversal 录制，顺序由此保证。

加分点

▪能说出 mTraversalScheduled 的置位与复位时机，比只背“会合并”更有说服力。

四  Android 15 专项（Q16 – Q19）

Q16  Android 15 强制 edge-to-edge 对布局有什么影响？

标准答案

targetSdk 35 起，setDecorFitsSystemWindows(true) 语义失效，内容默认延伸到状态栏与导航栏下方；relayoutWindow 返回的 Insets 从“窗口被扣掉的区域”变为“需要应用自行避让的区域”，根 MeasureSpec 可用尺寸变大。

因此布局必须显式消费 WindowInsets：用 ViewCompat.setOnApplyWindowInsetsListener 取 systemBars() 与 displayCutout() 的并集，给内容加 padding 或 margin；fitsSystemWindows 已不推荐。

加分点

▪指出绘制管线本身没变，变化的是“窗口内容区域的定义”和 Insets 语义。

▪提醒列表/图片延伸到系统栏下方后要注意对比度与手势区域，避免内容被遮挡。

Q17  View.setRequestedFrameRate 是什么？底层怎么落地？

标准答案

API 35 新增的逐 View 帧率请求：setRequestedFrameRate(float) / getRequestedFrameRate()，配合 addOnFrameRateChangeCallback 监听实际生效帧率。

链路：View 请求 → ViewRootImpl 汇总（取子树中有效的请求）→ SurfaceControl.Transaction#setFrameRate → SurfaceFlinger 决策 → 影响 Choreographer 的 vsync 节奏（60/90/120Hz 切换）。

加分点

▪它改变“多久画一次”，不改变“怎么画”；与 preferredRefreshRate 的区别是粒度从窗口细化到 View。

▪帧率切换本身有成本，工程上要做迟滞，避免频繁抖动。

Q18  BLASTBufferQueue 相比传统 BufferQueue 解决了什么问题？

标准答案

传统路径中，缓冲区提交与窗口几何（位置、裁剪、变换、z 序）分两步到达 SurfaceFlinger，中间可能被合成，出现“新帧配旧几何”的撕裂或闪烁。

BLAST 把 setBuffer 与 setGeometry/setTransform/setFrameRate 放进同一个 SurfaceControl.Transaction，一次 apply，保证这一帧的像素与窗口状态严格对应，同时支持应用侧 buffer 直接进入 SF 的 bypass 路径。

加分点

▪ViewRootImpl 的窗口更新与 SurfaceView（Android 10+ 默认）都走这套机制。

Q19  如何用 FrameTimeline / JankStats 定位卡顿？

标准答案

Choreographer.FrameData#getFrameTimelines()（Android 12+）能拿到每帧的 expectedPresentTime、gpuDeadline、startTime，据此判断是应用生产慢（doFrame 超时）、RenderThread 慢还是 SF 合成慢（GPU deadline 超时）。

JankStats（androidx.metrics）自动聚合卡顿帧并关联当前 UiState（如“列表滚动中”），便于上报归因；配合 Perfetto/Systrace 的 Choreographer#doFrame 与 DrawFrame 三段对齐分析。

加分点

▪结论要落到“UI 线程 / RenderThread / SF 合成”三分类，“掉帧了”没有价值。

五  场景与设计（Q20 – Q24）

Q20  列表滑动掉帧，你如何系统排查？

标准答案

按“先定位段、再定位因、最后验证”的顺序推进：

▪定位段：FrameTimeline 或 Systrace 看 doFrame 是否超过 16.6ms（120Hz 为 8.3ms），确认是应用侧还是合成侧。

▪UI 线程：onBindViewHolder 是否有 IO、onDraw 是否创建对象、是否有 requestLayout 抖动、布局层级是否过深。

▪RenderThread：DrawFrame 段是否超时，检查纹理上传、RenderEffect（模糊）、超大 bitmap。

▪过度绘制：开发者选项查看，减少背景层叠、用 clipRect 裁剪。

▪列表本身：setHasFixedSize(true)、合理设置 itemViewCacheSize、稳定 ID、DiffUtil 异步计算、图片按需下采样。

▪兜底：ItemPrefetch、AsyncLayoutInflater 预热、减少首帧 inflate 成本。

加分点

▪先量化（掉帧率、P99 帧耗时）再改代码，改完在同一场景回归对比。

▪区分“稳定掉帧”（每帧都超）与“偶发卡顿”（GC、IO 抖动），两者优化手段不同。

Q21  如何优化过度绘制？

标准答案

▪移除无用背景：主题背景 + 布局背景 + item 背景三层叠加是最常见来源。

▪用 canvas.clipRect() 限制绘制区域，自定义 View 与图表收益最大。

▪ViewStub / include 延迟加载不可见区域。

▪复杂子树用 setLayerType(LAYER_TYPE_HARDWARE) 缓存为一张纹理，避免重复栅格化。

▪列表用 getItemViewType 精确复用，避免每次 inflate。

加分点

▪区分“必要重叠”（阴影、渐变）与“冗余重叠”；硬件加速下过度绘制主要消耗 GPU 填充率，低端机表现为发热与掉帧。

Q22  如何实现一个高性能的自定义图表 View？

标准答案

▪数据与绘制分离：数据变更只 invalidate(dirtyRect)，不全量刷新。

▪预计算：坐标映射、路径点在数据变更时算好，onDraw 只做 drawPath/drawLine。

▪对象复用：Paint、Path、RectF 作为成员变量，onDraw 内零分配。

▪分层缓存：网格、坐标轴等静态内容画到 Bitmap 或独立 RenderNode，缩放/滚动只重绘数据层。

▪裁剪：clipRect(visibleRect)，只画可见区间；数据量大时按像素聚合。

加分点

▪提到用 drawPoints 批量绘制、用 rLineTo 减少 Path 指令数量，能体现真实图形经验。

Q23  冷启动首帧怎么优化？

标准答案

链路是 Application.onCreate → Activity.onCreate/setContentView → onResume → ViewRootImpl.setView → relayoutWindow → 首次 performTraversals → 首帧上屏。优化围绕“减少首帧前的工作量”：

▪降低布局层级：merge、ViewStub，去掉 windowBackground 之外的多余背景。

▪延迟非关键初始化：IdleHandler、后台线程；ContentProvider 延迟加载。

▪setContentView 之前不做 IO/DB，重活放到首帧之后异步执行。

▪用 layer-list 或 SplashScreen API 做“假首帧”，改善体感。

▪用 reportFullyDrawn() 与 Logcat 的 Displayed 指标量化。

加分点

▪区分 Displayed（首帧）与完全可用时间（数据加载完成），二者优化手段不同。

Q24  如果让你实现“根据内容自动降低帧率”，你会怎么做？

标准答案

统一收敛到一个 FrameRateController，按页面/组件注册与释放，避免多组件争抢：

▪静态内容（阅读、设置页）：降低请求帧率或窗口级 preferredRefreshRate。

▪视频：按视频帧率设置（24/30fps 内容不必跑 120Hz）。

▪动画/滚动：临时提升到屏幕最大帧率，结束后回落。

▪低端机兜底：用 Choreographer 实测帧间隔，动态降级（降分辨率、关阴影）。

加分点

▪强调帧率切换有成本，必须做迟滞（hysteresis）避免频繁抖动；并说明如何验证功耗收益。

六  考前速查表

| 关键词 | 一句话答案 |
| --- | --- |
| 三阶段 | measure → layout → draw，由 performTraversals 统一调度 |
| 触发 | scheduleTraversals：同步屏障 + Choreographer.CALLBACK_TRAVERSAL |
| MeasureSpec | 2 位 mode + 30 位 size；EXACTLY / AT_MOST / UNSPECIFIED |
| wrap_content 坑 | getDefaultSize 把 AT_MOST 当 EXACTLY 处理 |
| requestLayout | 冒泡 PFLAG_FORCE_LAYOUT，走 measure + layout |
| invalidate | 只标脏区走 draw；postInvalidate 可跨线程 |
| draw 顺序 | 背景 → onDraw → dispatchDraw → foreground → 焦点 |
| 硬件加速 | RenderNode 录 DisplayList，RenderThread 栅格化 |
| 提交 | BLASTBufferQueue（Transaction）→ SurfaceFlinger → HWC |
| 宽高为 0 | 尚未 measure/layout；用 OnGlobalLayoutListener 或 post |
| Android 15 | 强制 edge-to-edge、setRequestedFrameRate、BLAST 主流 |
| 定位卡顿 | FrameTimeline 分应用 / RenderThread / SF 三段 |

A  附录：术语表

| 术语 | 含义 |
| --- | --- |
| Vsync | 显示器的垂直同步信号，是帧调度的时间基准 |
| Choreographer | 应用侧帧调度器，把多类回调绑定到同一个 vsync |
| 同步屏障 | target 为 null 的屏障消息，只放行异步消息 |
| RenderNode | View 对应的渲染节点，保存 DisplayList 与几何属性 |
| DisplayList | 录制下来的绘制指令集合，由 RenderThread 回放 |
| RenderThread | 独立渲染线程，负责 GPU 栅格化与提交 |
| BLAST | BufferQueue + Transaction 的原子提交机制 |
| SurfaceFlinger | 系统合成服务，负责图层混合与送显 |
| HWC | 硬件合成器，决定图层由 GPU 还是专用硬件合成 |
| FrameTimeline | 跨进程帧时间线，用于卡顿归因 |

本文基于 AOSP 15 源码整理，源码位置与行为描述以 Android 15（API 35）为准；不同厂商 ROM 可能存在定制差异。