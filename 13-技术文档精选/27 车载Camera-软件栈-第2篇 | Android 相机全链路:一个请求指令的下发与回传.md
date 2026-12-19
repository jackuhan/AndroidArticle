https://mp.weixin.qq.com/s/vbNH1N9i8a74eJMPJR6Lxw

> **导读**：新系列第 2 篇。第 1 篇给了 Android 栈的整体架构，这一篇沿一次真实请求把它走透——从 Camera2 的一行 `capture()`，经 Binder 到 native 的 CameraService、再经 AIDL 到厂商 HAL，帧又怎么原路回来。讲清两条链路（控制流下行 / 数据流上行）、两套 AIDL（框架 AIDL vs HAL AIDL）、以及跨三进程的完整时序。全篇以 Android 官方文档为准，锚 Android 16 / AAOS 16。

#

> **阅读前提**
>
> - **系列内**：本篇承接《车载Camera·软件栈》第1篇《总览》——第1篇 给出了 Android 栈的整体架构（Camera2 → CameraService → CameraProvider → HAL），本篇深入其中，沿一次真实请求，逐层展开每一层的真实接口、数据结构与时序。未读过第1篇也可阅读，但建议先浏览那张四层架构图。
>
> - **系列外**：需要一点 **Binder**（Android 的跨进程调用机制）与 **AIDL / HIDL**（描述跨进程接口的接口定义语言）的概念。不熟悉也不影响阅读——遇到时按"跨进程调用一个远程方法"理解即可。

你在车机上点开相机 App，预览几乎瞬间铺满屏幕。若此时截取 logcat，会看到 cameraserver、camera provider 几个进程接连打印日志——这一帧，是跨过**三个进程**、两道 **AIDL** 接口边界才到你眼前的：应用进程、系统的 cameraserver、厂商的 camera provider。请求向下逐层传递，图像数据再向上回传。

第1篇 给出了整体架构：App → Camera2 → CameraService → CameraProvider → HAL。本篇不再停留在框图，而是沿一次请求走完全程——逐一辨明每一层的真实接口、数据结构与时序。

**一个问题**：读完，你能自己**追踪一次相机请求的全程**——从 Camera2 的一行 `capture()`，到帧数据回到 `onCaptureCompleted()`，中间经过哪些进程、哪些接口、哪些回调。

> 本篇所有类名、接口、方法均以 Android 官方文档（source.android.com/docs/core/camera、developer.android.com）为准，锚定当前稳定的 **Android 16 / AAOS 16**。

***

## 一、Camera 的两条链路：控制流下行、数据流上行

这条链路上有两股流向，方向相反、载荷也不同，最容易被当成一条，先分开看：

- **控制流（下行）**：由应用层发起——请求一帧、并指定参数。这条链路是**方法调用**，逐层向下传递：经 Binder 到 CameraService，再经 AIDL 到 HAL。承载的是**请求与参数**，数据量很小。

- **数据流（上行）**：真正的像素数据**并不沿**控制流的回调链原路返回。它由 `Surface`（底层是 BufferQueue 生产者-消费者队列）承载，buffer 是 gralloc / dma-buf 内存，由 HAL 填好后**直接抵达应用层注册的输出目标**。回到应用层 `onCaptureCompleted()` 的，只是这一帧的**元数据**（曝光、对焦、时间戳……），而非像素数据。

**记住这条分界：控制流传"请求"，数据流传"buffer"；元数据随控制流回、像素数据随数据流回。** 后文每一层，都对照这两条链路来看。

***

## 二、应用层：Camera2 的一次会话生命周期

应用层直接面对的是 `android.hardware.camera2`——**纯 Java，运行在应用自身进程内**。它的四个核心类，对应一次会话的四步：

- \*\*`CameraManager`\*\*：相机的总入口。经 `getSystemService(CAMERA_SERVICE)` 取得，用于枚举相机（`cameraIdList`）与打开相机（`openCamera`）。

- \*\*`CameraDevice`\*\*：一台已打开的相机。由它才能创建会话与请求。

- **`CameraCaptureSession`**：一次会话。它绑定一组**输出目标**（`Surface`）——例如车机上同时要预览与录像，便是一路 `Surface` 接预览、一路接录像编码器；此后所有请求都在该会话内提交。

- \*\*`CaptureRequest`\*\*：一个请求。它 = **一组参数（settings）+ 一组输出目标（targets）**，描述"这一帧如何拍摄、送往何处"。

这些参数与结果，底层是同一种结构：\*\*`CameraMetadata`\*\*——一张以 tag 为键的表（如 `CONTROL_AE_MODE`、`SENSOR_EXPOSURE_TIME`）。`CaptureRequest`、`CaptureResult`、`CameraCharacteristics` 都是它的具体形态。\*\*理解了"相机的一切配置与回报都是一张 metadata 表"，就掌握了 Camera2 的一半。\*\*

一段最小代码（Kotlin，省略错误处理与线程细节）：

```
// 1. 打开相机val manager = context.getSystemService(Context.CAMERA_SERVICE) as CameraManagermanager.openCamera(cameraId, object : CameraDevice.StateCallback() {    override fun onOpened(device: CameraDevice) {        // 2. 创建会话：将输出目标（预览 Surface）交给相机        val output = OutputConfiguration(previewSurface)        val config = SessionConfiguration(            SessionConfiguration.SESSION_REGULAR, listOf(output), executor,            object : CameraCaptureSession.StateCallback() {                override fun onConfigured(session: CameraCaptureSession) {                    // 3. 构建请求：模板 + 指定目标                    val req = device.createCaptureRequest(CameraDevice.TEMPLATE_PREVIEW)                    req.addTarget(previewSurface)                    // 4. 提交：预览为"重复请求"                    session.setRepeatingRequest(req.build(), captureCallback, handler)                }                override fun onConfigureFailed(s: CameraCaptureSession) {}            })        device.createCaptureSession(config)    }    override fun onDisconnected(d: CameraDevice) {}    override fun onError(d: CameraDevice, error: Int) {}}, handler)
```

（`SessionConfiguration` 收 `Executor`、`setRepeatingRequest` 收 `Handler`，都是官方合法重载，用于指定回调所在线程，此处不展开线程细节。）

提交分两种，不可混用：

- **`setRepeatingRequest`**：连续重复同一请求，直至 `stopRepeating()`。用于**预览、录像**，优先级低（会被单次请求打断）。

- **`capture`**：单帧一次。用于**拍照、抓拍**，优先级高。

结果经 `CameraCaptureSession.CaptureCallback` 回传：`onCaptureStarted(…, timestamp, frameNumber)` 于开始曝光时回，`onCaptureCompleted(session, request, TotalCaptureResult)` 于一帧完成时回。需注意：`TotalCaptureResult` 中是元数据（如 `result.get(CaptureResult.SENSOR_EXPOSURE_TIME)`），**像素数据不在其中**——它异步送往注册的 `Surface`（例如 `ImageReader.OnImageAvailableListener`）。这正对应第一节所述"元数据随控制流回、像素数据随数据流回"。

**应用层一句话：`CameraManager` 打开设备 → `CameraCaptureSession` 绑定输出 → `CaptureRequest` 提交参数与目标 → `CaptureCallback` 接收元数据；像素数据经 `Surface` 另一条链路回传。**

***

## 三、服务层：CameraService 与框架 AIDL

应用层的 Camera2 调用不会直接操作硬件。`CameraManager.openCamera()` 一步，实际会**跨进程**落到系统 **cameraserver 进程**中的 **CameraService**。

**CameraService 是 native C++ 服务**（源码位于 `frameworks/av/services/camera/libcameraservice/CameraService.cpp`），运行在 cameraserver 进程；应用层的 Camera2 是它的 Java 客户端。两者经 Binder 与一套**框架 AIDL** 通信，接口位于 `frameworks/av/camera/aidl/android/hardware`：

- \*\*`ICameraService`\*\*：相机服务主接口——枚举、打开设备。`openCamera` 落到这里，换回一个已打开设备的句柄。

- \*\*`ICameraDeviceUser`\*\*：那个"已打开设备"的句柄。应用层提交请求经它的 `submitRequest / submitRequestList`。

- \*\*`ICameraDeviceCallbacks`\*\*：设备回调给应用层框架——`onResultReceived`（结果元数据）、`onCaptureStarted`、`onDeviceError`。

- \*\*`ICameraServiceListener`\*\*：相机可用性回调（哪台相机上线 / 下线）。

为什么需要一个独立的系统进程来集中管理？因为**相机是受限的共享硬件**。车机上要用相机的应用不止一个——相机 App、视频通话、行车记录等，它们可能各用不同的摄像头，也可能先后争用同一颗。而在 Android 的模型里，一颗相机同一时刻通常只有一个 client 能独占（到 AAOS 才放开多 client 共享）；多颗相机又共用 ISP、带宽，无法无限并发打开。于是"谁能打开哪颗、多个 client 要同一颗时谁优先、并发开多颗受多少约束"，都需要一个统一的管理者集中裁决——这正是 cameraserver 的职责。（多 client 抢同一颗相机的仲裁规则，以及"Camera has been disconnected"的成因，是第4篇的主题，此处先记住它是集中管理者。）

**框架 AIDL 是 Android 框架内部的接口（应用层 ↔ 服务层），与 HAL 层的 HAL AIDL 并非一回事——这是初学最易混淆之处。**

***

## 四、HAL 层：CameraProvider 与 HAL AIDL

请求进入 CameraService 后，还需再跨一道进程边界才抵达厂商代码。CameraService 内部以 **`Camera3Device`** 抽象一台 HAL3 设备、以一个 **`RequestThread`** 将请求持续泵送至 HAL；而 HAL 并不与 CameraService 同进程，中间隔着 **CameraProvider**——Android 8.0 Treble 之后独立出来的厂商进程，经 **`ICameraProvider`** 枚举设备、管理状态。

真正的 HAL 接口位于 `hardware/interfaces/camera`，即**第二套 AIDL**：

- \*\*`ICameraDevice`\*\*：相机设备接口，`open` 出一个会话。

- **`ICameraDeviceSession`**：活动会话接口——**请求下行的核心**。

- \*\*`ICameraDeviceCallback`\*\*：HAL 回结果给框架的回调。

下面出现的 `configureStreams()`、`processCaptureRequest()`、`processCaptureResult()` 等，都是上述接口上的**方法**——框架跨进程调用它们，就完成了请求的下行与结果的回传。一次请求在这一层的真实时序（官方 HAL Subsystem 文档）：

1. **配置流**`ICameraDeviceSession::configureStreams`：将要使用的输入 / 输出流一次性告知 HAL。

2. **取默认参数**`constructDefaultRequestSettings`：取得一份模板设置。

3. **提交请求**`processCaptureRequest`：框架将请求（元数据 + 目标流）交给 HAL。**关键约束：HAL 必须阻塞该调用的返回，直至它准备好接收下一个请求**——这是相机流水线的节流阀。

4. **快门通知**`ICameraDeviceCallback::notify`：曝光真正开始时，HAL 发出一个 SHUTTER 消息，携带 frame number 与曝光起始时间戳。

5. **回传结果**`ICameraDeviceCallback::processCaptureResult`：经流水线延迟后，HAL 按**提交顺序（FIFO）**回传完成的帧；一帧的元数据可**分多次**回传（partial result），使应用层更早取得部分结果。

这里有一个容易忽略的模型：**多个请求可同时在途**（in-flight），具体数量取决于 HAL 的 **pipeline depth**。框架一边提交新请求、一边等待旧结果回传，吞吐才得以提升；但结果严格 FIFO，且同一请求所有输出的时间戳必须一致。**这正是相机采用流水线、而非一问一答的原因。**

版本敏感点（车载长期跨版本并存，务必分清）：

- HAL 接口在 **Android 8.0 – 12 使用 HIDL**（接口带版本号，如 `ICameraDeviceSession@3.2`）；**Android 13 起改用 AIDL**（包 `android.hardware.camera.device`，接口名相同、去掉版本号）。**Android 13 之后新增的相机特性仅在 AIDL 提供。**（这里易混：Android 11 起 HAL **通用**已支持用 AIDL 编写，但**相机 HAL** 直到 Android 13 才迁移——"HAL 能用 AIDL"与"相机 HAL 用 AIDL"是两个版本节点。）

- CameraService ↔ HAL 这道边界被视为**安全边界**：跨越它的参数 HAL 必须校验——因为 HAL 的权限与资源访问范围与 CameraService 不同。

**边界即在此处：`ICameraDeviceSession` 再往下，是厂商各自的 HAL 实现。在高通平台上，它就是 CamX-CHI（UseCase / Pipeline / Node）——那是第6篇的主题，本篇到接口为止。**

***

## 五、数据流：图像 buffer 的回传路径

控制流已经讲完，再看那条数据量更大的链路——像素数据。它自始至终**不经过** cameraserver 的回调链，而是经内存 buffer 回传：

- 应用层创建会话时交出的每个 `Surface`，底层是一条 **BufferQueue**（生产者-消费者队列），buffer 是 **gralloc / dma-buf** 分配的图形内存。

- HAL 将一帧填入 buffer，经 BufferQueue **直接送达消费者**（预览的 `SurfaceView`、录像的编码器、`ImageReader` 等），中途不复制到应用层的回调中。

buffer 从何而来、何时到达，Android 演进过一次：

- **旧模型**：框架在每个请求进入 HAL 时，预先塞满 N 块 buffer（N = pipeline depth）。HAL 可能长期握着 8 套 buffer，实际只用 2 套，白白占用内存。

- **新模型（Android 10 起，可选）**：请求**不携带 buffer** 下行，改由 HAL **按需拉取**——`ICameraDeviceCallback::requestStreamBuffers()` 一次 IPC 从多个流取 buffer，多余的经 `returnStreamBuffers()` 退回；框架在重新配置流前，经 `ICameraDeviceSession::signalStreamFlush()` 令 HAL 排空。官方称此举可节省"数百 MB 级"内存。

> 注意版本节点：**buffer 按需拉取自 Android 10 起**（当时随 HIDL `ICameraDevice@3.5`），不要与"HAL 接口自 Android 13 转 AIDL"混为一谈——这是两件事、两个版本节点。

这条数据流，正是上一个系列《技术全栈》第7篇所讲 zero-copy / buffer 分发在"软件栈这一侧"的对应：**同一块 buffer，如何在采集端与多个消费端之间零拷贝地传递。** 那一篇从数据流讲、本篇从软件接口讲，两面拼合方为全貌。

**一句话：控制流回传的是元数据，像素数据经 BufferQueue / gralloc 直达消费端；Android 10 起 HAL 还可按需拉取 buffer，以节省内存。**

***

## 六、全链路时序：一次请求的完整往返

四步跨三进程，连起来即一次预览帧的全程：

1. 应用层：`session.setRepeatingRequest(request)` —（框架 AIDL：`ICameraDeviceUser.submitRequest`）→

2. cameraserver：`CameraService` / `Camera3Device` 收下，`RequestThread` —（HAL AIDL：`ICameraDeviceSession.processCaptureRequest`）→

3. provider / HAL：厂商 HAL 配置流水线、驱动硬件曝光，`notify(SHUTTER)` 通知快门 →

4. 帧填入 buffer，**经 BufferQueue 直达应用层的 Surface**；同时 HAL `processCaptureResult` 将元数据 —（原路回传）→ cameraserver —→ 应用层的 `onCaptureCompleted(TotalCaptureResult)`。

预览即这套动作每秒重复数十次；拍照则是在重复流中插入一个高优先级的 `capture()`。

至于 **CameraX**：它是 Jetpack 对 Camera2 的上层封装，为应用层减少样板代码，但**底层仍是这一整套**——同样的 CameraService、同样的两套 AIDL、同样的 HAL。理解了 Camera2 这条链路，CameraX 不过是一个更简便的入口。

***

## 小结：三个要点

**第一，一次相机请求跨三进程、两套 AIDL。** 应用进程的 Camera2（Java）—框架 AIDL→ cameraserver 的 CameraService（native）—HAL AIDL→ provider 的厂商 HAL。两套 AIDL 并非一回事，是初学最易混淆之处。

**第二，控制流与数据流分开走。** 请求与元数据经 Binder / AIDL 的调用与回调链；像素数据经 `Surface` / BufferQueue / gralloc，由 HAL 直接送达消费端。回到 `onCaptureCompleted` 的是元数据，而非像素数据。

**第三，相机是流水线，而非一问一答。** 多请求在途、结果 FIFO、`processCaptureRequest` 阻塞节流、partial result 提前回传——这套模型决定了相机的吞吐与时延。

本篇是 Android 栈的全程追踪。\*\*下一篇（第3篇《Camera2 深入》）\*\*往应用层再钻一层：相机的能力分级、流组合、多摄、ZSL，以及车载才用得上的多 client 共享与早访问。

***

如果觉得有帮助，欢迎点赞、在看、转发三连。

> 这是《车载Camera·软件栈》系列第 2 篇。如果你在做车载摄像头、Android / QNX 相机开发，欢迎关注追更。

***

**系列导航**：《车载Camera·软件栈》讲应用层如何拿到摄像头画面、软件栈如何分层；另一个系列《车载Camera·技术全栈》讲一帧数据怎么流（硬件 → 驱动 → 框架 → 跨 VM 共享）。公众号点「合集」看全部。
