原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484374&idx=1&sn=6241235afd46f0b6619554a8f651e547&chksm=c3d6b693f4a13f855ef6c1b27e9df8d3d0efb664dd44875fcef11e4125a24dafc1f42c54beb7

# Android显示系统5 - BufferQueue 原理

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-19 06:00

![封面图](Android显示系统5_-_BufferQueue_原理_img_05.jpg)


> 本文回答两个问题：Buffer 为什么不会互相覆盖？Producer 与 Consumer 如何同步？

## 一、总体概览

BufferQueue 是 Android 图形栈中管理图形缓冲的生产-消费队列。生产端把渲染好的一帧写入缓冲交给队列，消费端从队列取走缓冲送往上屏，队列决定一帧缓冲何时可取、何时必须等待。《Surface 与 SurfaceControl 机制解析》已经讲到 BLASTBufferQueue 每取到一帧就组装事务提交给 SurfaceFlinger，帧在交给事务之前，先在 BufferQueue 里周转。本文进入 BufferQueue 内部，看清一帧缓冲的来路与归途，源码取自 Android 16。

> BufferQueue：图形缓冲的生产-消费队列，由槽位数组、空闲集合与 FIFO 队列组成，全部状态集中在一处由互斥锁保护。

它存在的价值来自生产与消费的异步关系：生产者运行在应用渲染线程，消费者最终是合成服务，GPU 渲染又发生在另一个异步节奏上。若缺少约束，会出现两个线程同时改写一块缓冲的竞争、生产快于消费时缓冲无限堆积、以及消费者读到画了一半的帧。BufferQueue 用槽位状态机、阻塞限流与同步栅栏分别解决这三处问题。

> 槽位状态机：槽位是缓冲在队列中的居所，归属在空闲、已取走、已入队、已获取四种状态之间迁移，非法迁移在表示上即不成立。
> 阻塞限流（英文资料称 backpressure）：生产快于消费时，生产端取缓冲被阻塞，在途缓冲数量因此有上限，内存不会无限增长。
> 同步栅栏（Fence）：基于内核同步点，标明 GPU 渲染、显示读取这类异步操作何时完成，随缓冲所有权转移而传递。

阻塞限流与同步栅栏都在协调两端的快慢，但作用不同。阻塞限流把在途缓冲的数量控制在有界范围内，栅栏防止消费者读到未完成的帧。

BufferQueue 的核心职责有四项：

- 槽位分配：以一固定大小的槽位数组为缓冲提供居所，取还都是租借槽位而不是拷贝像素。
- 状态机：槽位在四种归属之间迁移，每次易手都伴随一次状态变更。
- 阻塞限流：生产快于消费时让生产端等空闲槽，把在途缓冲数量限制在有界范围内。
- 同步交接：缓冲易手时附上一份同步栅栏，接收方等待栅栏放行即可，不必串行等待上一手操作完成。

它维护的数据是槽位数组 mSlots、待获取队列 mQueue、空闲集合 mFreeSlots 与 mFreeBuffers、活跃集合 mActiveBuffers，每个槽位再各自持有 GraphicBuffer、状态、同步栅栏与帧号。

上下游依赖：上游是应用的渲染线程，经 Surface 与 BufferQueueProducer 接入队列；下游是 BLASTBufferQueue，它经 BufferQueueConsumer 取走一帧、组装事务提交给 SurfaceFlinger。

> Surface：应用侧的生产端句柄，内部持有 BufferQueueProducer，渲染线程的取还请求都经它进入队列。
> BLASTBufferQueue：消费者框架，内部创建整条 BufferQueue 并注册帧监听者，每取到一帧就组装事务提交给 SurfaceFlinger。

本章引用的源码：

1. frameworks/native/libs/gui/BLASTBufferQueue.cpp:196（createBufferQueue 创建整条队列）
2. frameworks/native/libs/ui/include/ui/BufferQueueDefs.h:25（槽位总数 64）
3. frameworks/native/libs/gui/include/gui/BufferQueueCore.h:160（mMutex）、:220（mSlots）、:223（mQueue）、:227（mFreeSlots）、:231（mFreeBuffers）

## 二、总体架构

下图按进程边界铺开，应用进程内再按职责分层。BLAST 场景下生产端、共享状态与消费端同处应用进程，唯一跨进程调用是 BLASTBufferQueue 每帧一次的事务提交，SurfaceFlinger 运行在独立进程。

![](Android显示系统5_-_BufferQueue_原理_img_01.png)

组件按进程与分层分组：应用进程一侧自上而下分接口层、共享状态层、消费者框架层，独立进程一侧是合成层（SurfaceFlinger）。接口层只有生产端与消费端两个无状态转发对象，共享状态层是受 mMutex 保护的状态中心与槽位数组，消费者框架层是取帧并组装事务的 BLASTBufferQueue。

图中的分层是职责分层，不是 Java 与 native 的语言分层。六个节点全部在 native 层：前五个在 libgui 客户端库中，随应用进程链接；SurfaceFlinger 是独立进程运行的 native 系统服务。Java 层在图外上游，android.view.Surface 等类经 JNI 调到 native 后才接入生产端，BufferQueueProducer 节点的副标题标注的就是这个入口。

> BufferQueueProducer：IGraphicBufferProducer 接口的实现，生产端（渲染线程）经它取缓冲、提交缓冲。它不保存状态，操作都转发到 BufferQueueCore。
> BufferQueueCore：共享状态中心，持有槽位数组、空闲集合与 FIFO 队列，全部状态变更在 mMutex 保护下进行。
> BufferQueueConsumer：IGraphicBufferConsumer 接口的实现，消费端经它取走已提交的缓冲、读完归还。它同生产端一样不保存状态。

图中编号与调用流的路径说明对应：路径 1、2 是生产端向共享状态中心取缓冲、交还缓冲，路径 3 是中心通知消费端，路径 4、5 是消费端向中心取走、归还。除 Core 与 mSlots 的包含关系外，图中七条连线依次说明：

1. 路径 1，dequeue。渲染线程经 Surface 调 BufferQueueProducer.dequeueBuffer，从空闲集合找一个槽位，状态从 FREE 转为 DEQUEUED，返回槽位号和上一个消费者留下的同步栅栏。这条路径跨两个边界：线程从主线程切到渲染线程，调用经 Surface 的 JNI 进入 native；两端同处应用进程，是本地调用而不是跨进程。
2. 路径 2，queue。绘制命令提交后 Surface.queueBuffer 进入 BufferQueueProducer.queueBuffer，状态从 DEQUEUED 转为 QUEUED，槽位对应的 BufferItem 压入 mQueue，生产者随调用传入的 acquire Fence 存入槽位。
3. 路径 3，onFrameAvailable。入队后生产者触发监听者的回调，BLASTBufferQueue 创建时把自己注册为帧监听者，回调因此进入它的 onFrameAvailable。这条线只传控制不传数据，缓冲本体不走这里。
4. 路径 4，acquire。BLASTBufferQueue 经消费包装层调 BufferQueueConsumer.acquireBuffer，从 mQueue 队头取出 BufferItem，状态从 QUEUED 转为 ACQUIRED。若队列积压超过上限，会丢弃更早的帧只留最新的。
5. 路径 5，release。SurfaceFlinger 合成上屏后经事务完成回调通知 BLASTBufferQueue，它调 releaseBuffer 归还缓冲，状态从 ACQUIRED 转回 FREE，槽位放回 mFreeBuffers，再触发 notifyBufferReleased 令 mDequeueCondition.notify_all。
6. BUFFERITEM。消费端取到的帧以 BufferItem 形式从 BufferQueueConsumer 递给 BLASTBufferQueue，随物品携带槽位上那份 acquire Fence。它是路径 4 acquire 的返回捎带。
7. TRANSACTION。BLASTBufferQueue 把取到的缓冲挂进事务一次性提交给 SurfaceFlinger，这一步跨进程，是每帧唯一一次跨进程调用，发生在取帧之后、归还之前。

所有编号路径在画面持续变化时每个刷新周期各发生一次，画面静止时整条链路不动。

本章引用的源码：

1. frameworks/native/libs/gui/BufferQueueProducer.cpp:449（dequeueBuffer）、:953（queueBuffer）、:1212（触发 onFrameAvailable）
2. frameworks/native/libs/gui/BufferQueueConsumer.cpp:85（acquireBuffer）、:300（从队头取出）、:209（积压时丢弃旧帧）、:474（releaseBuffer）、:538（放回 mFreeBuffers）
3. frameworks/native/libs/gui/BufferQueueCore.cpp:397（notifyBufferReleased）、:398（notify_all）
4. frameworks/native/libs/gui/BLASTBufferQueue.cpp:209（注册帧监听者）、:556（acquireNextBufferLocked）、:656（setBuffer 挂进事务）、:538（调 releaseBuffer）

## 三、设计思想

BufferQueue 的关键设计决策有四项，取舍如下。

| 设计决策 | 选择理由 | 备选方案及原因 |
| --- | --- | --- |
| 用计数器编码槽位状态 | 迁移只增减计数，FREE 直接到 ACQUIRED 这类非法迁移在表示上即不成立 | 枚举状态机：含义直观，但每种迁移都要额外校验合法性 |
| 共享状态集中于 BufferQueueCore 单点 | 状态变更只发生在一处，竞争分析集中在同一把互斥锁上 | 状态随两端分置：取还各记一份，一致性要靠双向同步维持 |
| 用同步栅栏交接缓冲 | 接收方等待栅栏放行即可，不拷贝像素也不串行等待，CPU 与 GPU 并行 | 交接时拷贝缓冲或互斥锁串行：前者费带宽，后者丢并行 |
| 槽位上限 64 并另限同时获取数 | 在途缓冲有界，生产过快时阻塞 dequeue，用生产者实时性换内存可控 | 按需动态分配：没有阻塞限流，生产快于消费时内存无限增长 |

BufferQueue 是生产者-消费者模式的标准实现：共享状态中心即队列本体，生产端与消费端经无状态的接口对象访问它，接口对象只转发不保存状态。

本章引用的源码：

1. frameworks/native/libs/gui/include/gui/BufferSlot.h:35（BufferState）、:45-47（三个计数器）、:115（dequeue）、:129（queue）、:148（acquire）、:159（release）
2. frameworks/native/libs/gui/include/gui/BufferQueueCore.h:73（MAX_MAX_ACQUIRED_BUFFERS）、:160（mMutex）
3. frameworks/native/libs/ui/include/ui/BufferQueueDefs.h:25（槽位总数 64）
4. frameworks/native/libs/gui/BufferQueueProducer.cpp:334（waitForFreeSlotThenRelock）、:522（无空闲槽转入阻塞）、:869（经出参返回栅栏）

## 四、关键对象

这些对象谁持有谁，见下图。生产端在左、消费端在右、共享状态居中，嵌套方框表示内含，带箭头连线表示持有或弱引用。

![](Android显示系统5_-_BufferQueue_原理_img_02.png)

九个关键对象依次说明：

1. **BufferQueueProducer**：生产端接口，IGraphicBufferProducer 的实现，渲染线程经它取缓冲、提交缓冲。它不保存状态，操作都转发到 BufferQueueCore。关键方法有 dequeueBuffer、queueBuffer、cancelBuffer、requestBuffer。源码位置 frameworks/native/libs/gui/BufferQueueProducer.cpp。
2. **Surface**：应用侧的生产端句柄。关键字段 mGraphicBufferProducer 持有生产者接口，渲染线程的一切取还请求都经它进入队列。源码位置 frameworks/native/libs/gui/Surface.cpp。
3. **BufferQueueCore**：共享状态中心。关键字段 mSlots 是槽位数组，mQueue 是待获取队列，mFreeSlots 与 mFreeBuffers 是空闲集合，mActiveBuffers 是活跃集合，mMutex 保护全部状态变更，mDequeueCondition 是 dequeue 阻塞与 release 唤醒的对接点。源码位置 frameworks/native/libs/gui/include/gui/BufferQueueCore.h 与 BufferQueueCore.cpp。
4. **BufferSlot**：槽位，缓冲在队列中的居所，持有 GraphicBuffer、BufferState、Fence 与帧号。源码位置 frameworks/native/libs/gui/include/gui/BufferSlot.h:176。
5. **BufferState**：槽位状态机，用 mDequeueCount、mQueueCount、mAcquireCount 三个计数器编码 FREE、DEQUEUED、QUEUED、ACQUIRED 四种归属，迁移方法 dequeue、queue、cancel、acquire、release 只增减计数。源码位置 frameworks/native/libs/gui/include/gui/BufferSlot.h:35。
6. **BufferQueueConsumer**：消费端接口，IGraphicBufferConsumer 的实现，消费者经它取走已提交的缓冲、读完归还。它与生产端一样不保存状态。关键方法有 acquireBuffer、releaseBuffer、setMaxAcquiredBufferCount。源码位置 frameworks/native/libs/gui/BufferQueueConsumer.cpp。
7. **BLASTBufferQueue**：消费者框架，创建时生成整条 BufferQueue 并持有消费端，注册帧监听者，取到一帧后组装事务提交给 SurfaceFlinger。源码位置 frameworks/native/libs/gui/BLASTBufferQueue.cpp。
8. **Fence**：同步栅栏，随缓冲所有权转移而传递。槽位存取栅栏的位置是生产端 dequeueBuffer 的出参与 queueBuffer 的槽位存入。源码位置 frameworks/native/libs/gui/BufferQueueProducer.cpp:869、:1059。
9. **阻塞限流**：dequeue 阻塞与 release 唤醒共同形成的限流效果，落点在 mDequeueCondition。它依附于这两个动作存在，并非独立对象。源码位置 frameworks/native/libs/gui/BufferQueueProducer.cpp 的 waitForFreeSlotThenRelock 阻塞分支与 frameworks/native/libs/gui/BufferQueueCore.cpp 的 notifyBufferReleased。

本章引用的源码：

1. frameworks/native/libs/gui/include/gui/BufferSlot.h:35（BufferState）、:176（BufferSlot）
2. frameworks/native/libs/gui/include/gui/BufferQueueCore.h:160（mMutex）、:220（mSlots）、:223（mQueue）、:227（mFreeSlots）、:231（mFreeBuffers）
3. frameworks/native/libs/gui/BufferQueueProducer.cpp:97（requestBuffer）、:1232（cancelBuffer）
4. frameworks/native/libs/gui/BufferQueueConsumer.cpp:755（setMaxAcquiredBufferCount）
5. frameworks/native/libs/gui/BLASTBufferQueue.cpp:196（创建 BufferQueue）

## 五、工作机制

BufferQueue 的运转由三套机制支撑。状态机决定一块缓冲任一时刻归谁，阻塞限流决定生产端何时必须等，栅栏决定异步操作何时算完成。三套机制依次衔接，分别解决并发写入、缓冲无限堆积与读到画了一半的帧这三个问题。

### 5.1 槽位状态机

槽位状态机回答缓冲为什么不会互相覆盖。BufferState 用三个计数器标记一块缓冲当前被哪一环持有。三个计数全零是 FREE，mDequeueCount 为一表示生产者持有（DEQUEUED），mQueueCount 为一表示归队列所有（QUEUED），mAcquireCount 为一表示消费者持有（ACQUIRED）。正常流转下三个计数至多一个非零，一块缓冲同一时刻只有一个归属。

合法迁移只有五条，每条对应一个动作：

| 迁移 | 触发动作 | 计数变化 | 易手结果 |
| --- | --- | --- | --- |
| FREE → DEQUEUED | dequeue | mDequeueCount 加一 | 队列把槽位借给生产者 |
| DEQUEUED → QUEUED | queue | mDequeueCount 减一、mQueueCount 加一 | 生产者交还，队列接管 |
| DEQUEUED → FREE | cancel | mDequeueCount 减一 | 生产者放弃，槽位直接归还 |
| QUEUED → ACQUIRED | acquire | mQueueCount 减一、mAcquireCount 加一 | 队列把帧交给消费者 |
| ACQUIRED → FREE | release | mAcquireCount 减一 | 消费者读完，槽位归还 |

非法迁移不用单独拦截。迁移方法只做表中的固定增减，从 FREE 直接调 acquire 会把 mQueueCount 减成负值，这样的状态无法表示。全部迁移只在调用方持有 mMutex 时执行，两个线程因此拿不到同一块缓冲，状态变更自身也是串行的。

### 5.2 阻塞限流

阻塞限流回答在途缓冲为什么有界。槽位总数定长 64，同时可获取数受 setMaxAcquiredBufferCount 限制，上限为 MAX_MAX_ACQUIRED_BUFFERS，空闲集合的容量因此有界。

生产快于消费时空闲槽被取空，dequeueBuffer 在 waitForFreeSlotThenRelock 里找不到空闲槽，在 mDequeueCondition 上 wait_for 阻塞，渲染线程随之挂起。消费端 releaseBuffer 把槽位放回 mFreeBuffers，经 notifyBufferReleased 触发 mDequeueCondition.notify_all，阻塞的生产者被唤醒后重新扫描空闲集合，取到槽位继续渲染。

阻塞限流不存在于任何独立对象里，它是这条阻塞到唤醒的链路整体呈现出的效果。

阻塞限流生效的完整时间线见典型场景一章。

### 5.3 同步栅栏

同步栅栏（fence）解决的是像素什么时候可以读写。它是一个可以等待的完成信号，随缓冲所有权转手，由读写像素的 GPU 或显示硬件等待，写的人和读的人不必互相等待。

栅栏底层是内核里的同步对象，由文件描述符引用，只有未 signal 和已 signal 两种状态。要读写像素的一方调用 wait，线程在内核中睡眠；完成工作的一侧由驱动在完成时 signal，wait 随即返回。文件描述符为 -1 的空栅栏 Fence::NO_FENCE 表示没有要等的工作，wait 直接返回（Fence.cpp:38、:48-53）。

![](Android显示系统5_-_BufferQueue_原理_img_03.png)

栅栏处理的是所有权与像素之间的时间差。queueBuffer 发生时 GPU 可能还在画，releaseBuffer 发生时显示硬件可能还在读，所有权可以先交出去，像素的读写要等栅栏 signal。两张栅栏各管一个方向：acquire Fence 从生产者交给合成端，release Fence 从合成端交还生产者。一次完整的来回分五步。

1. 常见场景里，生产者是应用的渲染线程。它把绘制命令交给 GPU 后调用 queueBuffer，不等 GPU 画完，附带 acquire Fence，承诺栅栏 signal 时这一帧写完。BufferQueue 把栅栏存进槽位，也让 BufferItem 携带同一份（BufferQueueProducer.cpp:1059、:1083）。
2. 消费端 BLASTBufferQueue 调用 acquireBuffer 取出 BufferItem，栅栏随它出队，复制一份挂进事务（BLASTBufferQueue.cpp:644、:656），槽位里的引用换成 NO_FENCE（BufferQueueConsumer.cpp:290）。
3. 合成服务在读写像素前等待栅栏。HWC 合成把栅栏随图层交给显示硬件，由硬件在读取前等它 signal（OutputLayer.cpp:863）；GPU 合成在绘制前调用 waitFence（SkiaRenderEngine.cpp:1159）。生产侧 GPU 渲染完成时由驱动 signal，等待方恢复执行。
4. 合成端呈现这一帧后，经事务完成回调通知 BLASTBufferQueue，BLAST 调用 releaseBuffer，附带 release Fence，声明栅栏 signal 后不再读这块缓冲。栅栏写回槽位，留待下一次 dequeue 交出（BLASTBufferQueue.cpp:538、BufferQueueConsumer.cpp:526）。
5. 生产者下一次 dequeue 取回槽位和栅栏（BufferQueueProducer.cpp:869），写之前等栅栏 signal，之后才覆盖上一帧的像素。

图中三条泳道依次是生产端、BLASTBufferQueue 和合成端，时间自上而下。右侧两条珊瑚色区间是栅栏尚未 signal 的时段。acquire Fence A 在提交绘制时创建，经 queueBuffer 入队、由 BLASTBufferQueue 挂进事务转交，GPU 渲染完成才 signal，合成端在区间末端结束等待。release Fence R 由合成端在呈现时提供，随释放回调交回，显示硬件读完这一帧才 signal，生产者在区间末端结束等待。

槽位里的栅栏按状态表达含义：缓冲空闲时表示消费者何时读完，入队后表示生产者何时写完，被取走后随所有权转走（BufferSlot.h:223-231）。

BufferQueue 只保存和转交栅栏，不 signal 也不 wait。栅栏的 signal 来自完成工作的一侧，wait 落在要读写像素的一侧。

本章引用的源码：

1. frameworks/native/libs/gui/include/gui/BufferSlot.h:35（BufferState）、:45-47（三个计数器）、:115（dequeue）、:129（queue）、:136（cancel）、:148（acquire）、:159（release）、:223-231（槽位栅栏的含义随状态变化）
2. frameworks/native/libs/ui/include/ui/BufferQueueDefs.h:25（槽位总数 64）
3. frameworks/native/libs/gui/include/gui/BufferQueueCore.h:73（MAX_MAX_ACQUIRED_BUFFERS）、:160（mMutex）；frameworks/native/libs/gui/BufferQueueCore.cpp:397（notifyBufferReleased）、:398（notify_all）
4. frameworks/native/libs/gui/BufferQueueProducer.cpp:334（waitForFreeSlotThenRelock）、:439（wait_for 阻塞）、:522（转入阻塞）、:869（dequeue 出参返回栅栏）、:1059（存入 acquire Fence）、:1083（随 BufferItem 交出）
5. frameworks/native/libs/gui/BufferQueueConsumer.cpp:290（acquireBuffer 清空槽位栅栏）、:526（releaseBuffer 存入 release 栅栏）、:538（放回 mFreeBuffers）、:755（setMaxAcquiredBufferCount）
6. frameworks/native/libs/gui/BLASTBufferQueue.cpp:538（调 releaseBuffer）、:644（复制栅栏）、:656（挂进事务）；frameworks/native/services/surfaceflinger/CompositionEngine/src/Output.cpp:1699-1727（呈现后从 HWC 取 release 栅栏）；frameworks/native/services/surfaceflinger/CompositionEngine/src/OutputLayer.cpp:863（交给 HWC 等待）；frameworks/native/libs/renderengine/skia/SkiaRenderEngine.cpp:1159（GPU 合成前等待）；frameworks/native/libs/ui/Fence.cpp:38（NO_FENCE）、:48-53（wait 调用 sync_wait）

## 六、调用流

### 6.1 逐帧流转

调用流由内容变化驱动。Choreographer 收到 VSync 后调度渲染，渲染线程依次完成取缓冲、渲染、交还，BLASTBufferQueue 随后取走这一帧并提交事务。"每取到一帧"指每次从队列取走一帧缓冲，触发点是生产端的 queueBuffer，VSync 在更上游驱动渲染，消费端由 onFrameAvailable 事件叫醒。画面持续变化时每个刷新周期走一遍，画面静止时完全不动。下图是一帧的完整时序。

> Choreographer：应用侧的帧节奏调度器，收到 VSync 后依次调度输入、动画与绘制三类回调。
> VSync：显示设备发出的垂直同步信号，是帧节奏的时间基准。

![](Android显示系统5_-_BufferQueue_原理_img_04.png)

八步依次说明：

1. dequeueBuffer。渲染线程经 Surface 调 BufferQueueProducer.dequeueBuffer，Surface 的 JNI 入口转进 dequeueBufferInternal。这一步跨两个边界：线程从主线程切到渲染线程，调用经 Surface 的 JNI 进入 native；生产端与共享状态同进程，是本地调用。
2. 取槽位。BufferQueueProducer 持有 mMutex，调 waitForFreeSlotThenRelock 从空闲集合找一个槽位，执行 BufferState 的 dequeue，状态从 FREE 转为 DEQUEUED。返回槽位号和上一个消费者留下的 Fence，生产者必须等它放行再往里写，否则会覆盖正在被读的像素。若没有空闲槽，dequeue 在 mDequeueCondition 上阻塞等待，阻塞限流就落在这个阻塞点上。
3. queueBuffer。绘制命令提交后 Surface.queueBuffer 进入 BufferQueueProducer.queueBuffer，执行 BufferState 的 queue，状态从 DEQUEUED 转为 QUEUED，槽位存入生产者随调用传入的 acquire Fence，对应的 BufferItem 压入 mQueue。入队之后缓冲归队列所有，生产者不再触碰。
4. onFrameAvailable。生产者触发帧监听者的回调，进入 BLASTBufferQueue 的 onFrameAvailable。这条消息只传控制不传数据，它的作用是唤醒等待中的消费端。
5. acquireBuffer。BLASTBufferQueue 调 acquireNextBufferLocked，经消费包装层调 BufferQueueConsumer.acquireBuffer，从 mQueue 队头取出 BufferItem，执行 BufferState 的 acquire，状态从 QUEUED 转为 ACQUIRED，BufferItem 里带着槽位上那份 acquire Fence。若队列积压超过上限，会丢弃更早的帧只留最新的，因为消费端只关心最新内容。
6. setBuffer 与事务提交。BLASTBufferQueue 用 setBuffer 把缓冲挂进事务，事务一次性提交给 SurfaceFlinger。这一步跨进程，是每帧唯一一次跨进程调用。
7. 事务完成回调。SurfaceFlinger 合成上屏后经回调通知 BLASTBufferQueue，归还开始。
8. releaseBuffer。BLASTBufferQueue 调 releaseBuffer，执行 BufferState 的 release，状态从 ACQUIRED 转回 FREE，槽位放回 mFreeBuffers，随后触发 notifyBufferReleased，令 mDequeueCondition.notify_all。放回空闲集合后槽位可被下一次 dequeue 复用，notify_all 唤醒阻塞在第二步的生产者，生产端的阻塞随之解除。

本章引用的源码：

1. frameworks/native/libs/gui/Surface.cpp:666（dequeueBuffer）、:498（dequeueBufferInternal）、:542（queueBufferInternal）
2. frameworks/native/libs/gui/BufferQueueProducer.cpp:449（dequeueBuffer）、:334（waitForFreeSlotThenRelock）、:522（无空闲槽转入阻塞）、:953（queueBuffer）、:1059（槽位存入 acquire Fence）、:1060（mBufferState.queue()）、:1083（BufferItem 携带 acquire Fence）、:1109 与 :1149（mQueue.push_back）、:1212（触发 onFrameAvailable）
3. frameworks/native/libs/gui/BLASTBufferQueue.cpp:760（onFrameAvailable）、:556（acquireNextBufferLocked）、:589（经包装层调 acquireBuffer）、:656（setBuffer）、:538（调 releaseBuffer）
4. frameworks/native/libs/gui/BufferQueueConsumer.cpp:85（acquireBuffer）、:300（从队头取出）、:209（积压时丢弃旧帧）、:288（acquire()）、:474（releaseBuffer）、:527（release()）、:538（放回 mFreeBuffers）
5. frameworks/native/libs/gui/BufferQueueCore.cpp:397（notifyBufferReleased）、:398（notify_all）

### 6.2 连接建立与回收

逐帧流转之外还有五条路径，负责把队列接起来、准备缓冲对象和参数，或者在用完之后回收资源。它们不随每帧发生，触发时机各不相同。

1. connect 建立连接。队列刚建好时两端还没接上，取还缓冲都不成立。Surface 绑定时生产者 connect，BLASTBufferQueue 创建时消费者 connect，同时把自己注册为帧监听者，并设好同时可获取的缓冲数。连接时校验双方状态并登记监听。
2. requestBuffer 取到缓冲对象本身。dequeue 只返回槽位号，此时还不能写入。首次用到这个槽位时，渲染线程调 requestBuffer 取回对应的 GraphicBuffer 对象，之后直接往这块内存里画。
3. cancelBuffer 取消已取的缓冲。渲染中途放弃当前帧时，例如帧被跳过或窗口暂时不可见，渲染线程调 cancelBuffer，状态从 DEQUEUED 退回 FREE，槽位回到空闲集合。不取消的话，槽位会一直停在 DEQUEUED，可用槽位越来越少。
4. setMaxAcquiredBufferCount 限制消费者同时取走的缓冲数。消费者初始化时调用，设定同一时刻最多有多少个槽位处于 ACQUIRED 状态。上限由 MAX_MAX_ACQUIRED_BUFFERS 约束，比槽位总数少 2，留出周转空间。这个值越小，生产端等空闲槽的时间越长，内存越省，能并行的部分也越少。
5. disconnect 与 freeAllBuffers 断开并释放。窗口销毁、Surface 解绑或 BLASTBufferQueue 销毁时，生产者和消费者各自 disconnect。队列随之销毁时，Core 用 freeAllBuffers 释放全部 GraphicBuffer，把 gralloc 内存还给系统。

> gralloc：图形内存分配器，负责分配 GraphicBuffer 实际占用的物理内存。

本章引用的源码：

1. frameworks/native/libs/gui/BufferQueueProducer.cpp:1367（生产者 connect）；frameworks/native/libs/gui/BufferQueueConsumer.cpp:559（消费者 connect）；frameworks/native/libs/gui/BLASTBufferQueue.cpp:209（注册监听者）、:212（设置获取上限）
2. frameworks/native/libs/gui/BufferQueueProducer.cpp:97（requestBuffer）
3. frameworks/native/libs/gui/BufferQueueProducer.cpp:1232（cancelBuffer）；frameworks/native/libs/gui/include/gui/BufferSlot.h:136（cancel()）
4. frameworks/native/libs/gui/BufferQueueConsumer.cpp:755（setMaxAcquiredBufferCount）；frameworks/native/libs/gui/include/gui/BufferQueueCore.h:73（MAX_MAX_ACQUIRED_BUFFERS）
5. frameworks/native/libs/gui/BufferQueueProducer.cpp:1471（生产者 disconnect）；frameworks/native/libs/gui/BufferQueueConsumer.cpp:584（消费者 disconnect）；frameworks/native/libs/gui/BufferQueueCore.cpp:318（freeAllBuffersLocked）

## 七、典型场景

最能体现 BufferQueue 机制的场景是阻塞限流生效的一个周期：生产端持续出帧，消费端来不及取，空闲槽耗尽，生产端被阻塞，直到消费端归还才唤醒。它在主链路中的位置是逐帧流转第二步 dequeue 与第八步 release 的对接处。

时间线依次说明：

1. 画面内容变复杂，渲染出帧快于合成上屏，mFreeSlots 与 mFreeBuffers 逐渐被取空。
2. 渲染线程再次调 dequeueBuffer，waitForFreeSlotThenRelock 找不到空闲槽，在 mDequeueCondition 上 wait_for 阻塞，渲染线程挂起。
3. SurfaceFlinger 完成合成，事务完成回调到达 BLASTBufferQueue，releaseBuffer 把槽位从 ACQUIRED 转回 FREE 并放回 mFreeBuffers，notifyBufferReleased 触发 notify_all。
4. 阻塞在条件变量上的生产者被唤醒，重新扫描空闲集合，取到槽位继续渲染。
5. 结果是同时存在的在途缓冲被限制在槽位总数以内，内存有界；代价是生产者实时性让位给消费者，出帧节奏被消费端制约。

本章引用的源码：

1. frameworks/native/libs/gui/BufferQueueProducer.cpp:334（waitForFreeSlotThenRelock）、:439（wait_for 阻塞）
2. frameworks/native/libs/gui/BufferQueueCore.cpp:397（notifyBufferReleased）、:398（notify_all）
3. frameworks/native/libs/gui/BufferQueueConsumer.cpp:474（releaseBuffer）、:527（release()）、:538（放回 mFreeBuffers）

## 八、总结

BufferQueue 是图形缓冲的生产-消费队列，职责是槽位分配、状态机、阻塞限流与同步交接。设计上的关键选择是：状态用计数器编码、共享状态集中单点、用同步栅栏交接、槽位与在途数量都有上限。总体架构给出组件与进程边界，关键对象给出持有关系，工作机制拆解状态机、阻塞限流与栅栏三处内部机制如何咬合，调用流走完一帧的取、交、通知、取走、归还，外围路径负责连接、请求缓冲、取消、限流阈值与断开释放，典型场景给出阻塞限流生效的完整时间线。阻塞限流的闭环落在逐帧流转第二步的阻塞与第八步的唤醒之间：生产端在 dequeue 上等空闲槽，消费端在 release 后发通知，两端靠同一个条件变量对接。

回到开头的两个问题。Buffer 不会互相覆盖，因为一块缓冲在任一时刻只有一个归属。槽位状态机把每个槽位标记为 FREE、DEQUEUED、QUEUED、ACQUIRED 四种归属之一，生产者只在 DEQUEUED 时写入，消费者只在 ACQUIRED 时读取，QUEUED 期间归队列所有，谁都不碰；归属迁移只增减 BufferState 的三个计数，FREE 直接到 ACQUIRED 这类非法迁移在表示上即不成立，全部迁移又在 mMutex 保护下串行进行，两个线程因此拿不到同一块缓冲。Producer 与 Consumer 的同步分两层。第一层管线程之间的节奏，全部状态变更在 mMutex 下串行，生产端在 dequeue 上等空闲槽时挂在 mDequeueCondition 上阻塞，消费端 release 后 notify_all 唤醒。第二层管异步操作的完成时序，与 GPU、显示之间靠 Fence，dequeue 返回上一手读者留下的 Fence，生产者等它放行再写，queueBuffer 存入 acquire Fence，合成时等它 signal 再读取。接收方只等栅栏，不拷贝像素也不串行等待，CPU 与 GPU 得以并行。

仍待验证的问题：

- 槽位数组存在编译期开关 WB_UNLIMITED_SLOTS 的可变实现，本文按默认定长 64 叙述，未展开可变路径。
- Fence 的内核同步点只讲到 wait 与 signal 的语义，dma-fence 在驱动里的实现未展开。
- BLASTBufferQueue 内部的 mBufferItemConsumer 包装层与 BufferQueueConsumer 之间的层次关系未细读。
- setSharedBufferMode 共享缓冲模式未展开。

本章引用的源码：

1. frameworks/native/libs/gui/BufferQueueProducer.cpp:522（dequeue 阻塞分支）、:439（wait_for）
2. frameworks/native/libs/gui/BufferQueueCore.cpp:398（notify_all）
3. frameworks/native/libs/ui/include/ui/BufferQueueDefs.h:25（槽位总数 64）
