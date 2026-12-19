原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484384&idx=1&sn=7c02f04ea5a76809d7d8fb3f15937d62&chksm=c3d6b6a5f4a13fb3c8c7fb45452bc25600623d48a5bcdd261e99c0fb76cbbf8ffc8c3c35d08f

# Android显示系统6 - GraphicBuffer 与 Gralloc 的内存归属与跨进程共享

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-23 06:00

![封面图](Android显示系统6_-_GraphicBuffer_与_Gralloc_的内存归属与跨进程共享_img_07.jpg)


> 本文回答两个问题。第一，一帧画面的像素数据存放在哪里。第二，应用进程、SurfaceFlinger 与显示硬件为什么能访问同一块内存。

## 1. 总体概览

Android 图形栈里，应用渲染出的一帧画面要在多个进程之间流转。渲染发生在应用进程，合成发生在 SurfaceFlinger 进程，最终由 Composer HAL 交给显示控制器。整条链路传递的是一个叫 GraphicBuffer 的对象，像素数组不随对象一起拷贝。这个对象记录缓冲的尺寸、格式与用途，并持有一个 handle，handle 里的文件描述符指向内核管理的内存。

> GraphicBuffer：Android native 层的图形缓冲对象，继承 ANativeWindowBuffer，保存宽、高、行跨度（stride）、像素格式、用途标志（usage）等描述信息，以及一个 native_handle_t 指针。
> Gralloc：Graphics memory allocator 的缩写，是负责分配与映射图形缓冲的 HAL。分配器（allocator）创建缓冲，映射器（mapper）把缓冲导入当前进程并建立 CPU 可访问的映射。
> SurfaceFlinger：负责图层合成的系统服务，运行在独立进程。
> Composer HAL：显示硬件抽象层，接收 SurfaceFlinger 提交的图层与缓冲，配置显示控制器完成扫描输出。
> BLASTBufferQueue：应用进程内连接生产端与 SurfaceFlinger 的队列封装，负责取帧并组装 Transaction。

这两个问题容易混淆。GraphicBuffer 对象在每个进程里都有一份，像素数据只有一份。理解跨进程共享，需要把对象与对象引用的内存分开看。

> 图形缓冲（buffer）：一段带有宽、高、像素格式与用途约束的内存区域，保存一帧或一部分图像。
> 文件描述符（fd）：进程内用于引用内核对象的整数编号。同一个内核对象在不同进程中对应不同的编号。
> DMA-BUF：Linux 内核提供的缓冲共享框架，一块内存由一个内核对象管理，多个进程可以通过各自持有的文件描述符引用同一对象。

GraphicBuffer 的职责可以分成四项：

- 保存缓冲描述：宽、高、stride、像素格式、层数与 usage。
- 持有内存凭据：handle 指向的 native_handle_t 保存文件描述符与若干整数，文件描述符引用 gralloc 分配的内存。
- 提供访问入口：通过 GraphicBufferMapper 导入 handle，并通过 lock 与 unlock 建立或解除 CPU 映射。
- 支持跨进程传输：flatten 把描述信息与文件描述符写入 Parcel，unflatten 在接收进程重建对象。

它维护的数据分为三层。第一层是 GraphicBuffer 对象里的描述字段；第二层是 native_handle_t 结构，里面是文件描述符数组与整数数组；第三层是内核里的 DMA-BUF 对象与它背后的物理页面。

上下游依赖方面，GraphicBuffer 的上游是 BufferQueue 与 BLASTBufferQueue，应用渲染线程从队列取到它；下游是 SurfaceFlinger 与 Composer HAL，合成与显示阶段通过同一个 handle 访问像素。

本章引用的源码：

1. `frameworks/native/libs/ui/include/ui/GraphicBuffer.h:60-63`（GraphicBuffer 继承 ANativeWindowBuffer 与 Flattenable）
2. `frameworks/native/libs/ui/include/ui/GraphicBuffer.h:271-278`（mBufferMapper、mTransportNumFds、mTransportNumInts、mId）
3. `frameworks/native/libs/nativebase/include/nativebase/nativebase.h:66-103`（ANativeWindowBuffer 字段，第 96 行为 handle）
4. `system/core/libcutils/include/cutils/native_handle.h:34-49`（native_handle_t 结构）
5. `hardware/interfaces/graphics/allocator/aidl/android/hardware/graphics/allocator/AllocationResult.aidl:27-34`（分配结果包含 stride 与 NativeHandle 数组）

## 2. 总体架构

总体框图按六个层次从上到下排列，依次是应用层、框架层（Java）、Native 层、HAL 层、内核层与硬件层，进程画成闭合分组嵌在所属层的横条内。调用链上还有一处 JNI 边界，它不设单独的层横条，由连线上"经 JNI 进入"的标注表达。

![2026-10-22_graphicbuffer_layer_process_arch](Android显示系统6_-_GraphicBuffer_与_Gralloc_的内存归属与跨进程共享_img_01.png)

应用层与框架层的组件不画进进程分组，进程归属写在组件名称下方的标注里，应用层是应用进程的渲染线程，框架层是 android.view 的 Surface 与 SurfaceControl。Native 层横条内嵌应用进程与 SurfaceFlinger 进程两个闭合分组，分组覆盖该层全部组件；HAL 层横条内嵌 vendor 分配服务进程与 Composer HAL 进程两个闭合分组，两个 mapper 动态库画在该层横条内、分组之外，进程归属由名称下方的标注说明。内核层的 DMA-BUF 对象与硬件层的显示控制器不属于任何进程，单独成块。连线用颜色区分调用边界，灰色是进程内调用，蓝色是跨进程的 Binder 或 AIDL 调用，十一条编号路径里只有路径 2、6、10 跨进程。内核的 DMA-BUF 节点用橙色底色与描边标出，对应图例中的焦点样式，它是路径 3、5、9、11 的共同汇入点，全部像素只在这里存放一份。

各层职责从上到下依次展开。应用层是发起渲染的渲染线程，框架层的 Surface 与 SurfaceControl 是 Java API，渲染线程经它们进入 Native 层。Native 层承载链路主体，应用进程分组内的 Surface、BLASTBufferQueue 与 BufferQueue 槽位完成缓冲取用和事务提交，SurfaceFlinger 进程分组内的 Transaction 与 BufferData 接收事务，Layer 与 HWC 客户端完成合成提交，GraphicBuffer 与 GraphicBufferAllocator 在每个使用进程各持一份实例。HAL 层集中 vendor 实现，IAllocator 与 Composer 服务分处独立的 vendor 进程，mapper 动态库以 passthrough 形式加载进使用进程。内核层的 DMA-BUF 对象保存像素的物理页面，硬件层的显示控制器完成扫描输出。不带编号的连线表示衔接关系，例如渲染线程提交帧与 Composer 服务把帧交给显示控制器。

图中 mapper 库画出两个实例，分别运行在应用进程与 SurfaceFlinger 进程。Gralloc5 的 mapper 以动态库形式加载（`mapper.<suffix>.so`），属于 passthrough HAL，import 与 lock 是进程内调用，不经过 Binder（`frameworks/native/libs/ui/Gralloc5.cpp:92-116`）。分配器则不同，`IAllocator` 是注册在 servicemanager 里的 Binder 服务，分配请求跨进程进入 vendor 进程（`Gralloc5.cpp:50`、`:65-75`）。

图中带编号的十一条连线按执行顺序说明：

1. 路径 1，分配请求。应用渲染线程从 BufferQueue 取缓冲时发现槽位没有缓冲，由 BufferQueueProducer 创建 GraphicBuffer，进入 GraphicBufferAllocator。
2. 路径 2，跨进程分配。GraphicBufferAllocator 通过 IAllocator.allocate2 把 BufferDescriptorInfo 交给 vendor 分配服务，边界是 Binder。
3. 路径 3，内核分配。vendor 分配服务向内核申请内存，常见实现是 DMA-BUF 堆，返回一个或多个文件描述符。
4. 路径 4，导入。应用进程的 mapper 库对返回的 native_handle 调用 importBuffer，得到进程内可用的 imported handle。
5. 路径 5，映射。应用需要 CPU 访问时调用 lock，mapper 把 DMA-BUF 映射进应用进程地址空间。
6. 路径 6，提交事务。应用进程把 GraphicBuffer 放进 Transaction，经 Binder 发给 SurfaceFlinger。传输内容只有描述信息与文件描述符，像素不进入 Parcel。
7. 路径 7，接收与重建。SurfaceFlinger 的 BufferData 反序列化出 GraphicBuffer，unflatten 在本地重建 native_handle 并调用 mapper 导入。
8. 路径 8，合成取用。SurfaceFlinger 合成时通过 imported handle 访问缓冲，GPU 合成路径把它包装成 ExternalTexture。
9. 路径 9，SurfaceFlinger 映射。需要 CPU 访问时，SurfaceFlinger 的 mapper 把同一个 DMA-BUF 映射进自己的地址空间。
10. 路径 10，交给显示。HWC2 客户端（SurfaceFlinger 内的硬件合成接口）把 native_handle 与 acquire fence 经 AIDL 交给 Composer HAL。
11. 路径 11，显示侧导入。Composer HAL 在自己的进程导入同一块内存，交给显示控制器扫描输出。

本章术语说明：

> passthrough HAL：以动态库形式加载到调用进程地址空间的 HAL 实现，调用方与被调方同处一个进程，与 binder 化的 HAL 服务相对。
> imported handle：mapper 对分配器返回的原始 handle 调用 importBuffer 后得到的句柄，带有当前进程的运行时数据。原始 handle 指未经当前进程 mapper 导入的 native_handle_t。

本章引用的源码：

1. `frameworks/native/libs/ui/Gralloc5.cpp:50`（IAllocator 服务名）、`:65-75`（获取 Binder 服务）、`:92-116`（加载 mapper 动态库）
2. `frameworks/native/libs/ui/GraphicBufferAllocator.cpp:140`（转发到具体分配器）
3. `frameworks/native/libs/ui/Gralloc5.cpp:269`（allocate2）、`:290-295`（makeFromAidl 与 importBuffer）
4. `frameworks/native/libs/ui/GraphicBufferMapper.cpp:96-120`（importBuffer 与 validateBufferSize）
5. `frameworks/native/libs/ui/GraphicBuffer.cpp:400`（mapper lock）
6. `frameworks/native/libs/ui/GraphicBuffer.cpp:464-501`（flatten 写出描述与 fd）
7. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1201-1203`（Transaction.apply 调用 setTransactionState）
8. `frameworks/native/libs/gui/LayerState.cpp:1061-1063`（BufferData 写出 GraphicBuffer）
9. `frameworks/native/libs/ui/GraphicBuffer.cpp:597-615`（unflatten 在接收进程 import）
10. `frameworks/native/services/surfaceflinger/DisplayHardware/AidlComposerHal.cpp:950-961`（把 handle 交给 Composer）
11. `frameworks/base/core/java/android/view/Surface.java:70-87`（Java Surface 的 native 方法声明，经 JNI 操作 native 对象）

## 3. 设计思想

图形缓冲的实现目标是让多个硬件与多个进程访问同一块像素内存，同时避免拷贝。围绕这个目标产生了五项关键决策。

| 设计决策 | 选择理由 | 备选方案及原因 |
| --- | --- | --- |
| 对象与像素分离 | GraphicBuffer 只保存描述与 handle，对象可以在进程间复制，像素只保留一份 | 把像素数组放进对象，每次传递都复制，带宽与延迟不可接受 |
| 分配交给 gralloc HAL | 显存的排布、对齐、压缩与 tiling 由硬件决定，框架只描述需求 | 框架直接 malloc，得到的地址无法满足 GPU 与显示控制器的要求 |
| 分配器与映射器分离 | 分配涉及全局资源策略，放在 vendor 服务；映射是进程内行为，放在 passthrough 库 | 由同一个服务完成映射，指针无法跨进程返回 |
| 只传 handle 与 fd | fd 是内核对象的稳定引用，Binder 可以把它复制到接收进程 | 传输像素本体，受 Binder 事务大小限制且需要拷贝 |
| 只序列化 transport 部分 | imported handle 带有进程内运行时数据，接收进程需要重新导入 | 传输完整 imported handle，接收进程无法解释其中的运行时数据 |

第一项决策解决拷贝问题。一帧 1440×3200 的 RGBA 画面约占 18 MB，以 60 Hz 计算，每秒的数据量超过 1 GB。如果每次跨进程都复制，内存带宽会被迅速耗尽。GraphicBuffer 把描述与像素分开，描述可以随意复制，像素只保留一份。

第二项决策解决硬件约束。GPU 渲染、显示扫描、视频编码对内存排布的要求不同，像素格式还可能带压缩。框架通过 usage 位说明用途，由 vendor 的 gralloc 选择合适的内存类型与排布。GraphicBuffer 里保存的 stride 就是分配器返回的行跨度，说明物理排布由分配方决定。

第三项决策解决映射的进程属性。虚拟地址只在所属进程内有效，分配服务即使完成了 mmap，也无法把地址交给应用。映射动作必须发生在使用方进程。Gralloc5 因此把 mapper 做成动态库，由每个使用方进程加载（`Gralloc5.cpp:92-116`），import 与 lock 都在本地执行。

第四项决策解决传输问题。文件描述符是进程内的整数，直接发送整数没有意义，但 Binder 可以把 fd 所引用的内核对象复制到接收进程，并安装一个新的 fd。像素不进入 Parcel，只有描述信息与 fd 进入。

第五项决策解决 handle 的进程差异。imported handle 在 raw handle 之后附加了进程内运行时数据，大小由 `getTransportSize` 给出（`GraphicBufferMapper.cpp:127-131`）。GraphicBuffer 只把 raw 部分的 fd 与 int 序列化（`GraphicBuffer.cpp:487-491`），接收进程重新 import，得到自己的 imported handle（`GraphicBuffer.cpp:597-615`）。

代价同样存在。每个进程都要建立自己的映射，映射与解除映射有系统调用开销；fd 数量受进程与内核限制，缓冲数量必须受控；mapper 与 allocator 的版本需要匹配，GraphicBufferMapper 在构造时从 Gralloc5 到 Gralloc2 依次探测可用的 mapper 库（`GraphicBufferMapper.cpp:60-83`）。

本章引用的源码：

1. `frameworks/native/libs/ui/include/ui/GraphicBuffer.h:60-63`（对象继承关系）
2. `frameworks/native/libs/nativebase/include/nativebase/nativebase.h:87-97`（描述字段与 handle）
3. `frameworks/native/libs/ui/Gralloc5.cpp:92-116`（mapper 动态库加载）
4. `frameworks/native/libs/ui/GraphicBufferMapper.cpp:127-131`（getTransportSize）
5. `frameworks/native/libs/ui/GraphicBuffer.cpp:487-491`（flatten 只写 transport fd 与 int）
6. `frameworks/native/libs/ui/GraphicBuffer.cpp:597-615`（unflatten 重新 import）
7. `frameworks/native/libs/ui/GraphicBufferMapper.cpp:60-83`（mapper 版本探测）

## 4. 关键对象

下图只画类名与关系，字段与方法在下方逐项说明。

![](Android显示系统6_-_GraphicBuffer_与_Gralloc_的内存归属与跨进程共享_img_02.png)

1. **GraphicBuffer**：图形缓冲对象，继承 ANativeWindowBuffer，保存 width、height、stride、format、layerCount、usage、mId 与 handle。构造函数与 initWithSize 负责分配并初始化，initWithHandle 负责包装或导入已有 handle，flatten 与 unflatten 负责跨进程序列化，lockAsync 与 unlockAsync 负责 CPU 访问。源码位置 `frameworks/native/libs/ui/include/ui/GraphicBuffer.h` 与 `frameworks/native/libs/ui/GraphicBuffer.cpp`。
2. **native_handle_t**：handle 的内存结构，包含 version、numFds、numInts 与一个变长 data 数组。data 的前 numFds 个元素是文件描述符，后面是整数。native_handle_close 关闭 fd，native_handle_delete 释放结构占用的内存。源码位置 `system/core/libcutils/include/cutils/native_handle.h:34-49` 与 `system/core/libcutils/native_handle.cpp:99-158`。
3. **GraphicBufferAllocator**：分配器客户端，单例。AllocationRequest 描述宽高、格式、层数、usage 与请求者名字；allocate 把请求交给具体版本的分配器，free 通过 mapper 释放。源码位置 `frameworks/native/libs/ui/include/ui/GraphicBufferAllocator.h:51-73` 与 `frameworks/native/libs/ui/GraphicBufferAllocator.cpp:119-197`、`:296-314`。
4. **Gralloc5Allocator 与 IAllocator**：Gralloc5Allocator 是分配器客户端在 gralloc5 下的实现，把请求转成 BufferDescriptorInfo，调用 IAllocator.allocate2。IAllocator 是 vendor 分配服务的 Binder 接口，返回的 AllocationResult 包含 stride 与 NativeHandle 数组。源码位置 `frameworks/native/libs/ui/Gralloc5.cpp:252-313` 与 `hardware/interfaces/graphics/allocator/aidl/android/hardware/graphics/allocator/IAllocator.aidl:54`。
5. **GraphicBufferMapper 与 Gralloc5Mapper**：映射器客户端，负责 importBuffer、freeBuffer、lock、unlock 与 getTransportSize。Gralloc5Mapper 把调用转给 mapper 动态库导出的 AIMapper 接口。源码位置 `frameworks/native/libs/ui/GraphicBufferMapper.cpp:96-180` 与 `frameworks/native/libs/ui/Gralloc5.cpp:530-537`、`:605-615`。
6. **BufferQueueProducer 与 BufferSlot**：生产端接口与槽位。BufferSlot 用 `sp<GraphicBuffer>` 持有缓冲；dequeueBuffer 在需要新缓冲时创建 GraphicBuffer，requestBuffer 把槽位里的 GraphicBuffer 返回给生产端。源码位置 `frameworks/native/libs/gui/include/gui/BufferSlot.h:193-195`、`frameworks/native/libs/gui/BufferQueueProducer.cpp:655-679`、`:97-125`。
7. **BLASTBufferQueue、Transaction 与 BufferData**：BLASTBufferQueue 从 BufferQueue 取帧；Transaction 是应用提交给 SurfaceFlinger 的一组图层状态变更，缓冲与 fence 被记入其中；BufferData 持有 `sp<GraphicBuffer>` 并把缓冲写进 Parcel。源码位置 `frameworks/native/libs/gui/BLASTBufferQueue.cpp:588-598`、`:656-657` 与 `frameworks/native/libs/gui/LayerState.cpp:1058-1099`。
8. **SurfaceFlinger::Layer、HWC2::Layer 与 AidlComposer**：Layer 保存当前缓冲与 acquire fence，HWC2::Layer 把缓冲转给 Composer，AidlComposer 取出 GraphicBuffer 里的 native handle，经 AIDL 交给 Composer HAL。源码位置 `frameworks/native/services/surfaceflinger/Layer.cpp:899-949`、`frameworks/native/services/surfaceflinger/DisplayHardware/HWC2.cpp:832-847`、`frameworks/native/services/surfaceflinger/DisplayHardware/AidlComposerHal.cpp:950-961`。

本章引用的源码：

1. `frameworks/native/libs/ui/include/ui/GraphicBuffer.h:60-63`、`:250-302`
2. `frameworks/native/libs/ui/GraphicBuffer.cpp:144-164`、`:241-263`、`:464-501`、`:503-631`
3. `system/core/libcutils/include/cutils/native_handle.h:34-49`
4. `system/core/libcutils/native_handle.cpp:99-158`
5. `frameworks/native/libs/ui/include/ui/GraphicBufferAllocator.h:51-73`
6. `frameworks/native/libs/ui/GraphicBufferAllocator.cpp:119-197`、`:296-314`
7. `frameworks/native/libs/ui/Gralloc5.cpp:252-313`、`:530-537`、`:605-615`
8. `hardware/interfaces/graphics/allocator/aidl/android/hardware/graphics/allocator/IAllocator.aidl:54`
9. `frameworks/native/libs/gui/include/gui/BufferSlot.h:193-195`
10. `frameworks/native/libs/gui/BufferQueueProducer.cpp:97-125`、`:655-679`
11. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:588-598`、`:656-657`
12. `frameworks/native/libs/gui/LayerState.cpp:1058-1099`
13. `frameworks/native/services/surfaceflinger/Layer.cpp:899-949`
14. `frameworks/native/services/surfaceflinger/DisplayHardware/HWC2.cpp:832-847`
15. `frameworks/native/services/surfaceflinger/DisplayHardware/AidlComposerHal.cpp:950-961`

## 5. 关键机制说明

跨进程共享依赖文件描述符的复制与内核对象的引用。文件描述符只在所属进程内有意义，把整数 42 发给另一个进程，接收方看到的 42 可能指向完全不同的对象。Binder 传递 fd 时，由内核在接收进程安装一个新的 fd，指向同一个内核对象。GraphicBuffer 的序列化建立在这一点上。

下图展示一次 Transaction 提交中，GraphicBuffer 从应用进程到 SurfaceFlinger 进程的传递过程。

![](Android显示系统6_-_GraphicBuffer_与_Gralloc_的内存归属与跨进程共享_img_03.png)

1. flatten 把 13 个描述字写入缓冲区，其中 buf[10] 与 buf[11] 记录 fd 数量与整数数量，随后把 handle 的 fd 与 int 分别复制到 fds 数组与描述字之后（`GraphicBuffer.cpp:471-491`）。
2. Parcel 调用 writeDupFileDescriptor 复制每个 fd（`Parcel.cpp:1775-1786`），再以 BINDER_TYPE_FD 对象写入 Parcel（`Parcel.cpp:1759-1766`）。复制发生在发送进程，Parcel 持有副本，发送方可以安全关闭自己的 fd。
3. Binder 驱动在接收进程中安装新的文件描述符。接收方通过 readFileDescriptor 取得它，Flattenable 读取路径再用 F_DUPFD_CLOEXEC 复制一次（`Parcel.cpp:2803-2814`），让 Parcel 与 unflatten 各自持有独立的 fd。
4. unflatten 用 native_handle_create 重建 handle，把 fd 与 int 复制进去（`GraphicBuffer.cpp:570-581`），设置 mOwner 为 ownHandle，然后调用 mapper 的 importBuffer（`GraphicBuffer.cpp:595-600`）。临时 handle 随后关闭并释放（`GraphicBuffer.cpp:612-614`）。
5. importBuffer 由接收进程内的 mapper 库执行（`GraphicBufferMapper.cpp:96-120`），返回的 imported handle 属于接收进程。SurfaceFlinger 后续的 lock、GPU 上传与 HWC 提交都使用这个 handle。
6. 像素内存的生命周期由内核对象决定。DMA-BUF 对象带有引用计数，每个进程持有的 fd 与每次 import 都是一份引用。某个进程关闭 fd 只减少引用，所有引用都释放后内核才回收物理页面。GraphicBuffer 析构时按 mOwner 选择释放路径，ownHandle 走 mapper 的 freeBuffer，ownData 走 GraphicBufferAllocator::free（`GraphicBuffer.cpp:166-186`）。
7. 映射是另一层独立关系。fd 只表示引用，不表示地址。mapper 的 lock 把 DMA-BUF 映射进调用进程的地址空间，返回的指针只在当前进程有效（`GraphicBuffer.cpp:400-406`）。两个进程可以对同一个 DMA-BUF 建立不同虚拟地址的映射，读写落到同一批物理页面。

这套机制解释了为什么像素不需要复制。应用写入的是应用进程虚拟地址对应的物理页面，SurfaceFlinger 通过自己的映射读取同一批页面，显示控制器通过 Composer HAL 持有的 handle 扫描同一批页面。三方共享的是内核对象，不是对象里的数据副本。

本章引用的源码：

1. `frameworks/native/libs/ui/GraphicBuffer.cpp:464-501`（flatten）
2. `frameworks/native/libs/ui/GraphicBuffer.cpp:503-631`（unflatten、import、释放临时 handle）
3. `frameworks/native/libs/binder/Parcel.cpp:1759-1766`（BINDER_TYPE_FD）
4. `frameworks/native/libs/binder/Parcel.cpp:1775-1786`（writeDupFileDescriptor）
5. `frameworks/native/libs/binder/Parcel.cpp:1887-1931`（Flattenable 写入与 fd 复制）
6. `frameworks/native/libs/binder/Parcel.cpp:2776-2824`（Flattenable 读取与 fd 复制，含 `:2803-2814` 的 F_DUPFD_CLOEXEC）
7. `frameworks/native/libs/ui/GraphicBuffer.cpp:166-186`（析构与 free_handle）
8. `frameworks/native/libs/ui/GraphicBufferMapper.cpp:96-120`（接收进程 import）

## 6. 调用流

一帧画面从应用到显示要经过三个阶段。分配与取用发生在应用进程，提交事务跨越 Binder 进入 SurfaceFlinger，合成与显示再由 SurfaceFlinger 交给 Composer HAL。

### 6.1 分配与取用

应用渲染线程调用 dequeueBuffer 时，如果空闲槽位里没有可用缓冲，BufferQueue 会创建一个新的 GraphicBuffer。分配完成后，生产端通过 requestBuffer 拿到这个缓冲并锁定它。

![image](Android显示系统6_-_GraphicBuffer_与_Gralloc_的内存归属与跨进程共享_img_04.png)

image
1. `BufferQueueProducer::dequeueBuffer` 找到空闲槽位后，用宽高、格式、层数与 usage 构造 GraphicBuffer（`BufferQueueProducer.cpp:655-679`）。
2. GraphicBuffer 的构造函数调用 GraphicBufferAllocator::allocate（`GraphicBuffer.cpp:144-164`；另一条构造路径 initWithSize 在 `:241-263`）。GraphicBufferAllocator 再把请求转给 Gralloc5Allocator（`GraphicBufferAllocator.cpp:140`）。
3. Gralloc5Allocator 把请求转换成 BufferDescriptorInfo，调用 IAllocator.allocate2（`Gralloc5.cpp:252-269`）。这一步跨 Binder 进入 vendor 分配服务。
4. vendor 服务分配内存，返回 AllocationResult。AIDL 定义里，结果包含 stride 与 NativeHandle 数组（`AllocationResult.aidl:27-34`），NativeHandle 由 ParcelFileDescriptor 数组与整数数组组成（`NativeHandle.aidl:37-38`）。
5. 回到应用进程，Gralloc5Allocator 用返回的 handle 调用 mapper 的 importBuffer，得到 imported handle（`Gralloc5.cpp:290-295`）。随后 GraphicBuffer 记录 transport 大小（`GraphicBuffer.cpp:153`、`:251`）。
6. dequeueBuffer 把 GraphicBuffer 存入槽位（`BufferQueueProducer.cpp:686-688`），requestBuffer 把它返回给生产端（`BufferQueueProducer.cpp:122-124`）。如果生产端与 BufferQueue 分处两个进程，这一步会经过 BpGraphicBufferProducer 的 Binder 调用，reply 里写入的仍是扁平化的 GraphicBuffer（`IGraphicBufferProducer.cpp:97-116`、`:1101-1111`）。
7. 应用调用 lock 时，GraphicBuffer::lockAsync 把 handle 与 usage 交给 mapper，mapper 完成映射并返回 CPU 地址（`GraphicBuffer.cpp:400-406`）。

### 6.2 提交事务

渲染完成后，应用把缓冲交回 BufferQueue，BLASTBufferQueue 取到这一帧，把它放进 Transaction 发给 SurfaceFlinger。

> acquire fence（获取栅栏）：随缓冲一起提交的同步对象，消费者等待它发出信号后才读取缓冲内容。

![](Android显示系统6_-_GraphicBuffer_与_Gralloc_的内存归属与跨进程共享_img_05.png)

1. 渲染线程调用 queueBuffer 后，BLASTBufferQueue 的 onFrameAvailable 被触发，它在 acquireNextBufferLocked 里通过消费者接口取到 BufferItem（`BLASTBufferQueue.cpp:556-598`）。
2. BLASTBufferQueue 取出 BufferItem 里的 `sp<GraphicBuffer>`，调用 Transaction::setBuffer 记录缓冲与 acquire fence（`BLASTBufferQueue.cpp:656-657`）。
3. Transaction::apply 调用 ISurfaceComposer::setTransactionState（`SurfaceComposerClient.cpp:1201-1203`）。这一步跨 Binder，进入 SurfaceFlinger 进程。
4. BufferData::writeToParcel 把 GraphicBuffer 写入 Parcel（`LayerState.cpp:1061-1063`）。写入过程调用 flatten，像素不进入 Parcel，只有描述字段与 fd 进入。
5. SurfaceFlinger 的 BufferData::readFromParcel 创建空的 GraphicBuffer 并读入内容（`LayerState.cpp:1089-1099`）。GraphicBuffer::unflatten 重建 native_handle 并调用 mapper 导入（`GraphicBuffer.cpp:597-615`）。
6. SurfaceFlinger::setTransactionState 处理事务，最终调用 Layer::setBuffer 保存当前缓冲（`SurfaceFlinger.cpp:5786-5787`、`Layer.cpp:899-949`）。

### 6.3 合成与显示

SurfaceFlinger 合成时把缓冲交给 HWC。HWC 客户端从 GraphicBuffer 里取出 native handle，经 AIDL 传给 Composer HAL。

![](Android显示系统6_-_GraphicBuffer_与_Gralloc_的内存归属与跨进程共享_img_06.png)

1. CompositionEngine 的 OutputLayer 从 Layer 取到当前缓冲与 acquire fence，调用 HWC2::Layer::setBuffer（`OutputLayer.cpp:863`）。
2. HWC2::Layer::setBuffer 复制 fence，调用 ComposerHal 的 setLayerBuffer（`HWC2.cpp:832-847`）。
3. AidlComposer::setLayerBuffer 从 GraphicBuffer 取出 native handle（`AidlComposerHal.cpp:950-955`），把 handle 与 fence 写入 Composer 的 AIDL 调用（`:960-961`）。
4. Composer HAL 在自己的进程导入 handle，显示控制器读取同一批物理页面。像素在整个链路上没有发生进程间拷贝。

本章引用的源码：

1. `frameworks/native/libs/gui/BufferQueueProducer.cpp:655-679`（dequeueBuffer 分配）
2. `frameworks/native/libs/gui/BufferQueueProducer.cpp:686-688`（槽位保存 GraphicBuffer）、`:122-124`（requestBuffer 返回）
3. `frameworks/native/libs/ui/GraphicBuffer.cpp:144-164`、`:241-263`（构造与 initWithSize）
4. `frameworks/native/libs/ui/GraphicBufferAllocator.cpp:140`（转给具体分配器）
5. `frameworks/native/libs/ui/Gralloc5.cpp:252-295`（allocate2 与 import）
6. `hardware/interfaces/graphics/allocator/aidl/android/hardware/graphics/allocator/AllocationResult.aidl:27-34`
7. `hardware/interfaces/common/aidl/aidl_api/android.hardware.common/current/android/hardware/common/NativeHandle.aidl:37-38`
8. `frameworks/native/libs/gui/IGraphicBufferProducer.cpp:97-116`、`:1101-1111`（Binder 分支的 GraphicBuffer 读写）
9. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:556-598`、`:656-657`
10. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1201-1203`
11. `frameworks/native/libs/gui/LayerState.cpp:1061-1063`、`:1089-1099`
12. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5786-5787`、`frameworks/native/services/surfaceflinger/Layer.cpp:899-949`
13. `frameworks/native/services/surfaceflinger/CompositionEngine/src/OutputLayer.cpp:863`
14. `frameworks/native/services/surfaceflinger/DisplayHardware/HWC2.cpp:832-847`
15. `frameworks/native/services/surfaceflinger/DisplayHardware/AidlComposerHal.cpp:950-961`

## 7. 总结

像素数据存放在 gralloc 分配的内存里。在现代 Android 设备上，这块内存通常由 DMA-BUF 堆或 vendor 分配器提供，由内核对象管理，通过文件描述符引用。GraphicBuffer 对象只保存尺寸、格式、usage 与 handle，handle 里的 fd 指向这块内存。BufferQueue 的槽位持有 GraphicBuffer 的强指针，应用进程与 SurfaceFlinger 进程各自持有一份 GraphicBuffer 对象，像素只有一份。

跨进程共享依赖三层机制，三层共同实现零拷贝共享：

第一层是 fd 的内核语义，fd 是内核对象的引用，Binder 在接收进程安装新的 fd，指向同一个对象。

第二层是序列化协议，GraphicBuffer 只传描述与 fd，不传像素。

第三层是 mapper 的进程内导入与映射，每个进程用本地 mapper 库 import handle，lock 时建立自己的虚拟地址映射。

> 零拷贝（zero-copy）：像素只在生产者写入一次，后续进程通过内存映射读取同一批物理页面，传输阶段不再复制整块数据。

这套设计把硬件差异留给 gralloc HAL，把进程差异留给 mapper，把传输问题留给 Binder 的 fd 复制。框架层只需要维护描述信息与引用关系，不需要理解显存的物理排布。

仍待验证的问题有三项。第一，不同设备的 gralloc 实现可能使用 DMA-BUF 之外的内存类型，本文描述的是 AOSP 参考实现与主流做法。第二，native_handle 中 fd 与整数的具体数量与含义由 vendor 定义，本文只说明通用结构。第三，Binder 驱动复制 fd 的内核实现不在当前 AOSP 源码树内，本文的用户态证据来自 Parcel 与 native_handle 的处理流程。

本章引用的源码：

1. `frameworks/native/libs/ui/include/ui/GraphicBuffer.h:271-278`
2. `frameworks/native/libs/nativebase/include/nativebase/nativebase.h:87-97`
3. `frameworks/native/libs/ui/GraphicBuffer.cpp:464-501`、`:503-631`
4. `frameworks/native/libs/binder/Parcel.cpp:1759-1786`、`:1887-1931`、`:2776-2824`
5. `frameworks/native/libs/ui/Gralloc5.cpp:92-116`、`:252-295`
6. `frameworks/native/libs/ui/GraphicBufferMapper.cpp:96-120`
