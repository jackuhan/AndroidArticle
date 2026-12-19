原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484362&idx=1&sn=aa368e655a4e80b4ba4858b943e0b850&chksm=c3d6b68ff4a13f996ac3775efa018ba38c2872811fa7b680782f1f735d01c18c495d881df332

# Android显示系统4 - Surface 与 SurfaceControl 机制解析

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-18 18:00

![封面图](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_11.jpg)


> 本文面向 Android 初学者，讲解 Surface 与 SurfaceControl 这两个客户端句柄如何分工、图层在哪里创建、一帧内容怎样送到屏幕。源码依据取自 Android 16。本文回答两个问题：Surface 是什么时候创建的？为什么需要 SurfaceControl？相关文章有 Measure、Layout、Draw 三阶段流程解析、ViewRootImpl 绘制流程解析 与 VSync 到屏幕，从 SurfaceFlinger 到 Traversal 的完整链路。

## 一、总体概览

Surface 与 SurfaceControl 是 Android 图形栈中连接应用与 SurfaceFlinger 的两个客户端句柄。SurfaceControl 是 SurfaceFlinger 图层树中一个节点的操作句柄，承载位置、裁剪、透明度、Z 序与父子关系。Surface 是同一个节点的缓冲区生产端句柄，应用通过它取得一块可写内存并写入像素。内容显示在哪由 SurfaceControl 决定，显示什么由 Surface 决定。

> SurfaceFlinger：运行在独立进程中的系统服务，把各图层合成一帧后送显。
> 图层（layer）：SurfaceFlinger 中一块可独立合成的矩形内容，带位置、裁剪、透明度与 Z 序等属性。
> Z 序：表示图层叠放次序的数值，数值大的图层盖在数值小的图层上面。

显示路径要同时回答两个问题，像素由谁填，以及这块像素在屏幕的什么位置、盖在谁上面。前者属于内容生产，后者属于合成几何。缺少这层抽象时，进程要自己申请一块能被显示控制器读取的内存，自己写入，再自己通知 SurfaceFlinger 去读，由此产生四类缺陷：

- 缓冲区无法轮转，每帧都要经历分配、映射与释放。
- 内容与几何分两次提交，中间那一帧会出现新位置配旧内容的错位。
- 权限边界缺失，任一进程都能把自己的内容盖在系统状态栏之上。
- 并发写入导致撕裂，同一帧内出现两个时间点的内容。

> GraphicBuffer：图形缓冲区，由 gralloc 这个硬件抽象模块分配，可被 GPU 与 SurfaceFlinger 同时映射的共享内存。
> 撕裂（tearing）：同一帧内出现来自不同时间点的内容。

Surface 的职责有三项：

- 缓冲区生产，提供 dequeueBuffer 与 queueBuffer 接口。
- 软件绘制，通过 lockCanvas 与 unlockCanvasAndPost 提供 CPU 绘制路径。
- 帧周期跟踪，记录当前锁定的缓冲区与上一帧已提交的缓冲区。

SurfaceControl 的职责有四项：

- 图层句柄管理，持有 SurfaceFlinger 中 Layer 的 Binder 引用。
- 属性设置，通过 Transaction 批量修改几何与视觉属性。
- 层次组织，以父子关系构建场景图。
- 镜像，通过 mirrorDisplay 与 mirrorSurface 复制图层内容。

> 场景图（scene graph）：节点带父子关系、子节点几何变换相对父节点计算的树。
> Binder：Android 的跨进程调用机制，客户端与服务端经它传递请求与句柄。
> JNI：Java 调用与 native 代码之间的桥接层。

模块维护的数据集中在三处：

- BLASTBufferQueue 维护缓冲区槽位状态与出队计数。
- SurfaceControl 维护图层的几何属性、视觉属性与层次关系。
- Transaction 维护尚未提交的状态变更集合。

上下游依赖跨越三个进程。上游是应用进程的 ViewRootImpl 与 system_server 的 WindowManagerService，前者发起绘制，后者创建窗口图层并下发句柄。下游是 SurfaceFlinger 进程，图层实体与合成流程都在其中。中间的 JNI 层与 native 客户端库 libgui 以动态库形式链接进调用方进程。

## 二、总体架构

架构中的组件分布在三个进程与一组随调用方进程链接的库里。应用进程内有 ViewRootImpl、Java 层的 Surface 与 SurfaceControl、以及桥接两者的 BLASTBufferQueue。JNI 层与 native 客户端库 libgui 随调用方进程链接。system_server 内的 WindowManagerService 与 WindowStateAnimator 负责创建窗口图层。图层实体由 SurfaceFlinger 持有。

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_01.png)

- 应用进程一侧，ViewRootImpl 同时持有一个 SurfaceControl 与一个 Surface，两者在字段初始化时都是空壳，第一次 relayout 之后才具备内容。BLASTBufferQueue 内部持有一条 BufferQueue，消费端每取到一帧就把它写进一个事务提交给 SurfaceFlinger，是内容与几何两条通路的汇合点。
- JNI 层与 libgui 不构成独立进程。图层创建请求既可能由 system_server 发出，也可能由应用进程发出，取决于调用方是谁。
- system_server 一侧，WindowManagerService 在 relayoutWindow 中决定是否需要新建图层，WindowStateAnimator 用 SurfaceControl.Builder 把窗口参数翻译成创建请求，并把句柄经出参回传给应用。
- SurfaceFlinger 进程一侧，Client 是 ISurfaceComposerClient 的服务端实现，把创建请求转发给单例 SurfaceFlinger。Layer 是图层实体，也是缓冲区的最终归宿。

十二条路径按主链路上的发生顺序编号。按发生频率分，路径 1 到 7 在窗口第一次 relayout 时各发生一次，路径 8 到 12 每帧重复。按职责分，路径 1 到 5 是建图层与下发句柄，6 到 7 完成生产者绑定，最后 8 到 12 是绘制提交。箭头颜色区分调用性质，灰色为进程内调用，蓝色为 Binder 跨进程，珊瑚色为逐帧主链路。路径 4 与 12 在图中共线，前者只发生在首帧，后者每帧发生。

图中十二条路径的含义：

1. WindowStateAnimator.createSurfaceLocked 经 Builder 发起创建，参数打包进 Parcel 后交给 JNI 的 nativeCreate。窗口图层必须由 system_server 创建，这是权限边界的落点。
2. JNI 调 SurfaceComposerClient::createSurfaceChecked，经一次 Binder 调用跨进程到达 SurfaceFlinger，传递图层名、宽高、格式、标志位、父图层与窗口元数据。
3. Client::createSurface 构造 LayerCreationArgs 后调 SurfaceFlinger::createLayer。
4. SurfaceFlinger 按标志位分派生成 Layer 并挂进图层树，把 handle、layerId 与 transformHint 填入结果返回客户端。
5. relayoutWindow 把句柄经出参回传应用，实现是 copyFrom 内部的 writeToParcel 与 readFromParcel，传递的是 Binder 句柄。
6. ViewRootImpl 调 updateBlastSurfaceIfNeeded 创建或更新 BLASTBufferQueue，把图层、宽高与格式绑定到队列上。
7. createSurfaceWithHandle 返回生产端句柄，ViewRootImpl 用 transferFrom 把它接管进长期存在的 Surface 对象。
8. 绘制从 Surface.lockCanvas 进入，经 JNI 下到 native。
9. Surface::lock 连接 CPU 接口后 dequeueBuffer 取一块缓冲区，必要时把脏区域外的内容从上一帧拷回。
10. Surface::unlockAndPost 把缓冲区 queueBuffer 交回队列，BLASTBufferQueue 收到 onFrameAvailable。
11. BLASTBufferQueue 把缓冲区写进事务的 setBuffer 字段，以 one-way 方式 apply 发往 SurfaceFlinger。
12. SurfaceFlinger 在主线程 commit 时 flush 事务，逐层 merge 字段后由 latchBufferImpl 把缓冲区取到 Layer 上参与合成。

## 三、设计思想

四个决策与备选方案的对照：

| 设计决策 | 选择理由 | 备选方案及原因 |
| --- | --- | --- |
| 内容与几何拆成两个句柄 | 合成几何由 WindowManagerService 统一维护，应用只写缓冲区，权限边界与动画协同都能成立 | 单一句柄同时承载两者，应用可直接改合成几何，权限与动画协同都无法保证 |
| 图层之下再挂 `[BBQ]` 子图层 | 父句柄可自由复制传递，reparent 不打断生产 | BufferQueue 直接绑父图层，换父图层会改变缓冲区归属并丢帧 |
| one-way Binder 加 apply token | 应用不必等待服务端处理完即可继续绘制 | 同步 Binder，每帧等待服务端返回，绘制吞吐受限 |
| Java 与 native 各做一次加锁检查 | mNativeObject 可能在锁定期间被替换，native 层无法可靠识别重复加锁 | 只在 native 检查，重复加锁会以错误码而非异常形式出现，调用方难以察觉 |

一个窗口上屏涉及两样东西：一样是内容，即缓冲区里的像素；一样是几何，即窗口在屏幕上的位置、尺寸、裁剪与叠放次序。下面的四个决策都围绕这两样东西的职责归属展开。

- 决策一：把内容与几何拆成两个句柄，是这套机制最根本的决策。Surface 是内容句柄，应用拿着它调 lockCanvas 往缓冲区里画；SurfaceControl 是几何句柄，持有它可以修改位置、裁剪、透明度与 Z 序并提交事务。拆分后，屏幕上各窗口的叠放次序由系统统一裁决：动画期间的位置、Z 序与裁剪由 WindowManagerService 在动画线程逐帧维护，应用只写缓冲区，无法修改几何。备选的单一句柄方案让应用进程也能直接修改合成几何，权限边界无从建立；动画期间系统逐帧写位置，应用也写位置，两边的写入互相覆盖，最终结果取决于时序。
- 决策二：在图层之下再挂一个名为 `[BBQ]` 的子图层，是第二个决策。子图层由 SurfaceControl::generateSurfaceLocked 创建。`new Surface(surfaceControl)` 这类调用直接从句柄取生产端，缓冲区实际挂到子图层上，父句柄因此可以自由复制与传递，reparent 换父时缓冲区归属不变，生产不被打断。ViewRootImpl 走 BLASTBufferQueue 自建队列的路径，事务直接以父图层为 setBuffer 目标，不产生子图层。代价是走子图层路径的 SurfaceControl 在图层树里占两个节点。
- 决策三：事务提交默认使用 one-way Binder，是第三个决策。应用提交事务后不等待 SurfaceFlinger 处理完即可继续绘制，绘制吞吐不受服务端处理速度制约。代价是异步提交不再保证到达顺序与提交顺序一致，同一生产者连发的事务可能乱序到达。apply token 把同一生产者的事务归到同一条有序通道上，TransactionHandler 按 token 分桶后按序弹出，用分组有序替代全局有序，排序只发生在需要保证顺序的生产者之间。

加锁检查在 Java 与 native 两层各做一次，是第四个决策。Surface.lockCanvas 加锁、unlockCanvasAndPost 解锁，重复加锁必须被拦下，native 层本可以完成这项检查。但锁定期间 mNativeObject 可能被 transferFrom 替换，替换后的新 native 对象没有旧对象的锁定记录，重复加锁在 native 层看来合法，检查因此失效。Java 层用 mLockedObject 单独记录锁定的是哪个 native 对象，lock 时它非空就抛 IllegalArgumentException，补上被替换动作绕过的那次检查。

## 四、关键对象

理解主链路需要十个对象，按 Java API、native 客户端库、SurfaceFlinger 与窗口管理四组划分。

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_02.png)

1. **Surface（Java）**：生产者句柄的 Java 包装，提供 lockCanvas、unlockCanvasAndPost 与 lockHardwareCanvas 三个绘制入口。`mNativeObject` 指向 native Surface，`mLockedObject` 在锁定期间保存一份额外强引用，transferFrom 用于接管另一个 Surface 的 native 对象。
2. **SurfaceControl（Java）**：图层的客户端句柄。内部类 Builder 收集参数后一次性创建图层，copyFrom 完成句柄的跨进程重建，release 只释放本地引用。
3. **SurfaceControl.Transaction（Java）**：原子变更集合。setPosition、setLayer、setAlpha、reparent 等调用只记录状态，apply 时一次性发出。`mResizedSurfaces` 与 `mReparentedSurfaces` 保存 apply 前需要回调 Java 侧的通知。
4. **SurfaceSession（Java）**：与 SurfaceFlinger 的一条连接，对应一个 native SurfaceComposerClient，图层创建请求经它发出。
5. **BLASTBufferQueue（Java 侧）**：把缓冲区队列转换成图层状态的桥接对象。WaitForBufferReleaseCallback 上报等待缓冲区释放的时长，TransactionHangCallback 上报事务卡顿。
6. **Surface（native）**：实现 ANativeWindow 的生产者外观类，构造时把 dequeueBuffer、queueBuffer 等函数指针接到自己的 hook 实现上。`mGraphicBufferProducer` 是队列的生产者接口，`mLockedBuffer` 与 `mPostedBuffer` 记录当前锁定与上一帧已提交的缓冲区。
7. **SurfaceComposerClient（native）**：与 SurfaceFlinger 的客户端连接。createSurfaceChecked 创建图层，内部类 Transaction 的 apply 提交事务。
8. **Client（SurfaceFlinger 进程）**：ISurfaceComposerClient 的服务端实现。createSurface 构造 LayerCreationArgs 并转发，mirrorDisplay 与 mirrorSurface 处理镜像请求。
9. **SurfaceFlinger 与 Layer（SurfaceFlinger 进程）**：SurfaceFlinger 是服务端单例，createLayer 创建图层，setTransactionState 接收事务，主线程 commit 中 flush 事务并调用 latchBufferImpl。Layer 是图层实体，`mDrawingState` 保存客户端请求的状态，`mBufferInfo` 保存参与合成的缓冲区。
10. **WindowStateAnimator 与 WindowContainer（system_server）**：WindowStateAnimator 用 createSurfaceLocked 组装 Builder 参数，用 getSurfaceControl 把句柄写进出参。WindowContainer 的 makeSurface 向父容器请求子 Builder，assignChildLayers 分配 Z 序，prepareSurfaces 逐层更新几何属性。

## 五、调用流

主链路分四个阶段，图层创建与句柄下发、生产者绑定、CPU 绘制一帧的提交与几何属性提交。前两个阶段在窗口第一次 relayout 时各发生一次，后两个阶段每帧发生。

### 5.1 图层创建与句柄下发阶段

这一阶段从应用发起 relayout 开始，到应用拿到可用的 SurfaceControl 句柄结束，中间跨了两次进程边界。

relayout 由 ViewRootImpl 在每帧遍历中按条件发起，应用代码并不直接调用它。应用调 requestLayout 或 invalidate 后，Choreographer 在下一帧 VSync 驱动 performTraversals，遍历内部满足五类条件之一才执行 relayoutWindow（ViewRootImpl.java:3851）。五类条件是首帧、窗口尺寸变化、可见性变化、窗口属性变化与外部强制（屏幕旋转、Configuration 变化等）。本文主链路只在第一类条件下发生：setView 之后第一次 performTraversals 时 mFirst 为 true，必走 relayout。

先是创建请求的组装，从应用进程跨 Binder 进入 system_server，再经 JNI 下到 native 客户端库：

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_03.png)

请求到达 SurfaceComposerClient 后跨 Binder 进入 SurfaceFlinger 进程，图层在这一侧生成并挂进图层树：

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_04.png)

句柄回传应用的过程：

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_05.png)

这一阶段分六个步骤：

1. ViewRootImpl.relayoutWindow 把 mSurfaceControl 作为 relayout 的最后一个出参传入，该字段在声明时是空壳，此刻还没有内容。
2. WindowManagerService 判断需要新建图层时调 WindowStateAnimator.createSurfaceLocked，组装父图层、名字、格式、标志位与窗口元数据后 build。
3. makeSurface 向父容器请求子 Builder，父子关系在这一层确定。build 把参数打包进 Parcel 后交给 nativeCreate，跨 JNI 边界。
4. createSurfaceChecked 经 Binder 到达 Client 与 SurfaceFlinger，服务端生成 Layer 挂进图层树，把 handle、layerId 与 transformHint 填入结果返回。
5. WindowStateAnimator.getSurfaceControl 调 outSurfaceControl.copyFrom，内部经 nativeWriteToParcel 与 nativeReadFromParcel 完成序列化，跨 Binder 边界回到应用进程。
6. 写入 Parcel 的是 ISurfaceComposerClient 的 Binder、mHandle、layerId、名字、transformHint 与宽高格式，接收端用这些字段重建一个代理句柄，图层所有权仍在 SurfaceFlinger 侧。

### 5.2 生产者绑定阶段

这一阶段把上一步拿到的 SurfaceControl 与一个可绘制的 Surface 连起来，连接者是 BLASTBufferQueue。绑定逻辑在应用进程内执行，期间向 SurfaceFlinger 发出一次缓冲区数量查询与一次事务提交。队列创建与绑定的过程：

`![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_06.png)

生产端句柄移交的过程：

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_07.png)

这一阶段分五个步骤：

1. ViewRootImpl.relayoutWindow 在 mSurfaceControl 有效时调用 updateBlastSurfaceIfNeeded，绑定同一个 SurfaceControl 时只更新尺寸与格式，否则销毁旧队列并新建。
2. initialize 创建一条 BufferQueue，把出队超时设为无限大以便 dequeueBuffer 在无空闲缓冲区时阻塞，并把自己注册为帧可用监听者。
3. update 记录 mSurfaceControl，读取 transformHint，更新消费端的默认缓冲区尺寸，并为新队列设置 apply token 与背压标志，避免队列重建时事务被排到不同 token 上造成乱序。
4. createSurfaceWithHandle 经 JNI 调到 BLASTBufferQueue::getSurface，用队列自己的 mProducer 构造一个 BBQSurface 并附带 mSurfaceControl 的 handle，后续事务以父图层为 setBuffer 目标。
5. ViewRootImpl 用 mSurface.transferFrom 把生产端接管进长期存在的 Surface 对象，源对象的 mNativeObject 被置零，mGenerationId 递增供下游判断 EGL 资源是否需要重建。

SurfaceView 走同一套绑定，但发生在自己的更新流程里。createBlastSurfaceControls 依次建三层，一个容器层挂在 ViewRootImpl 的 bounds layer 之下，一个 BLAST 缓冲层与一个颜色背景层挂在容器层之下，随后为 BLAST 层创建 BLASTBufferQueue 并 update，copySurface 再用 copyFrom 完成 Java 侧绑定。

### 5.3 CPU 绘制一帧的提交阶段

这一阶段从应用取得一块可写缓冲区开始，到 SurfaceFlinger 把缓冲区取上图层结束，跨了 JNI 边界与两次 Binder 边界。绘制发生在取缓冲区与交回缓冲区两个动作之间。lockCanvas 把可写缓冲区包装成 Canvas 交给应用，View 树在 Canvas 上逐层 draw，画完后由 unlockCanvasAndPost 交回。软件路径下三个动作同在 ViewRootImpl.drawSoftware（ViewRootImpl.java:5977）内，依次是 5984 行的 lockCanvas、6034 行的 mView.draw(canvas) 与 6039 行的 unlockCanvasAndPost。序列图覆盖的是边界调用，绘制本体不在图中。

应用取缓冲区与交回的过程：

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_08.png)

事务组装与提交的过程：

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_09.png)

这一阶段分六个步骤：

1. Surface.lockCanvas 先用 mLockedObject 检查是否已锁定，已锁定则抛 IllegalArgumentException，否则经 JNI 调 Surface::lock。Surface::lock 连接 CPU 接口后 dequeueBuffer 取一块缓冲区，前后缓冲区尺寸格式一致时把脏区域外的内容从上一帧拷回，这是 lockCanvas 支持脏矩形更新的基础。
2. Surface::unlockAndPost 取得释放栅栏后 queueBuffer 把缓冲区交回队列，并把该缓冲区记为 mPostedBuffer 供下一帧拷回使用。
3. 缓冲区入队后 BLASTBufferQueue 收到 onFrameAvailable，调 acquireNextBufferLocked 从消费端 acquire 一个 BufferItem。
4. acquireNextBufferLocked 把缓冲区写进事务的 setBuffer，同时设置 dataspace、HDR 元数据、损伤区域、crop 与 transform。
5. 合并待处理事务后以 one-way 方式 apply，经 sf->setTransactionState 一次 Binder 调用发往 SurfaceFlinger。
6. SurfaceFlinger::setTransactionState 对状态做权限 sanitize 后入队，主线程 commit 时 flush 事务，逐层 merge 字段，随后 latchBufferImpl 把缓冲区取到 Layer 的 mBufferInfo 上参与合成。

### 5.4 几何属性提交阶段

几何属性与内容走同一条提交通道，区别在于发起者与提交时机。

![](Android显示系统4_-_Surface_与_SurfaceControl_机制解析_img_10.png)

这一阶段分四个步骤：

1. ViewRootImpl 侧的属性变更用 applyTransactionOnDraw 提交，硬件渲染可用时先 merge 进 mPendingTransaction，等渲染线程出帧时一起发出，属性变更因此与内容帧对齐。
2. 渲染线程的帧回调消费 mPendingTransaction，调 apply 后经 setTransactionState 发往 SurfaceFlinger。
3. system_server 侧，WindowContainer.prepareSurfaces 逐层递归更新子节点的位置、裁剪与透明度，assignChildLayers 按子节点顺序递增分配 Z 序，assignLayer 在过渡动画播放期间直接返回，把 Z 序让给动画。
4. 两条通路的事务在 SurfaceFlinger 侧由 TransactionHandler 按 apply token 分桶，同一个 token 上的事务保持提交顺序。

## 六、典型场景

6.1 到 6.4 覆盖主链路的四个分支，6.5 汇总选型判据与常见误用。

### 6.1 普通 Activity 窗口的首帧

场景目标是让应用窗口第一次出现在屏幕上，走的是 5.1 建图层与下发句柄、5.2 绑定生产者、5.3 提交绘制的完整主链路。触发条件是 ViewRootImpl.setView 之后的第一次 performTraversals。ViewRootImpl 代为持有 SurfaceControl 与 Surface，应用只写 View 树。relayoutWindow 拿到句柄后由 updateBlastSurfaceIfNeeded 完成绑定，performDraw 的软件路径调 lockCanvas 取缓冲区，绘制完成后 unlockCanvasAndPost 交回。结果是 SurfaceFlinger 侧 Layer 的 mDrawingState.buffer 首次由空值变为有效缓冲区，该图层进入合成上屏。

### 6.2 SurfaceView 独立线程绘制

场景目标是在应用进程内自建一棵图层树，用独立线程以高于界面刷新的频率绘制内容。生产端绑定走 5.2 的同一套流程，绑定对象是 SurfaceView 自己创建的 BLAST 子层，区别于 ViewRootImpl 的窗口图层。

下面的 SurfaceView 子类在独立线程上用 CPU 绘制一个移动的方块，覆盖 surfaceCreated 到 surfaceDestroyed 的完整生命周期。

```
public class BouncingSquareView extends SurfaceView implements SurfaceHolder.Callback {
    private RenderThread mThread;

    public BouncingSquareView(Context context) {
        super(context);
        getHolder().addCallback(this);
    }

    @Override
    public void surfaceCreated(SurfaceHolder holder) {
        mThread = new RenderThread(holder);
        mThread.start();
    }

    @Override
    public void surfaceDestroyed(SurfaceHolder holder) {
        mThread.quit();
        mThread = null;
    }

    privatestaticfinalclass RenderThread extends Thread {
        privatefinal SurfaceHolder mHolder;
        privatefinal Paint mPaint = new Paint();
        privatevolatileboolean mRunning = true;
        privatefloat mX;

        RenderThread(SurfaceHolder holder) {
            mHolder = holder;
            mPaint.setColor(Color.BLUE);
        }

        void quit() {
            mRunning = false;
            try {
                join();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }

        @Override
        public void run() {
            while (mRunning) {
                Canvas canvas = mHolder.lockCanvas();
                if (canvas == null) {
                    continue;
                }
                try {
                    canvas.drawColor(Color.WHITE);
                    canvas.drawRect(mX, 100f, mX + 80f, 180f, mPaint);
                    mX = (mX + 4f) % 400f;
                } finally {
                    mHolder.unlockCanvasAndPost(canvas);
                }
            }
        }
    }
}
```

布局里直接放置这个自定义 View 即可，需要导入 `android.content.Context`、`android.graphics.Canvas`、`android.graphics.Color`、`android.graphics.Paint` 与 `android.view.SurfaceHolder`。

```
<com.example.demo.BouncingSquareView
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

关键分支有两处。SurfaceHolder.lockCanvas 转到 internalLockCanvas，最终调用 mSurface.lockCanvas(dirty)。internalLockCanvas 在 Surface 尚未就绪时返回 null，并把后续调用节流到每 100ms 一次，示例里的判空分支因此是必要路径。绘制路径的选择也影响行为。CPU 路径的 lockCanvas(Rect) 支持脏矩形，GPU 路径的 lockHardwareCanvas 要求每次调用都完整覆盖整个 Surface。

结果是这个 SurfaceView 的内容由 SurfaceFlinger 单独合成，位置跟随容器层，不参与 View 树的动画属性计算。

### 6.3 窗口动画期间的双链提交

场景目标是动画期间几何与内容同时更新且不错位。内容更新走 5.3 的绘制提交链，几何更新走 5.4 的几何属性提交链，两条链并行执行，共享同一个 apply token。触发条件是 Choreographer 每帧回调，WindowManagerService 或 Shell 提交带 crop、matrix、alpha 的几何事务，应用提交带缓冲区的内容事务。

关键分支在 SurfaceFlinger 侧的排序。TransactionHandler 按 apply token 把事务分入各自的待处理队列并在主线程按序弹出，ViewRootImpl 给所有 BLASTBufferQueue 设置同一个 token，几何事务与内容事务因此落在同一条有序通道上。结果是几何与内容在同一帧生效。

### 6.4 跨进程嵌入视图层次

场景目标是把一个进程里的 View 树显示在另一个进程的窗口中。图层创建与下发复用 5.1 的流程但发起方调换：图层由被嵌入方创建，句柄经 Binder 传给宿主，由宿主 reparent 到自己的图层树下。

SurfaceControlViewHost 的实现分三步：

1. 创建一个容器层。
2. 把该层交给一个不带窗口的 WindowlessWindowManager。
3. 用它构造 ViewRootImpl。

跨进程传递依赖 SurfaceControl 的可序列化特性，接收端用 Parcel 里的字段重建代理句柄，图层所有权仍在 SurfaceFlinger 侧。结果是宿主对嵌入内容的可见性完全由 reparent 决定。

### 6.5 选型判据与常见误用

四种承载内容的方案对照：

| 方案 | 内容生产位置 | 是否独立图层 | 与 View 动画的协同 | 适用场景 |
| --- | --- | --- | --- | --- |
| 普通 View | 应用进程，DisplayList 交给 RenderThread | 否，共用窗口图层 | 完全参与 | 常规界面 |
| SurfaceView | 应用进程，独立线程写 Surface | 是，容器层加 BLAST 子层 | 不参与，靠容器层跟随 | 视频、相机预览、游戏 |
| TextureView | 应用进程，SurfaceTexture 作为消费端 | 否，内容再画回窗口图层 | 完全参与 | 需要变换的相机预览 |
| SurfaceControlViewHost | 独立进程，经容器层挂到宿主图层下 | 是 | 由宿主 reparent 决定 | 跨进程嵌入视图层次 |

三类场景不适合建独立图层：

- 需要与 View 树参与同一套测量、布局、绘制协议的内容。独立图层由 SurfaceFlinger 单独合成，View 的动画属性与 Z 序不会作用于它。
- 只绘制静态或低频更新内容的界面。每个图层都要占用缓冲区与合成带宽，普通 View 走 DisplayList 复用即可。
- 需要读取像素做后处理的场景。Surface 是生产端句柄，写入后的缓冲区归消费者，这种需求应使用 SurfaceTexture 或 ImageReader 作为消费端。

运行代价来自三处：

- 内存开销来自缓冲区数量与尺寸。BLASTBufferQueue 默认可出队缓冲区数为 2，一个全屏 RGBA_8888 窗口在 1080×2400 分辨率下每块缓冲区约 10 MB。
- 阻塞风险来自 dequeueBuffer。出队超时被设为无限大，SurfaceFlinger 长时间不释放缓冲区时绘制线程会一直阻塞，框架用 WaitForBufferReleaseCallback 与 TransactionHangCallback 上报这类卡顿。
- 复杂度开销来自双句柄模型。调试时需要同时看 WindowManagerService 侧的图层树与 SurfaceFlinger 侧的图层状态。

常见误用有三处：

- lockCanvas 返回 null 后继续使用画布会抛空指针异常，调用方必须判空。
- lockHardwareCanvas 只做局部重绘会留下上一帧残影，缓冲区内容在帧之间不保留。
- 调用 SurfaceControl.release() 之后图层仍留在屏幕上，要摘除必须用 Transaction.reparent 传入 null 父节点。

## 七、总结

Surface 与 SurfaceControl 把显示路径拆成内容生产与合成几何两个句柄，由 BLASTBufferQueue 在应用进程内把两者接起来。图层实体在 SurfaceFlinger 进程，客户端拿到的始终是可寻址该图层的 Binder 代理。一帧内容经 Surface::lock 取得缓冲区、unlockAndPost 交回队列，再由 BLASTBufferQueue 组装成事务以 one-way Binder 提交，几何属性走同一条通道，两者按 apply token 排序后于同一帧生效。

回到开头的两个问题。Surface 这个 Java 对象在 ViewRootImpl 初始化字段时就存在，此时只是空壳；第一次 relayout 时，WindowManagerService 经 5.1 的链路把 SurfaceControl 句柄下发给应用，随后 updateBlastSurfaceIfNeeded 创建 BLASTBufferQueue，用队列的生产者构造出生产端句柄，经 transferFrom 注入 Surface，它从这时起才可绘制。对象壳随 ViewRootImpl 建立，生产端内容在首帧 relayout 的绑定阶段填入，对应 5.1 与 5.2 两节。需要 SurfaceControl 的原因在决策一，内容与几何要分开裁决，像素由应用写，位置、裁剪与叠放次序由 WindowManagerService 统一维护；若句柄同时承载内容与几何，应用就能直接改叠放次序，权限边界无从建立，动画期间系统与应用的写入也会互相覆盖。

关键设计选择有四处：

- 内容与几何分离让权限边界与动画协同都能成立。
- `[BBQ]` 子图层让父句柄可以自由传递而生产不中断。
- one-way Binder 加 apply token 让应用不必等待服务端而顺序仍可保证。
- Java 与 native 各做一次加锁检查，因为 mNativeObject 可能在锁定期间被替换。

仍待验证的问题有三项：

- LayerSnapshotBuilder 如何按 TraversalPath 生成快照并写入 LayerFECompositionState 的具体字段，本文未展开，合成阶段的细节停留在 latchBufferImpl。
- 视频隧道模式（Transaction.setSidebandStream）绕过缓冲区提交路径，解码器输出直接接入显示管线，本文未涉及。
- MergeableHierarchyManager 与前端缓存标志 frontend_caching_v0 的关系在 SurfaceFlinger.cpp 中出现，本文未追踪其实现。
