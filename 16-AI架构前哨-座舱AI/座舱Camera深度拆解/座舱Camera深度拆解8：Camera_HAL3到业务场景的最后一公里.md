原文地址：https://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247486637&idx=1&sn=a177bdd6ae2c06d3bb00167be8dac366&chksm=f5ba0e2dcbe0cc92e1d32ba4faca325f945e787a47b0535adbddf77d2d8cb2532b5bd6cd91ac

# 座舱Camera深度拆解8：Camera HAL3到业务场景的最后一公里

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-06-24 20:41

![封面图](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_11.jpg)


> 📷 系列导航 ｜ 本文是「座舱Camera深度拆解」系列第8篇/共10篇

> 🎯 上一篇拆了 8 路并发的资源仲裁，硬件那点资源怎么分。这一篇往上走一层，看 Framework 怎么把这些硬件能力包装成用户真正用到的功能。

---

前面七篇拆的全是硬件侧，sensor、MIPI、ISP、QCX 架构、资源仲裁。但用户从来不关心这些，他看到的是行车记录仪的画面、环视的鸟瞰图、熄火后的哨兵录像、行驶中拍出来的车灯拖尾。

从底层 QCX 硬件到这些业务功能之间，隔着一层翻译，Camera HAL3 加 Camera Provider。这一层干的事，是把应用一句「我要一路 1080p 30fps 的录像流」翻译成具体的硬件 Pipeline 配置。这一篇就拆这最后一公里。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_01.png)

## Camera2 到 HAL3 到 Provider，三层翻译

整条链路分三层，各管各的事，边界很清楚。

最上面是 Camera2 API，应用只做声明式的描述，「我要什么样的输出流」，完全不碰硬件细节。中间 CameraService 是 system_server 里的原生服务，管权限校验、设备枚举、Request 排队、结果分发。最下面是 Camera Provider，一个独立的 vendor 进程，内部跑高通的 CamX-CHI 框架，把抽象的 HAL3 请求翻译成具体的硬件 Pipeline。

| 层 | 进程 | 职责 | 关心硬件吗 |
| --- | --- | --- | --- |
| Camera2 API | 应用进程 | 声明式描述需求 | 不关心 |
| CameraService | system_server | 权限、设备管理、Request 排队、结果分发 | 不关心 |
| Provider + CamX | vendor 独立进程 | 把抽象请求翻译成硬件 Pipeline | 全权负责 |

一个 CaptureRequest 走完全程，是应用发请求，经 Camera2 过 Binder 到 CameraService，再经 HIDL/AIDL 跨进程到 Provider，CamX 翻译成 CHI 节点图，配到 QCX Pipeline，ISP 处理完写 Buffer，再一路 callback 回去。端到端的延迟，不含曝光时间，控制在十几到几十毫秒量级。

> **反直觉**：这层翻译看着是性能损耗，其实是解耦的关键。Provider 里的 CHI-CDK 是高通开放给 OEM 的二次开发层，OEM 在这写 UseCase 的 XML，把 DVR、AVM、哨兵、流光各自的 Pipeline 拓扑用声明式配置定义出来。这么一来，「场景定义」从代码里抽到了配置里，产品迭代的速度不再被底层驱动的开发周期卡住。换硬件代际，上层业务代码可以零改动。

CameraService 的 Request 队列是带优先级的。预览请求进低优先级的 repeating 队列，拍照请求进高优先级的单次队列插队执行。队列深度一般设在十几的量级，满了 CameraService 会反压通知应用降速。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_02.png)

## CameraServer 进程内部，一帧请求怎么流转

上面把 CameraService 当黑盒，这一节拆开它。现代 Android 里它是个独立进程 cameraserver，内部不是一个对象，是一组各管一段的组件。

最外层 CameraService 是 binder 服务，管全局，发现 Provider、枚举设备、按 cameraId 分发 open。每个应用 open 一个相机，CameraService 建一个 CameraDeviceClient，这是这个应用的 CameraDevice 在服务端的对端，往上经 binder 接应用的 ICameraDeviceUser 调用、往回经 ICameraDeviceCallbacks 推结果。

CameraDeviceClient 底下挂一个 Camera3Device，这才是真正干活的核心，里面又分几块，各管一段。

| 组件 | 职责 |
| --- | --- |
| RequestThread | 一根专门线程，把请求排队、按帧持续喂 HAL 的 process_capture_request |
| InFlightRequestMap | 记着所有提交了还没回来的请求，按 frame_number 索引 |
| Camera3OutputStream | 每路输出流一个，管这路 Buffer 队列、跟 BufferQueue/Surface 对接 |
| ResultProcessor | 收 HAL 回调，组装 metadata 和 Buffer、按 frame_number 对上在途请求，再推回应用 |
| HalInterface | 把以上翻译成对 Provider 的 HIDL/AIDL 调用 |

> **反直觉**：cameraserver 单拎成一个进程，不是为了模块好看，是为了隔离和权限。相机是隐私敏感设备，要是塞进 system_server，一崩就拖垮整个系统服务，权限边界也糊成一团。独立进程让它崩了能单独重启，SELinux 策略还能精确限定它只碰相机相关的设备节点，碰不了别的。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_03.png)

## HAL 与 camera 的实现，接口到底长什么样

上面三层是逻辑分工，这一节落到实现，看这层翻译具体靠哪些接口，camera 在内核里又是怎么落地的。

先看 HAL 这层 Provider 要实现的那张契约，再看底下 camera 在内核里的真身，最后把一次请求从接口到内核的编排串起来。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_04.png)

### HAL3 接口，Provider 要实现的契约

HAL3 对 Provider 的要求，浓缩成两组函数。一组是 camera_module 级的，枚举有几个相机、查每个相机的能力、打开某一个。另一组是 camera3_device_ops，单个相机打开后真正干活的接口。

camera3_device_ops 里关键的几个，下面这张表对一下职责。

| 接口 | 干什么 | 时机 |
| --- | --- | --- |
| initialize | 注册结果回调 | 打开相机后一次 |
| configure_streams | 配置输出流组合，HAL 回填每路 Buffer 数和实际格式 | 每次切流组合 |
| construct_default_request_settings | 给预览/录像/拍照各一套默认参数模板 | 按需 |
| process_capture_request | 提交一个捕获请求 | 每帧 |
| flush | 紧急清空在途请求 | 切换/关闭时 |

数据回来走的是回调，不是返回值。HAL 处理完一帧，调 process_capture_result 把这帧的 Buffer 和 metadata 推回 CameraService；曝光开始、出错这些事件走 notify，带 SHUTTER 时间戳或者 ERROR 类型。

> **反直觉**：process_capture_request 是非阻塞的，提交完立刻返回，一帧的处理是异步的，结果什么时候回来不定。所以 HAL 内部维护一个在途请求队列，每个请求挂一个 frame_number，结果回来时按这个号对上。请求能连续提交、流水线并行处理，这才是相机跑得满帧率的根本。绝不能提交一帧、等一帧、再提交下一帧，那样帧率直接掉一个数量级。

### camera 的内核侧，V4L2 加 Media Controller

Provider 和 CamX 再往下，最终落到内核的 V4L2 框架。整条硬件链路在内核里是一张 Media Controller 拓扑图，每个硬件块是图上一个 subdev 节点。

sensor 是一个 v4l-subdev，CSID 是一个 subdev，IFE 是一个 subdev，链路末端挂一个 video 节点出 Buffer。CamX 通过 media controller 的 ioctl 把这张拓扑查出来，按 usecase 把需要的 subdev 用 link 连起来，再对每个 subdev 设格式、设分辨率。

取流靠 VIDIOC 那套 ioctl。先 REQBUFS 申请一组 Buffer，dma-buf 模式下这些 Buffer 是 Gralloc 在用户态分配好、以 fd 共享进内核的；STREAMON 开流；之后循环 QBUF 把空 Buffer 入队、DQBUF 把 ISP 填好的 Buffer 出队。每个 DQBUF 出来的 Buffer 带一个内核时间戳，就是上一节音视频同步说的那个对齐基准的来源。

所以 HAL3 的一次 process_capture_request，到内核这层会被 CamX 拆成对多个 subdev 的参数下发，加一组 QBUF。ISP 处理完触发中断，CamX 收到 DQBUF 拿到结果，再组装成 process_capture_result 回调上去。HAL3 概念上的「一帧」，对应内核里一整套 V4L2 操作的编排。这也是为什么换芯片只动 Provider 和驱动、上层业务不动，内核这层的复杂度全被 CamX 兜在了里面。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_05.png)

## 业务一，行车记录仪

DVR 是最基础也最关键的业务，法规盯得最紧。要求前后双录、持续 30fps、1080p、H.265 编码、循环存储。

翻到 HAL3 这层，DVR 的配置是一路 1080p 的 YUV 流直接进编码器，工作模式选持续录制低功耗优先那档，3A 用连续视频 AE 加自动 AWB，对焦关掉走固定焦距，Pipeline 走 sensor 到 IFE 到 IPE 降采样出 NV12，编码走 H.265，码率几 Mbps 量级，Buffer 用三缓冲轮转、dma-buf 零拷贝直传编码器。

DVR 的硬指标是一帧都不能丢。CRM 把它设成仅次于 ADAS 的 P1 优先级。ISP 一旦过载，先降帧的是 P3 的舱内 DMS，DVR 永远保证帧率。

循环录制的实现，是按分钟分段，写满整个存储空间后覆盖最早的文件。碰撞这种紧急事件由 G-sensor 触发，把当前段连同前后各几十秒锁定，标记成不可覆盖。

这里有两个工程上必须抠的细节。

一是热启动。车一上电，DVR 得在几秒内出画面，不然这段录像就是缺的。串行启动，sensor 上电再建 ISP Pipeline，要等好几秒。优化是 Provider 在 CameraService 启动阶段就预加载 DVR 的 UseCase 配置，sensor 上电和 Pipeline 创建并行做，启动时间能压掉一大半。

二是音视频同步。DVR 的音频从车载麦克风走 I2S 进来，视频从 ISP 出来，两条流靠硬件时间戳对齐，封装 MP4 时按 PTS 精确交织。时间戳的精度得压在一帧以内，不然录像的真实性在法规审查时可能被质疑。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_06.png)

## 业务二，哨兵模式

哨兵在熄火后持续盯着车周围。它最敏感的是功耗，整个 Camera 子系统得压在百毫瓦量级，跟正常行驶时几瓦的功耗完全不是一个数量级。

所以 HAL3 的配置策略整个反过来。分辨率降到几百乘几百直接喂运动检测的 NPU 模型，工作模式自定义一个低功耗档，帧率降到个位数大幅砍掉 ISP 和 DDR 的消耗，3A 用手动固定增益避免迭代功耗、AWB 干脆关掉接受偏色，Pipeline 走最小 tile 直出小图，编码用复杂度最低的 H.264 baseline。

一旦运动检测发现异常，Provider 内部做模式升级，从低功耗切到正常模式，唤醒更多 sensor 和 ISP 资源开始高清录制。靠上一篇讲的 UseCase 预创建，这个切换能在几十毫秒量级完成。

哨兵还有个藏得比较深的难题，散热。熄火后没有空调，夏天座舱里能到 70 度。ISP 和 DDR 的结温有上限，所以功耗预算其实不是「能用多少」，是「散热允许多少」。Provider 得盯着热区温度，超阈值就进一步降帧，甚至临时停录。

> **反直觉**：哨兵省功耗，难点不在「跑得多省」，在「醒得多快」。从运动检测触发到高清录制开始，中间隔着 NPU 中断、Provider 收事件、重配模式、sensor 切分辨率、ISP Pipeline 重建，这条唤醒链整体在几百毫秒量级。这个窗口里要是不补帧，录像就断一截，关键证据可能正好丢在这。所以低分辨率流不能停，得一直垫着，直到高清流接上。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_07.png)

## 业务三，流光快门

流光快门是个挺有意思的功能，行驶中拍出车灯拖尾的效果。它要的是长曝光、实时预览、运动补偿三样凑一块。

HAL3 这层的实现是两路同时输出，一路正常曝光的 YUV 走实时预览，一路长曝光的 RAW 出拖尾帧。3A 走手动，对两路给不同的曝光参数。ISP 这边一个 IFE 处理预览的短曝光，同时切一路 RDI 出长曝光的 RAW。最后在 GPU 上做多帧叠加，车灯区域保留长曝光的光轨，背景用短曝光防糊。

真正的技术难点是「双曝光同路」。同一颗 sensor 没法同时输出两种曝光。解法是交替曝光，奇数帧用很短的曝光出预览，偶数帧用长曝光出拖尾，ISP 按帧内的 metadata 区分，路由到不同的 Buffer。HAL3 的 setRepeatingRequest 支持在一个请求列表里放两个不同参数的请求，sensor 交替执行，正好用上。

合成在 GPU 上跑，对齐短曝光帧的锐利背景和长曝光帧的光轨，靠亮度 mask 分离车灯区域，单帧合成的耗时在十几毫秒量级。预览每秒输出十几张合成图，用户能实时看着光绘一点点累积。合成的 Buffer 直接提交给 SurfaceFlinger 显示，不额外拷贝。

流光还有个工程挑战是防抖。长曝光帧对车的震动极其敏感，光靠电子防抖不够。组合方案是光学防抖加裁切余量，sensor 多读一圈像素留出裁切空间，再用 IMU 陀螺仪的数据在 ISP 输出前做实时 warp 校正。IMU 的采样率得足够高才能覆盖发动机和路面那种高频震动。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_08.png)

## Buffer 流转与全链路零拷贝

所有这些业务，共用同一套 Buffer 流转机制。把这套机制看明白，就抓住了「最后一公里」效率优化的核心。

Buffer 由 HAL3 的 BufferManager 管，用基于 dma-buf 的 GraphicBuffer 分配。一块 Buffer 的完整生命周期是这样：Provider 经 Gralloc 分配，打上相机写和编码读的用途标记；ISP 用 DMA 直接写进去，全程不过 CPU；写完 signal 一个 release fence；编码器拿到 acquire fence 后读，读完再 signal；Buffer 回到空闲队列，等着被 ISP 再用。

零拷贝的关键，是这块 Buffer 从分配到最终编码，物理地址自始至终不变。ISP 写进去的，就是编码器读出来的同一块内存，中间没有任何 memcpy。这件事对 8 路并发至关重要，要是每帧都拷一遍，光 Buffer 拷贝就能吃掉 GB/s 量级的 DDR 带宽。

多个消费者要同一帧的时候，比如 DVR、预览、NPU 同时要，做法是把同一块 Buffer 的 fd 共享给多个消费者，配合 acquire fence 保证 ISP 写完了才被读。

fence 这套机制的精髓，是把同步从轮询等待变成事件驱动。ISP 写完 kernel signal 一个 fence，编码器的 poll 立刻返回开始干活。比起传统的 CPU 轮询每次空耗几微秒，fence 的响应延迟压到内核调度的粒度，而且等待期间 CPU 能去干别的。

Buffer 池是启动时按当前 UseCase 一次性预分配的，几路乘每路几块，占几百 MB 量级显存。运行时不再有分配释放的开销。UseCase 切换时做的是 Buffer 重映射，不是释放重分配，切换时间能压下来一截。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_09.png)

## 实战，最后一公里上容易栽的几个地方

理论走完，说点真在 HAL3 这层调会撞到的东西。数值随平台和配置变，这里说位置和思路。

**Surface 配错是新手第一坑。** 应用申请的输出 Surface，格式、尺寸、用途标记要跟 HAL3 支持的流组合严格对上。组合非法，CameraService 直接 configureStreams 失败，错误信息还经常不直观。稳妥做法是先查 StreamConfigurationMap，按设备真正支持的组合来配，别想当然。

**丢帧先分清是 HAL 层还是硬件层。** 业务侧看到掉帧，先看是 CameraService 的队列反压把请求丢了，还是底层 ISP 真过载。前者调队列深度和应用的发送节奏，后者才回到上一篇的调度和带宽问题，两条路别搞混。

**模式切换的 UseCase 必须预创建。** 哨兵唤醒、泊车进环视这种场景切换，要是切的时候才现建 Pipeline，那几十上百毫秒的卡顿用户直接能感知。凡是有实时性要求的切换，对应的 UseCase 都得提前建好挂着，切的时候只做资源绑定。

**fence 泄漏会拖垮整条流水线。** 哪个消费者拿了 Buffer 忘了 signal fence，这块 Buffer 就永远回不到池子，几帧之后池子空了，整条流水线卡死。这种问题偶现、难定位，得靠 Buffer 引用计数的日志和定期的泄漏检查兜。

**时间戳对齐别偷懒。** DVR 的音视频同步、流光的多帧合成、AVM 的多路拼接，全依赖准确的帧时间戳。HAL3 给的 SENSOR_TIMESTAMP 用的是哪个时钟域，跟音频、跟 IMU 是不是同一个基准，这件事不搞清楚，下游对齐全是错的，还特别难查。

## 我的判断

Camera HAL3 的设计哲学，一句话，用声明式 API 屏蔽掉命令式的硬件差异。

应用开发者不需要知道 QCX 有几个 IFE、ISP 怎么时分复用、CRM 怎么调度优先级。他只要声明「我要一路 1080p 30fps 的 YUV 用来录像」，底下整个 HAL3 加 Provider 加 CamX 的栈，负责把这句声明翻译成高效的硬件执行计划。

**这层翻译的价值，是业务代码和硬件代际解耦。** 从这一代 QCX 换到下一代，IFE 从两个变更多，上层 DVR、AVM、哨兵的代码零修改，只更新 Provider 和 CamX 的配置。这件事的分量，在车型生命周期长达七八年、芯片却两三年一换代的车载场景里，怎么强调都不过分。

**声明式的简洁不等于性能损失。** Provider 内部的零拷贝、预创建 Pipeline、fence 同步，保证了应用层感知不到硬件层那场复杂的资源博弈。真正的性能瓶颈，往往不在 HAL 接口本身，在 OEM 把 UseCase XML 配得好不好、Buffer 策略调得精不精。同一套 HAL3，配置质量能差出几倍的效率。

**这套架构，本质上跟数据库的「SQL 加查询优化器」是同构的。** 上层声明意图，下层负责执行计划的优化。好的 Provider 实现就像好的查询优化器，能从一句简洁的声明里推导出最优的硬件执行路径。理解了这个类比，就理解了为什么这层翻译看着多余、实则不可或缺。

| 新概念 | 已有领域 | 同构关键点 |
| --- | --- | --- |
| HAL3 声明式请求 | 数据库 SQL | 描述要什么，不描述怎么做 |
| Provider + CamX | 查询优化器 | 从声明推导最优执行计划 |
| UseCase XML 配置 | 索引 / 执行计划缓存 | 配置质量决定实际性能 |
| 硬件代际解耦 | 存储引擎可替换 | 上层不变，底层可换 |

下一篇进 AI ISP 管线，看神经网络怎么替掉传统 ISP 那二十步手工调参，在端侧做出语义级 HDR 和 AI 降噪。

---

以上，既然看到这里了，觉得有收获的话，点个关注不迷路。这个系列一共 10 篇，我们把座舱 Camera 从传感器一路拆到 AI 推理。

![](座舱Camera深度拆解8：Camera_HAL3到业务场景的最后一公里_img_10.png)