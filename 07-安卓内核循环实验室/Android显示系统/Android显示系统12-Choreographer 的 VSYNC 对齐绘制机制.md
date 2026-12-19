原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484453&idx=1&sn=37749ba80f37d372fc68ef3b14f7dfd5&chksm=c3d6b160f4a138764da61f9bf35f1b71fde462822c1b137d9f2603ca43b6e25bf45ab8cce699

# Android显示系统12-Choreographer 的 VSYNC 对齐绘制机制

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-11-19 06:00

![封面图](Android显示系统12-Choreographer_的_VSYNC_对齐绘制机制_img_06.jpg)


## 1. 总体概览

Choreographer 是应用进程中负责帧调度的核心类。它接收来自 SurfaceFlinger 的 VSYNC 信号，按照固定的顺序分发输入处理、动画计算、界面遍历和提交回调。ViewRootImpl 的绘制请求（measure、layout、draw）通过 Choreographer 注册为 TRAVERSAL 类型的回调，只在 VSYNC 到来时才被执行。UI 绘制跟随 VSYNC 节奏，这是 Choreographer 调度机制的直接结果。

Choreographer 解决的核心问题是：将应用的渲染节奏与显示面板的刷新节奏对齐。没有 Choreographer 之前，View 调用 invalidate 后直接触发绘制，绘制时刻与 VSYNC 无关，容易产生画面撕裂和帧间隔不均匀。Choreographer 把所有绘制请求收集起来，等到下一个 VSYNC 信号到达时统一执行，使每一帧的提交时刻都对齐到显示面板的刷新边界。

Choreographer 的核心职责有四项：

- 接收 VSYNC 信号。通过内部类 FrameDisplayEventReceiver 向 SurfaceFlinger 请求一次 VSYNC 脉冲，信号到达后触发 doFrame。
- 管理五类回调队列。INPUT、ANIMATION、INSETS_ANIMATION、TRAVERSAL 和 COMMIT 各有一个队列，doFrame 按此顺序依次执行。
- 计算帧时间。根据 VSYNC 时间戳和帧间隔计算本帧的逻辑时间，供动画和绘制使用，减少帧间抖动。
- 与 MessageQueue 的同步屏障协作。ViewRootImpl 在注册 TRAVERSAL 回调前插入同步屏障，确保 VSYNC 到达时 TRAVERSAL 优先于普通消息执行。

每个持有 Looper 的线程拥有独立的 Choreographer 实例。主线程的 Choreographer 负责 UI 绘制，其他线程的 Choreographer 可用于该线程上的动画和渲染。

整条链路上会出现的组件按所属进程和层次列举如下，每个组件说明一句职责，后文不再重复介绍，字段与方法细节见第 4 章。

**应用进程 · 框架层（Java）**

- **ViewRootImpl**：每个 Window 对应一个实例，负责发起一次界面遍历（measure、layout、draw），是绘制请求的源头。
- **Choreographer**：应用进程的帧调度器，收集各类回调并等 VSYNC 到达后统一执行，本文其余章节围绕它展开。
- **FrameDisplayEventReceiver**：Choreographer 的内部类，向上请求 VSYNC，向下在 VSYNC 到达时把执行 doFrame 的动作交给主线程的消息队列。
- **FrameHandler**：Choreographer 的内部类，接收并分发帧调度相关的消息。
- **CallbackQueue、CallbackRecord**：回调的存放结构。五类回调各有一个 CallbackQueue，队列内部由 CallbackRecord 链表节点串成，按到期时间排序。
- **DisplayEventReceiver**：VSYNC 事件在 Java 层的封装类，FrameDisplayEventReceiver 的父类，把请求转交给 native 层。
- **Looper、MessageQueue、Handler**：消息循环涉及的三个类。Looper 驱动一个线程反复取出消息并分发，MessageQueue 是它取出消息的队列，Handler 是投递消息的入口。Choreographer 的全部工作最终都由主线程的消息循环驱动，同步屏障是 MessageQueue 里一条特殊消息。

**应用进程 · Native 层（C++）**

- **DisplayEventDispatcher**：应用进程内的 native 分发器，通过 Binder 向 SurfaceFlinger 请求 VSYNC，收到事件后回调 Java 层的 FrameDisplayEventReceiver。

**SurfaceFlinger 进程**

- **EventThreadConnection**：SurfaceFlinger 为每个客户端连接创建的 Binder 对象，接收客户端的 VSYNC 请求。
- **EventThread**：SurfaceFlinger 中监听 VSYNC 并向已注册客户端分发事件的线程，运行在 SCHED_FIFO 实时调度策略下，减少分发抖动。
- **BitTube**：SurfaceFlinger 向应用进程投递 VSYNC 事件使用的 socket pair，基于 Unix domain socket 实现。

**显示与合成**

- **SurfaceFlinger**：系统进程，负责把各应用界面的缓冲合成为最终画面并送显，本文中的 VSYNC 事件也由它分发。
- **VSYNC**：显示面板完成一帧扫描后发出的垂直同步信号，是整条链路的时间基准。

本章术语说明：

> **Choreographer**：帧调度器，接收 VSYNC 信号并按固定顺序分发回调，协调输入、动画和绘制的时间。**doFrame**：Choreographer 的核心方法，在 VSYNC 到来时按顺序执行五类回调队列。**同步屏障（Sync Barrier）**：MessageQueue 中的一种特殊消息，target 为 null。屏障存在期间，MessageQueue 优先执行异步消息，跳过普通同步消息。

本章引用的源码：

1. `frameworks/base/core/java/android/view/Choreographer.java:94` - Choreographer 类定义
2. `frameworks/base/core/java/android/view/Choreographer.java:357-377` - Choreographer 构造函数
3. `frameworks/base/core/java/android/view/Choreographer.java:307-353` - 五种回调类型定义
4. `frameworks/base/core/java/android/view/Choreographer.java:371-373` - mCallbackQueues 数组按回调类型各建一个队列
5. `frameworks/base/core/java/android/view/Choreographer.java:1531-1550` - FrameHandler 内部类
6. `frameworks/base/core/java/android/view/Choreographer.java:1552-1615` - FrameDisplayEventReceiver 内部类
7. `frameworks/base/core/java/android/view/Choreographer.java:1617-1643` - CallbackRecord 链表节点
8. `frameworks/base/core/java/android/view/Choreographer.java:1645-1700` - CallbackQueue，addCallbackLocked 按 dueTime 升序插入
9. `frameworks/base/core/java/android/view/ViewRootImpl.java:335` - ViewRootImpl 类定义
10. `frameworks/base/core/java/android/view/DisplayEventReceiver.java:48` - DisplayEventReceiver 类定义
11. `frameworks/native/libs/gui/DisplayEventDispatcher.cpp:42` - DisplayEventDispatcher 构造函数
12. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.h:71` - EventThreadConnection 类定义
13. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:312` - EventThread 构造函数
14. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:334-339` - EventThread 设置 SCHED_FIFO 调度策略
15. `frameworks/base/core/java/android/os/LegacyMessageQueue/MessageQueue.java:52` - MessageQueue 类定义

## 2. 总体架构

Choreographer 位于应用进程的框架层，向上对接 ViewRootImpl 的绘制请求，向下通过 DisplayEventReceiver 与 SurfaceFlinger 进程通信获取 VSYNC 信号。

![2026-11-09_choreographer_architecture](Android显示系统12-Choreographer_的_VSYNC_对齐绘制机制_img_01.png)

2026-11-09_choreographer_architecture

图中包含三条层横条，自上而下纵向排列，每条横条右上角标注它所属的进程。Native 层横条有两条，分属两个进程，因为应用进程和 SurfaceFlinger 进程各自都有一份 Native 层代码。

**层横条**（从上到下）：

- 框架层：ViewRootImpl、Choreographer（及其内部类 FrameDisplayEventReceiver）、DisplayEventReceiver 均属于应用进程的 Java 框架。右上角标注"应用进程 · App Process"。
- Native 层（应用进程）：只有 DisplayEventDispatcher，它运行在应用进程的 Native 层，向上接收 JNI 调用，向下通过 Binder 与 SurfaceFlinger 通信，并把 VSYNC 回调给 Java 层。右上角标注"应用进程 · App Process"。
- Native 层（SurfaceFlinger 进程）：EventThreadConnection 接收 Binder 请求，EventThread 监听 VSYNC 并向各客户端分发。右上角标注"SurfaceFlinger 进程 · SF Process"。

Choreographer 和 EventThread 用橙色边框标注为焦点组件，其余组件用灰色边框。

**路径说明**（图中 7 条箭头）：

1. **scheduleTraversals**：ViewRootImpl 调用 Choreographer 注册 TRAVERSAL 回调。边界：应用进程内调用。
2. **scheduleVsync**：Choreographer 调用 DisplayEventReceiver.scheduleVsync 请求一次 VSYNC 脉冲。边界：应用进程内调用。
3. **nativeScheduleVsync（JNI）**：DisplayEventReceiver 通过 JNI 进入应用进程的 Native 层，调用 DisplayEventDispatcher。边界：Java → Native 跨语言调用。
4. **requestNextVsync（Binder）**：DisplayEventDispatcher 通过 Binder 调用 SurfaceFlinger 进程中 EventThreadConnection 的 requestNextVsync。边界：跨进程 Binder 调用（应用进程 → SurfaceFlinger 进程）。
5. **BitTube VSYNC 通知**：EventThread 收到 VSYNC 信号后，通过 BitTube（Unix domain socket pair）通知应用进程的 DisplayEventDispatcher。边界：跨进程通知（SurfaceFlinger → 应用进程）。
6. **onVsync 回调**：DisplayEventDispatcher 回调 FrameDisplayEventReceiver.onVsync，onVsync 将自身封装为异步消息发送到 FrameHandler。边界：Native → Java 回调。
7. **doCallbacks(TRAVERSAL)**：doFrame 执行到 TRAVERSAL 回调时，调用 ViewRootImpl 的 mTraversalRunnable，触发 performTraversals 完成 measure、layout、draw。边界：应用进程内调用。

路径 1-4 构成 VSYNC 请求链路（应用进程 → SurfaceFlinger），路径 5-7 构成 VSYNC 返回与绘制链路（SurfaceFlinger → 应用进程）。路径 3 跨越 JNI 边界，路径 4 和 5 跨越进程边界，路径 6 和 7 为虚线表示回调方向。

本章引用的源码：

1. `frameworks/base/core/java/android/view/ViewRootImpl.java:3085-3112` - scheduleTraversals，路径 1
2. `frameworks/base/core/java/android/view/Choreographer.java:872-901` - scheduleFrameLocked，路径 2
3. `frameworks/base/core/java/android/view/Choreographer.java:1270-1277` - scheduleVsyncLocked，路径 2
4. `frameworks/base/core/java/android/view/DisplayEventReceiver.java:363-370` - scheduleVsync，路径 3
5. `frameworks/base/core/jni/android_view_DisplayEventReceiver.cpp:375` - nativeScheduleVsync，路径 3
6. `frameworks/native/libs/gui/DisplayEventReceiver.cpp:94-100` - requestNextVsync，路径 4
7. `frameworks/base/core/java/android/view/Choreographer.java:1567-1608` - FrameDisplayEventReceiver.onVsync，路径 5-6
8. `frameworks/base/core/java/android/view/Choreographer.java:1021-1182` - doFrame，路径 7
9. `frameworks/base/core/java/android/view/ViewRootImpl.java:3123-3129` - doTraversal，路径 7

## 3. 设计思想

Choreographer 的设计围绕一个核心取舍：用"等待 VSYNC"的延迟换取"渲染对齐"的收益。

**设计决策一：回调收集后统一执行，而非逐帧即时绘制。**

View 调用 invalidate 后，Choreographer 不立即执行绘制，而是将 TRAVERSAL 回调加入队列，然后请求一次 VSYNC。VSYNC 到达时 doFrame 统一执行所有到期的回调。同一帧内多个 View 的 invalidate 被合并为一次遍历，避免重复 measure 和 layout。

选择这一方案的理由是：如果每次 invalidate 都立即绘制，一帧内 N 个 View 重绘就触发 N 次遍历，而 N 次遍历的结果与一次遍历相同，浪费了 CPU 时间。统一执行将 N 次合并为 1 次。

早期 Android（4.0 之前）采用即时绘制策略，画面撕裂和帧间隔不均匀是主要问题。

**设计决策二：五类回调按固定顺序执行。**

doFrame 按 INPUT、ANIMATION、INSETS_ANIMATION、TRAVERSAL、COMMIT 的顺序执行回调。输入事件最先处理，确保用户的触摸操作在本帧得到响应；动画次之，让动画状态在绘制前更新；遍历在动画之后执行，使绘制能反映最新的动画状态和布局；提交最后执行，用于帧完成后的清理工作。

固定顺序保证了帧内各阶段的因果关系：输入影响动画，动画影响布局，布局影响绘制。顺序不固定时，动画可能在绘制之后才更新，导致用户看到一帧延迟。

**设计决策三：通过同步屏障保证 TRAVERSAL 优先执行。**

ViewRootImpl 在注册 TRAVERSAL 回调前向 MessageQueue 插入同步屏障。屏障存在期间，MessageQueue 跳过普通同步消息，只投递异步消息。VSYNC 到达后，FrameDisplayEventReceiver 发送的 MSG_DO_FRAME 是异步消息，因此能绕过队列中排在前面的普通消息，被立即执行。

主线程的 MessageQueue 中可能积压大量普通消息（Handler post 的 Runnable、系统广播等）。VSYNC 到来时按正常顺序排队，doFrame 可能被延迟数百毫秒，失去与 VSYNC 对齐的意义。同步屏障让 doFrame 获得最高优先级。

将 doFrame 直接放在 VSYNC 回调中执行而不用 Handler 是一种替代方案，但这会跳过 Looper 的消息分发机制，导致与其他消息的交互（如输入事件的处理顺序）失控。

**设计决策四：每次 doFrame 只请求一次 VSYNC。**

doFrame 执行完毕后，mFrameScheduled 被置为 false。只有当新的回调被注册且队列为空时，scheduleFrameLocked 才会再次请求 VSYNC。没有绘制需求时，Choreographer 不消耗 VSYNC 资源。

持续请求 VSYNC 会让 EventThread 不断发送事件，浪费 SurfaceFlinger 的 CPU 时间和 BitTube 的带宽。按需请求使空闲状态下的 VSYNC 开销为零。

本章引用的源码：

1. `frameworks/base/core/java/android/view/Choreographer.java:612-634` - postCallbackDelayedInternal，回调注册逻辑
2. `frameworks/base/core/java/android/view/Choreographer.java:872-901` - scheduleFrameLocked，按需请求 VSYNC
3. `frameworks/base/core/java/android/view/Choreographer.java:1156-1166` - doFrame 中的回调分发顺序
4. `frameworks/base/core/java/android/view/ViewRootImpl.java:3106-3108` - 同步屏障与 TRAVERSAL 回调的注册

## 4. 关键对象

![2026-11-09_choreographer_objects](Android显示系统12-Choreographer_的_VSYNC_对齐绘制机制_img_02.png)

2026-11-09_choreographer_objects

图按执行体和职责分成四个分区。上方 API 层 · 应用进程主线程分区放 ViewRootImpl、Choreographer、DisplayEventReceiver 三个对外可见的类。中间内部类分区放 Choreographer 的三个私有内部类，以及回调链表的节点 CallbackRecord。左下消息机制 · 主线程分区放 Handler、Looper、MessageQueue。右下 Java 标准库分区只有 Runnable 一个接口。橙色描边的 Choreographer 是全图唯一的焦点节点，其余对象都是它的协作方。

线端形状表示关系类型，图例列出全部六种。实心菱形是组合，整体销毁时部件一并销毁。空心菱形是聚合，部件可以独立存活。三角是继承，虚线加三角是实现接口。开口箭头是关联，即持有一个引用。菱形画在整体一端，三角画在父类一端。

图中编号对应以下挂接关系。

1. ViewRootImpl 通过字段 mChoreographer 持有 Choreographer，这是应用侧进入帧调度的入口。
2. ViewRootImpl 通过字段 mQueue 持有主线程的 MessageQueue，scheduleTraversals 用它插入同步屏障，doTraversal 用它移除屏障。
3. Choreographer 组合 FrameHandler，两者随 Choreographer 一起创建和销毁。
4. Choreographer 组合 CallbackQueue 数组，数组长度为 CALLBACK_LAST + 1，即五个实例，每种回调类型占一个槽位。
5. Choreographer 组合 FrameDisplayEventReceiver，由它向 SurfaceFlinger 请求 VSYNC 并接收 native 层的回调。
6. CallbackQueue 聚合 CallbackRecord 链表。节点执行完毕后归还给 Choreographer 的 mCallbackPool，不随队列销毁，因此这里画空心菱形而不是实心菱形。
7. FrameDisplayEventReceiver 继承 DisplayEventReceiver，复用后者的 native 事件通道和 scheduleVsync 方法。
8. FrameDisplayEventReceiver 实现 Runnable。onVsync 把自身作为消息回调投递到主线程的消息队列，run 在主线程被调用并执行 doFrame。
9. FrameHandler 继承 Handler，绑定 Choreographer 所属线程的 Looper。
10. Handler 绑定 Looper，字段 mLooper 和 mQueue 分别指向所属线程的 Looper 与消息队列。
11. Looper 组合 MessageQueue，一个 Looper 线程独占一个消息队列。

DisplayEventReceiver 的字段 mMessageQueue 保存构造时传入的 Looper 的消息队列，作用是在 native 分发线程回调 Java 代码期间防止队列对象被回收，它本身不投递消息。投递动作由子类 FrameDisplayEventReceiver 通过 mHandler 完成，因此图中 DisplayEventReceiver 与 MessageQueue 之间没有连线。

1. **Choreographer**：帧调度器的核心类。维护五类回调队列（mCallbackQueues），持有 FrameDisplayEventReceiver 用于请求和接收 VSYNC，持有 FrameHandler 用于消息投递。每个 Looper 线程拥有独立实例，通过 ThreadLocal 管理。源码位置 `frameworks/base/core/java/android/view/Choreographer.java:94`。
2. **FrameDisplayEventReceiver**：Choreographer 的内部类，继承 DisplayEventReceiver 并实现 Runnable。onVsync 方法在 VSYNC 信号到达时被 native 层回调，将自身封装为异步消息发送到 FrameHandler；run 方法调用 Choreographer.doFrame 执行回调。源码位置 `frameworks/base/core/java/android/view/Choreographer.java:1552`。
3. **DisplayEventReceiver**：VSYNC 事件的 Java 层接收器。通过 JNI 持有 native 层的 NativeDisplayEventReceiver 指针，scheduleVsync 方法调用 nativeScheduleVsync 向 SurfaceFlinger 请求一次 VSYNC 脉冲。构造函数把所属 Looper 的消息队列保存为字段 mMessageQueue，该引用只用于防止队列在 native 分发线程回调 Java 代码期间被回收。源码位置 `frameworks/base/core/java/android/view/DisplayEventReceiver.java:48`。
4. **FrameHandler**：Choreographer 的内部类，继承 Handler，绑定到 Choreographer 所属 Looper。处理三种消息：MSG_DO_FRAME（执行 doFrame）、MSG_DO_SCHEDULE_VSYNC（请求 VSYNC）、MSG_DO_SCHEDULE_CALLBACK（注册延迟回调）。源码位置 `frameworks/base/core/java/android/view/Choreographer.java:1531`。
5. **CallbackQueue**：Choreographer 的内部类，每种回调类型对应一个实例。内部维护 CallbackRecord 链表，按 dueTime 排序。addCallbackLocked 插入回调，extractDueCallbacksLocked 提取到期回调。源码位置 `frameworks/base/core/java/android/view/Choreographer.java:1645`。
6. **CallbackRecord**：回调队列的链表节点。持有 dueTime（到期时间）、action（Runnable 或 FrameCallback）、token（标识回调类型的令牌）和 next（链表指针）。通过对象池（mCallbackPool）复用，避免频繁分配。源码位置 `frameworks/base/core/java/android/view/Choreographer.java:1617`。
7. **ViewRootImpl**：每个 Window 的控制中枢。scheduleTraversals 方法向 MessageQueue 插入同步屏障，然后将 mTraversalRunnable 注册为 Choreographer 的 TRAVERSAL 回调。doTraversal 方法在执行 performTraversals 前移除同步屏障。源码位置 `frameworks/base/core/java/android/view/ViewRootImpl.java:335`。
8. **MessageQueue**：消息队列。postSyncBarrier 插入同步屏障（一条 target 为 null 的消息），屏障存在期间 next 方法跳过同步消息只投递异步消息。removeSyncBarrier 移除屏障。源码位置 `frameworks/base/core/java/android/os/LegacyMessageQueue/MessageQueue.java:579`。

本章术语说明：

> **ThreadLocal**：Java 标准库提供的线程局部存储，每个线程访问该变量时获得独立的实例。Choreographer 用 ThreadLocal 保证每个 Looper 线程拥有自己的调度器。**对象池（Object Pool）**：预先分配一组对象并循环复用，避免频繁创建和销毁带来的内存分配开销。Choreographer 的 CallbackRecord 使用链表实现对象池。

本章引用的源码：

1. `frameworks/base/core/java/android/view/Choreographer.java:94-234` - Choreographer 字段定义
2. `frameworks/base/core/java/android/view/Choreographer.java:1531-1550` - FrameHandler
3. `frameworks/base/core/java/android/view/Choreographer.java:1552-1615` - FrameDisplayEventReceiver
4. `frameworks/base/core/java/android/view/Choreographer.java:1617-1643` - CallbackRecord
5. `frameworks/base/core/java/android/view/Choreographer.java:1645-1700` - CallbackQueue
6. `frameworks/base/core/java/android/view/ViewRootImpl.java:3085-3129` - scheduleTraversals / unscheduleTraversals / doTraversal
7. `frameworks/base/core/java/android/os/LegacyMessageQueue/MessageQueue.java:579-660` - postSyncBarrier / removeSyncBarrier
8. `frameworks/base/core/java/android/view/ViewRootImpl.java:658` - mChoreographer 字段
9. `frameworks/base/core/java/android/view/Choreographer.java:311-355` - 回调类型常量与 CALLBACK_LAST
10. `frameworks/base/core/java/android/view/Choreographer.java:371-372` - mCallbackQueues 数组的创建
11. `frameworks/base/core/java/android/view/Choreographer.java:207` - mCallbackPool 对象池
12. `frameworks/base/core/java/android/view/DisplayEventReceiver.java:94,141` - mMessageQueue 防回收引用
13. `frameworks/base/core/java/android/os/Looper.java:89,472` - Looper 创建并持有 MessageQueue
14. `frameworks/base/core/java/android/os/Handler.java:1074-1075` - mLooper 与 mQueue 字段

## 5. 同步屏障与帧调度机制

同步屏障是 Choreographer 能够将 UI 绘制对齐到 VSYNC 的关键支撑。没有同步屏障，即使 VSYNC 信号准时到达，doFrame 也可能被 MessageQueue 中积压的普通消息延迟执行。

### 5.1 同步屏障的运作方式

同步屏障是 MessageQueue 中一条 target 为 null 的特殊消息。MessageQueue.next 方法在遍历消息链表时，如果发现一条 target 为 null 的消息（即屏障），就跳过后续所有同步消息（target 不为 null），只查找异步消息（flags 中标记了 FLAG_ASYNCHRONOUS）进行投递。

屏障的生命周期由 postSyncBarrier 和 removeSyncBarrier 管理。postSyncBarrier 返回一个 token，removeSyncBarrier 使用该 token 精确移除对应的屏障。

![image](Android显示系统12-Choreographer_的_VSYNC_对齐绘制机制_img_03.png)

image

### 5.2 帧调度的完整流程

ViewRootImpl 的 scheduleTraversals 将同步屏障与 Choreographer 回调注册组合使用，形成完整的帧调度流程。

1. View 调用 invalidate 或 requestLayout，标记自身需要重绘或重新布局。
2. ViewRootImpl.scheduleTraversals 被调用。它先检查 mTraversalScheduled 标志位，避免重复调度。
3. 调用 mQueue.postSyncBarrier() 插入同步屏障，返回 token 存入 mTraversalBarrier。
4. 调用 mChoreographer.postCallback(CALLBACK_TRAVERSAL, mTraversalRunnable, null) 注册遍历回调。
5. Choreographer.postCallbackDelayedInternal 将回调加入 mCallbackQueues[CALLBACK_TRAVERSAL]，然后调用 scheduleFrameLocked。
6. scheduleFrameLocked 检查 mFrameScheduled 标志位。如果尚未请求 VSYNC，将其置为 true，调用 scheduleVsyncLocked。
7. scheduleVsyncLocked 调用 mDisplayEventReceiver.scheduleVsync()，通过 JNI 向 SurfaceFlinger 请求一次 VSYNC 脉冲。
8. VSYNC 信号到达后，FrameDisplayEventReceiver.onVsync 被 native 层回调。它将自身封装为异步消息（msg.setAsynchronous(true)），发送到 FrameHandler。
9. MessageQueue.next 发现同步屏障，跳过队列中的普通消息，直接投递异步消息 MSG_DO_FRAME。
10. FrameHandler.handleMessage 调用 FrameDisplayEventReceiver.run，run 调用 Choreographer.doFrame。
11. doFrame 按顺序执行五类回调队列。执行到 CALLBACK_TRAVERSAL 时，mTraversalRunnable.run 被调用。
12. mTraversalRunnable 调用 ViewRootImpl.doTraversal，doTraversal 先调用 mQueue.removeSyncBarrier(mTraversalBarrier) 移除同步屏障，再调用 performTraversals 执行 measure、layout、draw。

### 5.3 同步屏障的必要性

主线程的 MessageQueue 中通常有大量普通消息：系统广播、Handler post 的 Runnable、其他 View 的消息等。如果 VSYNC 到达时 doFrame 按正常顺序排队，它前面可能积压了几十毫秒的普通消息，导致绘制延迟，失去与 VSYNC 对齐的意义。

同步屏障的作用是让 doFrame 对应的异步消息获得最高优先级。屏障插入后，MessageQueue 跳过所有排在 doFrame 前面的普通消息，直接执行 doFrame。doFrame 完成（performTraversals 执行完毕）后，屏障被移除，普通消息恢复正常的投递顺序。

VSYNC 到达后 doFrame 立即执行，measure、layout、draw 完成后普通消息继续处理。整个过程中，绘制的时刻严格对齐到 VSYNC。

本章引用的源码：

1. `frameworks/base/core/java/android/os/LegacyMessageQueue/MessageQueue.java:579-660` - postSyncBarrier / removeSyncBarrier
2. `frameworks/base/core/java/android/os/LegacyMessageQueue/MessageQueue.java:260-340` - next 方法中屏障检测逻辑
3. `frameworks/base/core/java/android/view/ViewRootImpl.java:3085-3129` - scheduleTraversals / doTraversal
4. `frameworks/base/core/java/android/view/Choreographer.java:872-901` - scheduleFrameLocked
5. `frameworks/base/core/java/android/view/Choreographer.java:1021-1182` - doFrame

## 6. 调用流

### 6.1 注册阶段：从 invalidate 到请求 VSYNC

这一阶段从 View 发起重绘请求开始，到 Choreographer 向 SurfaceFlinger 请求 VSYNC 脉冲结束。

![image](Android显示系统12-Choreographer_的_VSYNC_对齐绘制机制_img_04.png)

image

**路径 1**：View 调用 invalidate()，标记自身需要重绘。invalidate 最终通过 ViewRootImpl 触发 scheduleTraversals。边界：应用进程内调用。

**路径 2**：ViewRootImpl.scheduleTraversals 检查 mTraversalScheduled 标志位，避免重复调度。边界：应用进程内调用。

**路径 3**：ViewRootImpl 调用 MessageQueue.postSyncBarrier() 插入同步屏障，返回的 token 存入 mTraversalBarrier。屏障插入后，MessageQueue 的 next 方法将优先投递异步消息。边界：应用进程内调用。

**路径 4**：ViewRootImpl 调用 Choreographer.postCallback(CALLBACK_TRAVERSAL, mTraversalRunnable, null)，将遍历回调注册到 Choreographer。边界：应用进程内调用。

**路径 5**：Choreographer.postCallbackDelayedInternal 创建 CallbackRecord，按 dueTime 插入 mCallbackQueues[CALLBACK_TRAVERSAL] 链表。由于 delayMillis 为 0，dueTime 等于当前时间，随后调用 scheduleFrameLocked。边界：应用进程内调用。

**路径 6**：scheduleFrameLocked 检查 mFrameScheduled。如果为 false，将其置为 true，表示已有帧在等待 VSYNC。由于当前在 Looper 线程执行，直接调用 scheduleVsyncLocked。边界：应用进程内调用。

**路径 7**：scheduleVsyncLocked 调用 mDisplayEventReceiver.scheduleVsync()。mDisplayEventReceiver 是 FrameDisplayEventReceiver 实例，继承自 DisplayEventReceiver。边界：应用进程内调用。

**路径 8**：DisplayEventReceiver.scheduleVsync 调用 native 方法 nativeScheduleVsync(mReceiverPtr)，通过 JNI 进入 native 层。边界：Java → Native 跨语言调用。

**路径 9**：JNI 层的 nativeScheduleVsync 将 receiverPtr 转为 NativeDisplayEventReceiver，调用其 scheduleVsync 方法，最终通过 Binder 调用 SurfaceFlinger 进程中 EventThreadConnection.requestNextVsync。边界：跨进程 Binder 调用（应用进程 → SurfaceFlinger 进程）。

### 6.2 触发阶段：从 VSYNC 到达至 doFrame 执行

这一阶段从 SurfaceFlinger 产生 VSYNC 信号开始，到 Choreographer.doFrame 按顺序执行五类回调结束。

![image](Android显示系统12-Choreographer_的_VSYNC_对齐绘制机制_img_05.png)

image

**路径 10**：EventThread 根据 VSyncPredictor 预测的时间点产生 VSYNC 信号，通过 BitTube（Unix domain socket pair）通知应用进程的 DisplayEventDispatcher。边界：跨进程通知（SurfaceFlinger → 应用进程）。

**路径 11**：DisplayEventDispatcher 的 looper 回调读取 BitTube 中的数据，调用 dispatchVsync，最终触发 FrameDisplayEventReceiver.onVsync。onVsync 接收 VSYNC 时间戳、物理显示器 ID、帧号和 VsyncEventData。边界：应用进程内调用（native → Java 回调）。

**路径 12**：onVsync 将 FrameDisplayEventReceiver 自身（Runnable）封装为 Message，设置 what 为 MSG_DO_FRAME，调用 msg.setAsynchronous(true) 标记为异步消息，然后通过 mHandler.sendMessageAtTime 发送到 FrameHandler。消息的投递时间设为 VSYNC 时间戳。边界：应用进程内调用。

**路径 13**：主线程的 Looper.loop 调用 MessageQueue.next 取消息。next 方法发现同步屏障（target 为 null 的消息），跳过所有同步消息，查找到 MSG_DO_FRAME（异步消息）并返回。边界：应用进程内调用。

**路径 14**：Looper 将消息分发给 FrameHandler.handleMessage。handleMessage 匹配 MSG_DO_FRAME，调用 FrameDisplayEventReceiver.run。边界：应用进程内调用。

**路径 15**：run 方法清除 mHavePendingVsync 标志，然后调用 Choreographer.doFrame，传入 VSYNC 时间戳、帧号和 VsyncEventData。边界：应用进程内调用。

**路径 16**：doFrame 首先进行帧时间校准：计算 jitter（当前时间与 VSYNC 时间戳的差值），如果 jitter 超过一帧间隔则重新计算帧时间。然后更新 FrameData，调用 AnimationUtils.lockAnimationClock 锁定动画时钟。边界：应用进程内调用。

**路径 17**：doCallbacks(CALLBACK_INPUT) 从 mCallbackQueues[CALLBACK_INPUT] 提取到期的回调并逐一执行。输入事件（如触摸、按键）的回调在此阶段处理。边界：应用进程内调用。

**路径 18**：doCallbacks(CALLBACK_ANIMATION) 执行动画回调。ValueAnimator 的帧更新在此阶段进行，动画状态在本阶段结束后确定。边界：应用进程内调用。

**路径 19**：doCallbacks(CALLBACK_INSETS_ANIMATION) 执行 Insets 动画回调。WindowInsets 动画的中间状态在此阶段汇总。边界：应用进程内调用。

**路径 20**：doCallbacks(CALLBACK_TRAVERSAL) 执行遍历回调。mCallbackQueues[CALLBACK_TRAVERSAL] 中注册的 mTraversalRunnable 在此被调用。边界：应用进程内调用。

**路径 21**：mTraversalRunnable.run 调用 ViewRootImpl.doTraversal。边界：应用进程内调用。

**路径 22**：doTraversal 检查 mTraversalScheduled 标志位，然后执行后续操作。边界：应用进程内调用。

**路径 23**：ViewRootImpl 调用 MessageQueue.removeSyncBarrier(mTraversalBarrier) 移除同步屏障。屏障移除后，MessageQueue 恢复正常投递顺序。边界：应用进程内调用。

**路径 24**：performTraversals 依次执行 performMeasure（测量 View 树）、performLayout（定位 View 树）和 performDraw（绘制 View 树）。绘制结果通过 Surface 提交给 SurfaceFlinger 进行合成。边界：应用进程内调用。

**路径 25**：doCallbacks(CALLBACK_COMMIT) 执行提交回调。COMMIT 回调在 TRAVERSAL 之后运行，用于帧完成后的清理和状态上报。如果 TRAVERSAL 耗时过长导致帧延迟，COMMIT 阶段的帧时间会被修正。边界：应用进程内调用。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:472-481` - EventThread 分发 VSYNC，路径 10
2. `frameworks/native/libs/gui/DisplayEventDispatcher.cpp:114-150` - DisplayEventDispatcher 回调，路径 11
3. `frameworks/base/core/java/android/view/Choreographer.java:1567-1608` - FrameDisplayEventReceiver.onVsync，路径 11-12
4. `frameworks/base/core/java/android/view/Choreographer.java:1531-1550` - FrameHandler.handleMessage，路径 14
5. `frameworks/base/core/java/android/view/Choreographer.java:1021-1182` - Choreographer.doFrame，路径 16-20, 25
6. `frameworks/base/core/java/android/view/Choreographer.java:1184-1248` - doCallbacks，路径 17-20, 25
7. `frameworks/base/core/java/android/view/ViewRootImpl.java:3123-3129` - doTraversal，路径 22-23
8. `frameworks/base/core/java/android/view/ViewRootImpl.java:3574` - performTraversals，路径 24

## 7. 典型场景：连续 invalidate 的合并处理

用户点击按钮后，多个 View 同时调用 invalidate 请求重绘。Choreographer 通过 mTraversalScheduled 标志位保证这些请求只触发一次遍历。

假设一帧内有三个 View 分别调用 invalidate。第一次 invalidate 触发 ViewRootImpl.scheduleTraversals，插入同步屏障并注册 TRAVERSAL 回调。此时 mTraversalScheduled 被置为 true。后续两次 invalidate 同样触发 scheduleTraversals，但由于 mTraversalScheduled 已为 true，方法直接返回，不会重复插入屏障或注册回调。

VSYNC 到达后，doFrame 执行 TRAVERSAL 回调，mTraversalRunnable 调用 doTraversal，doTraversal 移除屏障并执行 performTraversals。performTraversals 一次性遍历整棵 View 树，三个 View 的 measure、layout、draw 在同一次遍历中完成。

这个场景展示了 Choreographer 的合并机制：同一帧内的多次绘制请求被收集为一个 TRAVERSAL 回调，在下一个 VSYNC 到来时统一执行。合并减少了遍历次数，降低了 CPU 开销，同时保证了绘制时刻与 VSYNC 对齐。

本章引用的源码：

1. `frameworks/base/core/java/android/view/ViewRootImpl.java:3085-3112` - scheduleTraversals 中的 mTraversalScheduled 检查
2. `frameworks/base/core/java/android/view/Choreographer.java:612-634` - postCallbackDelayedInternal
3. `frameworks/base/core/java/android/view/Choreographer.java:1021-1182` - doFrame

## 8. 总结

Choreographer 是应用进程中连接 VSYNC 信号与 UI 绘制的桥梁。它通过 FrameDisplayEventReceiver 向 SurfaceFlinger 请求 VSYNC 脉冲，信号到达后通过 doFrame 按固定顺序执行五类回调。ViewRootImpl 的绘制请求被注册为 TRAVERSAL 回调，只在 VSYNC 到来时才被执行，这是 UI 绘制跟随 VSYNC 的直接原因。

关键设计选择包括：

- 回调收集后统一执行：同一帧内的多次 invalidate 被合并为一次遍历，减少 CPU 开销。
- 同步屏障保证优先级：doFrame 对应的异步消息绕过 MessageQueue 中的普通消息，确保 VSYNC 到达后立即执行绘制。
- 按需请求 VSYNC：没有绘制需求时不请求 VSYNC，空闲状态下 VSYNC 开销为零。

仍待验证的问题：

- Android 16 中引入的 DeliQueue 和 CombinedDeliMessageQueue 对同步屏障机制是否有影响，需要进一步分析 DeliQueue 中 postSyncBarrier 的实现细节。
- Choreographer 的 buffer stuffing recovery 机制（Android 14+ 引入）在实际场景中如何调整帧时间，需要结合 SurfaceFlinger 的 buffer 管理策略进一步分析。

本章引用的源码：

1. `frameworks/base/core/java/android/view/Choreographer.java` - Choreographer 完整实现
2. `frameworks/base/core/java/android/view/ViewRootImpl.java:3085-3129` - scheduleTraversals / doTraversal
3. `frameworks/base/core/java/android/os/LegacyMessageQueue/MessageQueue.java:579-660` - 同步屏障机制
4. `frameworks/base/core/java/android/os/DeliQueue/MessageQueue.java:768` - DeliQueue 的 postSyncBarrier（待验证）
