原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484346&idx=1&sn=f1e7d80780afd3bbc24dc807f0e6fe71&chksm=c3d6b6fff4a13fe9e2ef5e90df1e92d32f7099ddcec00e26999463ebe07f5b6e508faad5fd01

# Android 送显流程对象全景1

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-17 18:00

![封面图](Android_送显流程对象全景1_img_03.jpg)


> 本文面向 Android 初学者，由一次围绕两张图的讨论整理而成：一张送显流程对象全景图，一张 SurfaceFlinger 图层树结构图。全文回答两个问题，一帧从 View 树到屏幕经过哪些对象，这些对象挂在哪。源码依据取自 Android 16。
> 相关文章：Surface 与 SurfaceControl 机制解析、BufferQueue 机制解析、Measure、Layout、Draw 三阶段流程解析。

## 一、引言

《Measure、Layout、Draw 三阶段流程解析》讲过 View 树内部怎么画出一帧；本文把范围扩大到整条送显链路，从关键对象的角度再看一遍。数据流回答一帧的内容按什么顺序流过哪些对象，控制流回答每个环节由谁在什么时机触发、调用谁。

## 二、总体说明

![送显流程对象全景](Android_送显流程对象全景1_img_01.png)送显流程指应用把画好的一帧交给系统、最终由屏幕点亮的完整链路。链路跨越四个执行体：应用进程生产帧内容，system_server 里的 WindowManagerService 管理窗口，SurfaceFlinger 进程合成送显，显示硬件点亮像素。

> SurfaceFlinger：运行在独立进程中的系统服务，把各图层合成一帧后送显。 WindowManagerService（WMS）：system_server 中管理窗口增删、尺寸与层级的服务。

实线与虚线的划分对应两类不同的触发条件。主链路由内容变化触发，动画推进、View 内容失效或布局变化都会让 ViewRootImpl 申请下一个 VSync（显示硬件按固定周期发出的垂直同步信号，应用以它为节拍绘制），绘制被统一安排到 VSync 时机执行。虚线由生命周期事件触发，窗口创建、位置或尺寸变化、屏幕接入、缓冲回收各自是一段虚线的开关，事件发生即执行，不等内容变化。

发生频率也不同。主链路在画面持续变化时每个刷新周期执行一遍，画面静止时完全不运转；各段虚线里，建窗口每个窗口只执行一次，建屏幕层每块屏幕只执行一次，句柄移交随窗口位置或尺寸变化发生，释放回调每上屏一帧一次。

图上有两条虚线容易被误读。路径 25 每上屏一帧执行一次，却不属于实线主链路，两者的方向相反。实线主链路是内容变化驱动一帧诞生，释放回调是一帧结束后回收缓冲，它是链路的出口，不是驱动画面的源头。路径 24 的 SurfaceView 管线同样逐帧执行，但节拍来自内容源的帧率，不是屏幕的 VSync。

生产者和消费者分处不同进程，链路设计要同时满足三个约束：

- 像素零拷贝，帧数据在进程之间以缓冲区句柄流转。
- 每帧跨进程的次数收敛到一次，通信抖动才不拖累帧率。
- 整屏同帧生效，屏幕上不会出现一半新内容一半旧内容。

组件按所属执行体分组，执行体在图上以四条泳道呈现，不另占组件框。后文说明路径时直接引用这些名字。

应用进程一侧：

- View 树：一个窗口里全部 View 按父子关系组成的整体，测量、布局、绘制都以它为单位。
- Choreographer：主线程的帧调度器，把输入、动画和绘制安排进显示硬件的一个刷新周期。
- ViewRootImpl：View 树与窗口之间的桥梁，持有窗口的 Surface。
- 渲染线程：应用进程内的独立线程 RenderThread，主线程把绘制指令交给它执行。
- GraphicBuffer：由 Gralloc（图形缓冲区分配的硬件抽象模块）分配的共享图形内存，应用与 SurfaceFlinger 同时可见。
- Surface：缓冲区生产端句柄，应用往屏幕写的内容都经由它提交。
- BufferQueue：只有几个槽位的循环队列，缓冲在应用与 SurfaceFlinger 之间以槽位轮转。
- BLASTBufferQueue：BLAST（Android 12 起的提交机制，应用把缓冲放入事务一次性提交）在应用侧的实现。
- SurfaceControl：窗口在 SurfaceFlinger 图层树上对应节点的操作句柄，位置、层级等属性都设置在它上面。
- Transaction：一次提交的改动清单，可携带缓冲、位置、层级等多项变更。
- SurfaceView：自带独立缓冲管线的 View，常用于视频播放与相机预览。

WMS 一侧：

- 窗口会话（IWindowSession）：应用进程与 WMS 之间的长连接会话，窗口的增删、尺寸、可见性请求都走它。
- 窗口状态（WindowState）：窗口在 WMS 里的登记记录。
- 窗口层句柄：WMS 为窗口创建的 SurfaceControl，移交给应用后成为应用操作图层的入口。 - 同步攒批（BLASTSyncEngine）：WMS 的同步机制，把多方的状态更新汇集到同一生效点。
- 屏幕层：每块屏幕在图层树上的根容器，窗口层都挂在它下面。

SurfaceFlinger 一侧：

- 图层树：SurfaceFlinger 中以父子关系组织的图层集合，屏幕上每个可见内容都是树上某个节点的输出。
- 请求态（RequestedLayerState）：应用通过事务提交的最新期望，先记录、后生效。
- Layer 缓冲：图层节点正式持有的那块 GraphicBuffer，每帧换成最新写完的一块。
- 快照（LayerSnapshot）：合成阶段每个图层最终绘制方式的只读结论。
- 合成引擎（CompositionEngine）：SurfaceFlinger 内按快照逐层输出的合成模块。
- HWComposer（HWC）：显示硬件抽象层，负责图层叠加的硬件加速决策。
- DisplayDevice：SurfaceFlinger 中一块屏幕的抽象，合成结果的送显出口。

## 三、图层树

![图层树结构](Android_送显流程对象全景1_img_02.png)应用写出的缓冲最终落在图层树节点上，窗口层、屏幕层、SurfaceView 子层都在这棵树上各有位置。下面的图层树图分左右两半。左侧是应用进程，画出窗口、窗口挂着的 View 树和树里的 View；右侧是 SurfaceFlinger 的图层树，树上每个节点都是一个 Layer。连线旁的数字是路径编号，编号与全景图相互独立。

每块屏幕一棵树，根是 configureSurfaces 创建的屏幕层；每个窗口一个容器节点，即图上的窗口层。容器节点不装像素，承载位置、大小和层级，装像素的缓冲层挂在它之下，应用每帧写出的 GraphicBuffer 最终落在缓冲层。

这些对象的数量关系以窗口为单位清点。一个窗口对应一棵 View 树，WindowManagerGlobal.addView 每次为窗口新建一个 ViewRootImpl；对应一条 WindowState，WindowManagerService.addWindow 每次为窗口登记一条记录；对应一套缓冲结构，ViewRootImpl 持有一个 Surface 和一个 BLASTBufferQueue，BLASTBufferQueue 内部创建自己的 BufferQueue。在图层树上，窗口层下只有一个缓冲层，窗口里有多少个 SurfaceView 就有多少个子层；一块屏幕一棵图层树，树上的窗口层数等于这块屏幕上的窗口数。

View 树与图层树是两棵不同的树。View 树在应用进程里，一个窗口一棵，负责把这一窗口的内容画出来；图层树在 SurfaceFlinger 里，一块屏幕一棵，负责把整屏图层合成一帧。两棵树的联系有三条，图上画成点线，编号接着排到 9：

**点线 7，窗口对应容器节点**：一个窗口对应树上一个容器节点，就是前段清点的数量关系。

**点线 8，View 树的产出落到缓冲层**：整棵 View 树绘制出的缓冲经事务提交，落到窗口缓冲层。

**点线 9，SurfaceView 走独立管线**：SurfaceView 的内容从自己的子层上屏，与窗口缓冲分开。

六条路径说明这些节点怎么挂起来：

1. **路径 1，窗口层挂到屏幕层下**：窗口容器获得父节点时自动建层并 reparent 到父容器，窗口由此进入图层树。
2. **路径 2，窗口层 B 与窗口层 A 并排**：兄弟节点的上下顺序由 WMS 派发 setLayer 或 setRelativeLayer 排定，窗口之间的遮挡关系在这里决定。
3. **路径 3，镜像层挂到屏幕层下**：图中画在根下仅为示意，mirrorSurface 返回的控制挂在哪个父节点下，由调用者 reparent 决定。
4. **路径 4，窗口缓冲层挂到窗口层之下**：createSurfaceLocked 以窗口容器为父建缓冲层，缓冲层经 BLAST 提交。
5. **路径 5，SurfaceView 子层挂到窗口缓冲层之下**：子层实际挂在窗口的 Surface 之下，图上把中间容器略去；它以 sublayer −2 排到窗口内容之下，视频画面因此位于 UI 文字之下。
6. **路径 6，镜像层指向窗口层 A**：这条虚线画的是引用关系。镜像层不携带缓冲，SurfaceFlinger 用 mirrorIds 记录镜像源，镜像源内容变化时镜像随之更新；录屏、投屏、壁纸镜像都经由这条引用关系实现。

> reparent：把一个图层改挂到另一个父节点下的操作。
> sublayer：相对父层 Z 序的偏移值，负数表示排在父层内容之下。
> 镜像层：引用型节点，显示别的子树的实时画面，缓冲不复制。

## 四、绘制主链路

主链路由 VSync 驱动。应用推进动画，或 View 树因内容失效、布局变化需要重绘时，ViewRootImpl 调用 scheduleTraversals，向显示硬件申请下一个 VSync。VSync 到达后 Choreographer 执行 doFrame，4.1 的七段路径开始运行。一次遍历完成后申请标记复位，到下一次 scheduleTraversals 之前不再申请新的 VSync，画面无变化时这条链路不运转。SurfaceFlinger 侧同样以 VSync 为节拍，事务随时到达，VSync 时机统一生效与合成。

### 4.1 应用进程：帧的生产（路径 1 到 7）

一帧从 VSync 信号（显示硬件发出的垂直同步信号，应用以它为节拍绘制）开始。VSync 触发 Choreographer 后，一帧沿第一行实线穿过七个节点。这段主链路由七段路径组成，每段传递的内容不同：

1. **路径 1，Choreographer 到 View 树**：传的是画帧的时机。doFrame 回调进入 ViewRootImpl.performTraversals，整棵 View 树开始测量、布局、绘制。
2. **路径 2，View 树到渲染线程**：传的是绘制指令。主线程把每个 View 的绘制指令录成显示列表（记录各 View 绘制指令的数据结构），渲染线程据此执行 GPU 命令。绘制开销移出主线程，绘制耗时不再阻塞输入。
3. **路径 3，渲染线程到 GraphicBuffer**：渲染线程从 BufferQueue 出队一块空缓冲，把这一帧的像素写进去。GraphicBuffer 带有 Fence 标记，消费方不会读到画了一半的帧。
4. **路径 4，GraphicBuffer 到 Surface**：写完的缓冲经 Surface 交还。Surface 是生产端句柄，应用往屏幕写的所有内容都经由它提交。
5. **路径 5，Surface 到 BufferQueue**：queueBuffer 把缓冲入队。BufferQueue 是只有几个槽位的循环队列，每个槽在 FREE、DEQUEUED、QUEUED、ACQUIRED 四个状态间轮转，缓冲在两个进程间直接流转，像素永不拷贝。
6. **路径 6，BufferQueue 到 BLASTBufferQueue**：缓冲入队触发 onFrameAvailable 回调，这一帧的提交由 BLASTBufferQueue 执行。
7. **路径 7，BLASTBufferQueue 到 Transaction**：这一步组装事务。setBuffer 把缓冲设置到窗口的 SurfaceControl 上，连同其他改动组成一个 Transaction。

> Fence：缓冲区上的同步标记，标明生产方是否写完。

### 4.2 跨进程：唯一逐帧的一次提交（路径 8）

Transaction 组装完成后经路径 8 离开应用进程，这是整条链路上每帧唯一一次跨进程调用。Transaction.apply 以 one-way Binder 调用 SurfaceFlinger.setTransactionState。

> one-way Binder：单向跨进程调用，发出后不等待返回。

全景图上它是那条橙线，从最右端连到最左端。旧机制一帧要跨进程多次，BLAST 把跨进程次数收敛为一次，这是流畅度收益的主要来源。

### 4.3 SurfaceFlinger：生效与送显（路径 9 到 16）

事务到达 SurfaceFlinger 后，沿第三行实线经八段路径完成生效、合成与送显：

1. **路径 9，接收事务到请求态**：setTransactionState 把改动写进每个图层的请求态。应用想要什么此刻只是记录，还不生效。
2. **路径 10，请求态到图层树节点**：到下一个 VSync 的统一时机，SurfaceFlinger 把挂在图层树上的请求态批量生效。请求态集中到同一时机生效，整屏所有图层才能同帧切换，不出现这层是新的、那层还是旧的。
3. **路径 11，图层树节点到 Layer 缓冲**：latch 阶段把新缓冲正式取到图层上，并经 Fence 确认 GPU 确实写完。
4. **路径 12，Layer 缓冲到快照**：整棵树算完后，每个节点得到一份快照，即这个图层最终怎么画的只读结论，含位置、裁剪、透明度和用哪块缓冲。
5. **路径 13，快照到合成执行**：合成引擎按快照逐层输出画面。
6. **路径 14，合成执行到 HWComposer**：HWC 决定哪些图层交给显示芯片直接叠加、哪些用 GPU 合成。
7. **路径 15，HWComposer 到 DisplayDevice**：决策结果交给这块屏幕的送显出口。
8. **路径 16，DisplayDevice 到显示硬件**：提交给显示控制器（驱动面板按扫描周期输出的硬件），屏幕按扫描周期点亮像素。

> latch：SurfaceFlinger 每帧把新缓冲正式取到图层上的动作。

## 五、绘制主链路的控制

第四章的主链路每帧执行一次，本章的虚线为这条链路准备前提和回收出口，多数不随帧发生。窗口先经路径 17 到 19 登记并获得窗口层句柄，路径 21 把句柄移交给应用，第四章路径 7 的 setBuffer 才有可操作的 SurfaceControl。路径 25 的释放回调回收主链路消费过的缓冲，应用收到回调才出队下一块空缓冲。

各段虚线的触发条件不同：

- 路径 17 到 19，应用调用 addView 添加窗口，每个窗口一次。
- 路径 20，窗口几何变化，WMS 开启同步批次等待应用提交新帧。
- 路径 21，relayout，窗口尺寸或可见性变化时应用重新执行测量布局，新句柄随出参返回。
- 路径 22，静态指向关系，路径 19 建层后一直成立，无独立触发。
- 路径 23，显示设备接入，每块屏幕一次。
- 路径 24，SurfaceView 的内容更新，按内容帧率发生。
- 路径 25，缓冲上屏后的释放动作，每上屏一帧一次。

### 5.1 建窗口与句柄移交（路径 17 到 22）

窗口从登记到获得句柄，走六段虚线，全程不逐帧：

1. **路径 17，View 树到窗口状态**：ViewRootImpl 与 WMS 之间有一条长连接会话，窗口的增删、尺寸、可见性请求都走它。
2. **路径 18，窗口会话到窗口状态**：会话把请求落到对应的 WindowState，即每个窗口在 WMS 里的登记记录。
3. **路径 19，窗口状态到窗口层句柄**：WMS 决定给窗口建图层时，createSurfaceLocked 创建窗口层的 SurfaceControl。旧资料提到的 WindowSurfaceController 在 Android 16 已删除，窗口层的 SurfaceControl 在这里直接创建。
4. **路径 20，窗口层句柄到同步攒批**：窗口几何要变化时，窗口进入 BLASTSyncEngine 批次，WMS 把自己的状态更新与应用的下一帧提交合并为一批、同帧生效，动画与窗口内容因此保持同帧。
5. **路径 21，窗口层句柄到 Surface**：句柄经 relayoutWindow 出参跨进程传回应用，应用据此更新自己的 mSurface 并绑定 BLASTBufferQueue。移交是一次性动作，完成后每帧路径全部回到 4.1 和 4.2。
6. **路径 22，窗口层句柄到图层树节点**：这条画的是指向关系，不是调用。SurfaceControl 就是图层树上该窗口节点的操作句柄，之后所有 setBuffer、setPosition 都作用到那个节点。

### 5.2 屏幕层、独立管线与释放回调（路径 23 到 25）

其余三段虚线各自独立：

1. **路径 23，建屏幕层**：显示设备接入时，DisplayContent 先为这块屏幕创建根容器层，之后窗口层都挂在它下面。
2. **路径 24，独立管线**：SurfaceView 在 View 树里只占一个位置，绘制时自身区域保持透明；同时它创建自己的子层，Z 序排到窗口内容之下。视频和相机预览从这条管线按内容自身的帧率提交，与 UI 刷新互不拖累。它每帧同样有一次跨进程提交，由自己的 BLASTBufferQueue 执行，为保持主线清晰，图上折叠成了虚线。
3. **路径 25，释放回调**：SurfaceFlinger 合成完、缓冲上屏后，把槽位置回 FREE 并回调应用。应用收到回调才出队下一块空缓冲；这条线断了，几个槽位用完应用就会阻塞在出队上。

## 六、总结

一帧的旅程归纳为三段。应用进程内，VSync 触发 Choreographer（路径 1 到 7），主线程把绘制指令录成显示列表，渲染线程把像素写进缓冲。跨进程只发生一次（路径 8），BLAST 把缓冲放入事务一次性提交给 SurfaceFlinger。SurfaceFlinger 先把事务记为请求态（路径 9），到 VSync 统一生效，再按快照合成送显（路径 10 到 16），最后经释放回调回收缓冲（路径 25）。全部对象在图层树上各有挂接位置（树图路径 1 到 6），窗口的几何与层级由 WMS 决定（路径 17 到 22）。

全景图上二十三个框由此分成两类。白底的对象在帧与帧之间持续存在，灰底的请求与操作一次发生即被消费。。
