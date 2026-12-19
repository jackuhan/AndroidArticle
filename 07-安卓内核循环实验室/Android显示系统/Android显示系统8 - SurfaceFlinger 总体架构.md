原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484411&idx=1&sn=7e992356b3bdfd9d869157f916874a74&chksm=c3d6b6bef4a13fa867285d2eac96cc273170066902d89d70d17597855637345fc34c7c8db4bf

# Android显示系统8 - SurfaceFlinger 总体架构

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-28 18:00

![封面图](Android显示系统8_-_SurfaceFlinger_总体架构_img_04.jpg)


## 1. 总体概览

SurfaceFlinger 是 Android 系统的合成服务，负责把多个应用和系统组件提交的图层（Layer）合成为一帧图像，输出到显示屏。它是 Android 图形栈的核心枢纽，上游承接所有应用和系统 UI 的渲染结果，下游对接硬件合成器（Hardware Composer，HWC）和显示驱动。

SurfaceFlinger 的核心价值在于统一合成决策、显示资源独占和时序控制。

统一合成决策指多个应用同时渲染时，由 SurfaceFlinger 决定哪些图层由 GPU 合成、哪些由 HWC 硬件合成，保证最终画面一致且高效。显示资源独占指 SurfaceFlinger 持有 HWC 和显示设备的访问权，应用不能直接操作显示硬件，避免画面冲突和安全风险。时序控制指 SurfaceFlinger 对齐 VSync 信号调度合成，保证帧率稳定、延迟可控。

SurfaceFlinger 维护的核心数据包括所有图层的缓冲（GraphicBuffer）、图层的位置/大小/透明度等属性、显示设备的状态（分辨率、刷新率、电源模式）、合成策略（GPU 还是 HWC 合成）。

SurfaceFlinger 的上游依赖是应用进程和系统服务。应用进程通过 Binder 调用提交图层状态和缓冲；系统服务（如 WindowManagerService）通过 Binder 调用管理显示设备和窗口层级。

SurfaceFlinger 的下游依赖是 HWC、显示驱动和 RenderEngine。HWC（硬件合成器）执行实际的图层合成；显示驱动（DRM/KMS）把合成结果输出到屏幕；RenderEngine（GPU 合成引擎）处理 HWC 无法合成的图层。

本章术语说明：

> Hardware Composer（HWC）：硬件合成器，Android 定义的 HAL 接口，由设备厂商实现，负责高效合成多个图层（如视频层直接送显、UI 层 GPU 合成）。VSync：垂直同步信号，显示屏每刷新一帧产生一次，SurfaceFlinger 用它对齐合成时机，避免画面撕裂。RenderEngine：SurfaceFlinger 内的 GPU 合成引擎，处理 HWC 无法合成的图层（如带透明度的 UI 层）。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/main_surfaceflinger.cpp:80-162`（SurfaceFlinger 进程入口）
2. `frameworks/native/services/surfaceflinger/surfaceflinger.rc:1-7`（init 脚本，定义进程运行方式）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.h:205-211`（SurfaceFlinger 类声明）
4. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:931-1010`（init() 初始化）
5. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:610-612`（run() 启动主循环）

## 2. 总体架构

下图展示 SurfaceFlinger 在 Android 图形栈中的位置和核心组件。SurfaceFlinger 运行在独立进程中，通过 Binder 接收应用和系统服务的调用，通过 HWC HAL 与硬件合成器交互，并调用 RenderEngine 执行 GPU 合成。

![surfaceflinger_arch](Android显示系统8_-_SurfaceFlinger_总体架构_img_01.png)

surfaceflinger_arch

图中组件按进程分组。SurfaceFlinger 进程分组内包含 SurfaceFlinger（合成服务主体）、Scheduler（VSync 调度）、EventThread（VSync 事件线程）、MessageQueue（消息队列）、HWComposer（HWC HAL 封装）、CompositionEngine（合成引擎）、RenderEngine（GPU 合成引擎）、DisplayDevice（显示设备抽象）、Layer（图层对象）、Client（应用连接）、OutputLayer（输出图层）、FrameTimeline（帧时间线）、PowerAdvisor（功耗管理）、VsyncModulator（VSync 调制）、RefreshRateSelector（刷新率选择器）、RegionSamplingThread（区域采样线程）和 FpsReporter（FPS 报告器）十七个核心组件。应用进程分组内包含 Surface（ANativeWindow 实现）、BufferQueue（应用内缓冲队列）和 BLASTBufferQueue（队列消费端）三个组件。应用渲染线程画在分组上方的应用层，它调用 Surface 的接口将缓冲送入队列。HWC 进程分组内包含 HWC HAL 实现（设备厂商提供），负责硬件合成。内核层包含 DRM/KMS 驱动，负责把合成结果输出到显示屏。

连线用颜色区分调用边界，灰色是进程内调用，蓝色是跨进程的 Binder 调用，绿色是跨进程的 HIDL/AIDL 调用（HWC HAL），虚线表示跨越内核边界的信号与驱动调用。

SurfaceFlinger 是合成服务的主体，接收应用的图层状态变更（Transaction），管理所有图层和显示设备，调度合成时机，调用 CompositionEngine 和 RenderEngine 执行合成。Scheduler 决定这一帧在哪个 VSync 被处理，管理 VSync 配置和刷新率选择，它继承 MessageQueue 并实现 EventThread 的回调接口 IEventThreadCallback。EventThread 是 VSync 事件线程，向 VsyncSchedule 注册回调取得硬件 VSync 时间戳，通过 BitTube 把事件分发给各应用的 Choreographer；它不向 Scheduler 投递 VSync 事件，只在节流、查询周期或重新对齐时机时反向调用 Scheduler。MessageQueue 是 SurfaceFlinger 的消息队列，主线程阻塞在 MessageQueue 上等待 VSync 或事务消息。HWComposer 封装 HWC HAL 接口，向 HWC 提交合成请求，接收 HWC 的合成结果和反馈。CompositionEngine 管理合成流程，决定哪些图层由 GPU 合成、哪些由 HWC 合成，调用 RenderEngine 执行 GPU 合成。RenderEngine 是 GPU 合成引擎，处理 HWC 无法合成的图层（如带透明度的 UI 层）。DisplayDevice 抽象显示设备，管理显示设备的状态（分辨率、刷新率、电源模式）。Layer 表示一个图层，持有图层的缓冲和属性（位置、大小、透明度等）。Client 表示一个应用连接，应用通过 Client 创建和管理图层。OutputLayer 表示输出到特定显示设备的图层，是 Layer 在合成时的表现形式。FrameTimeline 管理帧的时间线信息，记录每帧的提交和合成时间。PowerAdvisor 向系统功耗管理模块发送提示，根据合成负载调整 CPU/GPU 频率。VsyncModulator 调制 VSync 信号的频率，根据显示内容动态调整刷新率。RefreshRateSelector 选择最优刷新率，平衡功耗和流畅性。RegionSamplingThread 采样屏幕区域的内容特征，为刷新率选择提供依据。FpsReporter 报告当前帧率信息，用于性能监控和调试。

应用进程侧的三个组件按生产者到消费者的顺序排列。Surface 是应用写入缓冲的入口，它是 ANativeWindow 在 Android 上的 native 实现，内部持有 BufferQueue 的生产端。BufferQueue 是一串可复用的缓冲槽位，Android 11 之后生产端和消费端都在应用进程内。BLASTBufferQueue 挂在这条队列的消费端，取出就绪的缓冲后把它写进 Transaction 提交给 SurfaceFlinger，并在事务完成回调里把缓冲归还队列。

图中的编号路径解释如下：

1. **路径 1，应用提交缓冲**。应用渲染线程调用 `Surface::queueBuffer()`，把绘制完成的缓冲交给 Surface。边界：进程内调用（应用进程内）。
2. **路径 2，缓冲入队**。`Surface::queueBuffer()` 内部调用 `mGraphicBufferProducer->queueBuffer()`，把缓冲槽位和脏区域写入 BufferQueue 的生产端。边界：进程内调用。
3. **路径 3，帧就绪回调**。缓冲入队后，BufferQueue 回调消费端的 `BLASTBufferQueue::onFrameAvailable()`。边界：进程内调用。
4. **路径 4，提交携带缓冲的事务**。`onFrameAvailable()` 从队列取出缓冲，写进 Transaction 并调用 `Transaction::apply()`。事务经 Binder 进入 `SurfaceFlinger::setTransactionState()`，该函数在 Binder 线程上把事务交给 `mTransactionHandler.queueTransaction()` 排队，再调用 `setTransactionFlags(eTransactionFlushNeeded, ...)` 请求主线程处理。边界：跨进程 Binder（应用进程 → SurfaceFlinger 进程）。
5. **路径 5，VSync 信号到达**。图中把这一跳简化为内核 VSync 源到 EventThread 的虚线。实际入口是 Composer HAL 的 VSync 回调，它进入 `SurfaceFlinger::onComposerHalVsync()`，经 `HWComposer::onVsync()` 更新 VsyncSchedule。EventThread 通过 `createDispatchCallback()` 向该调度器注册派发回调，回调被触发时执行 `EventThread::onVsync()`，把 VSync 事件排入 mPendingEvents。边界：HAL 回调线程 → SurfaceFlinger 进程。
6. **路径 6，回调 Scheduler**。EventThread 的线程取出 mPendingEvents 中的事件，通过 BitTube 发给各应用的 Choreographer。它不向 Scheduler 投递 VSync 事件，而是通过 `IEventThreadCallback` 反向调用 Scheduler 的四个接口，分别用于按 UID 节流（throttleVsync）、查询周期（getVsyncPeriod）、重新对齐时机（resync）和上报预期上屏时间（onExpectedPresentTimePosted）。边界：进程内调用（EventThread 线程 → Scheduler）。
7. **路径 7，注册一次唤醒**。Scheduler 继承 MessageQueue，`scheduleFrame` 复用基类实现。SurfaceFlinger 在 `scheduleCommit()` 中调用 `mScheduler->scheduleFrame()`，落到 `MessageQueue::scheduleFrame()`，向 VSyncDispatch 注册一次带工作时长预算的唤醒。边界：进程内调用。
8. **路径 8，唤醒主线程**。到达预定时刻，`MessageQueue::vsyncCallback()` 生成 vsyncId 并调用 `Handler::dispatchFrame()`，后者通过 `mLooper->sendMessage()` 把消息投递到主线程的 Looper。主线程从 `waitMessage()` 返回后执行 `Handler::handleMessage()`，它调用 `Scheduler::onFrameSignal()`。边界：进程内调用（派发线程 → 主线程）。
9. **路径 9，处理事务并启动合成**。`Scheduler::onFrameSignal()` 先调用 `compositor.commit()` 进入 `SurfaceFlinger::commit()`，把排队的事务刷入图层状态。本帧有内容需要上屏时继续调用 `compositor.composite()` 进入 `SurfaceFlinger::composite()`，后者调用 `mCompositionEngine->present()` 启动合成。边界：进程内调用。
10. **路径 10，询问设备合成类型**。CompositionEngine 的 Display 调用 `HWComposer::getDeviceCompositionChanges()`，确认本帧哪些图层可以由 HWC 设备合成、哪些必须由 GPU 合成。边界：进程内调用。
11. **路径 11，GPU 合成**。CompositionEngine 的 Output 把 HWC 无法接管的图层交给 `RenderEngine::drawLayers()`，绘制到显示设备的客户端目标缓冲。边界：进程内调用。
12. **路径 12，客户端目标交回**。RenderEngine 绘制完成后，客户端目标缓冲连同 acquire fence 交回 SurfaceFlinger，由 SurfaceFlinger 作为设备合成的输入之一提交给 HWC。边界：进程内调用。
13. **路径 13，提交给 HWC**。HWComposer 经 `HWC2::Display` 调用 Composer HAL 的 `validateDisplay()` 与 `presentDisplay()`（HWC2.cpp:524、:422），发起方分别是 `getDeviceCompositionChanges()` 和 `presentAndGetReleaseFences()`。当上一帧的 validate 结果仍然可用时，`getDeviceCompositionChanges()` 改走 `presentOrValidate()`（HWC2.cpp:543），用一次 HAL 往返同时完成验证与提交；提交成功就当场取回 release fence，失败则继续按 validate 结果走 GPU 合成。边界：跨进程 HIDL/AIDL（SurfaceFlinger 进程 → HWC 进程）。
14. **路径 14，HWC 执行合成**。HWC 按 validate 阶段确定的分工，用硬件图层处理合成设备图层，等 GPU 合成完客户端目标后拼出一帧。边界：进程内调用（HWC 进程内）。
15. **路径 15，输出到显示屏**。HWC 调用 DRM/KMS 驱动把合成结果送显。边界：HWC 进程 → 内核，图中虚线。
16. **路径 16，返回合成结果**。`presentDisplay()` 的输出参数带回图层类型、present fence 和各图层的 release fence，HWComposer 在 `presentAndGetReleaseFences()` 中取出并保存。边界：跨进程 HIDL/AIDL（HWC 进程 → SurfaceFlinger 进程）。
17. **路径 17，合成结果回到合成引擎**。CompositionEngine 读取 HWComposer 保存的 present fence 与图层类型，完成本帧的 present 流程。边界：进程内调用。
18. **路径 18，归还缓冲**。SurfaceFlinger 通过 `TransactionCallbackInvoker` 调用应用注册的 `ITransactionCompletedListener::onTransactionCompleted()`，把携带 release fence 的结果发回应用进程。`BLASTBufferQueue::releaseBufferCallback()` 调用 `releaseBuffer()`，最终执行 `mBufferItemConsumer->releaseBuffer()` 把缓冲归还 BufferQueue，等待生产端再次取用。边界：跨进程 Binder（SurfaceFlinger 进程 → 应用进程）。

路径 1 到 4 与路径 18 构成一帧的完整往返，路径 5 到 9 决定这一帧在哪个 VSync 被处理，路径 10 到 17 是一帧内部的 GPU 合成与设备合成。其中路径 4 和路径 18 是应用进程与 SurfaceFlinger 进程之间唯一的一进一出，两者都使用 Binder，区别在于路径 4 由应用主动发起，路径 18 由 SurfaceFlinger 在完成回调里发起。

本章术语说明：

> Transaction：应用提交给 SurfaceFlinger 的一组图层状态变更，包含缓冲、位置、大小、透明度等属性，一次 Binder 调用原子生效。BufferQueue：一串可复用的缓冲槽位。Android 11 引入 BLAST 之后，生产端和消费端都在应用进程内，SurfaceFlinger 不再直接持有这条队列。BLASTBufferQueue：BufferQueue 消费端的封装，取出就绪缓冲后把它写进 Transaction 提交给 SurfaceFlinger，并在事务完成回调里归还缓冲。HIDL/AIDL：Android 的进程间通信机制，HWC HAL 使用 HIDL 或 AIDL 与 SurfaceFlinger 通信。BitTube：EventThread 向应用分发 VSync 事件所用的单向共享内存管道，底层是一对 Binder 文件描述符。

本章引用的源码：

1. `frameworks/native/libs/gui/Surface.cpp:1332-1397`（Surface::queueBuffer 调用生产端入队）
2. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:715`（Transaction::apply）、`:760`（onFrameAvailable）、`:470`、`:529` 与 `:538`（release 回调归还缓冲）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359`（setTransactionState）、`:5500`（事务入队）、`:5509`（置事务标志）、`:2430-2435`（scheduleCommit 注册唤醒）、`:2452`（onComposerHalVsync）、`:2845`（commit）、`:3118`（composite）、`:3233`（CompositionEngine::present）
4. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:472`（onVsync）、`:897`（createDispatchCallback）；`frameworks/native/services/surfaceflinger/Scheduler/EventThread.h:147-161`（IEventThreadCallback 四个接口）
5. `frameworks/native/services/surfaceflinger/Scheduler/MessageQueue.cpp:32`（dispatchFrame）、`:44`（handleMessage）、`:59`（vsyncCallback）、`:191`（scheduleFrame）
6. `frameworks/native/services/surfaceflinger/Scheduler/Scheduler.cpp:416`（onFrameSignal）、`:475`（commit）、`:506`（composite）；`Scheduler/Scheduler.h:86`（Scheduler 继承 MessageQueue）
7. `frameworks/native/services/surfaceflinger/CompositionEngine/src/Display.cpp:275`（getDeviceCompositionChanges）、`:432`（presentAndGetReleaseFences）；`CompositionEngine/src/Output.cpp:1455`（drawLayers）
8. `frameworks/native/services/surfaceflinger/DisplayHardware/HWComposer.cpp:157`（onVsync）、`:535`（getDeviceCompositionChanges）、`:656`（presentAndGetReleaseFences）
9. `frameworks/native/services/surfaceflinger/DisplayHardware/HWC2.cpp:422`（Display::present）、`:524`（Display::validate）、`:543`（Display::presentOrValidate）
10. `frameworks/native/services/surfaceflinger/TransactionCallbackInvoker.cpp:233`（onTransactionCompleted）

## 3. 设计思想

SurfaceFlinger 单独运行是一个关键设计决策，背后有多重考量。

**设计决策 1：SurfaceFlinger 运行在独立进程**

SurfaceFlinger 运行在独立进程的原因包括安全隔离、崩溃隔离和实时调度。安全隔离方面，SurfaceFlinger 持有 HWC 和显示设备的访问权，如果运行在应用进程内，应用可以直接操作显示硬件，绕过权限检查，显示其他应用的画面或窃取屏幕内容。独立进程配合 SELinux 策略确保只有 SurfaceFlinger 能访问显示硬件。崩溃隔离方面，应用崩溃是常态，如果 SurfaceFlinger 运行在应用进程内，应用崩溃会导致显示服务崩溃，整个系统画面丢失。独立进程确保应用崩溃不影响显示服务；SurfaceFlinger 崩溃时，init 进程会重启它（`surfaceflinger.rc` 第 6 行 `onrestart restart --only-if-running zygote`），同时重启 Zygote 恢复所有应用。实时调度方面，SurfaceFlinger 需要在 VSync 信号到达后尽快完成合成，否则会出现掉帧。独立进程允许 SurfaceFlinger 使用 SCHED_FIFO 实时调度策略（`main_surfaceflinger.cpp:107-113`），优先级高于普通应用线程，保证合成时机不被抢占。

备选方案包括把 SurfaceFlinger 运行在 system_server 进程内或每个应用进程内。运行在 system_server 内的方案不可行，因为 system_server 已经运行了大量系统服务，如果 SurfaceFlinger 也运行在其中，system_server 崩溃会导致显示服务崩溃，风险集中；且 system_server 的线程调度策略不适合实时合成。运行在每个应用进程内的方案不可行，因为无法统一合成决策，多个应用同时渲染时会出现画面冲突；且每个应用都需要持有 HWC 访问权，安全风险高。

**设计决策 2：SurfaceFlinger 使用 Binder + HIDL/AIDL 双层通信**

SurfaceFlinger 使用 Binder 和 HIDL/AIDL 双层通信的原因在于两种机制各有适用场景。Binder 用于应用与 SurfaceFlinger 之间的通信，因为 Binder 支持同步调用、权限检查、对象引用传递，适合应用提交图层状态和缓冲。HIDL/AIDL 用于 SurfaceFlinger 与 HWC 之间的通信，因为 HWC 是 HAL 层，需要支持设备厂商的自定义实现，HIDL/AIDL 提供了稳定的接口和版本管理机制。

备选方案包括全部使用 Binder 或全部使用 HIDL/AIDL。全部使用 Binder 的方案不可行，因为 HWC 是 HAL 层，需要支持设备厂商的自定义实现，Binder 的接口稳定性不如 HIDL/AIDL，且 HIDL/AIDL 支持 Treble 架构，允许 HWC 独立更新。全部使用 HIDL/AIDL 的方案不可行，因为应用与 SurfaceFlinger 之间的通信需要高频、低延迟，Binder 的同步调用模型更适合；且 Binder 支持权限检查，HIDL/AIDL 的权限检查机制不如 Binder 成熟。

**设计决策 3：图层状态分阶段提交，合成阶段只读快照**

SurfaceFlinger 把一次合成拆成 commit 和 composite 两个阶段，目的是让应用线程和主线程可以同时改动图层状态而不互相干扰。Binder 线程收到事务后只做排队，调用 `mTransactionHandler.queueTransaction()` 把事务放进待处理队列，不触碰绘制中的状态（`SurfaceFlinger::setTransactionState()`，SurfaceFlinger.cpp:5359、:5500）。主线程在 `SurfaceFlinger::commit()`（:2845）里调用 `updateLayerSnapshots()`（:2646）集中处理这些事务：先 `mTransactionHandler.collectTransactions()`（:2664）收集，再依次调用 `mLayerLifecycleManager.addLayers()`（:2679）、`mLayerLifecycleManager.applyTransactions()`（:2697）更新每个图层可变的 `RequestedLayerState`，用 `mLayerHierarchyBuilder.update()`（:2702）重建图层树，最后由 `mLayerSnapshotBuilder.update()`（:2733）为受影响的图层生成只读快照。合成阶段 CompositionEngine 遍历的是这些快照，而不是图层对象本身，因此本帧画面不会被随后到达的事务改变。

历史实现用两个状态集合承担同样的职责：应用提交的事务写入 mCurrentState，主线程在合成前把 mCurrentState 整体赋值给 mDrawingState。这条路径在 Android 16 仍然存在，`doCommitTransactions()` 里保留着 `mDrawingState = mCurrentState`（SurfaceFlinger.cpp:5010-5013），由 `commitTransactions()`（:2839）在 `updateLayerSnapshots()` 末尾触发。变化在于 State 的内容：它现在只剩显示设备列表 `displays`、全局色彩矩阵 `colorMatrix` 和阴影设置 `globalShadowSettings`（SurfaceFlinger.h:388-407），赋值运算符也明确只复制这三项，图层状态已经迁到前述的 `RequestedLayerState` 与快照。

备选方案包括单状态模型和加锁保护图层状态。单状态模型让应用提交后立即生效，合成过程中读到的事务状态可能来自另一帧，画面出现图层之间的时间错位，也无法保证一次事务里多个图层的原子性。给图层状态加读写锁的方案，锁竞争发生在每帧的提交与合成路径上，性能下降，仍然要保证一次事务的多图层同时可见；分阶段快照模型让合成读的是固定快照，不需要在合成期间与提交路径争锁。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/surfaceflinger.rc:6`（onrestart 重启策略）
2. `frameworks/native/services/surfaceflinger/main_surfaceflinger.cpp:107-113`（SCHED_FIFO 调度策略）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.h:388-407`（State 类定义，含 displays 与全局色彩矩阵）、`:1385`（mCurrentState）、`:1412`（mDrawingState）
4. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2845`（commit）、`:2646`（updateLayerSnapshots）、`:2664`、`:2679`、`:2697`、`:2702`、`:2733`（FrontEnd 逐阶段更新）、`:2839`（commitTransactions）、`:5010-5013`（doCommitTransactions 状态复制）

## 4. 关键对象

总体架构章的框图已展示核心组件的进程分组和调用关系。下方逐类说明各对象的职责和关键字段，类之间的挂接关系参见总体架构图中组件之间的连线。

1. **SurfaceFlinger**：合成服务的主体，继承 `BnSurfaceComposer` 接收应用的 Binder 调用（SurfaceFlinger.h:205）。它持有 `mTransactionHandler`（:1657）暂存 Binder 线程排队来的事务，持有 `mLayerLifecycleManager`、`mLayerHierarchyBuilder`、`mLayerSnapshotBuilder`（:1641-1643）维护图层状态，`mScheduler`（:1572）与 `mCompositionEngine`（:1559）分别负责调度和合成。`mCurrentState`（:1385）和 `mDrawingState`（:1412）保留为显示设备状态与全局色彩、阴影设置的两份拷贝，不再承载图层状态。
2. **Scheduler**：调度器，决定合成在哪一次 VSync 唤醒主线程，并管理刷新率策略。它同时继承 `IEventThreadCallback` 和 `android::impl::MessageQueue`（Scheduler.h:86），因此既是 VSync 事件的回调接收方，又复用消息队列的唤醒实现。关键字段 `mVsyncConfiguration`（:553）保存各刷新率下的 VSync 偏移配置，`mVsyncModulator`（:556）按事务与 GPU 合成状态选择早/晚唤醒时刻，`mLayerHistory`（:561）统计图层内容帧率供刷新率选择参考。
3. **EventThread**：VSync 事件线程，独立线程向 `VsyncSchedule` 注册回调取得硬件 VSync 时间戳（EventThread.h:164），把事件写入 `mPendingEvents`（:253）后逐个发给 `mDisplayEventConnections`（:252）中注册的应用连接。`mCallback`（:246）是 Scheduler 的引用，它只在节流、查询周期、重新对齐和上报预期上屏时间四种情况下反向调用 Scheduler（`IEventThreadCallback`，:147-161）。
4. **MessageQueue**：主线程的消息队列，`waitMessage()` 阻塞在 `mLooper` 上，被唤醒后进入 `ICompositor` 的 commit 与 composite。关键字段 `mLooper` 持有 Looper 实例，`mHandler` 用于派发帧消息（MessageQueue.h:118-119），`vsyncCallback()`（:110）由 VSyncDispatch 在预定时刻回调。
5. **HWComposer**：HWC HAL 封装，屏蔽 AIDL 与 HIDL 两代接口差异，向上提供 `getDeviceCompositionChanges()` 与 `presentAndGetReleaseFences()` 两个入口（HWComposer.h:163、:174），向下持有 HAL 对象 `mComposer`（:601）。HAL 侧的 VSync 回调也经它转发（HWComposer.cpp:157 `onVsync`）。
6. **CompositionEngine**：合成引擎，按显示设备组织 Output，决定哪些图层交给 GPU、哪些交给 HWC。接口提供 `getRenderEngine()` 与 `setRenderEngine()` 访问 GPU 合成引擎（CompositionEngine.h:58-59），逐帧入口是 `present()`（:68）。
7. **RenderEngine**：GPU 合成引擎，把 HWC 无法接管的图层绘制到客户端目标缓冲。核心接口是 `drawLayers()`（RenderEngine.h:237），返回携带 release fence 的 Future；`mThreaded`（:329）标记该实现是否把工作转发到独立渲染线程。
8. **DisplayDevice**：显示设备抽象，封装一个逻辑显示及其目标缓冲，持有 `mRefreshRateSelector`（DisplayDevice.h:285）决定该设备的模式与帧率。
9. **Layer**：遗留前端（legacy front-end）的图层对象（Layer.h:81），缓冲与帧号记录在内部结构 `BufferInfo mBufferInfo`（:255），归还缓冲用的端点在 `mBufferReleaseChannel`（:259）。新前端下图层的应用侧状态保存在 `RequestedLayerState`（FrontEnd/RequestedLayerState.h:36，继承 `layer_state_t`），合成时读取的是它派生出的只读快照 `LayerSnapshot`（FrontEnd/LayerSnapshot.h:63），缓冲以 `externalTexture`（:97）形式持有。
10. **Client**：应用连接，应用通过它创建图层，`mFlinger` 持有 SurfaceFlinger 引用（Client.h:34、:62）。
11. **FrameTimeline**：帧时间线，为每个 vsyncId 记录提交、合成与预期上屏时刻，用于 jank 归类。`mTokenManager`（Scheduler/FrameTimeline.h:548）分配帧 token。
12. **PowerAdvisor**：功耗提示，向 Power HAL 报告本帧负载，字段 `mPowerHal` 是 HAL 控制器（PowerAdvisor/PowerAdvisor.h:150、:199）。
13. **VsyncModulator**：VSync 调制，按当前是否有事务、是否需要 GPU 合成，在 Early、EarlyGpu、Late 三套配置间切换唤醒时刻。关键字段 `mVsyncConfigSet`（Scheduler/VsyncModulator.h:97）保存三套配置，`mTransactionSchedule`（:102）记录下一次事务采用哪套。
14. **RefreshRateSelector**：刷新率选择器，在设备支持的多个模式中选择满足应用诉求且功耗合适的帧率。`mKnownFrameRates`（Scheduler/RefreshRateSelector.h:553）列出可用帧率，`mConfig`（:555）保存选择策略参数。
15. **BufferQueue**：应用进程内的缓冲队列，一串可复用的缓冲槽位 `mSlots`（BufferQueueCore.h:220）。生产端由 Surface 持有，消费端由 BLASTBufferQueue 持有，SurfaceFlinger 不再直接接入这条队列。
16. **BLASTBufferQueue**：BufferQueue 消费端的封装（BLASTBufferQueue.h:89），实现 `ConsumerBase::FrameAvailableListener`。`mBufferItemConsumer`（:289）取出就绪缓冲，`mSurfaceControl`（:196）是它为之提交事务的图层句柄。缓冲以 Transaction 的形式跨越进程边界交给 SurfaceFlinger，归还走事务完成回调 `releaseBufferCallback()`（BLASTBufferQueue.cpp:470、:529）。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/SurfaceFlinger.h:205`（SurfaceFlinger 类声明）、`:1385`、`:1412`、`:1559`、`:1572`、`:1641-1643`、`:1657`（关键字段）
2. `frameworks/native/services/surfaceflinger/Scheduler/Scheduler.h:86`（类声明）、`:544`、`:553`、`:556`、`:561`（关键字段）
3. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.h:147-161`（IEventThreadCallback）、`:164`（类声明）、`:246`、`:252`、`:253`（关键字段）
4. `frameworks/native/services/surfaceflinger/Scheduler/MessageQueue.h:64`（接口）、`:118-119`（关键字段）
5. `frameworks/native/services/surfaceflinger/DisplayHardware/HWComposer.h:90`（类声明）、`:163`、`:174`、`:601`
6. `frameworks/native/services/surfaceflinger/CompositionEngine/include/compositionengine/CompositionEngine.h:46`（类声明）、`:58-59`、`:68`
7. `frameworks/native/libs/renderengine/include/renderengine/RenderEngine.h:126`（类声明）、`:237`、`:329`
8. `frameworks/native/services/surfaceflinger/DisplayDevice.h:81`（类声明）、`:285`
9. `frameworks/native/services/surfaceflinger/Layer.h:81`（类声明）、`:255`、`:259`
10. `frameworks/native/services/surfaceflinger/FrontEnd/RequestedLayerState.h:36`、`FrontEnd/LayerSnapshot.h:63`、`:97`
11. `frameworks/native/services/surfaceflinger/Client.h:34`、`:62`
12. `frameworks/native/services/surfaceflinger/Scheduler/FrameTimeline.h:388`（实现类）、`:548`
13. `frameworks/native/services/surfaceflinger/PowerAdvisor/PowerAdvisor.h:150`、`:199`
14. `frameworks/native/services/surfaceflinger/Scheduler/VsyncModulator.h:39`、`:97`、`:102`
15. `frameworks/native/services/surfaceflinger/Scheduler/RefreshRateSelector.h:46`、`:553`、`:555`
16. `frameworks/native/libs/gui/include/gui/BufferQueueCore.h:220`（mSlots）
17. `frameworks/native/libs/gui/include/gui/BLASTBufferQueue.h:89`（类声明）、`:196`、`:289`

## 5. 关键机制说明：VSync 调度与合成流水线

SurfaceFlinger 的核心机制是 VSync 调度与合成流水线，它决定一次事务在哪一个 VSync 周期被处理，以及这一周期内合成怎么完成。

理解这个机制的关键点是：驱动合成时机的是软件定时器，而不是硬件 VSync 信号本身。硬件 VSync 只用于校准，让软件定时器算出的唤醒时刻和屏幕实际刷新对齐。

下图展示 VSync 调度与合成流水线的运作流程。

![](Android显示系统8_-_SurfaceFlinger_总体架构_img_02.png)

VSync 调度与合成流水线的运作流程如下。

1. **硬件 VSync 到达，用于校准**。Composer HAL 通过 VSync 回调把显示设备的刷新时间戳送进 SurfaceFlinger，进入 `SurfaceFlinger::onComposerHalVsync()`（SurfaceFlinger.cpp:2452），转交 `HWComposer::onVsync()`（HWComposer.cpp:157）换算成物理显示 ID 后更新 VsyncSchedule。触发条件是显示屏刷新一帧。终止条件是时间戳写入 VsyncSchedule，不直接触发合成。
2. **EventThread 分发 VSync**。EventThread 向 VsyncSchedule 注册了回调，硬件时间戳更新后被唤起执行 `EventThread::onVsync()`（EventThread.cpp:472），为这一帧分配 vsyncId 并写入 `mPendingEvents`，再由线程取出，通过 BitTube 发给各应用注册的 DisplayEventConnection。应用的 Choreographer 据此安排下一帧的绘制。终止条件是事件派发完毕。
3. **Scheduler 注册一次唤醒**。SurfaceFlinger 在 `scheduleCommit()` 中调用 `mScheduler->scheduleFrame()`，落到 `MessageQueue::scheduleFrame()`（MessageQueue.cpp:191），用 `mVsync.registration->schedule()` 向 VSyncDispatch 提交一次带工作时长预算的唤醒请求。VSyncDispatch 是软件定时器队列，它按 VsyncSchedule 校准出的周期计算唤醒时刻。终止条件是定时器已 armed。
4. **到点唤醒主线程**。定时器到期回调 `MessageQueue::vsyncCallback()`（MessageQueue.cpp:59），生成 vsyncId 后调用 `Handler::dispatchFrame()`（MessageQueue.cpp:32），通过 `mLooper->sendMessage()` 把帧消息投递到主线程 Looper。主线程从 `waitMessage()` 返回，`Handler::handleMessage()`（MessageQueue.cpp:44）调用 `Scheduler::onFrameSignal()`（Scheduler.cpp:416）。终止条件是控制权进入主线程。
5. **commit 阶段刷事务、生成快照**。`onFrameSignal()` 调用 `compositor.commit()`（Scheduler.cpp:475），进入 `SurfaceFlinger::commit()`（SurfaceFlinger.cpp:2845），其中 `updateLayerSnapshots()`（:2646）把排队事务交给 FrontEnd，更新 `RequestedLayerState` 并重建图层快照。本帧需要上屏时返回 true。终止条件是事务刷完、快照就绪。
6. **composite 阶段确定分工**。`onFrameSignal()` 继续调用 `compositor.composite()`（Scheduler.cpp:506），进入 `SurfaceFlinger::composite()`（SurfaceFlinger.cpp:3118），调用 `mCompositionEngine->present()`（:3233）。CompositionEngine 先通过 `HWComposer::getDeviceCompositionChanges()`（HWComposer.cpp:535）询问本帧哪些图层可由设备合成，该方法经 `HWC2::Display::validate()`（HWC2.cpp:524）调用 HAL 的 `validateDisplay()`；当上一帧的验证结果仍可复用时改走 `presentOrValidate()`（HWC2.cpp:543），一次 HAL 往返同时完成验证与提交。终止条件是拿到图层合成类型。
7. **GPU 合成与设备合成依次执行**。HWC 拒收的图层交给 `RenderEngine::drawLayers()`（Output.cpp:1455）绘制到客户端目标缓冲；随后 `HWComposer::presentAndGetReleaseFences()`（HWComposer.cpp:656）经 `HWC2::Display::present()`（HWC2.cpp:422）调用 HAL 的 `presentDisplay()` 提交整帧。HWC 完成硬件合成并送显，返回 present fence 与各图层 release fence，CompositionEngine 读取后结束本帧 present。终止条件是 fence 收集完成。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2452`（onComposerHalVsync）、`:2845`（commit）、`:3118`（composite）、`:3233`（CompositionEngine::present）
2. `frameworks/native/services/surfaceflinger/DisplayHardware/HWComposer.cpp:157`（onVsync）、`:535`（getDeviceCompositionChanges）、`:656`（presentAndGetReleaseFences）
3. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:472`（onVsync）
4. `frameworks/native/services/surfaceflinger/Scheduler/MessageQueue.cpp:32`（dispatchFrame）、`:45`（handleMessage）、`:59`（vsyncCallback）、`:191`（scheduleFrame）
5. `frameworks/native/services/surfaceflinger/Scheduler/Scheduler.cpp:416`（onFrameSignal）、`:475`（commit 调用点）、`:506`（composite 调用点）
6. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2646`（updateLayerSnapshots）
7. `frameworks/native/services/surfaceflinger/CompositionEngine/src/Output.cpp:1455`（drawLayers 调用点）
8. `frameworks/native/services/surfaceflinger/DisplayHardware/HWC2.cpp:422`、`:524`、`:543`（Display::present / validate / presentOrValidate）

## 6. 调用流

本章展开总体架构图里编号路径的方法级细节，聚焦一帧从应用提交到缓冲归还的完整调用链。触发条件是应用完成一次绘制并提交缓冲，或 SurfaceFlinger 收到一次 VSync 唤醒。

下图以序列方式展示这条调用流，图中生命线与实际类名对应。

![](Android显示系统8_-_SurfaceFlinger_总体架构_img_03.png)

调用流的执行顺序如下。

1. **应用入队缓冲**。应用渲染线程调用 `Surface::queueBuffer()`，内部转成 `mGraphicBufferProducer->queueBuffer()`，把槽位号和脏区域写进 BufferQueue 生产端。边界：应用进程内。源码位置：`frameworks/native/libs/gui/Surface.cpp:1332-1397`。
2. **消费端收到帧就绪回调**。缓冲入队后回调同进程的消费端 `BLASTBufferQueue::onFrameAvailable()`。边界：应用进程内（BufferQueue 回调线程）。源码位置：`frameworks/native/libs/gui/BLASTBufferQueue.cpp:760`。
3. **组装并提交事务**。BLASTBufferQueue 取出 BufferItem，通过 `Transaction::setBuffer()` 把缓冲写进事务，再调用 `t->setApplyToken(mApplyToken).apply(false, true)` 以 one-way 方式提交。边界：应用进程内组装，跨进程 Binder 发送。源码位置：`frameworks/native/libs/gui/SurfaceComposerClient.cpp:1685`（setBuffer）、`BLASTBufferQueue.cpp:715`（apply）。
4. **Binder 线程接收事务**。SurfaceFlinger 的 Binder 线程执行 `SurfaceFlinger::setTransactionState()`，把事务交给 `mTransactionHandler.queueTransaction()` 排队，随后 `setTransactionFlags(eTransactionFlushNeeded, ...)` 请求主线程处理。Binder 线程不改动绘制状态。边界：跨进程 Binder 进入 SurfaceFlinger 进程，再切到主线程。源码位置：`frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359`、`:5500`、`:5509`。
5. **主线程被唤醒进入 commit**。VSync 到期后 `MessageQueue::Handler::handleMessage()` 调用 `Scheduler::onFrameSignal()`，后者调用 `compositor.commit()`，进入 `SurfaceFlinger::commit()`。边界：进程内，派发线程 → 主线程。源码位置：`frameworks/native/services/surfaceflinger/Scheduler/MessageQueue.cpp:44`、`Scheduler/Scheduler.cpp:416`、`:475`、`SurfaceFlinger.cpp:2845`。
6. **刷事务、生成图层快照**。`SurfaceFlinger::commit()` 调用 `updateLayerSnapshots()`：`mTransactionHandler.collectTransactions()` 与 `flushTransactions()` 取出排队事务，`mLayerLifecycleManager.applyTransactions()` 更新 `RequestedLayerState`，`mLayerHierarchyBuilder.update()` 重建层级，`mLayerSnapshotBuilder.update()` 生成合成用的只读快照。缓冲在这一过程进入快照的 `externalTexture`。边界：进程内。源码位置：`frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2646`、`:2664`、`:2680`、`:2697`、`:2702`、`:2733`；`FrontEnd/LayerSnapshot.h:63`、`:97`。
7. **进入合成阶段**。commit 返回 true 后 `onFrameSignal()` 调用 `compositor.composite()`，进入 `SurfaceFlinger::composite()`，组装 `CompositionRefreshArgs` 后调用 `mCompositionEngine->present()`。边界：进程内。源码位置：`frameworks/native/services/surfaceflinger/Scheduler/Scheduler.cpp:506`、`SurfaceFlinger.cpp:3118`、`:3233`。
8. **询问设备合成类型**。CompositionEngine 的 Display 调用 `HWComposer::getDeviceCompositionChanges()`，由它经 `HWC2::Display::validate()` 调用 HAL 的 `validateDisplay()`，拿到每个图层的合成类型（DEVICE 或 CLIENT）。条件允许时这一步换成 `presentOrValidate()`，把验证与提交合并成一次 HAL 往返。边界：跨进程 HIDL/AIDL。源码位置：`frameworks/native/services/surfaceflinger/CompositionEngine/src/Display.cpp:275`、`DisplayHardware/HWComposer.cpp:535`、`DisplayHardware/HWC2.cpp:524`、`:543`。
9. **GPU 合成客户端图层**。被判为 CLIENT 的图层交给 `RenderEngine::drawLayers()` 绘制到客户端目标缓冲，返回绘制完成的 fence。边界：进程内。源码位置：`frameworks/native/services/surfaceflinger/CompositionEngine/src/Output.cpp:1455`、`libs/renderengine/include/renderengine/RenderEngine.h:237`。
10. **提交整帧给 HWC**。CompositionEngine 调用 `HWComposer::presentAndGetReleaseFences()`，由它经 `HWC2::Display::present()` 调用 HAL 的 `presentDisplay()`；输出参数带回 present fence，随后 `getReleaseFences()` 取回各图层的 release fence。边界：跨进程 HIDL/AIDL。源码位置：`frameworks/native/services/surfaceflinger/CompositionEngine/src/Display.cpp:432`、`DisplayHardware/HWComposer.cpp:656`、`DisplayHardware/HWC2.cpp:422`。
11. **完成回调发回应用**。合成结果经 `TransactionCallbackInvoker` 调用应用注册的 `ITransactionCompletedListener::onTransactionCompleted()`，把每个缓冲的 release fence 送回应用进程。边界：跨进程 Binder（SurfaceFlinger 进程 → 应用进程）。源码位置：`frameworks/native/services/surfaceflinger/TransactionCallbackInvoker.cpp:233`。
12. **缓冲归还队列**。`BLASTBufferQueue::releaseBufferCallback()` 找到之前提交的 BufferItem，调用 `releaseBuffer()`，最终执行 `mBufferItemConsumer->releaseBuffer()` 把槽位释放回 BufferQueue，等待生产端再次取用。边界：应用进程内。源码位置：`frameworks/native/libs/gui/BLASTBufferQueue.cpp:470`、`:529`、`:538`。

本章引用的源码：

1. `frameworks/native/libs/gui/Surface.cpp:1332-1397`（Surface::queueBuffer）
2. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:715`（apply）、`:760`（onFrameAvailable）、`:470`、`:529`、`:538`（归还缓冲）
3. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1685`（Transaction::setBuffer）
4. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359`、`:5500`、`:5509`（事务接收与排队）、`:2845`（commit）、`:2646`、`:2664`、`:2680`、`:2697`、`:2702`、`:2733`（快照更新）、`:3118`、`:3233`（composite）
5. `frameworks/native/services/surfaceflinger/Scheduler/MessageQueue.cpp:44`（handleMessage）；`frameworks/native/services/surfaceflinger/Scheduler/Scheduler.cpp:416`、`:475`、`:506`
6. `frameworks/native/services/surfaceflinger/CompositionEngine/src/Display.cpp:275`、`:432`；`CompositionEngine/src/Output.cpp:1455`
7. `frameworks/native/services/surfaceflinger/DisplayHardware/HWComposer.cpp:535`、`:656`；`DisplayHardware/HWC2.cpp:422`、`:524`、`:543`
8. `frameworks/native/services/surfaceflinger/TransactionCallbackInvoker.cpp:233`
9. `frameworks/native/libs/renderengine/include/renderengine/RenderEngine.h:237`（drawLayers）

## 7. 总结

SurfaceFlinger 是 Android 图形栈的核心枢纽，负责统一合成决策、独占显示资源、控制合成时序。它单独运行在独立进程中，通过 Binder 接收应用和系统服务的调用，通过 HIDL/AIDL 与 HWC 交互，并调用 RenderEngine 执行 GPU 合成。

SurfaceFlinger 单独运行的核心原因是安全隔离、崩溃隔离和实时调度。安全隔离方面，SurfaceFlinger 持有 HWC 和显示设备的访问权，独立进程配合 SELinux 策略确保只有 SurfaceFlinger 能访问显示硬件，应用不能直接操作显示硬件。崩溃隔离方面，应用崩溃不影响显示服务；SurfaceFlinger 崩溃时，init 进程会重启它，同时重启 Zygote 恢复所有应用。实时调度方面，SurfaceFlinger 使用 SCHED_FIFO 实时调度策略，优先级高于普通应用线程，保证合成时机不被抢占，避免掉帧。

仍待验证的问题：

- SurfaceFlinger 的 SELinux 策略具体如何限制应用访问显示硬件？需要查看 SELinux 策略文件确认。
- SurfaceFlinger 崩溃重启时，如何恢复之前的图层状态？需要查看 init 脚本和 SurfaceFlinger 的恢复逻辑确认。
- HWC 的合成策略如何决定哪些图层由硬件合成、哪些由 GPU 合成？需要查看 HWC HAL 的实现确认。
