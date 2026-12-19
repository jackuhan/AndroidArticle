https://mp.weixin.qq.com/s/vHygMm9GIelpb2TUOFQi4A

> **导读**：前几篇把 Camera2 的能力和控制拆开讲透了，这一篇把它们接到一个真实车载功能上——**搭一个行车记录仪（DVR）**，而且照 **AAOS 官方 Dashcam 方案**来（Stream / Recording / Trigger 三模块，用 Camera2 取流）。你会看到：DVR 为什么是系统相机、走 Camera2 不走 CameraX；多路流的三路上限；录像怎么无缝分段（`setNextOutputFile`）；以及最容易被想错的一点——**DVR 抓事件不是"拍一张照片"，而是 G-sensor 触发 + preroll 锁存事件前后一段视频**。全篇以官方文档为准，锚 Android 16 / AAOS 16，代码用 Java。

#

> **阅读前提**
>
> - **系列内**：承接第3篇《Camera2 核心》——那篇讲了"怎么问能力、怎么逐帧控制"。本篇把这些接到一个真实功能上。会话骨架、`Surface`、控制流/数据流的分工见第2篇。
>
> - **系列外**：需要 Camera2 的基本会话流程（`openCamera` → `createCaptureSession` → `CaptureRequest`）。

前面我们把 Camera2 的能力和控制拆开讲透了。这一篇搭一个真东西：**行车记录仪（DVR）**，**照 AAOS 官方的 Dashcam 集成方案来**（`source.android.com/docs/automotive/hmi/dashcam`）。官方这套方案本身就是"用 EVS 或 Camera2 取相机"，配置里直接写 `Camera ID="Camera2:1"`；架构分成三个模块：**Stream（取流）、Recording（录制）、Trigger（事件触发）**。

我们就顺着这三块，看 **Camera2 在一个真实车载功能里怎么用、每一步撞什么坑**，并讲清 DVR 抓事件到底怎么做——\*\*它不是"拍一张照片"\*\*。

> 本篇类名、方法、约束、版本均以 Android 官方文档为准（链接见文末参考资料），锚定 **Android 16 / AAOS 16**；代码用 Java。

***

## 一、入口：DVR 的系统相机身份与 Camera2 选择

搭 DVR 的第一件事不是打开相机，是搞清楚**它是什么身份的应用**。看官方 Dashcam 的要求就明白了：它是**系统应用**（`privileged: true` + `platform` 证书），要的权限是 `CAMERA` + **`SYSTEM_CAMERA`** + \*\*`CAMERA_HEADLESS_SYSTEM_USER`\*\*。

这三样权限，正好点出 DVR 和普通相机应用的根本区别：

- \*\*`SYSTEM_CAMERA`\*\*：DVR 用的往往是标记为"系统相机"的车载摄像头，普通应用看不到、也开不了。

- **`CAMERA_HEADLESS_SYSTEM_USER`**：DVR 要在 \*\*Headless System User（User 0）\*\*下常开取流——**不随前台用户切换而中断**，谁在用车机、锁没锁屏，它都得录。

这也解释了 DVR 为什么不用更省事的 CameraX：CameraX 的立身之本是 `bindToLifecycle`，把相机绑在某个界面的生命周期上、界面退后台就停机；而 DVR 要的恰恰相反——**脱离任何界面、常驻后台录**。方向相反，所以 DVR 走 Camera2 / 系统相机路径，不走 CameraX。

身份清楚了，才开始查这颗相机能给什么（能力体系第3篇讲透，这里只取要用的）：

```
// CameraManager 是系统服务、相机的总入口（枚举、查能力、打开相机都从它走）CameraManager manager = (CameraManager) context.getSystemService(Context.CAMERA_SERVICE);String cameraId = pickDvrCamera(manager);   // 从 manager.getCameraIdList() 里选中 DVR 那颗CameraCharacteristics chars = manager.getCameraCharacteristics(cameraId);Integer level = chars.get(CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL);   // 硬件分级StreamConfigurationMap map = chars.get(CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP);
```

**DVR 是系统级、脱离生命周期常驻的相机——身份决定了它走 Camera2 + 系统相机权限（`SYSTEM_CAMERA` / Headless System User），而不是绑界面生命周期的 CameraX。**

***

## 二、Stream：预览与编码两路流

对应官方 Dashcam 的 **Stream 模块**。DVR 最核心是两路输出：一路**预览**给中控显示（可选，纯后台录可以没有），一路**编码**去存文件。两路各对应一个 `Surface`：

```
// 预览：SurfaceView 的 Surface —— PRIV 流Surface previewSurface = surfaceView.getHolder().getSurface();// 编码：MediaCodec 的输入 Surface —— 也是 PRIV 流MediaCodec encoder = MediaCodec.createEncoderByType("video/hevc");encoder.configure(format, null, null, MediaCodec.CONFIGURE_FLAG_ENCODE);Surface encoderSurface = encoder.createInputSurface();
```

`PRIV(预览) + PRIV(编码)`——这正是官方保证组合表里的"标准录像"组合。这里要记住一条硬约束：**任何设备最多输出三路同时流**（官方明说）。DVR 用掉两路，还剩一路余量（比如再挂一路 `YUV` 做车道/物体分析）——但**别想当然凑第四路，出了保证范围换个平台就崩**。所以建会话前先问设备：

```
SessionConfiguration sc = new SessionConfiguration(    SessionConfiguration.SESSION_REGULAR,    Arrays.asList(new OutputConfiguration(previewSurface),                  new OutputConfiguration(encoderSurface)),    executor, sessionStateCallback);// 先问这组流能不能同开，true 再建会话；别拿 onConfigureFailed 试错（它不告诉你为什么失败）boolean ok = cameraDevice.isSessionConfigurationSupported(sc);
```

整条"查能力 → 打开相机 → 验流组合 → 建会话 → 录像重复请求带起两路"的时序，串起来是这样：

![](assets/image_133_1ca1e77fa3f4.jpg)

***

## 三、Recording：连续录制、循环分段与按龄清理

对应 **Recording 模块**。会话建好，用**录像模板**发重复请求，把两路喂起来：

```
public void onConfigured(CameraCaptureSession session) {    CaptureRequest.Builder rec =            cameraDevice.createCaptureRequest(CameraDevice.TEMPLATE_RECORD);    rec.addTarget(previewSurface);    // 中控显示    rec.addTarget(encoderSurface);    // 编码录制    session.setRepeatingRequest(rec.build(), null, handler);    encoder.start();}
```

用 `TEMPLATE_RECORD` 而不是 `TEMPLATE_PREVIEW`——它是官方为视频录制预置的请求模板，默认参数按录像场景优化。帧一进 `encoderSurface`，`MediaCodec` 就编码，你把码流交给 `MediaMuxer` 封装成文件。

但 DVR 不是"录一段就完"，它要**连续录、按段存、循环覆盖**，而且切段时**一帧都不能丢**——事故常常就发生在两段交界那一瞬。自己 `stop()` 完再 `start()` 去切，中间必然掉几帧。正确做法是让录制侧提前排好下一段：\*\*`MediaRecorder.setNextOutputFile(File)`（Android 8.0 / API 26 起）\*\*——当前文件还在写，就把下一段准备好，写满自动无缝切过去：

```
// 当前段还在写时，就排好下一段（无缝切换，不丢帧）mediaRecorder.setNextOutputFile(nextSegmentFile);
```

（这里若用 `MediaRecorder`，它把编码 + 封装 + 切文件都管了，最省事；要自控编码/HDR 才下沉到 `MediaCodec` 自己 muxing。）循环覆盖也在这层做——官方 Dashcam 就有 `maxAgeHoursBeforePrune`、`maxStorageUsageMegabytes` 这类配置，按龄、按容量自动清理旧段；而且**强烈建议存到外部可移除存储（SD 卡）**，别拿车机内部存储反复写、加速磨损。

**"能录像"和"是行车记录"的差距，不在会不会接编码器 Surface，在切段那一下丢不丢帧、以及循环覆盖与清理的策略。**

***

## 四、Trigger：G-sensor 事件与 preroll 锁存

对应官方 **Trigger 模块**，也是最容易被误解的一块：DVR 抓事件**不是碰撞时拍一张照片，而是锁存事件前后的一段视频**，靠两件事——**传感器触发** + **preroll（预滚缓冲）**。

**触发**：`ITriggerModule` 监控传感器数据（VHAL 或 `SensorManager`），比如 G-sensor 的加速度。官方给了阈值判断方式 `thresholdType`（`PEAK` / `AVERAGE` / `BOOLEAN` 等）和防抖 `triggerCooldown`——一次急刹/碰撞超过阈值，就触发一次事件录制。

**preroll 是关键**：碰撞发生时，那一刻**已经过去了**——你这时才开始录，只能录到事故之后。所以 DVR 必须**一直在录、始终保留最近几秒的滚动缓冲**；事件一触发，就把**事件前 `prerollLengthMs` + 事件后 `recordingLengthMs`** 这一整段锁存成一个 event clip，单独保存、不被循环覆盖冲掉。

```
连续编码，始终保留最近 N 秒滚动缓冲        │  ┌─────┴─────────────────────────────┐  │  …滚动缓冲（preroll）…│  G-sensor 超阈值 → 触发  │  …继续录 recordingLength… │  └───────────────────────┴────────────┴──────────────────────────┘        └────────────── 锁存为 event clip（事件前 + 事件后）──────────────┘
```

这也解释了 DVR 为什么"看着没在存却一直在耗资源"——**编码流一刻没停，preroll 才有帧可取**。而这一整套里，**没有拍照、没有 precapture 那套让 AE 重新收敛的序列**——那是"主动拍一张静态照片"的做法（手机相机那套），会花时间、恰恰会错过事件那一瞬，**DVR 不用它**。

![](assets/image_134_a0b9782ef5a5.jpg)

**DVR 抓事件 = 传感器触发 + preroll 锁存事件前后几秒，不是拍照。因为事件已发生、等不起，只有一直在录、留着 preroll 缓冲，才录得到撞击前那一刻。**

***

## 五、环视四路：并发白名单与分辨率降档

单颗 DVR 相机跑通了，车上还要环视——**四颗相机一起出图**。这时前面的链会断在两处。

一是**四路远超三路上限**：四颗相机各自还要预览/录像，路数直接爆。现实做法是共享取流、按需保留路数。二是**多相机并发有另一套约束**：Android 11 起支持并发多相机，但能不能一起开，厂商**预先验证好、列成白名单**：

```
// 每个 Set 是一组"保证能并发"的相机 ID；不在名单里的组合不保证for (Set<String> combo : manager.getConcurrentCameraIds()) { /* ... */ }
```

而且并发的强制流组合，保证的分辨率**比单相机低一档——官方大致到 720p（1280×720）**（具体设备可能更高但不保证）。所以**环视四路同开、还想每路都上 1080p，几乎没有跨设备保证；要稳就得接受降到 720p 档**。这不是配错了，是并发本身就得省着来——环视清晰度和路数之间的取舍，就卡在这条硬约束上。

**多相机并发是厂商预验证的白名单（`getConcurrentCameraIds`），且并发保证的分辨率降一档（约 720p）——环视四路要跨设备稳，就得为并发让掉单路高分辨率。**

***

## 小结

照官方 Dashcam 的路子把行车记录仪搭一遍，你会发现 Camera2 落在一个真实车载功能里是这样一条链：**系统相机身份**（`SYSTEM_CAMERA` / Headless System User，所以走 Camera2 不走 CameraX）→ **Stream** 配预览+编码两路（三路上限、先验证）→ **Recording** 连续录、`setNextOutputFile` 无缝分段、按龄清理 → **Trigger** 传感器触发 + preroll 锁存事件前后 → **环视** 并发白名单 + 720p 降档。

最该记住的一条判断：**DVR 抓事件靠的是"一直在录 + preroll"，不是拍照。** 谁把它当成"碰撞时拍张照"，谁就录不到撞击前那一刻。做车载相机，先看功能在车上到底怎么实现，别拿手机的习惯去套。

到此，应用层"怎么拿到、怎么控制、怎么输出摄像头画面"就成体系了。再往下，是这些请求穿过应用进程之后的世界——相机服务如何在多个应用间仲裁、厂商 HAL 又在芯片上如何实现。那是本系列后面要走的路。

***

## 参考资料

- AAOS Dashcam 集成 — Android 官方：本篇架构依据（Stream / Recording / Trigger、Camera2 取流、系统权限、preroll 与事件触发、存储策略）。

- Camera2 多路流与保证组合 — Android 官方：三路上限、PRIV/YUV/JPEG 与尺寸档、保证组合表。

- Camera2 视频录制（MediaCodec）— Android 官方：`createInputSurface` 接编码器、录像重复请求接替预览。

- MediaRecorder — Android 官方 API 参考：`setNextOutputFile`（API 26 起）无缝分段。

- 并发相机流 — Android 官方：`getConcurrentCameraIds` 与并发分辨率约束。

***

如果觉得有帮助，欢迎点赞、在看、转发三连。

> 这是《车载Camera·软件栈》系列深入篇。如果你在做车载摄像头、Android / QNX 相机开发，欢迎关注追更。

***

**系列导航**：《车载Camera·软件栈》讲应用层如何拿到摄像头画面、软件栈如何分层；另一个系列《车载Camera·技术全栈》讲一帧数据怎么流（硬件 → 驱动 → 框架 → 跨 VM 共享）。公众号点「合集」看全部。
