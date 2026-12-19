https://mp.weixin.qq.com/s/__HNJd2PAArR8tQI8Z_rCA

> **导读**：第2篇走通了"一次会话怎么跑"，这一篇往深里钻两层——**先问相机能干什么，再逐帧指挥它怎么干**。前半讲能力体系：按硬件分级、能力位读清一颗车规相机的边界（含逻辑多摄）；后半讲 Camera2 的心脏——`CaptureRequest` 逐帧控制 3A（自动 / 锁定 / 手动）与 `CaptureResult` 回读，落到 DMS 锁曝光、倒车环视稳定成像。这是《车载Camera·软件栈》系列第 3 篇，全程以 Android 官方文档为准、锚 Android 16 / AAOS 16。

#

> **阅读前提**
>
> - **系列内**：承接第2篇《相机全链路》——那一篇走通了"一次会话怎么跑"（`CameraManager` 打开设备 → `CameraCaptureSession` 绑定输出 → `CaptureRequest` 提交 → `CaptureCallback` 回元数据）。本篇不重复这套骨架，往两个纵深钻：**先问相机能干什么（能力体系），再逐帧指挥它怎么干（3A 与手动控制）**。
>
> - **系列外**：需要 Camera2 的基本会话流程——第2篇讲过，不熟可先回看。

DMS（驾驶员监测）相机的工作方式，和手机拍照应用完全不同：它要常开、曝光要**固定**在一个稳定值、还得跟红外补光的节奏同步——不能像手机自动模式那样，画面一会儿亮、一会儿暗。要做到这些，第一步不是 `openCamera`，而是**先问这颗相机：你是什么级别、支不支持手动锁曝光、是不是一个逻辑 ID 背后挂了广角加长焦**。

这就是 Camera2 比"能出图"更深的两层：**能力协商，与逐帧控制**。第2篇把会话跑通了；这一篇把这两层讲透。

**一个问题**：读完，你能用 `CameraCharacteristics` 读清一颗车规相机的能力边界（硬件分级、能力位、是否逻辑多摄），并用 `CaptureRequest` 逐帧控制 3A 与手动曝光——比如给 DMS 锁定曝光、跟红外补光同步，而不是任由相机自动忽明忽暗。

> 本篇所有类名、能力位、方法均以 Android 官方文档（source.android.com/docs/core/camera、developer.android.com）为准，锚定 **Android 16 / AAOS 16**。

***

## 一、能力自述：CameraCharacteristics 与硬件分级

写 Camera2 的第一步，不是 `openCamera`，而是**读这台相机的能力清单**。

`CameraManager.getCameraCharacteristics(id)` 返回一个 **`CameraCharacteristics`**——一张只读的能力表（和第2篇讲的 `CameraMetadata` 同源，以 tag 为键）。它回答"这台相机支持什么"，其中最该先看的是**硬件分级**`INFO_SUPPORTED_HARDWARE_LEVEL`：

- \*\*`LEGACY`\*\*：只有基础能力，等价于旧 Camera1 的一层封装。

- \*\*`LIMITED`\*\*：基础加部分高级能力。

- \*\*`FULL`\*\*：完整手动控制、逐帧参数、高质量成像。

- \*\*`LEVEL_3`\*\*：FULL 之上再加 YUV reprocessing、RAW 等。

- \*\*`EXTERNAL`\*\*：USB / 外接相机，能力近似 LIMITED，但不做保证。

这个分级不是标签，它**直接决定你能用哪些控制、哪些流组合**。车载上尤其要留意：板载、走片上 ISP 的相机通常是 FULL / LEVEL\_3；而**外接或 USB 相机常是 EXTERNAL / LIMITED**——同一份代码，换颗外接相机就可能因为能力退化而配置失败，或本篇第三节的手动曝光根本不被支持。

```
CameraCharacteristics chars = manager.getCameraCharacteristics(cameraId);Integer level = chars.get(CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL);switch (level) {    case CameraMetadata.INFO_SUPPORTED_HARDWARE_LEVEL_3:    case CameraMetadata.INFO_SUPPORTED_HARDWARE_LEVEL_FULL:        // 可用手动控制与复杂流组合        break;    case CameraMetadata.INFO_SUPPORTED_HARDWARE_LEVEL_LIMITED:    case CameraMetadata.INFO_SUPPORTED_HARDWARE_LEVEL_EXTERNAL:        // 退化路径：只用基础能力，别假设手动曝光、高级流组合        break;    default:        // LEGACY：按 Camera1 的能力对待        break;}
```

**写 Camera2 的第一步是读 `CameraCharacteristics`、按硬件分级分支——而不是打开相机后才发现能力不够。**

![](assets/image_045_465c5198580d.jpg)

***

## 二、能力位与逻辑多摄：功能开关与多镜头拆解

硬件分级给的是粗档，更精确的"功能开关清单"是 `REQUEST_AVAILABLE_CAPABILITIES`——一串**能力位**，逐条声明这台相机支持哪些进阶能力：

- **`MANUAL_SENSOR`**：支持手动曝光、手动 ISO、手动帧长——**第三节给 DMS 锁曝光，前提就是它**。

- \*\*`MANUAL_POST_PROCESSING`\*\*：支持手动白平衡、色彩矩阵。

- \*\*`RAW`\*\*：能输出 RAW（Bayer）帧。

- \*\*`LOGICAL_MULTI_CAMERA`\*\*：这是一颗逻辑多摄相机（下面详述）。

- 还有 `PRIVATE_REPROCESSING` / `YUV_REPROCESSING`、`SYSTEM_CAMERA` 等，本系列后续篇会用到。

规则很简单：**能力位没声明的功能，就别在请求里下发**——否则不是被忽略，就是直接配置失败。所以进阶功能的每一步，都先在这里查一次。

```
int[] caps = chars.get(CameraCharacteristics.REQUEST_AVAILABLE_CAPABILITIES);// caps 是 int[]，hasCapability 为遍历数组判断是否包含该能力位的小工具boolean canManual = hasCapability(caps, CameraMetadata.REQUEST_AVAILABLE_CAPABILITIES_MANUAL_SENSOR);boolean isLogical = hasCapability(caps, CameraMetadata.REQUEST_AVAILABLE_CAPABILITIES_LOGICAL_MULTI_CAMERA);
```

其中 `LOGICAL_MULTI_CAMERA` 对车载格外重要，单独说清。

**你拿到的一个相机 ID，未必对应一颗物理传感器。** 现代设备（以及不少车载多镜头模组）用**逻辑相机**：对应用呈现为单台相机，背后却是广角、长焦、超广等**多颗物理相机**。它对外输出的，可能是多颗融合后的流，也可能是被选中的某一颗的流——**由 OEM 决定**。

判断与拆解，全在 `CameraCharacteristics`：

```
// 1. 背后有哪几颗物理相机Set<String> physicalIds = chars.getPhysicalCameraIds();   // 例如 ["1", "2"]// 2. 把某个 Surface 定向到某一颗物理相机OutputConfiguration outWide = new OutputConfiguration(wideSurface);outWide.setPhysicalCameraId("1");OutputConfiguration outTele = new OutputConfiguration(teleSurface);outTele.setPhysicalCameraId("2");// 打开仍用「逻辑相机 ID」，会话里按物理 ID 分流
```

**关键区分：打开相机用逻辑 ID；要单独取某一颗物理相机的流，用 `OutputConfiguration.setPhysicalCameraId()`。** 用途上，手机侧多用于变焦（在物理相机间切换）、深度、背景虚化；车载侧则常用于**多镜头环视融合**，或**单独取某颗物理相机的原始流**送入感知算法。要留意的边界：**能否单独取物理流、融合逻辑由谁做，取决于 OEM 实现**——不是所有逻辑相机都开放物理流访问；且物理流**只支持非 reprocessing 请求、仅限 monochrome / bayer 传感器**。用前先查 `physicalCameraIds` 与相关能力。

**`REQUEST_AVAILABLE_CAPABILITIES` 是功能开关清单，进阶能力先查再用；其中逻辑多摄把多颗镜头包装成一台，`setPhysicalCameraId()` 是按需拆取单颗物理流的钥匙。**

![](assets/image_046_72959cd8add1.jpg)

***

## 三、逐帧的心脏：CaptureRequest 与 3A

能力问清了，才轮到"指挥它怎么拍"。这一层是 Camera2 和旧 Camera1 的本质差别，也是它真正的心脏——**每一帧，都由一个 `CaptureRequest` 精确描述**。

`CaptureRequest` = 一组**参数（settings）**加一组**输出目标（targets）**。参数从一个**模板**起步，避免从零填：

- `TEMPLATE_PREVIEW`：预览。

- `TEMPLATE_STILL_CAPTURE`：拍照。

- `TEMPLATE_RECORD`：录像。

模板只是给了一套合理默认值，真正的控制权在你手里的每一个 tag。其中最核心的是 **3A**——三个自动子系统：

- **AE（Auto Exposure）自动曝光**：`CONTROL_AE_MODE`。

- **AF（Auto Focus）自动对焦**：`CONTROL_AF_MODE`。

- **AWB（Auto White Balance）自动白平衡**：`CONTROL_AWB_MODE`。

默认全自动，手机拍照够用。但\*\*车载要的往往是"控制"，不是"自动"\*\*：DMS 需要曝光恒定以便算法稳定、跟红外补光同步；倒车与环视要画面稳定，不能忽明忽暗、曝光不能来回浮动。这就要从"自动"转向"锁定"或"手动"。

**锁定**最轻量——保持自动算法，但把结果冻住：

```
builder.set(CaptureRequest.CONTROL_AE_LOCK, true);    // 冻结曝光builder.set(CaptureRequest.CONTROL_AWB_LOCK, true);   // 冻结白平衡，避免偏色漂移
```

**手动**更彻底——直接关掉自动、自己给值（前提：第二节查到的 `MANUAL_SENSOR` 能力位）：

```
CaptureRequest.Builder req = device.createCaptureRequest(CameraDevice.TEMPLATE_PREVIEW);// 关闭自动曝光，转手动req.set(CaptureRequest.CONTROL_AE_MODE, CameraMetadata.CONTROL_AE_MODE_OFF);req.set(CaptureRequest.SENSOR_EXPOSURE_TIME, 8_000_000L);  // 曝光时长，纳秒（约 8ms）req.set(CaptureRequest.SENSOR_SENSITIVITY, 200);           // ISOreq.set(CaptureRequest.CONTROL_AWB_LOCK, true);req.addTarget(previewSurface);session.setRepeatingRequest(req.build(), captureCallback, handler);
```

顺带一提，\*\*Android 16 起还多了一档介于两者之间的"混合自动曝光"\*\*：可以只手动 ISO、或只手动曝光时长，其余仍交给 AE 算法——比"全自动或全手动"二选一更灵活。

下发只是一半。**每一帧拍完，相机会回一个 `TotalCaptureResult`**——同样是 metadata，里面是这一帧**实际**用的参数与状态，按 `frameNumber` 与请求一一对应：

```
@Overridepublic void onCaptureCompleted(        CameraCaptureSession s, CaptureRequest r, TotalCaptureResult result) {    Long exp = result.get(CaptureResult.SENSOR_EXPOSURE_TIME); // 这一帧实际曝光    Long ts  = result.get(CaptureResult.SENSOR_TIMESTAMP);     // 帧时间戳，跨源同步用    Integer af = result.get(CaptureResult.CONTROL_AF_STATE);   // 对焦状态机}
```

请注意：**这里回来的只是元数据，像素数据不在其中**——它经 `Surface` 走另一条数据流（第2篇讲的"元数据随控制流回、像素随数据流回"）。逐帧控制的闭环，就是"下发 `CaptureRequest` → 相机执行 → 回读 `CaptureResult`"这一圈，每秒重复几十次。

落到车载：**DMS 用"关 AE + 手动曝光"把亮度固定住，再用 `SENSOR_TIMESTAMP` 与红外补光对齐**；**倒车、环视用 AE/AWB 锁定**，让驾驶员看到的画面稳定一致，而不是随光线跳动。

**`CaptureRequest` 逐帧描述"这一帧怎么拍"，3A 可自动、可锁定、可手动；`CaptureResult` 逐帧回读实际参数——这个下发与回读的闭环，就是 Camera2 的心脏，也是车载稳定成像的关键。**

![](assets/image_047_b1f9ece3ee93.jpg)

***

## 小结：先问能力，再逐帧指挥

**第一，先问能力。**`CameraCharacteristics` 的硬件分级（LEGACY/LIMITED/FULL/LEVEL\_3/EXTERNAL）划出粗档，`REQUEST_AVAILABLE_CAPABILITIES` 能力位给出精确的功能开关。车载外接相机常是 EXTERNAL/LIMITED，不要套用板载相机的假设——手动曝光、逻辑多摄这些，都得先查再用。

**第二，逐帧指挥。**`CaptureRequest` 从模板起步，3A 可自动、可锁定、可手动；`CaptureResult` 逐帧回读实际参数与状态。这个下发—回读的闭环，是 Camera2 区别于 Camera1 的本质，也是 DMS 锁曝光、倒车环视稳定成像的落点。

所以这一篇真正想留给你的判断是：**车载做相机，第一步不是 `openCamera`，是读 `CameraCharacteristics` 问清这颗车规相机的能力边界；出图之后，稳不稳，看你会不会逐帧控制 3A。**

能力读清了、逐帧会控了，下一步是把这些能力接到**多路输出**上真正出图。这一步——环视四路同显加录制加 DMS 并发、一组流为什么配置失败、`getConcurrentCameraIds` 与并发约束怎么查、以及拍照那条比预览复杂得多的真实序列——本系列会有一篇《Camera2 实战》深入篇专门展开。

***

如果觉得有帮助，欢迎点赞、在看、转发三连。

> 这是《车载Camera·软件栈》系列第 3 篇。如果你在做车载摄像头、Android / QNX 相机开发，欢迎关注追更。

***

**系列导航**：《车载Camera·软件栈》讲应用层如何拿到摄像头画面、软件栈如何分层；另一个系列《车载Camera·技术全栈》讲一帧数据怎么流（硬件 → 驱动 → 框架 → 跨 VM 共享）。公众号点「合集」看全部。
