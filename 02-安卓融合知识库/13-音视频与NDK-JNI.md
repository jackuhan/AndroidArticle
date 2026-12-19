# 音视频开发与 NDK/JNI（Android 资深向深度提炼）


## 相关文档

- [[14-跨平台与Flutter]]
- [[15-计算机基础-网络OS算法设计模式]]
- [[16-存储-WebView-安全与工程细节]]
- [[21-音视频与图像进阶]]
- [[22-SQLite与本地存储进阶]]

---

> 面向 3~5 年以上 Android 工程师。覆盖：音视频基础 → 采集 → 前处理 → 编码 → 封装 → 传输 → 解封装 → 解码 → 渲染全链路，MediaCodec/MediaExtractor/MediaMuxer、Camera/Camera2/CameraX、OpenGL ES、音频 API 与音频焦点、FFmpeg 与交叉编译、JNI 原理与引用模型、NDK 构建与 ABI/so 兼容、崩溃捕获，以及车载 Android 多媒体。
>
> 源文档未覆盖但确实正确的补充知识用 `[补充]` 标注。

---

## 一、音视频基础概念与全链路

### 1.1 音视频全链路架构图（纯文本）

```
【推流端 / 采集端】                            【传输层】                【播放端 / 拉流端】

Camera2 ──► SurfaceTexture ──► OES Texture      RTMP / HTTP-FLV        ┌──────────────┐
   │            │                  │            HLS / WebRTC          │ MediaExtractor│
   │            │ GL 滤镜/美颜      │            RTP/RTSP              │  (解封装)     │
   │            ▼                  ▼                                  └──────┬───────┘
   │       FBO 离屏渲染        编码器输入 Surface                            │ AVPacket/H.264 NALU
   │            │                  │                                         ▼
   │            │            ┌───────────┐                            ┌──────────────┐
   │            └───────────►│ MediaCodec│  ◄── Surface 输入(零拷贝)   │ MediaCodec   │
   │                         │  (H.264)  │                            │  (解码)      │
   │                         └─────┬─────┘                            └──────┬───────┘
   │                               │ ByteBuffer + BufferInfo                │ 输出 Surface(直接渲染)
   │                               ▼                                        ▼
   │                         ┌───────────┐                            SurfaceView / TextureView
   │                         │MediaMuxer │  mp4 / webm / 3gp                │
   │                         └─────┬─────┘                                  ▼
   │                               │                                    EGL + GLES 渲染
   │                               ▼                                        │
AudioRecord ──► PCM ──► MediaCodec(AAC) ──► 同上 Muxer ──► 推流 ──► ... ──► AudioTrack / AAudio / Oboe
   │                                                                        │
   └── AudioRecord: 采样率/位深/声道 → 一帧 20ms 的 PCM = 8000*2*16/8*0.02 = 640 Byte
```

要点：整条链路中"零拷贝"的地方只有两处——**编码器的 Surface 输入**（Camera/GL 直接把图形 buffer 交给 MediaCodec，避免 YUV 拷贝回 Java）和**解码器的 Surface 输出**（解码帧直接渲染到 Surface，不经过 ByteBuffer）。这两处是移动端性能的分水岭。

### 1.2 音频基础：采样率 / 位深 / 声道

| 概念 | 含义 | 常见取值 | 说明 |
|---|---|---|---|
| 采样率 sampleRate | 每秒从连续信号中提取的样本数 | 8k(电话)/16k/44.1k(CD)/48k(视频伴音) | 奈奎斯特：采样率 ≥ 2×最高频率 |
| 位深 bitDepth | 一个采样用多少 bit 表示 | 8bit / 16bit / 24bit / 32bit float | 决定动态范围与量化噪声 |
| 声道 channels | 独立音频信号路数 | 1(单)/2(立体)/5.1/7.1 | 声道数 = 录制音源数或回放扬声器数 |
| 码率 bitRate | 单位时间数据量 | — | **PCM 码率 = 采样率 × 位深 × 声道数** |

量化算例（源文档）：44.1kHz、16bit、双声道 PCM 的码率 = 44100 × 16 × 2 = **1411.2 kb/s**，显然不适合网络传输，所以必须编码。

> PCM：纯音频采样数据，没有任何格式信息。
> WAV：在 PCM 前加了 **44 字节 WAV Header**（RIFF/ChunkSize/WAVE/fmt Subchunk/AudioFormat/NumChannels/SampleRate/ByteRate/BlockAlign/BitsPerSample/Subchunk2Size/data）。所以 WAV ≈ PCM + 头。

音频帧的概念不像视频帧那样统一，取决于编码格式：

- **PCM**：没有帧概念，按采样率和精度就能播。
- **AMR**：每 20ms 一帧，每帧独立，可能采用不同编码参数。
- **MP3**：帧长不固定（由比特率决定），帧头记录采样率/比特率/版本，帧之间独立。
- **AAC**：在码流开头携带采样率、声道、采样大小等参数（ADTS 头每帧 7 字节，或 MP4 中放在 `avcC`/`esds` 里）。这就是"AAC 和 PCM 的区别"高频题的答案。

### 1.3 视频基础：RGB 与 YUV

| 格式 | 每像素占比 | 说明 |
|---|---|---|
| RGB_565 | 2 Byte | R5 G6 B5，无 alpha，Android Bitmap 常用 |
| ARGB_4444 | 2 Byte | 质量差，已基本弃用 |
| ARGB_8888 | 4 Byte | 默认 Bitmap 配置 |
| RGBA_F16 | 8 Byte | HDR，Android 8+ |

YUV 的核心思想：**人眼对亮度（Y）远敏感于色度（UV）**，所以保留全量 Y、对 UV 降采样。YUV 在工程中实际是 **YCbCr**（Y=亮度，Cb=蓝色差，Cr=红色差）。

采样格式（以 4×4 为例）：

| 采样 | UV 相对 Y 的比例 | 每像素字节数 | 典型用途 |
|---|---|---|---|
| YUV 4:4:4 | 1 : 1（无降采样） | 3 | 无损/专业制作 |
| YUV 4:2:2 | 水平 1/2 | 2 | 高清采集、HDMI 内部 |
| YUV 4:1:1 | 水平 1/4 | 1.5 | DV |
| YUV 4:2:0 | 水平+垂直各 1/2（总量 1/4） | 1.5 | H.264/H.265/Android Camera 主流 |

存储格式（决定内存排布）：

```
Planar（平面）:  Y 全部 → U 全部 → V 全部
Semi-Planar(SP): Y 全部 → UV 交错（或 VU 交错）
Packed（打包）:  Y U V Y U V 逐像素交错
```

Android 上必须分清的几个名字：

| 名字 | 排布 | 等价/别名 | 谁在用 |
|---|---|---|---|
| I420 / YU12 | Y + U + V（Planar） | YUV420P | FFmpeg `AV_PIX_FMT_YUV420P` |
| YV12 | Y + V + U（Planar） | YUV420P，U/V 顺序相反 | 老 Camera、Stagefright |
| NV12 | Y + UV 交错（Semi-Planar） | YUV420SP | MediaCodec、iOS、Intel |
| NV21 | Y + VU 交错（Semi-Planar） | YUV420SP，U/V 顺序相反 | **Camera1 默认预览格式**、libyuv |
| YUY2 / YUYV | YUYV 交错（Packed 4:2:2） | — | 部分采集设备 |

内存布局与 stride（关键坑）：

```
width=6, height=4 的 NV21（Y + VU 交错）
Y plane  : 字节数 = stride * height            （stride ≥ width，通常是 16/32/64 对齐）
           +---------------------------+
stride   | Y...........................|<-- 右侧 padding 是无效像素
           ... 共 height 行
VU plane : 字节数 = stride * (height/2)，V U 交错，每 2x2 像素共用一组 UV

I420 的 plane 偏移：
  data[0] = Y,  长度 stride[0] * height
  data[1] = U,  长度 stride[1] * height/2
  data[2] = V,  长度 stride[2] * height/2
```

**stride ≠ width** 是最经典的坑：解码出的 AVFrame 中 `linesize[0]` 通常大于 `width`（为了 SIMD/对齐优化），每行尾部有无效像素，直接 `memcpy(frame->data[0], buf, w*h)` 会得到花屏/斜条纹。必须用 `sws_scale()` 或逐行拷贝 `for(i<h) memcpy(dst+i*w, src+i*linesize[0], w)`。

### 1.4 H.264 压缩原理与码流结构

H.264 能压缩 100 倍以上，靠的是一连串组合拳：

```
原始帧序列
   │
   ├─ 帧分组：相邻帧差异 <10% 像素、亮度差 <2%、色度差 <1% → 划为一个 GOP
   │
   ├─ 划分宏块：默认 16×16，可再分子块 8×16/16×8/8×8/4×8/8×4/4×4
   │
   ├─ 帧间压缩（去时间冗余）：运动估计 + 运动补偿
   │      在参考帧的搜索窗口找 BestMatch 宏块 → 得到运动矢量 MV
   │      保存 残差 D = (P_cur - P_ref)  + MV  ← 数据量远小于整帧
   │
   ├─ 帧内压缩（去空间冗余）：帧内预测
   │      4×4 亮度块 9 种模式（Vertical/Horizontal/DC/Diagonal Down-Left/...）
   │      16×16 亮度块 4 种模式（V/H/DC/Plane）
   │      8×8 色度块 4 种模式
   │      选与原图差异最小的模式，只存预测模式 flag + 残差
   │
   ├─ 整数 DCT（去相关性）：残差块 → 频域系数 → 量化
   │
   └─ CABAC / CAVLC 熵编码（无损）：高频短码、低频长码 + 上下文自适应
```

I / P / B 帧与 GOP：

| 帧类型 | 全称 | 参考关系 | 压缩率 | 是否可作参考帧 | 特点 |
|---|---|---|---|---|---|
| I 帧 | Intra Picture（关键帧） | 不依赖任何帧，帧内压缩 | 最低（约 1:7） | 是（GOP 的基础帧） | 数据量最大；可独立解码；是 seek 的落点 |
| P 帧 | Predictive Frame | 参考前面最近的 I/P 帧 | 中（约 1:20） | 是 | 存运动矢量 + 残差；解码错误会扩散 |
| B 帧 | Bi-directional Predictive | 参考前、后双向 | 最高（1:50+） | **否** | 不扩散错误；带来编解码延迟与 CPU 开销 |
| IDR | Instantaneous Decoder Refresh | 特殊 I 帧 | — | — | 解码器收到后**清空参考帧队列**并刷新 SPS/PPS |

```
GOP = 两个 I 帧之间的图像序列
码流顺序（含 B 帧时 PTS ≠ DTS）：
 显示顺序 PTS:  I  B  B  P  B  B  P ...
 解码顺序 DTS:  I  P  B  B  P  B  B ...   ← 必须先解出 B 依赖的后向 P 帧
```

**H.264 分层结构**（从大到小）：

```
视频序列 → 图像(frame) → 片组 → 片(slice) → NALU → 宏块(MB) → 像素
              ↑                     ↑
            VCL 层               NAL 层
   Video Coding Layer      Network Abstraction Layer
   负责有效表示视频内容     负责格式化数据 + 头信息，适配各种信道/存储介质
```

- **VCL**：压缩后的视频数据（运动估计、变换、预测、去块滤波、熵编码）。
- **NAL**：以太网 MTU 1500 字节，而一帧往往大于它，所以必须拆包/组包，这事由 NAL 层完成。

NALU 头 1 字节：`0AABBBBB` → forbidden_zero_bit(1) + nal_ref_idc(2) + nal_unit_type(5)。

| nal_unit_type | 类型 | 常见头字节 |
|---|---|---|
| 5 | IDR 图像的片（I 帧） | 0x65 |
| 1 | 非 IDR 图像的片（P/B） | 0x61 / 0x01 |
| 6 | SEI 补充增强信息 | 0x06 |
| 7 | **SPS 序列参数集** | 0x67 |
| 8 | **PPS 图像参数集** | 0x68 |
| 9 | AU 分隔符 | 0x09 |

`nal_ref_idc`：0 = 可被解码器丢弃且不扩散错误（B slice、SEI）；>0 = 不可丢弃（SPS/PPS/I/P slice），值越大越需要优先保护。

**SPS vs PPS（高频题）**：

| | SPS（Sequence Parameter Set） | PPS（Picture Parameter Set） |
|---|---|---|
| 粒度 | 一段图像序列（整个码流）级 | 一幅/多幅图像级 |
| 典型内容 | profile、level、分辨率、参考帧数、帧/场编码、GOP 结构 | 熵编码模式、片组数、量化参数、去块滤波开关 |
| 数量 | 一般一处（MP4 中通常只有一个） | 每个 slice 可引用不同 PPS，数量较多 |
| 位置要求 | 必须在引用它的所有 NALU 之前；MP4 中放在 `moov→trak→mdia→minf→stbl→stsd→avc1→avcC` | 同左 |
| 丢失后果 | 整段码流无法解码 | 图像级解码失败 |

**H.264 的两种存储形态（高频题）**：

```
a) Annex-B（字节流格式）
   [00 00 00 01] NALU [00 00 00 01] NALU ...      （3 字节起始码也有 00 00 01）
   防竞争字节：码流内出现 00 00 00/01/02/03 时插入 0x03 → 00 00 03 01
   用途：网络流媒体（RTMP、RTP、TS）、直播、大多数编码器输出

b) AVCC（也叫 AVCC / length-prefixed）
   [4字节长度] NALU [4字节长度] NALU ...          （长度域可以是 1/2/4 字节，由 avcC 指定）
   特点：MP4 文件中不含 SPS/PPS 的 NALU，它们在 avcC box 里
   用途：文件存储（mp4）
```

Annex-B ↔ AVCC 的互转，本质就是"去掉 4 字节起始码换成 4 字节长度 + 把 SPS/PPS 提取到容器头"，这就是 FFmpeg 里 `h264_mp4toannexb` bitstream filter 干的事。

### 1.5 PTS / DTS 与音画同步

| | 全称 | 含义 |
|---|---|---|
| DTS | Decoding Time Stamp | 何时把这一帧送入解码器 |
| PTS | Presentation Time Stamp | 何时把解码后的帧显示出来 |

有 B 帧时 DTS ≠ PTS（B 帧必须等后向参考帧先解）；无 B 帧时两者通常相等。

音画同步三原则（工程实践）：

1. **基准时钟选音频**：音频是等时连续播放的，视频按音频时钟对齐（master = audio clock）。人耳对音频抖动极敏感，对视频丢帧相对不敏感。
2. 视频帧 `delay = pts_video - clock_audio`，`delay > 阈值` 就重复上一帧，`delay < -阈值` 就丢帧追赶。
3. 时间戳单位：FFmpeg 中 `AVStream.time_base` 是分数，Android MediaCodec/MediaMuxer 用**微秒（us）**；`MediaExtractor.getSampleTime()` 也是 us。混用时务必换算。

### 1.6 封装格式（容器）

| 封装格式 | 特点 |
|---|---|
| MP4 | 主导格式；有 moov 头（含 SPS/PPS、stsz 样本大小表）；支持 seek；**moov 在尾部时点播需等待下载完整**（故有 `faststart` 优化） |
| FLV | 有文件头 + 变长 Tag；**一般不支持拖动进度**；直播推流常用 |
| TS | 无文件头，固定 188 字节 TS Packet；抗丢包，适合直播/HLS |
| MKV | 万能封装，可挂字幕，容错好 |
| AVI | 微软 90 年代标准，只支持 CBR，索引弱 |
| MOV | QuickTime |
| RMVB / WMV | 历史格式 |

### 1.7 常见坑与排查手段（基础篇）

| 症状 | 根因 | 排查 |
|---|---|---|
| YUV 预览花屏/斜条纹 | stride ≠ width 或 NV21/NV12 弄反 | 打印 width/stride/height；用 `ffplay -s WxH -pix_fmt nv21 x.yuv` 验证 |
| 画面偏绿/偏紫 | U/V 平面顺序反了（NV21 当 NV12 用） | 交换 UV 或换格式常量 |
| 硬编码输出播不出来 | sps/pps 没送给解码器（codec-config 帧被丢） | 检查 `BUFFER_FLAG_CODEC_CONFIG`，MP4 走 avcC、RTMP 走 Annex-B 前置 |
| 音画不同步 | 时间戳单位错（us vs ms）或 pts 未累加 | 打点打印 pts/dts |
| 首帧慢 | `avformat_find_stream_info` 探流耗时 | 调小 `probesize` / `analyzeduration`（见秒开优化） |
---

## 二、Camera 采集：Camera1 / Camera2 / CameraX

### 2.1 Camera2 Pipeline 与数据流图

```
                      ┌───────────────────────────────────────────────┐
                      │              CameraManager                    │
                      │  getCameraIdList() / getCameraCharacteristics │
                      └───────────────────┬───────────────────────────┘
                                          │ openCamera(id, cb, handler)
                                          ▼
                      ┌───────────────────────────────────────────────┐
                      │   CameraDevice  (StateCallback: onOpened /     │
                      │    onDisconnected / onError)                   │
                      └───────────────────┬───────────────────────────┘
                                          │ createCaptureSession(List<Surface>, cb, handler)
                                          ▼
        ┌─────────────────────────────────────────────────────────────────────┐
        │                        CameraCaptureSession                          │
        │   ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐       │
        │   │ Surface 1    │  │ Surface 2    │  │ Surface 3            │       │
        │   │ (预览         │  │ (ImageReader │  │ (MediaRecorder /     │       │
        │   │  TextureView)│  │  JPEG 拍照)   │  │  MediaCodec Surface)│       │
        │   └──────────────┘  └──────────────┘  └──────────────────────┘       │
        └───────┬─────────────────────────────────────────────────────────────┘
                │  CaptureRequest (Builder 由 device.createCaptureRequest(TEMPLATE_*) 产生)
                │
                ├─ setRepeatingRequest(previewRequest)   → 循环提交，预览
                ├─ capture(stillRequest)                 → 单次提交，拍照
                ├─ stopRepeating() / abortCaptures()     → 停止
                ▼
        CaptureResult (TotalCaptureResult) 回调：AF/AE/AWB 状态、sensor 曝光时间、时间戳
```

Camera2 的**三种典型输出 Surface**：

| 输出 Surface | 来源 | 格式 | 用途 |
|---|---|---|---|
| 预览 | `SurfaceView` / `TextureView` 的 `Surface` | 由框架处理 | 实时预览 |
| 拍照 | `ImageReader.newInstance(w,h,ImageFormat.JPEG, maxImages)` | JPEG | 高质量静图 |
| 逐帧分析 | `ImageReader.newInstance(w,h,ImageFormat.YUV_420_888, n)` | YUV_420_888 | 算法/编码/推流 |
| 录制 | `MediaRecorder.getSurface()` 或 `MediaCodec.createInputSurface()` | 编码器私有 | 录像/直播 |

### 2.2 Camera1 vs Camera2 vs CameraX 对比

| 维度 | Camera1 (`android.hardware.Camera`) | Camera2 (`android.hardware.camera2`) | CameraX (Jetpack) |
|---|---|---|---|
| 引入 / 现状 | API 1，**已废弃** | API 21 (Android 5.0) | 2019，current |
| 编程模型 | 同步命令式，`Camera.Parameters` 一把梭 | 异步 Pipeline：Request → Session → Result | 用例（UseCase）+ 生命周期感知 |
| 控制粒度 | 粗，仅基本参数 | 细，可逐帧控制曝光/对焦/感光度/帧率范围 | 中等，通过用例配置 + Extensions |
| 多流并发 | 难 | 原生支持多 Surface 同时输出 | 原生支持（Preview + ImageAnalysis + ImageCapture 可组合） |
| 逐帧回调 | `setPreviewCallback(NV21)` | `ImageReader` + `YUV_420_888` | `ImageAnalysis.setAnalyzer` |
| 兼容性 | 全版本 | 依赖 `INFO_SUPPORTED_HARDWARE_LEVEL`（LEGACY/LIMITED/FULL/LEVEL_3） | 内部自动降级到 Camera2/Camera1，屏蔽差异 |
| 典型坑 | 参数 set 崩、预览变形、方向错 | 状态机复杂、LEGACY 设备能力缺失 | 版本碎片、Extensions 依赖厂商 |
| 适用 | 老项目维护 | 需要精细控制 / 专业相机 | 新项目首选 |

`INFO_SUPPORTED_HARDWARE_LEVEL` 决定你能干什么：

| Level | 能力 |
|---|---|
| LEGACY | 向后兼容模式，能力 ≈ Camera1 |
| LIMITED | 部分 Camera2 能力 |
| FULL | 完整 Camera2：逐帧控制、≥30fps @ 最大分辨率、MANUAL 模板 |
| LEVEL_3 | FULL + YUV 后处理、RAW 输出 |
| EXTERNAL | 外接摄像头（Android 9+） |

### 2.3 Camera2 关键代码

```java
// 1) 打开相机
CameraManager manager = (CameraManager) ctx.getSystemService(Context.CAMERA_SERVICE);
String cameraId = manager.getCameraIdList()[0];
CameraCharacteristics cc = manager.getCameraCharacteristics(cameraId);
StreamConfigurationMap map = cc.get(CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP);
Size[] previewSizes = map.getOutputSizes(SurfaceTexture.class);
int sensorOrientation = cc.get(CameraCharacteristics.SENSOR_ORIENTATION);
manager.openCamera(cameraId, new CameraDevice.StateCallback() {
    @Override public void onOpened(@NonNull CameraDevice device) { createSession(device); }
    @Override public void onDisconnected(@NonNull CameraDevice d) { d.close(); }
    @Override public void onError(@NonNull CameraDevice d, int error) { d.close(); }
}, bgHandler);   // 必须传 Handler，否则回调在调用线程，容易 ANR/死锁

// 2) 创建 Session：一次绑定多个 Surface
private void createSession(CameraDevice device) {
    SurfaceTexture st = textureView.getSurfaceTexture();
    st.setDefaultBufferSize(previewSize.getWidth(), previewSize.getHeight());
    Surface previewSurface = new Surface(st);

    imageReader = ImageReader.newInstance(capW, capH, ImageFormat.JPEG, 2);
    imageReader.setOnImageAvailableListener(reader -> {
        Image image = reader.acquireLatestImage();   // 用 acquireLatest 丢掉旧帧，避免堆积
        ByteBuffer buf = image.getPlanes()[0].getBuffer();
        byte[] jpeg = new byte[buf.remaining()]; buf.get(jpeg);
        image.close();                               // 不 close 会阻塞后续帧（maxImages 耗尽）
    }, bgHandler);

    List<Surface> outputs = Arrays.asList(previewSurface, imageReader.getSurface());
    device.createCaptureSession(outputs, new CameraCaptureSession.StateCallback() {
        @Override public void onConfigured(@NonNull CameraCaptureSession s) { startPreview(s); }
        @Override public void onConfigureFailed(@NonNull CameraCaptureSession s) { /* 降级 */ }
    }, bgHandler);
}

// 3) 预览 Request
private void startPreview(CameraCaptureSession session) {
    CaptureRequest.Builder b = cameraDevice.createCaptureRequest(CameraDevice.TEMPLATE_PREVIEW);
    b.addTarget(previewSurface);
    // 自动对焦 + 自动曝光 + 自动白平衡
    b.set(CaptureRequest.CONTROL_AF_MODE, CaptureRequest.CONTROL_AF_MODE_CONTINUOUS_PICTURE);
    b.set(CaptureRequest.CONTROL_AE_MODE, CaptureRequest.CONTROL_AE_MODE_ON);
    b.set(CaptureRequest.CONTROL_AWB_MODE, CaptureRequest.CONTROL_AWB_MODE_AUTO);
    // 固定帧率区间，避免低照度掉帧
    b.set(CaptureRequest.CONTROL_AE_TARGET_FPS_RANGE, new Range<>(30, 30));
    session.setRepeatingRequest(b.build(), captureCallback, bgHandler);
}

// 4) 拍照 Request（可复用同一 Session，不重建）
private void takePicture(CameraCaptureSession session) {
    CaptureRequest.Builder b = cameraDevice.createCaptureRequest(CameraDevice.TEMPLATE_STILL_CAPTURE);
    b.addTarget(imageReader.getSurface());
    b.set(CaptureRequest.JPEG_ORIENTATION, getJpegOrientation());  // 解决照片旋转
    b.set(CaptureRequest.CONTROL_AF_MODE, CaptureRequest.CONTROL_AF_MODE_CONTINUOUS_PICTURE);
    session.capture(b.build(), null, bgHandler);   // 单次提交
}
```

`CaptureRequest` 模板选择：

| 模板 | 用途 | 隐含行为 |
|---|---|---|
| `TEMPLATE_PREVIEW` | 预览 | 高帧率优先，画质次要 |
| `TEMPLATE_STILL_CAPTURE` | 拍照 | 画质优先，允许慢 |
| `TEMPLATE_RECORD` | 录像 | 稳定的帧率，避免 AE 抖动 |
| `TEMPLATE_VIDEO_SNAPSHOT` | 录像中拍照 | 不打断录像流 |
| `TEMPLATE_MANUAL` | 全手动 | 需 FULL level |
| `TEMPLATE_ZERO_SHUTTER_LAG` | 零延迟快门 | 用环形 buffer 回取历史帧 |

对焦与曝光控制常用 Key：

| Key | 说明 |
|---|---|
| `CONTROL_AF_MODE` | `OFF / AUTO / MACRO / CONTINUOUS_VIDEO / CONTINUOUS_PICTURE / EDOF` |
| `CONTROL_AF_TRIGGER` | `START / CANCEL`，与 `CONTROL_AF_STATE` 配合判断对焦完成 |
| `CONTROL_AE_MODE` | `OFF / ON / ON_ALWAYS_FLASH / ON_AUTO_FLASH` |
| `CONTROL_AE_REGIONS` / `CONTROL_AF_REGIONS` | 点测光 / 点对焦（相对 ACTIVE_ARRAY 坐标系） |
| `CONTROL_AE_EXPOSURE_COMPENSATION` | 曝光补偿 EV |
| `SENSOR_EXPOSURE_TIME` / `SENSOR_SENSITIVITY` | 手动快门（ns）/ ISO，需 MANUAL |
| `SCALER_CROP_REGION` | 数码变焦 / 区域裁剪 |
| `CONTROL_AE_TARGET_FPS_RANGE` | 目标帧率区间 |
| `CONTROL_VIDEO_STABILIZATION_MODE` | 视频防抖（会裁切画面） |

### 2.4 YUV / JPEG 处理与经典坑

**变形三件套**（源文档核心结论）：`SurfaceView 尺寸`、`PreviewSize`、`PictureSize` 三者的**宽高比必须尽量一致**，否则出现三种变形：

1. 预览画面拉伸 —— SurfaceView 与 PreviewSize 比例不一致。
2. 照片拉伸 —— PreviewSize 与 PictureSize 比例不一致。
3. 拍照瞬间预览停顿并变形 —— 同上，与部分机型底层实现有关。

**方向问题**：相机传感器默认成像方向是横屏（横边为长边）。竖屏应用必须设置预览方向（`Camera1: setDisplayOrientation`）或拍照方向（`Camera2: JPEG_ORIENTATION`），并用 `ExifInterface` 读写方向：

```java
ExifInterface exif = new ExifInterface(path);
exif.setAttribute(ExifInterface.TAG_ORIENTATION,
        String.valueOf(ExifInterface.ORIENTATION_ROTATE_90));
exif.saveAttributes();          // 一定要 saveAttributes()，否则无效
```

**YUV_420_888 的正确读取**（不要假设一定是 NV21！）：

```java
Image image = reader.acquireLatestImage();
int w = image.getWidth(), h = image.getHeight();
Image.Plane[] p = image.getPlanes();      // [0]=Y  [1]=U  [2]=V
// 注意：pixelStride 可能 >1（U/V 交错），rowStride 含 padding
int ySize = p[0].getRowStride() * h;
int uvSize = p[1].getRowStride() * h / 2;
byte[] nv21 = new byte[w * h * 3 / 2];
p[0].getBuffer().get(...)  // 逐行按 rowStride 取，跳过 padding
image.close();
```

正确姿势是按 `rowStride`/`pixelStride` 逐行拷贝，或用 libyuv / RenderScript（`ScriptIntrinsicYuvToRGB`，源文档提到 easyrs）。

**Camera2 常见 Crash/异常**：

| 异常 | 原因 |
|---|---|
| `CameraAccessException` | 相机被占用 / 权限不足 / 设备策略限制 |
| `IllegalStateException` | 在错误状态调用（同一时刻只能有 1 个 active Session；maxImages 耗尽未 close） |
| `onError: ERROR_CAMERA_IN_USE / ERROR_MAX_CAMERAS_IN_USE` | 相机是**公共资源**，必须及时 `close()` |
| 预览黑屏 | Surface 未 setDefaultBufferSize / Session 未配置完成就提交 |
| 低照度掉帧 | AE 拉长曝光，需限制 `CONTROL_AE_TARGET_FPS_RANGE` |

---

## 三、MediaCodec：编解码核心

### 3.1 MediaCodec 状态机

```
                          createDecoderByType / createEncoderByType
                                       │
                                       ▼
                        ┌──────────────────────────────┐
                        │        Uninitialized          │
                        └──────┬────────────────┬──────┘
                    configure()│                │ 发生错误
                               ▼                ▼
                        ┌─────────────┐   ┌──────────┐
                        │  Configured │   │  Error   │
                        └──────┬──────┘   └──────────┘
                     start()   │
                               ▼
        ┌──────────────────────────────────────────────────┐
        │                    Executing                      │
        │   ┌─────────┐  dequeue  ┌─────────┐  EOS   ┌──────────────┐
        │   │ Flushed │──────────►│ Running │───────►│End-of-Stream │
        │   └────▲────┘           └────┬────┘        └──────────────┘
        │        │ flush()             │ queue EOS input
        └────────┼─────────────────────┼─────────────────────────────┘
                 │               stop()│
                 ▼                     ▼
              (回到 Configured)   ┌──────────┐
                                  │ Released │  ← release() 释放所有资源
                                  └──────────┘

Stopped 子状态：Uninitialized / Configured / Error
Executing 子状态：Flushed / Running / End-of-Stream
```

关键约束：

- `configure()` 只能在 Uninitialized 调用；`start()` 只能在 Configured 调用。
- `flush()` 回到 Flushed，输入 buffer 被丢弃（输出不受影响）。
- `stop()` 回到 Uninitialized，需重新 `configure()`。
- `release()` 后对象彻底不可用。**不用了必须 release**，MediaCodec 占用的是有限的硬件编解码器实例（同一时刻并发实例数受 SoC 限制，常见 4~8 路），不释放会导致其他应用/自己的多路解码失败。

### 3.2 InputBuffer / OutputBuffer 数据流图

```
【A. 同步模式 - 解码（ByteBuffer 输入 / Surface 输出）】

  MediaExtractor                    MediaCodec(Buffer↔Surface)
  ─────────────                     ───────────────────────────
  readSampleData(inBuf,0) ──────┐
                                ▼
                    ┌─── dequeueInputBuffer(timeoutUs) ───┐
                    │  返回 index 或 INFO_TRY_AGAIN_LATER  │
                    └───────────────┬─────────────────────┘
                                    │ getInputBuffer(index) → ByteBuffer
                                    │ put(数据); queueInputBuffer(idx, off, size, ptsUs, flags)
                                    ▼
                        ┌───────────────────────┐
                        │   codec 内部异步工作    │
                        └───────────┬───────────┘
                                    ▼
                    ┌─── dequeueOutputBuffer(info, timeoutUs) ───┐
                    │  INFO_OUTPUT_FORMAT_CHANGED → getOutputFormat()
                    │  INFO_TRY_AGAIN_LATER → 继续等
                    │  index >= 0 → 有效帧
                    └───────────────┬────────────────────────────┘
                                    │ BUFFER_FLAG_END_OF_STREAM → 结束
                                    │ releaseOutputBuffer(index, render=true)  ← Surface 模式直接渲染
                                    ▼
                                 Surface 显示

【B. 异步模式 - 编码（Surface 输入 / ByteBuffer 输出 + Muxer）】

  Camera2 / GL ──draw──► Input Surface（codec.createInputSurface()）
                              │  无需 dequeueInputBuffer，系统自动取帧
                              ▼
                      MediaCodec(encoder)
                              │ setCallback(cb)   ← API 21+，回调在 codec 的内部线程
                              ▼
        onOutputBufferAvailable(codec, idx, info):
              ByteBuffer out = codec.getOutputBuffer(idx);
              if ((info.flags & BUFFER_FLAG_CODEC_CONFIG) != 0) { /* sps/pps，Surface 模式不会来 */ }
              else muxer.writeSampleData(videoTrack, out, info);
              codec.releaseOutputBuffer(idx, false);
        onOutputFormatChanged(codec, fmt):
              videoTrack = muxer.addTrack(fmt); muxer.start();
        onError(codec, e):   // CodecException：可 isRecoverable() / isTransient()
```

### 3.3 同步 vs 异步模式对比

| 维度 | 同步模式（ByteBuffer API） | 异步模式（Callback API） |
|---|---|---|
| 引入版本 | API 16 | API 21（Android 5.0）；API 23 起可在 Running 状态下 setCallback |
| 核心 API | `dequeueInputBuffer` / `dequeueOutputBuffer` | `setCallback(MediaCodec.Callback, Handler)` |
| 线程模型 | 自己开线程跑 while 循环，阻塞式 | codec 内部线程回调，**必须在 setCallback 前 configure（API 21~22）**；回调线程不能做耗时操作 |
| 代码复杂度 | 高：要自己管理超时、EOS、format change | 低：事件驱动，天然不会漏处理 |
| 死锁风险 | 有：输入塞满 + 输出不取 → 互相等待；需要用 `-1`（无限等待）谨慎 + 及时取输出 | 低，但回调中阻塞会卡死 codec 线程 |
| 推荐场景 | 需要精确控制背压、转码/离线处理 | 直播推流、播放器等实时链路（**官方推荐**） |
| 常见坑 | `dequeueOutputBuffer` 超时返回 INFO_TRY_AGAIN_LATER 被误判为错误 | 回调里调 `MediaMuxer.writeSampleData` 阻塞导致 jitter |

`BufferInfo.flags` 的值：

| Flag | 含义 |
|---|---|
| `BUFFER_FLAG_KEY_FRAME` (1) | 关键帧 |
| `BUFFER_FLAG_CODEC_CONFIG` (2) | 编解码配置数据（SPS/PPS / AAC 的 AudioSpecificConfig），**Surface 输入模式不会产生** |
| `BUFFER_FLAG_END_OF_STREAM` (4) | 结束标记，必须 queue 一个空 input 带此 flag，输出侧才能收到 EOS |
| `BUFFER_FLAG_PARTIAL_FRAME` (8) | 部分帧（分包场景） |

### 3.4 MediaFormat 关键参数

编码器必配参数：

| Key | 说明 |
|---|---|
| `KEY_MIME` | `video/avc`(H.264) / `video/hevc` / `audio/mp4a-latm`(AAC) |
| `KEY_WIDTH` / `KEY_HEIGHT` | 编码分辨率（必须是 codec 支持的对齐粒度，常见 16 的倍数） |
| `KEY_BIT_RATE` | 目标码率 bps |
| `KEY_FRAME_RATE` | 帧率（只是提示，实际由送入帧的时间戳决定） |
| `KEY_I_FRAME_INTERVAL` | **I 帧间隔，单位是秒**（不是帧数！），0 = 只有第一帧是 I 帧 |
| `KEY_COLOR_FORMAT` | 编码器输入色彩格式；Surface 模式用 `MediaCodecInfo.CodecCapabilities.COLOR_FormatSurface`，ByteBuffer 模式用 `COLOR_FormatYUV420SemiPlanar`(NV12) 或 `COLOR_FormatYUV420Flexible` |
| `KEY_PROFILE` / `KEY_LEVEL` | H.264 profile/level，见 `MediaCodecInfo.CodecProfileLevel` |
| `KEY_BITRATE_MODE` | 码率控制模式（API 21+） |
| `KEY_MAX_INPUT_SIZE` | ByteBuffer 模式下输入缓冲上限 |
| `KEY_REPEAT_PREVIOUS_FRAME_AFTER` | 画面静止时重复上一帧的时限（省码率，API 24+，部分 SoC 支持） |
| `KEY_OPERATING_RATE` | 工作速率（API 23+），设高可让 codec 跑在实时之上 |
| `KEY_LATENCY` / `KEY_LOW_LATENCY` | 低延迟编码（API 30+），直播场景 |
| `KEY_MAX_FPS_TO_ENCODER` | 限制送入编码器的帧率（API 31+），配合 Camera2 帧率控制 |

码率控制模式（`MediaCodecInfo.EncoderCapabilities`）：

| 模式 | 常量 | 说明 | 适用 |
|---|---|---|---|
| CQ | `BITRATE_MODE_CQ` | 恒定质量，忽略 `KEY_BIT_RATE`，由 `KEY_QUALITY` 控制 | 本地录像、追求画质 |
| VBR | `BITRATE_MODE_VBR` | 可变码率，画面复杂时码率上升 | 点播、对带宽不敏感 |
| CBR | `BITRATE_MODE_CBR` | 恒定码率（**Android 实际是"尽力 CBR"**，短窗口内仍有波动） | 直播推流、带宽受限 |

H.264 profile/level 选择经验：

| Profile | 兼容性 | 压缩率 | 建议 |
|---|---|---|---|
| Baseline | 最好 | 低（无 B 帧、无 CABAC） | 极低端设备/实时通信兜底 |
| Main | 好 | 中 | **直播常用** |
| High | 一般（部分老设备不支持） | 高（CABAC + 8x8 变换） | 本地录制/点播 |

### 3.5 MediaCodec 异步编码完整代码（Surface 输入 + MediaMuxer）

```java
MediaFormat format = MediaFormat.createVideoFormat(MediaFormat.MIMETYPE_VIDEO_AVC, W, H);
format.setInteger(MediaFormat.KEY_COLOR_FORMAT,
        MediaCodecInfo.CodecCapabilities.COLOR_FormatSurface);
format.setInteger(MediaFormat.KEY_BIT_RATE, 4_000_000);
format.setInteger(MediaFormat.KEY_FRAME_RATE, 30);
format.setInteger(MediaFormat.KEY_I_FRAME_INTERVAL, 1);        // 每秒一个 I 帧
format.setInteger(MediaFormat.KEY_BITRATE_MODE,
        MediaCodecInfo.EncoderCapabilities.BITRATE_MODE_CBR);

MediaCodec encoder = MediaCodec.createEncoderByType(MediaFormat.MIMETYPE_VIDEO_AVC);
encoder.setCallback(new MediaCodec.Callback() {
    @Override public void onInputBufferAvailable(MediaCodec c, int idx) {
        // Surface 输入模式无需处理输入，正常不会回调；出现了说明配置错误
    }
    @Override public void onOutputBufferAvailable(MediaCodec c, int idx, MediaCodec.BufferInfo info) {
        ByteBuffer out = c.getOutputBuffer(idx);
        if ((info.flags & MediaCodec.BUFFER_FLAG_CODEC_CONFIG) != 0) {
            info.size = 0;                                     // sps/pps 不写入 sample
        }
        if (info.size > 0 && muxerStarted) {
            out.position(info.offset); out.limit(info.offset + info.size);
            muxer.writeSampleData(videoTrack, out, info);      // 注意 writeSampleData 会修改 position
        }
        c.releaseOutputBuffer(idx, false);
        if ((info.flags & MediaCodec.BUFFER_FLAG_END_OF_STREAM) != 0) { /* 收尾 */ }
    }
    @Override public void onOutputFormatChanged(MediaCodec c, MediaFormat fmt) {
        videoTrack = muxer.addTrack(fmt);                      // 必须在 start() 之前 addTrack
        muxer.start(); muxerStarted = true;
    }
    @Override public void onError(MediaCodec c, MediaCodec.CodecException e) {
        if (e.isRecoverable()) { /* 可恢复：flush 后继续 */ } else { /* 重建 codec */ }
    }
});
encoder.configure(format, null, null, MediaCodec.CONFIGURE_FLAG_ENCODE);
Surface inputSurface = encoder.createInputSurface();           // 必须在 configure 之后、start 之前
encoder.start();

// 停止：signalEndOfInputStream() 通知编码器输入结束（Surface 模式专用 API 18+）
encoder.signalEndOfInputStream();
// 收尾：stop -> release -> muxer.stop -> muxer.release
```

**MediaMuxer 要点**：

| 项 | 说明 |
|---|---|
| 输出格式 | `OutputFormat.MUXER_OUTPUT_MPEG_4`（mp4）、`MUXER_OUTPUT_WEBM`、`MUXER_OUTPUT_3GPP` |
| 轨道限制 | 一路视频 + 一路音频（WebM 还可加字幕）；**不支持多路视频轨** |
| 调用顺序 | `new MediaMuxer(path, fmt)` → `addTrack()`（全部轨道）→ `start()` → `writeSampleData()` → `stop()` → `release()` |
| 时间戳 | 必须单调递增，单位微秒；音视频轨时间基可以不同但都由你换算 |
| 坑 | mp4 必须调用 `stop()`，否则 moov box 写不出来，文件损坏；`writeSampleData` 会修改 ByteBuffer 的 position |
| 方向 | `muxer.setOrientationHint(degrees)` 写的是显示方向矩阵，不旋转像素 |

**MediaExtractor 解封装**：

```java
MediaExtractor extractor = new MediaExtractor();
extractor.setDataSource(path);
for (int i = 0; i < extractor.getTrackCount(); i++) {
    MediaFormat fmt = extractor.getTrackFormat(i);
    String mime = fmt.getString(MediaFormat.KEY_MIME);
    if (mime.startsWith("video/")) {
        videoTrack = i; extractor.selectTrack(i);
        codec = MediaCodec.createDecoderByType(mime);
        codec.configure(fmt, surface, null, 0); codec.start();
    }
}
ByteBuffer in = ByteBuffer.allocate(...);
while (true) {
    int sz = extractor.readSampleData(in, 0);
    if (sz < 0) { codec.queueInputBuffer(idx, 0, 0, 0, BUFFER_FLAG_END_OF_STREAM); break; }
    long pts = extractor.getSampleTime();                       // 微秒
    codec.queueInputBuffer(idx, 0, sz, pts, extractor.getSampleFlags());
    extractor.advance();                                        // 不 advance 会死循环
}
```

### 3.6 硬编硬解 vs 软编软解

| 维度 | 硬编/硬解（MediaCodec） | 软编/软解（x264/x265 + FFmpeg） |
|---|---|---|
| 性能 | 高（专用 DSP/VPU），功耗低 | 低（吃 CPU，发热） |
| 兼容性 | **差**：不同 SoC/ROM 能力差异大，存在大量黑屏、绿边、花屏 | 好：纯 CPU，行为一致可预期 |
| 可控性 | 低：封装在 OMX/ codec2 里，参数有限 | 高：x264 参数丰富，码控精细 |
| 画质/压缩率 | 一般（同码率下通常略逊于 x264 veryslow） | 高（x264 medium 以上通常优于硬编） |
| 体积 | 0（系统自带） | libx264 约 1~2MB so，libx265 更大 |
| 延迟 | 低（配合低延迟配置） | 较高 |
| 典型坑 | 见下 | 低端机 CPU 打满、ARM 上编译优化 |

**硬编硬解的经典坑与兜底**：

1. **能力查询不可信**：`MediaCodecList` 报支持不等于真能编。必须真跑一遍，出现 `CodecException` 或输出异常就降级到软编。
2. **分辨率/对齐限制**：部分 codec 只支持宽高为 16 的倍数（甚至 64）；H.264 level 限制了最大分辨率×帧率。
3. **颜色空间不一致**：`COLOR_FormatYUV420SemiPlanar` 在部分厂商实现里实际是 NV21 而非 NV12，导致色度反了 → **优先用 Surface 输入模式**，或按 `COLOR_FormatYUV420Flexible` + 逐帧按 stride 拷贝。
4. **SPS/PPS 丢失**：ByteBuffer 模式需要在收到 `BUFFER_FLAG_CODEC_CONFIG` 时把数据保存下来（直播时把它作为第一个 packet 发出去）；Surface 模式下 codec 自己处理。
5. **并发实例上限**：同时创建太多 MediaCodec 会失败（`CodecException: Error 0xfffffff4` 等），需要池化 + 串行化。
6. **Seek 后花屏**：seek 到下一段非 IDR 位置会花屏，必须从最近的 IDR 开始解码并丢弃到目标 pts。
7. **MediaCodec 在后台/息屏**：部分 ROM 限制，需要 `KEY_PRIORITY` 或前台服务。
8. **[补充] Android 12+ codec2**：底层由 OMX 迁移到 Codec2.0，行为差异需在真机回归。

### 3.7 低延迟编码配置清单

```
1) KEY_BITRATE_MODE = BITRATE_MODE_CBR          → 码率平稳，网络友好
2) KEY_I_FRAME_INTERVAL = 1~2 秒                → 太短码率暴涨，太长首帧/seek 慢
3) 关闭 B 帧（多数 Android 硬编默认就不开）      → 消除重排序延迟
4) KEY_LATENCY / KEY_LOW_LATENCY（API 30+）      → 请求低延迟管线
5) KEY_OPERATING_RATE = 帧率数（API 23+）        → 告诉 codec 别按自己的节奏攒帧
6) 输出不等 buffer 攒够就发（避免应用层缓冲）
7) Camera2 用 CONTROL_AE_TARGET_FPS_RANGE 锁 30fps
8) 编码器输入用 Surface，避免 YUV→Java→native 拷贝
```

---

## 四、OpenGL ES 渲染

### 4.1 OpenGL ES 渲染管线（纯文本）

```
                        ┌──────────────────────────────────────────┐
   顶点数据              │             OpenGL ES 渲染管线             │
   (VBO / 顶点数组)      └──────────────────────────────────────────┘
        │
        ▼
  ┌───────────────┐
  │  顶点着色器    │  attribute: aPosition / aTexCoord / aColor
  │ Vertex Shader │  uniform:   uMVPMatrix / uTexMatrix
  └───────┬───────┘  varying:   vTexCoord（传给片元）
          ▼
  ┌───────────────┐
  │  图元装配      │  glDrawArrays(TRIANGLES/...) → 点/线/三角形
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │  光栅化        │  图元 → 片段(fragment)，并对 varying 做插值
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │  片元着色器    │  sampler2D / samplerExternalOES → gl_FragColor
  │Fragment Shader│  在这里做：滤镜/LUT/美颜/磨皮/水印/降噪
  └───────┬───────┘
          ▼
  ┌───────────────┐
  │ 逐片段操作     │  裁剪 → 深度测试 → 模板测试 → 混合(Blend) → 抖动
  └───────┬───────┘
          ▼
    Framebuffer（默认窗口 FBO 或 用户 FBO / 纹理附件）
          │
          ▼
    eglSwapBuffers(eglDisplay, eglSurface)  → 上屏
```

### 4.2 EGL 与 GLThread

```
┌──────────────────────────────────────────────────────────────┐
│                        EGL 上下文关系                          │
│                                                               │
│  EGLDisplay  ──eglInitialize──►  与本地窗口系统建立连接          │
│      │                                                        │
│      ├─ eglChooseConfig ──► EGLConfig (RGBA/深度/模板/MSAA)     │
│      │                                                        │
│      ├─ eglCreateContext(dpy, cfg, shareCtx, attribs) ──► EGLContext
│      │        ↑ 一个线程只能 makeCurrent 一个 context           │
│      │                                                        │
│      └─ eglCreateWindowSurface(dpy, cfg, Surface) ──► EGLSurface
│            或 eglCreatePbufferSurface（离屏，无窗口）            │
│                                                               │
│  绑定：eglMakeCurrent(dpy, drawSurface, readSurface, ctx)      │
│  交换：eglSwapBuffers(dpy, drawSurface)                        │
└──────────────────────────────────────────────────────────────┘

GLThread 生命周期（GLSurfaceView 内部模型）：
  onSurfaceCreated  → 建 EGLContext、编译 shader、建纹理/FBO
  onSurfaceChanged  → glViewport(0,0,w,h)、重算投影矩阵
  onDrawFrame       → 绘制 + eglSwapBuffers
  onSurfaceDestroyed→ 销毁资源、eglDestroyContext
```

要点：
- `EGLContext` 与线程绑定（`eglMakeCurrent`），**GL 资源不能在线程间直接共享**，需要 `shareContext` 或 `SurfaceTexture` 跨线程传递。
- `GLSurfaceView` 默认 `RENDERMODE_WHEN_DIRTY`（按需渲染）与 `RENDERMODE_CONTINUOUSLY`（60fps 循环），预览/相机用前者配合 `requestRender()`。
- `TextureView` 必须在**硬件加速**窗口中使用；`SurfaceView` 开独立 Window，不受 View 属性变换控制（不能平移缩放），但性能更好、有独立的 SurfaceFlinger 层。

### 4.3 着色器代码（Camera 预览 + OES 外部纹理）

```glsl
// 顶点着色器（Camera 预览必须配 uTexMatrix 做坐标变换）
attribute vec4 aPosition;
attribute vec4 aTexCoord;
uniform   mat4 uMVPMatrix;
uniform   mat4 uTexMatrix;    // 来自 SurfaceTexture.getTransformMatrix()
varying   vec2 vTexCoord;
void main() {
    gl_Position = uMVPMatrix * aPosition;
    vTexCoord   = (uTexMatrix * aTexCoord).xy;
}
```

```glsl
// 片元着色器：OES 外部纹理（相机/解码器输出）
#extension GL_OES_EGL_image_external : require
precision mediump float;
uniform samplerExternalOES uTexture;   // 注意：不是 sampler2D
varying vec2 vTexCoord;
void main() {
    vec4 c = texture2D(uTexture, vTexCoord);
    // 示例：简单灰度滤镜
    float g = dot(c.rgb, vec3(0.299, 0.587, 0.114));
    gl_FragColor = vec4(vec3(g), c.a);
}
```

```java
// 1) 创建 OES 纹理并包成 SurfaceTexture
int[] tex = new int[1];
GLES20.glGenTextures(1, tex, 0);
GLES20.glBindTexture(GLES11Ext.GL_TEXTURE_EXTERNAL_OES, tex[0]);
GLES20.glTexParameterf(GLES11Ext.GL_TEXTURE_EXTERNAL_OES,
        GLES20.GL_TEXTURE_MIN_FILTER, GLES20.GL_LINEAR);
GLES20.glTexParameterf(GLES11Ext.GL_TEXTURE_EXTERNAL_OES,
        GLES20.GL_TEXTURE_WRAP_S, GLES20.GL_CLAMP_TO_EDGE);   // OES 纹理不支持 REPEAT
GLES20.glTexParameterf(GLES11Ext.GL_TEXTURE_EXTERNAL_OES,
        GLES20.GL_TEXTURE_WRAP_T, GLES20.GL_CLAMP_TO_EDGE);
SurfaceTexture st = new SurfaceTexture(tex[0]);
st.setOnFrameAvailableListener(() -> glSurfaceView.requestRender());

// 2) 绘制前取变换矩阵
st.updateTexImage();
st.getTransformMatrix(texMatrix);     // 处理 OES 的 Y 轴翻转与裁剪
GLES20.glUseProgram(program);
int loc = GLES20.glGetUniformLocation(program, "uTexMatrix");
GLES20.glUniformMatrix4fv(loc, 1, false, texMatrix, 0);

// 3) FBO 离屏渲染（滤镜链/美颜）
int[] fbo = new int[1], fboTex = new int[1];
GLES20.glGenFramebuffers(1, fbo, 0);
GLES20.glGenTextures(1, fboTex, 0);
GLES20.glBindTexture(GLES20.GL_TEXTURE_2D, fboTex[0]);
GLES20.glTexImage2D(GLES20.GL_TEXTURE_2D, 0, GLES20.GL_RGBA, w, h, 0,
        GLES20.GL_RGBA, GLES20.GL_UNSIGNED_BYTE, null);
GLES20.glBindFramebuffer(GLES20.GL_FRAMEBUFFER, fbo[0]);
GLES20.glFramebufferTexture2D(GLES20.GL_FRAMEBUFFER, GLES20.GL_COLOR_ATTACHMENT0,
        GLES20.GL_TEXTURE_2D, fboTex[0], 0);
// ... 绘制到 FBO（第一遍：美颜/磨皮），再以 fboTex 为输入绘制到窗口（第二遍：LUT/水印）
```

### 4.4 OpenGL ES 2.0 vs 3.0

| 维度 | GLES 2.0 | GLES 3.0 |
|---|---|---|
| 引入 | Android 2.2（API 8） | Android 4.3（API 18） |
| 着色器语言 | GLSL ES 1.00（`attribute`/`varying`/`gl_FragColor`） | GLSL ES 3.00（`in`/`out`/自定义 out 变量，`#version 300 es` 必须首行） |
| 纹理 | `GL_TEXTURE_2D` / OES | 增加 `TEXTURE_2D_ARRAY`、`TEXTURE_3D`、浮点纹理、整数纹理 |
| 关键特性 | 基础管线 | **VAO**、UBO、Transform Feedback、MRT（多渲染目标）、Instancing、Occlusion Query、`glBlitFramebuffer` |
| 像素格式 | 有限 | 支持 `RGBA16F`/`R11F_G11F_B10F` 等浮点格式（HDR） |
| 拷贝 | 只能重绘 | `glBlitFramebuffer` / PBO 异步读回（`glReadPixels` 阻塞是性能杀手） |
| MSAA | 依赖 EGL 配置 | 原生支持多样本 FBO |
| 兼容度 | 几乎 100% | 现代设备 98%+，但老设备/模拟器可能缺 |
| 建议 | 兼容兜底 | 新项目用 3.0，同时保留 2.0 fallback |

### 4.5 美颜/滤镜链路与 Vulkan 取舍

```
Camera2 → OES 纹理 → [Pass 1] 磨皮(双边滤波/高斯) → FBO A
                  → [Pass 2] 美白/LUT 查表(3D LUT 纹理) → FBO B
                  → [Pass 3] 瘦脸大眼(网格形变 warp) → FBO C
                  → [Pass 4] 贴纸/水印混合(glEnable(GL_BLEND)) → 编码器 Input Surface
                                                                （或直接绘制到预览 Surface）
```

性能要点：
- 分辨率决定一切：磨皮等大卷积核建议在 **1/2 或 1/4 分辨率**的 FBO 上做，再上采样混合。
- 减少 `glReadPixels`（会强制 GPU→CPU 同步，几十毫秒级），必须回读时用 **PBO（GLES 3.0）+ 延迟一帧读**。
- 多 Pass 复用 FBO，避免每帧 `glGenFramebuffers`。
- 纹理上传用 `glTexSubImage2D` 而不是 `glTexImage2D`（后者每次重新分配显存）。

**OpenGL ES vs Vulkan**：

| 维度 | OpenGL ES | Vulkan |
|---|---|---|
| API 风格 | 状态机，驱动替你做大量隐式同步/资源跟踪 | 显式：自己管内存、同步（fence/semaphore）、命令缓冲 |
| 驱动开销 | 高（每次 draw call 有驱动开销） | 低（批处理命令缓冲，多线程录制） |
| 开发成本 | 低 | 高（几百行代码才画出一个三角形） |
| Android 支持 | 全版本 | Android 7.0+（API 24），Android 9+ 要求新设备支持 1.1 |
| 调试 | 成熟 | 需要 Validation Layer，崩溃难查 |
| 建议 | 滤镜/美颜/相机预览，GLES 足够 | 重度 3D/游戏/需要极致多核利用时 |

---

## 五、音频：AudioRecord / AudioTrack / OpenSL ES / AAudio / Oboe

### 5.1 音频采集与播放链路图

```
【采集】                                      【播放】
麦克风 → AudioRecord(PCM)                    PCM → AudioTrack(MODE_STREAM)
  或   → OpenSL ES(SLRecordItf)                 或 → OpenSL ES(缓冲队列回调)
  或   → AAudio / Oboe(低延迟)                  或 → AAudio / Oboe
           │                                        │
           ▼                                        ▼
   MediaCodec(AAC 编码)                     AudioTrack(MODE_STATIC 短音)
           │                                        │
           ▼                                        ▼
   推流 / MediaMuxer                         AudioFlinger → HAL → 扬声器/蓝牙
```

### 5.2 音频 API 对比（高频）

| API | 引入 | 数据格式 | 延迟 | 线程 | 适用场景 |
|---|---|---|---|---|---|
| `MediaPlayer` | API 1 | 封装后的压缩格式（mp3/aac/...） | 高 | 内部封装 | 简单播放，不需要处理 PCM |
| `AudioTrack` | API 3 | **仅 PCM** | 中（几十 ms） | Java 线程 write | 通用 PCM 播放、播放器输出 |
| `AudioRecord` | API 3 | **仅 PCM** | 中 | Java 线程 read | 采集 |
| `SoundPool` | API 1 | 压缩/PCM | 低（预加载） | 内部 | 游戏音效、短音（限制 1MB/声道） |
| `OpenSL ES` | API 9 (Android 2.3) | PCM | 较低 | native 回调 | NDK 播放器、需要 native 链路 |
| `AAudio` | API 26 (Android 8.0) | PCM | **最低**（MMAP 模式） | native 回调 | 专业音频、乐器、VoIP |
| `Oboe` | Jetpack 库 | PCM | 最低 | native 回调 | **[补充] Google 官方 C++ 封装，API 26+ 走 AAudio，以下自动回退 OpenSL ES** |
| `MediaCodec(AAC)` | API 16 | 压缩 | — | — | 编解码 |

选择建议：
- 只播 mp3/aac 文件 → `MediaPlayer` / `ExoPlayer`。
- 要拿到 PCM 做处理（变声、混音、可视化）→ `AudioTrack` + `AudioRecord` 或解码到 PCM。
- 要低延迟（<20ms 往返，如乐器、实时耳返）→ `AAudio`/`Oboe`，并检查 `AudioManager.getProperty(PROPERTY_OUTPUT_FRAMES_PER_BUFFER)` 与 `PROPERTY_SUPPORTS_MMAP`。

### 5.3 AudioTrack 的两种模式

| 模式 | 常量 | 工作方式 | 缓冲区 | 适用 |
|---|---|---|---|---|
| 静态 | `MODE_STATIC` | 一次性 `write()` 全部数据后 `play()` | 小，一次性分配 | 短音效、提示音（几十 ms~几秒） |
| 流式 | `MODE_STREAM` | 边 `write()` 边播，write 阻塞直到数据被消费 | 需计算 `getMinBufferSize()` | 音乐、网络流、实时播放 |

```java
// 现代写法（API 21+ 推荐 Builder + AudioAttributes，替代已废弃的 STREAM_MUSIC）
AudioAttributes attrs = new AudioAttributes.Builder()
        .setUsage(AudioAttributes.USAGE_MEDIA)
        .setContentType(AudioAttributes.CONTENT_TYPE_MUSIC)
        .build();
AudioFormat fmt = new AudioFormat.Builder()
        .setSampleRate(44100)
        .setChannelMask(AudioFormat.CHANNEL_OUT_STEREO)
        .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
        .build();
int minBuf = AudioTrack.getMinBufferSize(44100,
        AudioFormat.CHANNEL_OUT_STEREO, AudioFormat.ENCODING_PCM_16BIT);
AudioTrack track = new AudioTrack.Builder()
        .setAudioAttributes(attrs)
        .setAudioFormat(fmt)
        .setBufferSizeInBytes(minBuf * 2)
        .setTransferMode(AudioTrack.MODE_STREAM)
        .build();
track.play();
track.write(pcmBytes, 0, pcmBytes.length);   // MODE_STREAM 下会阻塞
// 结束：track.stop(); track.flush(); track.release();
```

`AudioTrack.getMinBufferSize()` 返回的是**保证不 underrun 的最小值**，实际工程上取 2~4 倍，并在低延迟场景权衡（buffer 越大延迟越大）。

### 5.4 AudioRecord 采集

```java
int minBuf = AudioRecord.getMinBufferSize(
        16000, AudioFormat.CHANNEL_IN_MONO, AudioFormat.ENCODING_PCM_16BIT);
AudioRecord record = new AudioRecord.Builder()
        .setAudioSource(MediaRecorder.AudioSource.MIC)      // 或 VOICE_COMMUNICATION（带 AEC/NS）
        .setAudioFormat(new AudioFormat.Builder()
                .setSampleRate(16000)
                .setChannelMask(AudioFormat.CHANNEL_IN_MONO)
                .setEncoding(AudioFormat.ENCODING_PCM_16BIT).build())
        .setBufferSizeInBytes(minBuf * 2)
        .build();
record.startRecording();
// 循环：int n = record.read(buf, 0, buf.length); 若 n < 0 → 错误码(ERROR_INVALID_OPERATION 等)
```

`AudioSource` 选择很关键：

| Source | 说明 |
|---|---|
| `MIC` | 原始麦克风，可能带自动增益 |
| `VOICE_COMMUNICATION` | **带回声消除 AEC + 噪声抑制**，VoIP/直播连麦必选 |
| `VOICE_RECOGNITION` | 语音识别优化 |
| `CAMCORDER` | 录像定向拾音 |
| `UNPROCESSED` | 未经处理（API 24+），算法自研时用 |

### 5.5 音频焦点 AudioFocus（Android 8+ / 12）

焦点管理的**黄金准则**（源文档重点）：

1. 即将开始播放前调用 `requestAudioFocus()`，并验证返回 `AUDIOFOCUS_REQUEST_GRANTED`。
2. 其他应用获得焦点时：停止/暂停播放，或降低音量（ducking）。
3. 播放停止后 `abandonAudioFocusRequest()`。

```
Android 8.0(API 26) 之前：requestAudioFocus(listener, streamType, durationHint)
                           abandonAudioFocus(listener)
Android 8.0(API 26) 起  ：requestAudioFocus(AudioFocusRequest)           ← 必须传
                           abandonAudioFocusRequest(AudioFocusRequest)   ← 必须用同一个实例
Android 12(API 31) 起   ：[补充] 系统对失去焦点的应用强制淡出(fade out)；
                          通话结束时系统会自动恢复被抢占的应用
```

焦点类型与触发的回调：

| 请求类型 | 触发其他应用收到 |
|---|---|
| `AUDIOFOCUS_GAIN` | `AUDIOFOCUS_LOSS` |
| `AUDIOFOCUS_GAIN_TRANSIENT` | `AUDIOFOCUS_LOSS_TRANSIENT` |
| `AUDIOFOCUS_GAIN_TRANSIENT_EXCLUSIVE` | `AUDIOFOCUS_LOSS_TRANSIENT`（录音/语音识别用） |
| `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK` | `AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK` |

返回值：`AUDIOFOCUS_REQUEST_GRANTED` / `AUDIOFOCUS_REQUEST_FAILED` / `AUDIOFOCUS_REQUEST_DELAYED`。

```java
AudioManager am = (AudioManager) ctx.getSystemService(Context.AUDIO_SERVICE);
AudioFocusRequest focusRequest;
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    focusRequest = new AudioFocusRequest.Builder(AudioManager.AUDIOFOCUS_GAIN)
            .setAudioAttributes(new AudioAttributes.Builder()
                    .setUsage(AudioAttributes.USAGE_MEDIA)
                    .setContentType(AudioAttributes.CONTENT_TYPE_MUSIC).build())
            .setAcceptsDelayedFocusGain(true)      // 通话中被锁定时延迟授予
            .setWillPauseWhenDucked(true)          // 被 duck 时暂停而非降音量（听书类）
            .setOnAudioFocusChangeListener(focusChange -> {
                switch (focusChange) {
                    case AudioManager.AUDIOFOCUS_GAIN:                    resume(); break;
                    case AudioManager.AUDIOFOCUS_LOSS:                    pause(); abandon(); break;
                    case AudioManager.AUDIOFOCUS_LOSS_TRANSIENT:          pause(); break;
                    case AudioManager.AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK: lowerVolume(); break;
                }
            }, handler)
            .build();
    int res = am.requestAudioFocus(focusRequest);
    // 返回 AUDIOFOCUS_REQUEST_DELAYED 时不播，等 onAudioFocusChange(GAIN) 再播
}
```

车载场景的**强制要求**（源文档强调）：音频焦点不是强制的——失去焦点后你依然可以出声，但**车载应用绝对不能这么做**。司机同时使用收音机和导航，若导航提示音被压制可能导致偏航甚至事故。所以车载必须严格响应 `AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK`。

### 5.6 OpenSL ES 使用流程（源文档）

```
1. 创建接口对象   slCreateEngine → SLObjectItf engineObject → Realize → GetInterface(SL_IID_ENGINE)
2. 设置混音器     CreateOutputMix → Realize
3. 创建播放器/录音器 CreateAudioPlayer(SLDataLocator_AndroidSimpleBufferQueue, SLDataSink_OutputMix)
                     或 CreateAudioRecorder(SLDataLocator_IODevice, SL_DATALOCATOR_ANDROIDBUFFERQUEUE)
4. 设置缓冲队列和回调 RegisterCallback(slBufferQueueItf, callback) → 用 PCM 填充/消费
5. 设置播放状态   SetPlayState(SL_PLAYSTATE_PLAYING)
6. 启动回调函数   (*bq)->Enqueue(bq, buf, size) → 回调中继续 Enqueue，形成流水线
```

OpenSL ES 可播放 url、assets 中的文件、mp3（`SLDataLocator_URI` / `SLDataLocator_AndroidFD`）。它的价值在于**整个链路在 native 层**，避免 PCM 在 Java/native 之间来回拷贝，且缓冲队列回调在 native 线程，抖动比 Java 层小。

### 5.7 低延迟音频与蓝牙延迟

| 场景 | 典型往返延迟 | 说明 |
|---|---|---|
| 普通 AudioTrack(STREAM) | 50~120 ms | buffer 越大越稳但越慢 |
| OpenSL ES | 30~60 ms | |
| AAudio MMAP（独占 + 无 DSP 后处理） | **10~20 ms** | 需 `PROPERTY_SUPPORTS_MMAP` 且 `PROPERTY_MMAP_EXCLUSIVE` |
| 蓝牙 A2DP | **额外 150~300 ms** | 编码(SBC/AAC/LDAC) + 传输 + 解码 |

低延迟优化清单：

1. 用 `AAudio`/`Oboe`，`setPerformanceMode(PERFORMANCE_MODE_LOW_LATENCY)`，`sharingMode = EXCLUSIVE`。
2. 采样率用设备原生值（`AudioManager.getProperty(PROPERTY_OUTPUT_SAMPLE_RATE)`），避免重采样。
3. buffer size 用 `PROPERTY_OUTPUT_FRAMES_PER_BUFFER` 的整数倍，回调中按 burst 读写。
4. 回调线程**绝对不能**：`malloc`、加锁、文件 IO、JNI 调用、打日志。
5. 蓝牙：A2DP 延迟无法从 App 侧消除，只能做**音画同步补偿**（视频延迟播放约 200ms）；通话走 `VOICE_COMMUNICATION` + SCO/HFP。
6. 用 `AudioTrack.setPlaybackPositionUpdateListener` 或 AAudio 的 `getTimestamp()` 做精确同步。

---

## 六、MediaPlayer / MediaSession 与车载多媒体

### 6.1 MediaPlayer 状态机（源文档重点）

```
                      new MediaPlayer() / reset()
                               │
                               ▼
                       ┌──────────────┐
                       │     Idle     │ ◄─────────────┐
                       └──────┬───────┘               │
              setDataSource() │                       │ reset()
                               ▼                       │
                       ┌──────────────┐                │
                       │ Initialized  │                │
                       └──────┬───────┘                │
       prepare() / prepareAsync() │                    │
                ┌──────────────┴───────┐               │
                ▼                      ▼               │
      ┌──────────────┐        ┌──────────────┐         │
      │  Prepared    │ ◄──────│  Preparing   │         │
      └──────┬───────┘ 异步完成└──────────────┘         │
             │ start()                                  │
             ▼                                          │
      ┌──────────────┐   pause()   ┌──────────┐         │
      │   Started    │ ◄─────────► │  Paused  │         │
      └──────┬───────┘             └──────────┘         │
             │ 播放到末尾                                │
             ▼                                          │
      ┌────────────────────┐                            │
      │ PlaybackCompleted  │ ──start()──► Started        │
      └────────────────────┘                            │
      stop() → Stopped ──prepare()──► Prepared ─────────┘
      任意状态出错 ──► Error ──► release() ──► End
```

关键约束：
- **Idle 状态下调用** `getCurrentPosition()/getDuration()/start()/stop()/prepare()` 等会触发 `onError` 并进入 Error（源文档明确列举）。
- `prepare()` 是同步耗时操作，**不要在主线程**；用 `prepareAsync()` + `setOnPreparedListener`。
- `MediaPlayer.create()` 内部已 prepare，可直接 `start()`。
- 后台播放必须放 Service；需要 `WAKE_LOCK` 权限 + `setWakeMode()`；流媒体还需 `WifiLock`。
- 必须 `release()`，否则占用有限的媒体服务资源。
- Android 8.0+ 支持 DRM（`MediaDrm` 高层封装）。

### 6.2 MediaSession 框架（C/S 架构）

```
      客户端（UI / 车机 Launcher / 通知栏 / Widget）
      ┌──────────────────────────────────────────────┐
      │  MediaBrowser.connect()                       │
      │      └─► onGetRoot() ─► BrowserRoot           │
      │      └─► subscribe() ─► onLoadChildren()      │
      │  MediaBrowser.getSessionToken()               │
      │      └─► MediaController(ctx, token)          │
      │            ├─ registerCallback(Callback)      │
      │            ├─ transportControls.play()/pause()│
      │            └─ playbackInfo / metadata         │
      └────────────────────┬─────────────────────────┘
                           │ Binder
      服务端（Service）     ▼
      ┌──────────────────────────────────────────────┐
      │  MediaBrowserService                          │
      │   ├─ MediaSession (setCallback /              │
      │   │   setPlaybackState / setMetadata)          │
      │   └─ Player (MediaPlayer / ExoPlayer)          │
      └──────────────────────────────────────────────┘
```

四个核心成员：

| 角色 | 端 | 说明 |
|---|---|---|
| `MediaBrowser` | 客户端 | 连接 Service、订阅媒体树。**不是线程安全的**，所有调用必须在构造它的线程 |
| `MediaController` | 客户端 | 发送控制指令，**线程安全**；必须在 `MediaBrowser` 连接成功后创建；`MEDIA_CONTENT_CONTROL` 权限需系统级应用（车载应用通常就是系统级） |
| `MediaBrowserService` | 服务端 | 承载 Player 和 MediaSession；必须复写 `onGetRoot()`（返回 null 可拒绝连接）和 `onLoadChildren()` |
| `MediaSession` | 服务端 | 受控端，通过 `MediaSession.Callback` 接收指令；`PlaybackState` 同步播放状态，`MediaMetadata` 同步元信息 |

`MediaBrowserService.Result` 用法要点：异步返回前先 `result.detach()`，再 `result.sendResult()`。

```kotlin
class MediaService : MediaBrowserService() {
    private lateinit var mediaSession: MediaSession
    override fun onCreate() {
        super.onCreate()
        mediaSession = MediaSession(this, "TAG")
        mediaSession.setCallback(object : MediaSession.Callback() {
            override fun onPlay() {
                // 车载应用：别忘了处理音频焦点
                mediaSession.isActive = true
                mediaSession.setPlaybackState(
                    PlaybackState.Builder()
                        .setState(PlaybackState.STATE_PLAYING, position, 1f)
                        .build())
            }
        })
        sessionToken = mediaSession.sessionToken
    }
    override fun onGetRoot(clientPackageName: String, clientUid: Int,
                           rootHints: Bundle?): BrowserRoot? = BrowserRoot(ROOT_ID, null)
    override fun onLoadChildren(parentId: String,
                                result: Result<MutableList<MediaBrowser.MediaItem>>) {
        result.detach()          // 允许稍后 sendResult
        result.sendResult(list)  // 从媒体库查询后返回
    }
}
```

Manifest 注册：

```xml
<service android:name=".MediaService" android:label="@string/service_name">
    <intent-filter>
        <action android:name="android.media.browse.MediaBrowserService" />
    </intent-filter>
</service>
```

**播放器选型**：`MediaPlayer`（简单，格式支持取决于 ROM） vs `ExoPlayer`（Google 出品，基于 MediaCodec，可定制 `DataSource`/`Renderer`，支持 DASH/HLS/SmoothStreaming，可随 App 升级不依赖 ROM）。新项目优先 ExoPlayer。

**SurfaceView vs TextureView**：

| | SurfaceView | TextureView |
|---|---|---|
| 窗口 | 独立 Window，独立 SurfaceFlinger 层 | 普通 View，在 View 树中作为硬件加速层 |
| 变换 | **不能**平移/缩放/旋转（不受 View 属性控制） | 可以任意变换、动画 |
| 性能 | 高（独立合成，功耗低） | 略低（需经过 GPU 合成） |
| 延迟 | 低 | 高 1~3 帧 |
| 适用 | 全屏播放、相机预览 | 列表内播放、需要动画/圆角/缩放 |

---

## 七、FFmpeg

### 7.1 FFmpeg 库组成

| 库 | 职责 |
|---|---|
| `libavcodec` | 编解码核心（H.264/HEVC/AAC/MP3...），含 `allcodecs.c` 注册、`avcodec.h` 结构体 |
| `libavformat` | 容器封装/解封装 + 协议（file/http/rtmp/hls），`avio`/`aviobuf` IO 层 |
| `libavutil` | 公共工具：像素格式宏、大小端转换、数学、rational（分数/时基） |
| `libswscale` | 视频缩放、色彩空间转换（YUV↔RGB），`sws_scale()` |
| `libswresample` | 音频重采样、混音、声道/采样格式转换 |
| `libavfilter` | 滤镜：加水印、变速、变声、混音、裁剪 |
| `libavdevice` | 设备输入输出（摄像头、屏幕录制） |
| `libpostproc` | 后处理（去块效应等） |

工具：`ffmpeg`（转码）、`ffplay`（播放，基于 SDL）、`ffprobe`（分析）、`ffserver`（流媒体服务器，已废弃）。

FFmpeg 内部**三层抽象**（源码结构图核心）：

```
架构函数区（左）  →  URLProtocol（右上，协议层：file/rtmp/udp/http）
                      url_open / url_read / url_write / url_seek / url_close
                 →  AVInputFormat / AVOutputFormat（右中，封装层）
                      读：read_probe / read_header / read_packet / read_seek / read_close
                      写：write_header / write_packet / write_trailer
                 →  AVCodec（右下，编解码层）
                      init / decode / encode2 / close
```

例：FLV 走 `ff_flv_demuxer` → `flv_read_packet()`；H.264 解码走 `ff_h264_decoder` → `h264_decode_frame()` → `decode_nal_units()`；x264 编码走 `ff_libx264_encoder` → `X264_frame()` → `x264_encoder_encode()`。

### 7.2 关键数据结构

| 结构 | 职责 | 关键字段 |
|---|---|---|
| `AVFormatContext` | 全局上下文，统领一切 | `iformat`、`nb_streams`、`streams[]`、`duration`（微秒）、`bit_rate` |
| `AVInputFormat` | 每种封装格式一个 | `name`、`extensions`、读写函数指针 |
| `AVStream` | 每条流一个 | `codec`(AVCodecContext)、`time_base`、`r_frame_rate` |
| `AVCodecContext` | 编解码上下文 | `width/height/pix_fmt`、`sample_rate/channels/sample_fmt` |
| `AVCodec` | 编解码器 | `name`、`type`、`id` |
| `AVPacket` | **一帧压缩数据** | `pts`、`dts`、`data`、`size`、`stream_index` |
| `AVFrame` | **一帧解码后数据** | `data[]`、`linesize[]`（=stride）、`key_frame`、`pict_type` |

### 7.3 完整转码流程（解复用 → 解码 → 重采样/缩放 → 编码 → 复用）

```
  输入文件(mp4)
      │
      ▼ avformat_open_input() + avformat_find_stream_info()
  AVFormatContext ──► AVStream(video) / AVStream(audio)
      │
      ▼ av_read_frame(&pkt)                      循环读压缩包
  AVPacket (H.264 / AAC)                         注意按 pkt.stream_index 分流
      │
      ├─► avcodec_send_packet() / avcodec_receive_frame()  （新 API，取代 avcodec_decode_video2）
      │           ▼
      │       AVFrame (YUV420P / PCM)   ← linesize[0] ≠ width，有 padding
      │           ▼
      │       sws_scale() 缩放/转像素格式      swr_convert() 重采样
      │           ▼
      │       AVFrame (目标格式：NV12 / 目标采样率+声道)
      │           ▼
      └─► avcodec_send_frame() / avcodec_receive_packet()
                  ▼
              AVPacket (目标编码)
                  ▼
              av_interleaved_write_frame()  ← 必须在 av_write_header() 之后
                  ▼
              av_write_trailer() + 释放资源
```

最小解封装骨架（源文档示例；注意 `av_register_all()` 在 FFmpeg 4.0+ 已废弃）：

```c
#include <libavformat/avformat.h>
#include <libavutil/log.h>
int main(int argc, char *argv[]) {
    AVFormatContext *fmt_ctx = NULL;
    av_log_set_level(AV_LOG_DEBUG);
    // FFmpeg >= 4.0 不再需要 av_register_all()
    int ret = avformat_open_input(&fmt_ctx, "./test.mp4", NULL, NULL);
    if (ret < 0) { av_log(NULL, AV_LOG_ERROR, "cannot open: %s\n", av_err2str(ret)); return -1; }
    av_dump_format(fmt_ctx, 0, "./test.mp4", 0);
    avformat_close_input(&fmt_ctx);
    return 0;
}
// 编译：clang -g -o mediainfo mediainfo.c `pkg-config --libs libavutil libavformat`
```

抽取音频流（源文档核心流程）：`avformat_open_input` → `av_find_best_stream(fmt, AVMEDIA_TYPE_AUDIO, -1, -1, NULL, 0)` → while `av_read_frame()` 中判断 `pkt.stream_index == stream_index` 写文件 → 每次循环 `av_packet_unref(&pkt)`（引用计数 -1，防止泄漏）。

### 7.4 Android 交叉编译（x264 / fdk_aac / mp3lame）

源文档给出的是 Ubuntu 主机编译（`--enable-gpl --enable-nonfree --enable-libfdk-aac --enable-libx264 --enable-libmp3lame --enable-shared --enable-pthreads`）；Android 需要 NDK toolchain 交叉编译：

```bash
# 1) 准备 NDK clang 工具链（NDK r21+ 统一用 llvm 目录下的 *-linux-android{API}-clang）
API=21; ARCH=arm64; CPU=armv8-a
export CC=$NDK/toolchains/llvm/prebuilt/$HOST_TAG/bin/aarch64-linux-android${API}-clang
export CXX=$NDK/toolchains/llvm/prebuilt/$HOST_TAG/bin/aarch64-linux-android${API}-clang++
export AR=$NDK/toolchains/llvm/prebuilt/$HOST_TAG/bin/llvm-ar
export SYSROOT=$NDK/toolchains/llvm/prebuilt/$HOST_TAG/sysroot

# 2) libx264（必须 --enable-pic，Android 上 so 要求 PIC）
./configure --prefix=$PREFIX --enable-static --enable-pic --disable-cli \
            --host=aarch64-linux-android --cross-prefix=$CC_PREFIX --sysroot=$SYSROOT
make -j8 && make install

# 3) libfdk-aac（非 GPL 兼容，需 --enable-nonfree，商用注意授权）
./configure --prefix=$PREFIX --enable-static --host=aarch64-linux-android

# 4) libmp3lame
./configure --prefix=$PREFIX --enable-static --disable-shared --host=arm-linux-android

# 5) FFmpeg（关键：打开 mediacodec 硬件解码 + jni）
./configure --prefix=$PREFIX \
  --target-os=android --arch=aarch64 --cpu=armv8-a \
  --cc=$CC --cxx=$CXX --enable-cross-compile --sysroot=$SYSROOT \
  --enable-gpl --enable-nonfree \
  --enable-libx264 --enable-libfdk-aac --enable-libmp3lame \
  --enable-pic --enable-shared --disable-static --disable-doc --disable-programs \
  --enable-jni --enable-mediacodec --enable-decoder=h264_mediacodec \
  --enable-decoder=hevc_mediacodec --enable-hwaccel=h264_mediacodec --enable-neon
make -j8 && make install
```

**Android 上必须修改 configure 的 soname 规则**（源文档给出，非常关键）：

```makefile
# 修改前
SLIBNAME_WITH_MAJOR='$(SLIBNAME).$(LIBMAJOR)'
SLIB_INSTALL_NAME='$(SLIBNAME_WITH_VERSION)'
SLIB_INSTALL_LINKS='$(SLIBNAME_WITH_MAJOR)$(SLIBNAME)'
# 修改后（产出 libavcodec.so 而不是 libavcodec.so.58）
SLIBNAME_WITH_MAJOR='$(SLIBPREF)$(FULLNAME)-$(LIBMAJOR)$(SLIBSUF)'
SLIB_INSTALL_NAME='$(SLIBNAME_WITH_MAJOR)'
SLIB_INSTALL_LINKS='$(SLIBNAME)'
```

原因：Android 的 `System.loadLibrary("avcodec")` 只接受 `libavcodec.so`，带版本号的 soname 无法被直接加载。

| 第三方库 | License | 注意 |
|---|---|---|
| libx264 | GPL | 商用需开源，或改用 openh264(BSD) |
| libfdk-aac | 非自由（非 GPL 兼容） | 需 `--enable-nonfree`，商用需授权；替代：FFmpeg 原生 `aac` 编码器 |
| libmp3lame | LGPL | 可用 |

**FFmpeg 硬件解码（mediacodec）**：打开 `--enable-mediacodec --enable-jni` 后，可在 `avcodec_find_decoder_by_name("h264_mediacodec")`，并把 `AVCodecContext` 绑定到 Java 的 Surface（`AMediaCodec` / `ANativeWindow`）实现零拷贝渲染。注意：mediacodec 解码器**只能输出 Surface**，不支持直接拿 YUV buffer，需要配合 `AV_CODEC_FLAG_...` 或改用软解。

### 7.5 FFmpeg 常用命令

```bash
# 查看信息
ffprobe -v error -show_format -show_streams input.mp4
ffmpeg -i input.mp4

# 转封装（不重编码，只"脱马甲+穿马甲"，最快）
ffmpeg -i input.avi -c:v copy -c:a copy output.mp4

# 转码（H.264 + AAC）
ffmpeg -i input.avi -c:v libx264 -preset medium -crf 23 -c:a aac -b:a 128k output.mp4

# 抽音频 / 抽视频
ffmpeg -i input.mp4 -vn -acodec copy audio.aac
ffmpeg -i input.mp4 -an -vcodec copy video.h264

# 裁剪 / 截取
ffmpeg -ss 00:00:10 -i input.mp4 -t 00:01:30 -c copy out.mp4   # -ss 放 -i 前走关键帧 seek，更快

# 改分辨率 / 帧率 / 码率
ffmpeg -i in.mp4 -s 1280x720 -r 30 -b:v 2M out.mp4

# 图片序列 ↔ 视频
ffmpeg -f image2 -i img%d.jpg video.mp4
ffmpeg -i video.mp4 img%d.jpg

# 录制屏幕 / 播放裸流（Linux）
ffmpeg -f x11grab -video_size cif -framerate 25 -i $DISPLAY /tmp/out.yuv
ffplay -s 352x288 -pix_fmt nv12 out.yuv     # -s 和 -pix_fmt 必须与录制时一致

# 音频合并（concat 拼接 / amix 混音）
ffmpeg -i "concat:1.mp3|2.mp3" -acodec copy out.mp3
ffmpeg -i a.mp3 -i b.mp3 -filter_complex amix=inputs=2:duration=first out.mp3

# mp4 关键帧优化（moov 前置，点播秒开）
ffmpeg -i in.mp4 -c copy -movflags +faststart out.mp4
```

常用参数：`-i`(输入) `-c:v/-c:a`(编解码器) `-b:v/-b:a`(码率) `-r`(帧率) `-s`(尺寸) `-ar`(采样率) `-ac`(声道) `-vn/-an`(禁视频/音频) `-ss`(起点) `-t`(时长) `-y`(覆盖)。

### 7.6 直播秒开优化

源文档给出的首开优化清单：

| 手段 | 说明 |
|---|---|
| DNS 预解析 + 缓存 | 播放域名→IP 提前解析，播放时直接传 IP（**需修改 FFmpeg 底层以支持 IP 直连**） |
| 调整缓冲策略 | 第一帧未渲染出来前不做任何主动缓冲，直接送入解码器 |
| 调小 `probesize` / `analyzeduration` | 缩短 `avformat_find_stream_info()` 耗时；太小会导致只有音频无视频或解析失败 |
| 服务端关键帧缓冲 | GOP 缓存，拉流即拿到 IDR |
| CDN 就近调度 | 减少网络 RTT |

推流协议对比（源文档）：

| 协议 | 优点 | 缺点 |
|---|---|---|
| RTMP | CDN 支持好、协议简单、易实现 | 基于 TCP，传输成本高，Adobe 私有，浏览器不支持 |
| WebRTC | W3C 标准、基于 UDP、低延迟 | CDN 支持差，弱网时序可能错乱 |
| HTTP-FLV | RTMP 的 HTTP 化，穿透性好 | 同 RTMP 系列 |
| HLS | 跨平台、支持回放 | 延迟高（切片级，通常 5~10s+） |
| 自定义 UDP | 可定制空间大 | 开发成本高，CDN 不友好 |

---

## 八、JNI 原理与工程实践

### 8.1 Java ↔ Native 调用栈与结构图

```
   Java 层                          JNI 桥                            Native 层
┌─────────────────┐            ┌──────────────┐            ┌──────────────────────┐
│ MainActivity    │            │              │            │ libnative-lib.so     │
│  native int add │───────────►│  JNIEnv*     │───────────►│ Java_com_xxx_add(    │
│                 │  JNI 调用   │  (线程私有)   │  函数指针表  │   JNIEnv*, jobject, …)│
└─────────────────┘            │              │            └──────────────────────┘
        ▲                      │  JavaVM*     │                       │
        │  反射调用 Java 方法    │  (进程唯一)   │                       │
        └──────────────────────┤              │◄──────────────────────┘
                               │  函数表       │   CallVoidMethod / CallStaticIntMethod
                               │  (~300 个     │   NewObject / SetObjectField ...
                               │   JNINativeIn │
                               │   terface 函数│
                               │   指针)       │
                               └──────────────┘

关键结构：
  JavaVM（进程唯一）  ──GetEnv()──►  JNIEnv（每线程一个，绝对不能跨线程缓存！）
  JNIEnv 本质是指向线程局部 JNINativeInterface 函数表的指针（二级指针）

  局部引用表（每线程一张，ART 上容量 512）
  ┌─────────────────────────────────────────┐
  │ slot 0 │ slot 1 │ slot 2 │ ... │ slot 511│
  │ jobject│ jclass │ jstring│     │         │
  └─────────────────────────────────────────┘
   由 EnsureLocalCapacity / PushLocalFrame 管理，
   native 方法返回时整表自动释放；超限 → JNI ERROR (app bug): local reference table overflow (512)

  全局引用表（进程级，无 512 限制，但要手动 DeleteGlobalRef）
  弱全局引用表（进程级，对象被 GC 后返回 NULL）
```

### 8.2 JavaVM / JNIEnv / 线程绑定

| 概念 | 生命周期 | 数量 | 说明 |
|---|---|---|---|
| `JavaVM` | 进程级 | 1 | 可以跨线程保存，用于 `GetEnv()` / `AttachCurrentThread()` |
| `JNIEnv` | **线程级** | 每线程 1 个 | **绝对不能缓存到全局变量跨线程用**；native 方法的第一个参数由 JVM 传入 |
| `jclass` | 局部引用 | — | 需要长期持有必须 `NewGlobalRef` |

在 native 线程（pthread）中调用 Java 的正确姿势：

```c++
static JavaVM *g_vm = NULL;                     // 在 JNI_OnLoad 中保存
static jobject g_callback_obj = NULL;           // 全局引用，提前缓存
static jmethodID g_onFrame = NULL;

JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM *vm, void *) {
    g_vm = vm;
    JNIEnv *env = NULL;
    if (vm->GetEnv((void **) &env, JNI_VERSION_1_6) != JNI_OK) return -1;
    jclass cls = env->FindClass("com/example/NativeBridge");
    g_onFrame = env->GetMethodID(cls, "onFrame", "([BJI)V");
    return JNI_VERSION_1_6;
}

static void *renderThread(void *) {
    JNIEnv *env = NULL;
    // 把当前 pthread attach 到 JVM，之后才能拿到 JNIEnv
    if (g_vm->AttachCurrentThread(&env, NULL) != JNI_OK) return NULL;
    ...
    env->CallVoidMethod(g_callback_obj, g_onFrame, jbuf, pts, type);
    if (env->ExceptionCheck()) { env->ExceptionDescribe(); env->ExceptionClear(); }
    env->DeleteLocalRef(jbuf);
    g_vm->DetachCurrentThread();    // 必须 detach，否则 ART 会报 thread detach 泄漏/崩溃
    return NULL;
}
```

要点：
- `AttachCurrentThread` 之后**必须** `DetachCurrentThread`，否则 JVM 会在线程退出时报错（ART 上会 abort）。
- 已 attach 的线程再调用 `GetEnv` 会返回已存在的 JNIEnv。
- 源文档建议：**在底层线程中获取不到 Java 对象/属性时，应在创建线程之前获取并保存为全局引用**供线程使用。这条经验直接避免了后面 FindClass 失败的坑。

### 8.3 三类引用对比（高频）

| | 局部引用 LocalRef | 全局引用 GlobalRef | 弱全局引用 WeakGlobalRef |
|---|---|---|---|
| 创建 | JNI 函数返回值、`NewLocalRef` | `NewGlobalRef` | `NewWeakGlobalRef` |
| 释放 | native 方法返回时**自动**释放；或 `DeleteLocalRef` | 必须 `DeleteGlobalRef` | 必须 `DeleteWeakGlobalRef` |
| 生命周期 | 当前 native 方法调用期间 | 显式释放前一直有效 | 显式释放前，但**对象可被 GC** |
| 表容量 | **512**（ART/Dalvik 均为 512） | 无硬限制（受内存限制） | 无硬限制 |
| 跨线程 | 否 | 是 | 是 |
| 阻止 GC | 是 | 是 | **否** |
| 失效判断 | — | 不会失效 | `IsSameObject(wref, NULL)` 返回 JNI_TRUE 表示已被回收 |
| 典型泄漏 | 循环里 `GetObjectArrayElement`/`FindClass` 不 Delete | 忘记 `DeleteGlobalRef` | 忘记 `DeleteWeakGlobalRef` |
| 用途 | 临时对象、回调参数 | 缓存 jclass / 回调对象 | 缓存可被回收的对象（如 Activity） |

**局部引用泄漏的经典场景**（循环中创建大量局部引用）：

```c++
// 错误：1024 次循环后 local reference table overflow (512)
for (int i = 0; i < n; i++) {
    jstring s = env->NewStringUTF(items[i]);
    env->CallVoidMethod(list, add, s);
}
// 正确 1：手动释放
for (int i = 0; i < n; i++) {
    jstring s = env->NewStringUTF(items[i]);
    env->CallVoidMethod(list, add, s);
    env->DeleteLocalRef(s);
}
// 正确 2：Push/PopLocalFrame 批量释放
if (env->PushLocalFrame(128) == 0) {     // 预留 128 个槽
    ...  // 期间的局部引用
    env->PopLocalFrame(NULL);            // 一次性全部释放（NULL=不保留返回值）
}
```

`jmethodID` / `jfieldID` **不是**引用，不需要也不需要 `DeleteLocalRef`；它们在类卸载前一直有效（JNI 规范允许缓存，只要持有对该类的全局引用防止卸载）。

### 8.4 静态注册 vs 动态注册

| 维度 | 静态注册 | 动态注册（RegisterNatives） |
|---|---|---|
| 绑定方式 | 按函数名 `Java_包名_类名_方法名` 在 so 中查找 | 运行时 `env->RegisterNatives(clazz, methods, n)` |
| 函数名 | 长、含包名（`Java_com_example_cdemo_MainActivity_printPerson`） | 任意，短 |
| 首次调用开销 | 需要 `dlsym` 查符号（首次较慢） | JNI_OnLoad 时一次注册，之后直接函数指针调用 |
| 重载 | 需加 `__` + 参数签名后缀 | 签名写在 JNINativeMethod 里，天然支持 |
| 头文件 | 需 `javah` 或 AS 自动生成 | 不需要 |
| 混淆 | **必须 keep 住类名方法名**，否则找不到 | 只需 keep 住 native 方法声明（类名在 C 字符串里由你控制，可配合混淆调整） |
| 反编译难度 | 低（符号名暴露包名类名） | 略高 |
| 推荐 | Demo / 简单场景 | **生产环境推荐** |

```c++
// ===== 静态注册 =====
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_cdemo_MainActivity_stringFromJNI(JNIEnv *env, jobject thiz) {
    std::string hello = "Hello from C++";
    return env->NewStringUTF(hello.c_str());
}
// 重载的静态注册：Java_com_xxx_foo__I  /  Java_com_xxx_foo__Ljava_lang_String_2

// ===== 动态注册 + JNI_OnLoad =====
extern "C" JNIEXPORT void JNICALL dynamicJavaFunc1(JNIEnv *env, jobject thiz) {
    LOGE("调用了 dynamicJavaFunc1");
}
extern "C" JNIEXPORT jint JNICALL dynamicJavaFunc2(JNIEnv *env, jobject thiz, jint i) {
    return 666;
}
static const JNINativeMethod methods[] = {
        {"dynamicJavaFunc1", "()V",  (void *) dynamicJavaFunc1},
        {"dynamicJavaFunc2", "(I)I", (void *) dynamicJavaFunc2}
};
static const char *mClassName = "com/example/cdemo/MainActivity";

JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM *vm, void *reserved) {
    JNIEnv *env = NULL;
    if (vm->GetEnv((void **) &env, JNI_VERSION_1_6) != JNI_OK) return JNI_ERR;
    jclass cls = env->FindClass(mClassName);
    if (cls == NULL) return JNI_ERR;
    if (env->RegisterNatives(cls, methods,
            sizeof(methods) / sizeof(methods[0])) != JNI_OK) return JNI_ERR;
    return JNI_VERSION_1_6;     // 返回值必须是 JVM 支持的版本，否则 loadLibrary 失败
}
// 可选：JNI_OnUnload 中 DeleteGlobalRef 释放缓存
```

注意 `JNI_OnLoad` 是 `System.loadLibrary()` 时由虚拟机主动查找并调用的；返回值决定 JNI 版本（`JNI_VERSION_1_2/1_4/1_6`）。返回不支持的版本会导致 `UnsatisfiedLinkError`。

### 8.5 方法签名速查

| Java 类型 | JNI 签名 |
|---|---|
| `void` | `V` |
| `boolean` / `byte` / `char` / `short` | `Z` / `B` / `C` / `S` |
| `int` / `long` | `I` / `J` |
| `float` / `double` | `F` / `D` |
| `String` | `Ljava/lang/String;` |
| 任意类 | `L全限定类名;`（包名 `.` 保持为 `/`，结尾必须有 `;`） |
| 数组 | `[元素签名`，如 `[I`、`[[B`、`[Ljava/lang/String;` |
| 方法 | `(参数签名依次排列)返回值签名` |

示例：
- `void f()` → `()V`
- `int add(int a, int b)` → `(II)I`
- `void onFrame(byte[] data, long pts, int type)` → `([BJI)V`
- `String getName()` → `()Ljava/lang/String;`
- `void setMap(java.util.Map<String,Integer>)` → `(Ljava/util/Map;)V`（泛型被擦除）

用 `javap -s -p com.example.Foo` 可直接导出所有签名，避免手写出错。

### 8.6 C 调 Java / Java 调 C 完整示例

```c++
// Java 调 C（主线程通过 thiz 反射拿到类名，源文档示例）
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_cdemo_MainActivity_stringFromJNI(JNIEnv *env, jobject thiz) {
    jclass thisclazz = env->GetObjectClass(thiz);            // 等价于 getClass()
    jmethodID midGetClass = env->GetMethodID(thisclazz, "getClass", "()Ljava/lang/Class;");
    jobject instance = env->CallObjectMethod(thiz, midGetClass);
    jclass clazz = env->GetObjectClass(instance);
    jmethodID midName = env->GetMethodID(clazz, "getName", "()Ljava/lang/String;");
    jstring name = static_cast<jstring>(env->CallObjectMethod(instance, midName));
    const char *cname = env->GetStringUTFChars(name, NULL);   // 必须 Release
    LOGD("class name:%s", cname);
    env->ReleaseStringUTFChars(name, cname);
    env->DeleteLocalRef(thisclazz);   // 局部引用手动释放，避免 512 溢出
    env->DeleteLocalRef(clazz);
    env->DeleteLocalRef(instance);
    env->DeleteLocalRef(name);
    return env->NewStringUTF("hello");
}

// C 调 Java：静态方法 / 实例方法 / 字段
jclass cls = env->FindClass("com/example/Utils");
jmethodID midStatic = env->GetStaticMethodID(cls, "log", "(Ljava/lang/String;)V");
jstring arg = env->NewStringUTF("from native");
env->CallStaticVoidMethod(cls, midStatic, arg);
env->DeleteLocalRef(arg);

jmethodID ctor = env->GetMethodID(cls, "<init>", "()V");
jobject obj = env->NewObject(cls, ctor);
jfieldID fid = env->GetFieldID(cls, "count", "I");
env->SetIntField(obj, fid, 42);
int v = env->GetIntField(obj, fid);
```

字符串处理要点：
- `GetStringUTFChars` / `ReleaseStringUTFChars` 必须成对；Java 内部是 UTF-16（modified UTF-8 与标准 UTF-8 不同，emoji/补充平面字符行为需注意）。
- Java 层 `String` 是引用类型，不能直接按 C 字符串访问，只能通过 JNI 函数（源文档明确）。
- 大字符串建议 `GetStringRegion` / `GetStringUTFRegion`（复制到自己的 buffer，无 pin 风险）。

### 8.7 FindClass 在 native 线程失败的真正原因

```
FindClass 的 ClassLoader 选取规则：
  1. 如果调用栈最上层是一个 Java 方法（即 Java → native 的调用），
     使用该 Java 方法所属类的 ClassLoader。      ← 正确，能找到 App 的类
  2. 如果调用栈最上层是 native 线程（pthread attach 上来的），
     没有 Java 栈帧 → 退化为 bootstrap/system ClassLoader，
     它只认识 java.* / android.* 等系统类。      ← 找不到 com.example.* → 返回 NULL

三种解法：
  A. JNI_OnLoad 中 FindClass 并缓存为全局引用（推荐）
        JNI_OnLoad 是 Java 线程发起的（System.loadLibrary），ClassLoader 正确
        static jclass g_cls;  g_cls = (jclass) env->NewGlobalRef(env->FindClass("com/example/Foo"));
  B. 在创建 native 线程之前先拿到 jclass 全局引用，传进线程
  C. 把 ClassLoader 传下来，反射调用 loadClass：
        jclass clCls   = env->FindClass("java/lang/ClassLoader");
        jmethodID load = env->GetMethodID(clCls, "loadClass",
                                          "(Ljava/lang/String;)Ljava/lang/Class;");
        jclass target  = (jclass) env->CallObjectMethod(g_classloader, load, env->NewStringUTF("com/example/Foo"));
```

### 8.8 异常检查与 Critical API

```c++
// 调用任何可能抛异常的 Java 方法后必须检查
env->CallVoidMethod(obj, mid);
if (env->ExceptionCheck()) {
    env->ExceptionDescribe();    // 打印到 logcat
    env->ExceptionClear();       // 清除，否则后续 JNI 调用行为未定义（多数会 abort）
    return;
}
```

注意：`ExceptionOccurred()` 返回异常对象引用，`ExceptionCheck()` 只返回布尔、更轻量，官方推荐用 `ExceptionCheck()`。**在异常挂起状态下只能调用少数几个 JNI 函数**（如 `ExceptionClear`、`ExceptionDescribe`、`ReleaseXXX`、各种 `Delete`），其他调用会崩溃。抛异常回 Java：`env->ThrowNew(env->FindClass("java/lang/RuntimeException"), "msg")`。

Critical API（零拷贝，但有 GC 风险）：

| API | 说明 | 风险 |
|---|---|---|
| `GetPrimitiveArrayCritical` / `ReleasePrimitiveArrayCritical` | 直接暴露数组内存（或返回拷贝） | **临界区内禁止调用任何其他 JNI 函数、禁止阻塞、禁止长时间占用**。ART 上临界区会暂停 GC（或退化为拷贝），长时间不 Release 会导致其他线程 OOM/ANR |
| `GetStringCritical` / `ReleaseStringCritical` | 同上，针对字符串 | 同上 |

```c++
// 正确用法：极短的临界区，只做 memcpy
jint len = env->GetArrayLength(jarr);
void *p = env->GetPrimitiveArrayCritical(jarr, NULL);
if (p) {
    memcpy(dst, p, len * sizeof(jbyte));     // 只做纯粹的拷贝/运算
    env->ReleasePrimitiveArrayCritical(jarr, p, JNI_ABORT);  // JNI_ABORT=不回写
}
// 错误用法：临界区里 CallVoidMethod / 打印日志 / 等待锁 / 长循环
```

### 8.9 JNI 开销与优化

| 开销项 | 量级 | 优化 |
|---|---|---|
| 单次 JNI 调用 | 数十 ~ 上百 ns | 批量接口，减少调用次数 |
| `FindClass` / `GetMethodID` | 远慢于普通调用（要查表、解析签名） | **缓存**：JNI_OnLoad 里一次拿到 jclass 全局引用 + jmethodID |
| 数组访问 | 每次都拷贝（`GetByteArrayRegion`） | 大数据用 `GetPrimitiveArrayCritical` 或 `ByteBuffer`（DirectBuffer 用 `GetDirectBufferAddress`，零拷贝） |
| 字符串转换 | UTF-16 → UTF-8 转换开销 | 缓存转换结果；非必须不转 |
| 局部引用管理 | 每次都入表 | 循环内 `DeleteLocalRef` 或 `PushLocalFrame` |

音视频场景的**最重要一条**：1920×1088 的 NV21 一帧约 3.1MB，如果走 `byte[]` → JNI → native，`GetByteArrayElements` 会产生一次完整拷贝（ART 上通常是 pin 而非拷贝，但仍有开销与不确定性）。正确做法是：

1. 用 `ImageReader` 的 `Image` 在 Java 层拿 `ByteBuffer`；
2. 或直接用 `AHardwareBuffer` / `HardwareBuffer` + `ANativeWindow`；
3. 或让 Camera2 直接输出到 MediaCodec 的 `Input Surface`（完全不经过 Java）；
4. 编码后数据用 `MediaCodec` 的 `ByteBuffer`（本身就是 DirectBuffer）直接送 native。

**CheckJNI**：debug 版 ROM / `adb shell setprop debug.checkjni 1` 开启，会检查局部引用泄漏、非法参数、异常状态下调用等，是排查 JNI 问题的利器（有性能损耗，只在调试用）。

---

## 九、NDK 构建、ABI 与 so 兼容

### 9.1 NDK 构建流程：ndk-build vs CMake

```
【A. ndk-build / Android.mk】

  jni/Android.mk              jni/Application.mk
  ┌──────────────────┐        ┌──────────────────────┐
  │ LOCAL_PATH       │        │ APP_ABI := arm64-v8a │
  │ LOCAL_MODULE     │        │ APP_PLATFORM         │
  │ LOCAL_SRC_FILES  │        │ APP_STL := c++_shared│
  │ LOCAL_C_INCLUDES │        │ APP_OPTIM            │
  │ LOCAL_LDLIBS     │        └──────────┬───────────┘
  │ LOCAL_STATIC_... │                   │
  │ include BUILD_   │                   │
  │   SHARED_LIBRARY │                   │
  └────────┬─────────┘                   │
           └───────────┬─────────────────┘
                       ▼
              ndk-build  →  读取 $NDK/build/core 下的 GNU Makefile
                       ▼
            编译 .c/.cpp → obj/local/<abi>/objs/*.o
                       ▼
            链接 → libs/<abi>/libxxx.so（strip 后）

【B. CMake】

  CMakeLists.txt
      │
      ▼  cmake（由 Gradle 的 externalNativeBuild 驱动）
  ┌─────────────────────────────────────────┐
  │ 生成 ninja 构建脚本（Android Studio 默认）│
  └──────────────────┬──────────────────────┘
                     ▼
  ninja  →  app/.cxx/cmake/<variant>/<abi>/   （中间产物）
                     ▼
  链接 → build/intermediates/cmake/.../obj/<abi>/libxxx.so
```

构建命令示例（源文档）：

```bash
ndk-build NDK_PROJECT_PATH=. NDK_APPLICATION_MK=./jni/Application.mk NDK_LIBS_OUT=./jniLibs
# NDK_PROJECT_PATH  自动读取该目录下的 jni/Android.mk
# NDK_APPLICATION_MK 指定 Application.mk 位置
# NDK_LIBS_OUT       指定 so 输出目录（默认 Android Studio 读 jniLibs）
```

| 维度 | ndk-build（Android.mk/Application.mk） | CMake（CMakeLists.txt） |
|---|---|---|
| 现状 | 传统方式，仍被支持 | **Android Studio 2.2+ 默认，官方推荐** |
| 脚本语言 | GNU Makefile 片段 | CMake DSL（跨平台） |
| 中间产物 | `obj/local/<abi>/` | `app/.cxx/cmake/<variant>/<abi>/` |
| IDE 支持 | 一般 | 好（AS 直接识别、可跳转、可调试） |
| 第三方引入 | `PREBUILT_SHARED_LIBRARY` / `PREBUILT_STATIC_LIBRARY` | `add_library(... IMPORTED)` + `target_link_libraries` |
| 编译器 | gcc（已弃）/clang | clang（NDK r13 起默认；r11 起建议切 clang，gcc 锁定 4.9 不再更新） |
| 适用 | 老项目、纯 Makefile 生态（如移植 FFmpeg 官方脚本） | 新项目、需要跨平台的库 |

关键变量说明（源文档）：

```
Android.mk：
  LOCAL_PATH := $(call my-dir)         # 必须开头，my-dir 返回当前目录
  include $(CLEAR_VARS)                # 清空除 LOCAL_PATH 外的所有 LOCAL_XXX
  LOCAL_MODULE := Hello                # 生成 libHello.so
  LOCAL_SRC_FILES := Hello.c           # 直接交给编译器的源文件（不需要列头文件）
  include $(BUILD_SHARED_LIBRARY)      # .so；改成 BUILD_STATIC_LIBRARY 得到 .a
Application.mk：
  APP_ABI := armeabi armeabi-v7a x86 mips   # 或 all
  APP_STL := c++_static / c++_shared / none / system
  APP_PLATFORM := android-21
```

### 9.2 CMakeLists.txt 配置（可直接用）

```cmake
cmake_minimum_required(VERSION 3.22.1)
project("avnative")

# 1) 编译产物
add_library(avnative SHARED
        native-lib.cpp
        codec/jni_encoder.cpp
        gl/gl_renderer.cpp)

# 2) 引入已编译的第三方 so（IMPORTED）
add_library(avcodec SHARED IMPORTED)
set_target_properties(avcodec PROPERTIES
        IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/../jniLibs/${ANDROID_ABI}/libavcodec.so)
add_library(avformat SHARED IMPORTED)
set_target_properties(avformat PROPERTIES
        IMPORTED_LOCATION ${CMAKE_SOURCE_DIR}/../jniLibs/${ANDROID_ABI}/libavformat.so)

# 3) 头文件
target_include_directories(avnative PRIVATE
        ${CMAKE_SOURCE_DIR}/include/ffmpeg
        ${CMAKE_SOURCE_DIR}/gl)

# 4) 链接：NDK 提供的系统库用 -l 前缀或直接写名字
target_link_libraries(avnative
        avcodec avformat avutil swscale swresample     # 第三方
        android                                        # libandroid.so: AAssetManager/ANativeWindow
        log                                            # liblog.so: __android_log_print
        mediandk                                       # libmediandk.so: AMediaCodec/NdkMedia*
        EGL GLESv2 GLESv3                              # 图形
        OpenSLES                                       # 音频
        jnigraphics                                    # libjnigraphics.so: AndroidBitmap_*
        z m)                                           # zlib / libm

# 5) 编译选项
set(CMAKE_C_FLAGS   "${CMAKE_C_FLAGS}   -Wall -Wextra -fvisibility=hidden")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++17 -fexceptions -frtti -fvisibility=hidden")
# 按 ABI 开 NEON
if (${ANDROID_ABI} MATCHES "arm64-v8a")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -march=armv8-a")
elseif (${ANDROID_ABI} MATCHES "armeabi-v7a")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -march=armv7-a -mfpu=neon -mfloat-abi=softfp")
endif ()

# 6) 16KB 页面对齐（Android 15 要求，见 9.4）
target_link_options(avnative PRIVATE "-Wl,-z,max-page-size=16384")
```

Gradle 侧：

```groovy
android {
    defaultConfig {
        externalNativeBuild {
            cmake { cppFlags "-std=c++17" ; abiFilters "arm64-v8a", "armeabi-v7a" }
        }
        ndk { abiFilters "arm64-v8a", "armeabi-v7a" }   // 只打这两个 ABI
    }
    externalNativeBuild {
        cmake { path "src/main/cpp/CMakeLists.txt"; version "3.22.1" }
    }
}
```

### 9.3 ABI 类型与兼容性

| ABI | 指令集 | 状态 | 说明 |
|---|---|---|---|
| `armeabi` | ARMv5TE，软浮点 | **已移除**（NDK r17 起） | 历史遗留 |
| `armeabi-v7a` | ARMv7-A + VFPv3-D16，**可选 NEON** | 支持（逐步淘汰） | 32 位；Play 仍要求保留一段时期 |
| `arm64-v8a` | AArch64（ARMv8-A） | **主流** | 64 位，寄存器更多，性能更好 |
| `x86` | i686 | 支持 | 模拟器、少数平板 |
| `x86_64` | x86-64 | 支持 | 模拟器、ChromeOS |
| `mips` / `mips64` | MIPS | **已移除**（NDK r17 起） | — |

加载规则（决定 `UnsatisfiedLinkError` 的根源）：

```
APK 安装时，PackageManager 按设备支持的 ABI 优先级选择解压哪套 so：
  arm64 设备：arm64-v8a > armeabi-v7a > armeabi
  armv7 设备：armeabi-v7a > armeabi
  x86_64 设备：x86_64 > x86 > ...（多数 x86 设备也支持 armeabi 的二进制转译层）

关键规则：一旦某个 ABI 目录存在，系统只会从该目录取库，不会跨目录混取。
  → 若 arm64-v8a 目录里少了 libfoo.so，而 armeabi-v7a 里有，
    64 位设备加载 libfoo 时报：
    "libfoo.so is 32-bit instead of 64-bit" 或 "couldn't find libfoo.so"
```

| 常见错误 | 原因 | 解决 |
|---|---|---|
| `X.so is 64-bit instead of 32-bit` | ABI 目录不齐，32/64 位混用 | 所有 ABI 目录的 so **集合必须完全一致**（数量与名字） |
| `dlopen failed: library "libxxx.so" not found` | 依赖的 so 没打包 / 不在搜索路径 | `readelf -d libfoo.so \| grep NEEDED` 查依赖，全部打进 jniLibs |
| `... is not accessible for the namespace` | Android 7.0(API 24)+ linker namespace 限制 | 不能 dlopen 系统私有库（非 NDK 公开 API）；改为自己打包或走公开 API |
| `UnsatisfiedLinkError: No implementation found for ...` | 静态注册函数名/签名不匹配、或没 keep | 检查函数名、加 `-keep`、改用动态注册 |
| `java.lang.UnsatisfiedLinkError: JNI_ERR returned from JNI_OnLoad` | JNI_OnLoad 返回了不支持的版本 | 返回 `JNI_VERSION_1_6` |

`System.load` vs `System.loadLibrary`：

| | `System.load(String filename)` | `System.loadLibrary(String libname)` |
|---|---|---|
| 参数 | **绝对路径** | 库名（不带 `lib` 前缀和 `.so` 后缀） |
| 搜索 | 直接按路径加载 | 从系统 lib 路径 + App 的 nativeLibraryDir 搜索 |
| 依赖解析 | 依赖库必须在同一目录或已在进程 | 同左，系统按 namespace 规则解析 |
| 适用 | 动态下发/插件化 so（热修复、动态加载） | 常规随包 so |
| 注意 | Android 7+ 的 namespace 限制；路径需有可执行权限（不能从 sdcard 任意位置，需 `/data/data/...`） | |

### 9.4 16KB 页面对齐（Android 15 新要求）

```
背景：
  传统 Android 设备页大小 = 4KB
  Android 14 起支持 16KB 页大小的设备（提升性能：TLB 命中率↑、缺页开销↓）
  Android 15(API 35) 起，16KB 页大小设备成为主流配置要求

影响：
  ELF 共享库的 LOAD 段必须按 16KB 对齐（段内 offset ≡ 段内 vaddr mod 16384）
  未对齐的 so 在 16KB 设备上 dlopen 失败：
    "dlopen failed: ... has bad ELF alignment" / 直接崩溃

解决方案：
  1. 升级到 NDK r27+（默认已按 16KB 对齐）
  2. 或在链接参数加：  -Wl,-z,max-page-size=16384
     ndk-build:  LOCAL_LDFLAGS += -Wl,-z,max-page-size=16384
     CMake:      target_link_options(xxx PRIVATE "-Wl,-z,max-page-size=16384")
  3. 升级 AGP 8.3+ / 8.5+（对打包/对齐有优化）

验证：
  $ readelf -l libfoo.so | grep -A1 LOAD      # 看 Align 是否为 0x4000 (16384)
  $ $NDK/toolchains/llvm/prebuilt/*/bin/llvm-readelf -l libfoo.so
  Android Studio 的 APK Analyzer 也会给出警告

注意：所有 so 都要检查，包括第三方 SDK/OpenCV/FFmpeg 的预编译产物
```

### 9.5 体积优化：strip 与裁剪

| 手段 | 效果 | 说明 |
|---|---|---|
| `strip` | 大幅（常见 30%~60%） | 去掉符号表。发布版 AGP 默认对 `libs/<abi>/` 里的 so strip；调试符号保留在 `obj/local/<abi>/` 或 `.cxx` 目录供 `addr2line` |
| `-fvisibility=hidden` + `JNIEXPORT` | 减小动态符号表、加快加载 | 只导出必要符号 |
| `--gc-sections` + `-ffunction-sections -fdata-sections` | 去掉未引用代码 | |
| `-Oz` / `-Os` | 比 `-O2` 小 | 性能略降 |
| 只保留必要 ABI | 立竿见影 | 只打 `arm64-v8a` 可省一半以上（但会失去 32 位设备支持） |
| `APP_STL := c++_static` | 避免打包 `libc++_shared.so` | 多个 so 都用 c++_static 会重复，需权衡 |
| 去 exception/RTTI | 较小 | `-fno-exceptions -fno-rtti`，但会限制 C++ 用法 |
| 避免 `-Wl,--no-...` 保留调试段 | | 发布包不要 `-g` |

### 9.6 崩溃捕获与排查（native crash）

```
native 崩溃处理链路：

  崩溃信号(SIGSEGV/SIGABRT/SIGILL/SIGBUS/SIGFPE)
        │
        ├─► 系统 debuggerd 写 tombstone 到 /data/tombstones/tombstone_XX
        │     （含寄存器、backtrace、/proc/self/maps、ABI、线程名）
        │
        ├─► 线上：Breakpad / Crashpad 客户端捕获 → 生成 minidump → 上报
        │     符号化：dump_syms libfoo.so > libfoo.so.sym
        │            minidump_stackwalk crash.dmp libfoo.so.sym > out.txt
        │
        └─► 本地排查：
             方式 1: adb logcat | ndk-stack -sym obj/local/armeabi-v7a/
                     （源文档：直接把 backtrace 地址翻译成 文件:行号）
             方式 2: arm-linux-androideabi-addr2line -e obj/local/armeabi/libfoo.so 0x580001d
                     （注意必须用**未 strip** 的 so，即 obj/ 下的，不是 libs/ 下的）
             方式 3: llvm-symbolizer / ndk 的 llvm-addr2line（NDK r21+ 统一到 llvm 工具）
```

`ndk-stack` / `addr2line` 使用要点（源文档）：
- 传入的 so 必须是**带符号的版本**（`obj/local/<abi>/` 下的未 strip 产物），用 `libs/<abi>/` 下 strip 过的会翻译出 `??`。
- 地址是**相对地址**（tombstone 里的 pc 减去 so 的加载基址），ndk-stack 会自动处理，addr2line 需要自己算。

**Address Sanitizer（ASan）**：检测 native 内存错误（越界读写、use-after-free、double-free）。

```cmake
# 在 build.gradle 或 CMake 中开启（仅调试包）
set(CMAKE_C_FLAGS   "${CMAKE_C_FLAGS}   -fsanitize=address -fno-omit-frame-pointer")
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fsanitize=address -fno-omit-frame-pointer")
set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -fsanitize=address")
# 还需要在 jniLibs 或 wrap.sh 中带上 libclang_rt.asan-<arch>-android.so
```

其他 Sanitizer：`HWASan`（Android 10+ 支持，`-fsanitize=hwaddress`，比 ASan 内存开销小很多，真机可用）、`UBSan`、`TSan`（数据竞争）。

### 9.7 Bionic 与 native 编程要点（源文档）

| 主题 | 要点 |
|---|---|
| Bionic | Android 的 C 库，取代 glibc，追求轻量与快；**不支持全部 POSIX**（NDK 文档有缺失列表） |
| System V IPC | **不支持**（避免 DoS 与内核资源泄漏），请用 Binder |
| 系统属性 | `__system_property_get/find/read`（`sys/system_properties.h`） |
| 执行 shell | `system("cmd")`；需要与子进程交互用 `popen()` + `pclose()` |
| 线程 | `pthread_create/join`；同步用 `pthread_mutex_*`（互斥锁）与 `sem_init/sem_wait/sem_post`（信号量） |
| 调度策略 | `SCHED_FIFO`（先进先出）/ `SCHED_RR`（轮转），定义在 `sched.h`，通过 `pthread_attr_t.sched_policy` 或 `pthread_setschedparam` 设置 |
| 字符序 | 网络字节序是 Big-endian；Java 已是 Big-endian 无需转换，native 需 `htons/htonl/ntohs/ntohl` |
| Socket | TCP：`socket→bind→listen→accept→recv/send`；UDP：`sendto/recvfrom`；异步 IO 用 `select` |
| C++ 运行时 | 系统运行库**不支持** C++ 标准库 / 异常 / RTTI；需选 `c++_static` / `c++_shared` / `gnustl`(已移除) / `stlport`(已移除) |
| NEON | ARM SIMD  intrinsics，用于 YUV 转换、图像卷积、音频 DSP 的加速 |

原生代码使用 Java 线程 vs 原生线程（源文档对比）：

| 用 Java 线程的优点 | 用 Java 线程的不足 |
|---|---|
| 更容易建立 | native 空间没有创建 Java 线程的 API，建线程逻辑得写在 Java |
| native 代码不需修改 | Java 线程对 native 透明，需假设 native 代码是安全的 |
| 已在 JVM 中，无需显式 attach，可直接用 JNIEnv | 不能受益于信号量等并发原语 |
| 能与 `java.lang.Thread` API 无缝交互 | 不同线程中的 native 代码不能直接共享资源 |

---

## 十、车载 Android（Android Automotive）

### 10.1 Android Automotive vs Android Auto

| 维度 | Android Automotive | Android Auto |
|---|---|---|
| 运行位置 | **直接运行在车载硬件上**的操作系统/平台 | 运行在**用户手机**上，通过 USB 投射到车机 |
| 是否 Android 分支 | 否，「就是 Android 平台」，与手机/平板同一代码库同一仓库 | 是一个投影方案 |
| 可定制性 | 极高，全栈开源，OEM 可深度定制 | 低 |
| 应用形态 | 支持为 Android 打造的应用 + 为 Android Auto 打造的应用 | 仅支持专为车载设计的应用 |
| 能力 | 可访问 CAN/LIN 总线、控制空调等整车子系统 | 不能 |

### 10.2 架构分层图

```
┌──────────────────────────────────────────────────────────────┐
│  App 层：Car Launcher / CarMediaApp / 空调 / 车辆设置 / 导航     │
│          使用 Car API（android.car.*）                         │
├──────────────────────────────────────────────────────────────┤
│  Car API（car-lib）                                            │
│    /platform/packages/services/Car/car-lib                    │
│    CarSensorManager / CarMediaManager / CarAudioManager /      │
│    CarPackageManager / CarHvacManager / CarPropertyManager ... │
├──────────────────────────────────────────────────────────────┤
│  CarService                                                    │
│    /platform/packages/services/Car/                            │
│    系统服务，Binder 向 App 暴露车辆能力；负责：                  │
│    音频路由/音量组、电源策略、多用户、多屏、媒体源管理             │
├──────────────────────────────────────────────────────────────┤
│  Car HAL（Vehicle HAL）                                        │
│    hardware/libhardware/include/hardware/vehicle.h             │
│    为 Framework 提供一致接口（屏蔽物理传输层差异）                │
├──────────────────────────────────────────────────────────────┤
│  物理总线：CAN / LIN / MOST / 汽车级以太网(BroadR-Reach)         │
└──────────────────────────────────────────────────────────────┘

为什么要 HAL：不同厂商的总线类型与协议差异极大（CAN/LIN/MOST/以太网），
OEM 只需实现平台 HAL 接口，把它与自家 CAN 总线连接，Framework 无需改动。
```

编译调试（源文档）：

```bash
source build/envsetup.sh
lunch                      # 选择 aosp_car_x86_64-userdebug 或 aosp_car_x86-userdebug
make -j8
emulator -partition-size 1500
# 注意：AS 自带创建的 Android Automotive 模拟器是 production 版本，拿不到 root/remount，
# 不利于调试 → 建议自行下载编译 userdebug 版本
# 手机模拟器获取 root/remount：emulator -writable-system -netdelay none -netspeed full -avd <名字>
```

### 10.3 车载多媒体的特殊之处

车载多媒体相比手机，多出来的硬要求（源文档重点）：

1. **音频焦点必须严格遵守**。手机的焦点机制是非强制的（失去焦点也能出声），但车载场景下：司机同时使用收音机和导航，若导航提示音被压制 → 可能偏航甚至交通事故。因此必须响应 `AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK`（降音量）与 `AUDIOFOCUS_LOSS_TRANSIENT`（暂停）。典型优先级：蓝牙电话 > 导航 > 收音机/音乐。
2. **后台播放 + 唤醒锁定**：车载设备休眠策略各主机厂不同，**尚无统一规范**。原生系统用 `setWakeMode(PowerManager.PARTIAL_WAKE_LOCK)`；流媒体还需 `WifiLock`。
3. **MediaSession 是强制的**：车机 Launcher、方向盘按键、语音助手都通过 `MediaBrowserService` + `MediaController` 来控制你的 App。不实现 MediaSession，车机就无法显示/控制你的媒体。
4. **媒体源选择**：`CarMediaManager` 管理当前媒体源；Launcher 通过 `AppLauncherUtils.getMediaSource()` 枚举 `MediaBrowserService.SERVICE_INTERFACE` 的组件，并可配置 `customMediaComponents`（不在 Launcher 显示的媒体组件）与 `openMediaCenter`。
5. **多屏/多用户**：目标 App 在**哪个屏幕**上启动对车载多屏系统非常重要（源文档明确指出）；需要 `MANAGE_USERS` 等系统权限处理多用户。
6. **DRM**：车载多媒体中出现 DRM 的情况不多（源文档作者也表示没遇到过）。

### 10.4 车载音视频方向的能力清单（面试可展开）

| 主题 | 要点 |
|---|---|
| 音频路由 | `CarAudioManager`：按 **audio zone**（主驾/副驾/后排）划分，每个 zone 有独立音量组与路由策略 |
| 音量组 | `getVolumeGroupCount()` / `getVolumeGroupIdForUsage()`，对 `USAGE_MEDIA`/`USAGE_ASSISTANCE_NAVIGATION_GUIDANCE` 分别控音量 |
| 媒体源 | `CarMediaManager`：设置/获取当前媒体源，监听 `MediaSourceChanged` |
| 多用户 | 车载 Android 支持多用户（驾驶员 profile），App 需注意 per-user 的 `Context` 与数据隔离 |
| 电源 | `CarPowerManager`：监听电源状态（ON/SHUTDOWN_PREPARE/SUSPEND），需在关机前保存播放状态 |
| 行车安全 | `CarUxRestrictionsManager`：车辆行驶中限制 UI（禁视频画面、限制列表项数），只保留音频 |

---

## 十一、全链路坑清单与排查速查表

| 环节 | 症状 | 根因 | 排查/修复 |
|---|---|---|---|
| 采集 | 预览变形 | SurfaceView / PreviewSize / PictureSize 三者宽高比不一致 | 统一比例；拍照后二次裁剪成方形 |
| 采集 | 照片旋转 90° | 传感器默认横屏成像 + EXIF 方向 | `JPEG_ORIENTATION` + `ExifInterface.setAttribute(TAG_ORIENTATION)` |
| 采集 | 预览卡顿/掉帧 | 低照度 AE 拉长曝光 | `CONTROL_AE_TARGET_FPS_RANGE` 锁帧率 |
| 采集 | `ImageReader` 不再回调 | `maxImages` 耗尽未 `image.close()` | 用 `acquireLatestImage()` 且务必 close |
| 编码 | 输出绿屏/色度反 | NV21/NV12 或 I420/YV12 弄反；`COLOR_FormatSemiPlanar` 厂商实现不一致 | 改用 Surface 输入；或按 stride 逐行拷贝 |
| 编码 | 播不出来 | SPS/PPS 未送给解码器 | 保存 `BUFFER_FLAG_CODEC_CONFIG` 帧并前置发送 |
| 编码 | 首帧慢 | I 帧间隔过大 / 编码器攒帧 | `KEY_I_FRAME_INTERVAL=1`；`KEY_LOW_LATENCY` |
| 编码 | `CodecException` | 分辨率超 level 限制 / 并发实例超上限 | 真机能力探测 + 降级软编 + 实例池化 |
| 封装 | mp4 文件损坏 | 未调用 `muxer.stop()` | 必须 stop + release |
| 封装 | 音视频不同步 | 时间戳单位错（us/ms 混用） | 统一微秒；用音频时钟做主时钟 |
| 渲染 | 花屏斜条纹 | stride ≠ width 直接 memcpy | `sws_scale` 或逐行拷贝 |
| 渲染 | `glReadPixels` 卡 | GPU→CPU 同步阻塞 | PBO 异步读 / 延迟一帧 |
| 渲染 | OES 纹理黑屏 | 未 `updateTexImage()` / 未用 `uTexMatrix` / WRAP 设成了 REPEAT | OES 只支持 CLAMP_TO_EDGE |
| 音频 | 蓝牙延迟明显 | A2DP 固有时延 150~300ms | 视频延迟 ~200ms 补偿 |
| 音频 | 导航音被压制 | 未响应 AudioFocus | 严格实现焦点回调 |
| JNI | `local reference table overflow (512)` | 循环内未释放局部引用 | `DeleteLocalRef` / `PushLocalFrame` |
| JNI | native 线程 `FindClass` 返回 NULL | 用了 bootstrap ClassLoader | JNI_OnLoad 缓存全局 jclass |
| JNI | 偶发崩溃/ANR | 临界区里调 JNI/阻塞 | 缩短 `GetPrimitiveArrayCritical` 区间 |
| NDK | `is 32-bit instead of 64-bit` | ABI 目录不齐 | 各 ABI 目录 so 集合必须一致 |
| NDK | Android 15 上 dlopen 失败 | so 未按 16KB 对齐 | `NDK r27+` 或 `-Wl,-z,max-page-size=16384` |
| NDK | addr2line 出 `??` | 用了 strip 过的 `libs/` 下的 so | 用 `obj/local/<abi>/` 下未 strip 的 |
| FFmpeg | Android 加载 so 失败 | soname 带版本号 | 改 configure 的 `SLIBNAME_WITH_MAJOR` |
| FFmpeg | 首开慢 | `avformat_find_stream_info` 探流久 | 调小 `probesize`/`analyzeduration` + faststart |

---

## 面试宝典

> 15 个高频深度问题 + 完整答案。

**Q1：为什么巨大的原始视频可以编码成很小的视频？其中的技术是什么？**

靠消除五类冗余：①空间冗余（相邻像素强相关，用帧内预测消除）；②时间冗余（相邻帧内容相似，用运动估计/运动补偿消除，这是最大的冗余）；③编码冗余（不同像素值出现概率不同，用熵编码 CABAC/CAVLC 消除）；④视觉冗余（人眼对高频细节不敏感，用量化+DCT 消除）；⑤知识冗余（规律性结构可先验推导）。H.264 具体流程：宏块划分（16×16，可再分子块 8×16/16×8/8×8/4×8/8×4/4×4）→ 帧分组（GOP）→ 运动估计与补偿 → 帧内预测（4×4 亮度 9 模式、16×16 亮度 4 模式、8×8 色度 4 模式）→ 残差整数 DCT + 量化 → CABAC 熵编码。整体可压缩 100 倍以上。

**Q2：I 帧 / P 帧 / B 帧的区别？GOP 和 IDR 是什么？**

I 帧（Intra）是帧内编码关键帧，不依赖任何其他帧，可独立解码，压缩率最低（约 1:7），是 GOP 的基础帧，也是 P/B 帧的参考帧。P 帧（Predictive）参考前面最近的 I/P 帧，存运动矢量 + 残差，压缩率约 1:20，可作为后续帧的参考（因此解码错误会扩散）。B 帧（Bi-directional）双向参考前后帧，压缩率最高（1:50+），但**不是参考帧**、不扩散错误，代价是编解码延迟与 CPU 开销。GOP 是两个 I 帧之间的图像序列，一个 GOP 只有一个 I 帧。IDR 是特殊 I 帧，解码器收到后会**清空参考帧队列**并刷新 SPS/PPS，是解码的"重新同步点"。

**Q3：SPS 和 PPS 有什么区别？丢了会怎样？**

SPS（序列参数集）是序列级参数：profile、level、分辨率、参考帧数、帧/场编码方式等，一般一处；PPS（图像参数集）是图像级参数：熵编码模式、片组数、量化参数、去块滤波开关等，一个 slice 可引用不同 PPS，数量较多。二者都是特殊的 NALU（type 7 / 8，头字节 0x67 / 0x68）。规范要求：SPS/PPS 必须在引用它的所有 NALU 之前传输。MP4 中它们不在码流里，而放在 `moov→trak→mdia→minf→stbl→stsd→avc1→avcC`。丢了 SPS 整段码流无法解码；丢了 PPS 图像级解码失败。直播时必须把 codec-config 帧（带 sps/pps）作为第一个包发出去。

**Q4：H.264 有哪两种存储形态？有什么区别？**

①Annex-B：以 `00 00 00 01`（或 `00 00 01`）起始码分隔 NALU，内部为防止竞争插入防竞争字节 `0x03`（`00 00 00/01/02/03` → `00 00 03 01`），多用于网络流媒体（RTMP、RTP、TS）。②AVCC：用 1/2/4 字节的长度前缀表示 NALU 长度（长度域大小由 `avcC` 指定），MP4 中不含 SPS/PPS 的 NALU（它们在容器头里），多用于文件存储（mp4）。互转就是"起始码 ↔ 长度前缀 + SPS/PPS 提取到容器头"，对应 FFmpeg 的 `h264_mp4toannexb` bitstream filter。

**Q5：YUV 有哪些格式？NV21 和 I420 的区别？为什么处理 YUV 一定要关心 stride？**

采样格式决定降采样比例：4:4:4（每像素 3 字节）、4:2:2（2 字节）、4:1:1/4:2:0（1.5 字节）。存储格式决定排布：Planar（Y、U、V 三个平面）、Semi-Planar（Y 平面 + UV 交错平面）、Packed（逐像素交错）。I420 是 Planar 的 Y+U+V（即 YUV420P，FFmpeg 的 `AV_PIX_FMT_YUV420P`）；NV21 是 Semi-Planar 的 Y+VU 交错；NV12 是 Y+UV 交错。Camera1 默认预览格式是 NV21，MediaCodec 常用 NV12，二者 U/V 顺序相反，用错会"偏色"。stride（FFmpeg 里叫 `linesize`）是为内存对齐/SIMD 优化而设的，通常 **大于 width**，每行尾部有无效像素。直接按 `width*height` memcpy 会把 padding 当像素，产生花屏或斜条纹。必须逐行拷贝（`src + i*linesize[0]`，取 `width` 字节）或用 `sws_scale()`。

**Q6：PTS 和 DTS 的区别？怎么做音画同步？**

DTS 是解码时间戳，PTS 是显示时间戳。无 B 帧时两者通常相等；有 B 帧时不等——B 帧依赖后向参考帧，必须先解出后面的 P 帧，所以解码顺序（DTS）与显示顺序（PTS）不同。音画同步的工程做法：**以音频时钟为主时钟**（音频等时连续播放，人耳对抖动极敏感；视频丢帧/重复帧相对不易察觉），计算视频帧 `delay = pts_video - clock_audio`，delay 过大就重复上一帧，delay 为负且超过阈值就丢帧追赶。时间戳单位务必统一（Android MediaCodec/MediaMuxer/MediaExtractor 用**微秒**，FFmpeg 用 `AVStream.time_base` 换算）。

**Q7：MediaCodec 的状态机是怎样的？同步模式和异步模式怎么选？**

状态机分三态：Stopped（子状态 Uninitialized / Configured / Error）、Executing（子状态 Flushed / Running / End-of-Stream）、Released。`configure()` 只能在 Uninitialized 调用，`start()` 只能在 Configured 调用，`flush()` 回 Flushed（丢弃输入），`stop()` 回 Uninitialized，`release()` 彻底释放。同步模式用 `dequeueInputBuffer`/`dequeueOutputBuffer` 在自己的线程里 while 循环，控制力强但要自己管超时、背压、EOS、format change，容易"输入塞满+输出不取"互相死锁。异步模式用 `setCallback()`（API 21+，API 23 起可在 Running 状态调用），事件驱动、代码简单、不易漏处理，是官方推荐，适合直播/播放；但回调在 codec 内部线程，**不能做耗时操作**。`BufferInfo.flags` 要正确处理：`BUFFER_FLAG_CODEC_CONFIG`（sps/pps）、`BUFFER_FLAG_END_OF_STREAM`（必须 queue 一个空输入带此 flag 才能收到输出 EOS）、`BUFFER_FLAG_KEY_FRAME`。

**Q8：硬编硬解和软编软解怎么取舍？硬编有哪些坑？**

硬编硬解（MediaCodec）性能高、功耗低、延迟低、不增加包体积，但**兼容性差**——不同 SoC/ROM 能力差异大，有大量黑屏、绿边、花屏、参数不生效的问题，可控性也低。软编软解（x264 + FFmpeg）行为一致可预期、参数精细、同码率画质通常更好，但吃 CPU、发热、增加 1~2MB 体积。硬编主要坑：①`MediaCodecList` 报支持不等于真能编，必须真跑一遍并准备软编降级；②分辨率/对齐/level 限制；③色彩格式厂商实现不一致（优先用 Surface 输入避免）；④SPS/PPS 需自己传递；⑤并发实例数受 SoC 限制（常见 4~8 路），需池化；⑥seek 必须从 IDR 开始；⑦Android 12+ 底层由 OMX 迁移到 Codec2，行为差异需真机回归。

**Q9：Camera2 的 Pipeline 是怎样的？预览、拍照、录制怎么组织？**

`CameraManager` 查询 `CameraCharacteristics`（注意 `INFO_SUPPORTED_HARDWARE_LEVEL`：LEGACY/LIMITED/FULL/LEVEL_3）→ `openCamera()` 得到 `CameraDevice`（回调必须传 Handler）→ `createCaptureSession(List<Surface>)` 一次绑定多个输出 Surface（预览的 SurfaceView/TextureView、拍照的 `ImageReader(JPEG)`、逐帧分析的 `ImageReader(YUV_420_888)`、录制的 `MediaRecorder/MediaCodec` 的 Surface）→ 用 `createCaptureRequest(TEMPLATE_PREVIEW/STILL_CAPTURE/RECORD/...)` 构造 `CaptureRequest` → 预览用 `setRepeatingRequest()` 循环提交，拍照用 `capture()` 单次提交。控制项：`CONTROL_AF_MODE`（CONTINUOUS_PICTURE/VIDEO）、`CONTROL_AE_MODE`、`CONTROL_AE_TARGET_FPS_RANGE`、`CONTROL_AF/AE_REGIONS`（点对焦/点测光）、`SCALER_CROP_REGION`（变焦）、`JPEG_ORIENTATION`（方向）。典型坑：三尺寸（SurfaceView/Preview/Picture）宽高比不一致导致变形；`ImageReader` 的 `maxImages` 耗尽未 close 导致不再回调；相机是公共资源，用完必须 close。

**Q10：Camera1、Camera2、CameraX 怎么选？**

Camera1 已废弃，同步命令式、`Camera.Parameters` 一把梭，控制粒度粗，仅用于维护老项目。Camera2（API 21）异步 Pipeline（Request→Session→Result），可逐帧控制曝光/对焦/ISO/帧率，原生支持多 Surface 并发输出，是专业相机/需要精细控制的场景首选，但状态机复杂且受硬件 level 限制。CameraX 是 Jetpack 库，用用例（Preview / ImageAnalysis / ImageCapture / VideoCapture）+ 生命周期感知抽象，内部自动处理设备兼容降级，开发成本最低，**新项目首选**。需要厂商能力（夜景、HDR、人像）时用 CameraX 的 Vendor Extensions。

**Q11：OpenGL ES 的渲染管线是怎样的？Camera 预览为什么要用 OES 纹理？**

管线：顶点数据（VBO）→ 顶点着色器（attribute/uniform/varying，做 MVP 变换）→ 图元装配 → 光栅化（对 varying 插值）→ 片元着色器（采样纹理、做滤镜，输出 `gl_FragColor`）→ 逐片段操作（裁剪/深度/模板/混合）→ Framebuffer → `eglSwapBuffers` 上屏。Camera/解码器的输出是 **外部纹理**（`GL_TEXTURE_EXTERNAL_OES`），必须用 `samplerExternalOES` 采样器 + `#extension GL_OES_EGL_image_external : require`，不能用 `sampler2D`；且它只支持 `GL_CLAMP_TO_EDGE`（不支持 REPEAT）。每次绘制前要 `updateTexImage()` 并用 `getTransformMatrix()` 得到的矩阵变换纹理坐标（处理 OES 的 Y 翻转与裁剪）。滤镜链用 FBO 离屏多 Pass：磨皮（降分辨率做）→ LUT → 形变 → 贴纸混合，最后画到预览 Surface 或编码器的 Input Surface。

**Q12：AudioTrack 的 MODE_STATIC 和 MODE_STREAM 区别？低延迟音频怎么做？**

`MODE_STATIC` 一次性 `write()` 全部数据再 `play()`，缓冲区小、延迟低，适合短音效/提示音；`MODE_STREAM` 边写边播，`write()` 会阻塞直到数据被消费，需要按 `getMinBufferSize()` 的 2~4 倍分配缓冲，适合音乐/网络流/实时播放。低延迟：首选 `AAudio`/`Oboe`（Oboe 在 API 26+ 走 AAudio，以下回退 OpenSL ES），设 `PERFORMANCE_MODE_LOW_LATENCY`、`sharingMode=EXCLUSIVE`、开启 MMAP；采样率用设备原生值避免重采样；buffer 用 `PROPERTY_OUTPUT_FRAMES_PER_BUFFER` 的整数倍并按 burst 读写；**回调线程内禁止 malloc、加锁、文件 IO、JNI 调用、打日志**。蓝牙 A2DP 有 150~300ms 固有时延，无法从 App 侧消除，只能做音视频同步补偿（视频延迟约 200ms 播放）。

**Q13：Android 8.0 之后音频焦点怎么用？车载场景有什么特殊要求？**

API 26 起必须传 `AudioFocusRequest`：`AudioFocusRequest.Builder(AUDIOFOCUS_GAIN)` 设置 `setAudioAttributes()`、`setAcceptsDelayedFocusGain(true)`、`setWillPauseWhenDucked(true)`、`setOnAudioFocusChangeListener(listener, handler)`；释放时用**同一个实例**调用 `abandonAudioFocusRequest()`。焦点类型与触发：`GAIN`→其他收到 `LOSS`；`GAIN_TRANSIENT`→`LOSS_TRANSIENT`；`GAIN_TRANSIENT_MAY_DUCK`→`LOSS_TRANSIENT_CAN_DUCK`；`GAIN_TRANSIENT_EXCLUSIVE`（录音/语音识别）。返回值有 `GRANTED`/`FAILED`/`DELAYED`（延迟授予，需在 `onAudioFocusChange(GAIN)` 后才播）。准则：播放前请求并验证 GRANTED；失去焦点时暂停或降音量；停止后放弃焦点。Android 12(API 31) 起系统会对失去焦点的应用强制淡出。车载特殊点：音频焦点机制是**非强制**的（失去焦点后仍可出声），但车载**绝对不能这么做**——司机同时用收音机和导航时，导航提示音被压制可能导致偏航甚至事故，必须严格响应 `LOSS_TRANSIENT` 与 `LOSS_TRANSIENT_CAN_DUCK`。

**Q14：JNI 中局部引用、全局引用、弱全局引用的区别？为什么会有 512 限制？**

局部引用由 JNI 函数返回或 `NewLocalRef` 创建，存在**每线程一张、容量 512** 的局部引用表中（ART 与 Dalvik 都是 512），native 方法返回时整表自动释放，也可 `DeleteLocalRef` 手动释放；超出会报 `JNI ERROR (app bug): local reference table overflow (512)`。全局引用由 `NewGlobalRef` 创建，进程级、无 512 限制、**必须手动 `DeleteGlobalRef`**，跨线程可用，会阻止 GC。弱全局引用由 `NewWeakGlobalRef` 创建，跨线程可用但**不阻止 GC**，对象被回收后 `IsSameObject(wref, NULL)` 返回 `JNI_TRUE`，用前必须判空，用完必须 `DeleteWeakGlobalRef`。典型泄漏：循环里 `NewStringUTF`/`FindClass`/`GetObjectArrayElement` 不释放 → 用 `DeleteLocalRef` 或 `PushLocalFrame/PopLocalFrame` 批量释放；`jclass` 缓存忘记 `DeleteGlobalRef`。注意 `jmethodID`/`jfieldID` 不是引用，不需要释放，可以缓存（但要持有类的全局引用防止类被卸载）。

**Q15：为什么在 native 线程里 `FindClass` 会失败？怎么解决？**

`FindClass` 的 ClassLoader 取决于调用栈最上层的方法：如果是 Java 方法（Java → native 的调用），用该方法所属类的 ClassLoader，能找到 App 的类；如果是 native 线程（pthread `AttachCurrentThread` 上来的），调用栈里没有 Java 栈帧，退化为 **bootstrap/system ClassLoader**，它只认识 `java.*`/`android.*`，所以 `com.example.*` 返回 NULL。三种解法：①在 `JNI_OnLoad` 中（它由 `System.loadLibrary` 触发，处于 Java 线程，ClassLoader 正确）`FindClass` 并 `NewGlobalRef` 缓存；②在创建 native 线程之前取好 jclass 全局引用传进去（源文档给出的经验正是这条）；③把 ClassLoader 对象传下来，反射调用 `ClassLoader.loadClass("com.example.Foo")`。

**Q16：静态注册和动态注册的区别？`JNI_OnLoad` 做了什么？**

静态注册按函数名 `Java_包名_类名_方法名`（包名 `.` 换 `_`，重载加 `__` + 参数签名）由虚拟机 `dlsym` 查找，函数名长、首次查找慢、需要 keep 住类名方法名防混淆、符号名暴露包名类名。动态注册在 `JNI_OnLoad` 中用 `env->RegisterNatives(clazz, JNINativeMethod[], n)` 把 `{方法名, 签名, 函数指针}` 注册进去，函数名可任意、一次注册之后直接函数指针调用、天然支持重载、更安全，生产环境推荐。`System.loadLibrary()` 时虚拟机会查找并调用 `JNI_OnLoad(JavaVM*, void*)`，返回值是 JNI 版本（`JNI_VERSION_1_6`），返回不支持的版本会导致 `UnsatisfiedLinkError`。`JNI_OnLoad` 里通常做：保存 `JavaVM*`、缓存 jclass 全局引用与 jmethodID、RegisterNatives。对应地可在 `JNI_OnUnload` 里 `DeleteGlobalRef` 释放。

**Q17：`JNIEnv` 和 `JavaVM` 的关系？native 线程怎么调用 Java 方法？**

`JavaVM` 进程唯一，可跨线程保存；`JNIEnv` 每线程一个（本质是指向线程局部的 `JNINativeInterface` 函数表的二级指针），**绝对不能缓存后跨线程使用**。Java → native 调用时 JVM 会把当前线程的 `JNIEnv*` 作为第一个参数传入。在 native 线程中：`g_vm->AttachCurrentThread(&env, NULL)` 拿到 `JNIEnv` → 用**全局引用**的 jobject 和缓存的 jmethodID 调 `CallVoidMethod` 等 → 调用后用 `ExceptionCheck()` 检查异常 → `DeleteLocalRef` 释放 → 退出前**必须** `g_vm->DetachCurrentThread()`，否则 ART 上会 abort。

**Q18：`GetPrimitiveArrayCritical` 有什么风险？什么时候该用？**

它追求零拷贝，直接暴露数组内存（或退化为拷贝），但代价是**临界区内会暂停/阻碍 GC**：规范要求在 `Get` 和 `Release` 之间**不能调用任何其他 JNI 函数、不能阻塞、不能做耗时操作**，否则可能导致其他线程 GC 阻塞、OOM 甚至死锁。正确用法是极短的临界区只做 `memcpy`，`Release` 时传 `JNI_ABORT` 表示不回写（或 0 表示回写、`JNI_COMMIT` 表示回写但不释放）。它适合"一次性大块拷贝"的场景；如果临界区里有任何 JNI 调用或耗时逻辑，应改用 `GetByteArrayRegion`/`GetByteArrayElements`，或者干脆用 `ByteBuffer.allocateDirect` + `GetDirectBufferAddress()` 实现真正的零拷贝。

**Q19：so 的 ABI 兼容有哪些坑？Android 15 的 16KB 页对齐是什么？**

坑一：**ABI 目录必须齐全且一致**。一旦某个 ABI 目录存在，系统只从该目录取库，不会跨目录混取。若 `arm64-v8a` 少了某个 so 而 `armeabi-v7a` 里有，64 位设备会报 `X.so is 32-bit instead of 64-bit`。坑二：`dlopen failed: library "libxxx.so" not found` 通常是依赖的 so 没打包，用 `readelf -d libfoo.so | grep NEEDED` 查依赖。坑三：Android 7.0(API 24) 起的 **linker namespace** 限制，App 不能 dlopen 系统私有库（非 NDK 公开 API），报 `... is not accessible for the namespace`。坑四：`armeabi`/`mips`/`mips64` 已在 NDK r17 移除。16KB 页对齐：Android 15 起 16KB 页大小设备成为主流，要求 so 的 ELF LOAD 段按 16384 对齐，否则 `dlopen` 失败。解决：升级 NDK r27+（默认已对齐）或链接参数 `-Wl,-z,max-page-size=16384`（CMake 用 `target_link_options`），并用 `readelf -l` 检查 Align 是否为 `0x4000`；**所有第三方预编译 so 都要检查**。

**Q20：native crash 怎么排查？tombstone / addr2line / ndk-stack / Breakpad 各自的作用？**

崩溃发生时系统 `debuggerd` 会在 `/data/tombstones/tombstone_XX` 写一份完整报告（信号、寄存器、backtrace、`/proc/self/maps`、ABI、线程名）。本地排查：`adb logcat | ndk-stack -sym <未strip的so目录>` 可直接把地址翻译成 `文件:行号`；或 `arm-linux-androideabi-addr2line -e obj/local/armeabi/libfoo.so 0x580001d`（NDK r21+ 统一到 `llvm-addr2line`）。**关键：必须用 `obj/local/<abi>/` 下未 strip 的 so**，`libs/<abi>/` 下的已 strip 会翻译出 `??`。线上：接入 Breakpad/Crashpad，客户端捕获信号生成 minidump 上报，服务端用 `dump_syms` 生成符号、`minidump_stackwalk` 还原堆栈。调试阶段还可用 ASan（`-fsanitize=address`）检测越界/use-after-free/double-free，Android 10+ 推荐 HWASan（内存开销小得多，可在真机跑）。辅助：把 stdout/stderr 重定向到 logcat（`adb shell setprop log.redirect-stdio true`）。

**Q21：直播秒开怎么优化？**

①DNS 预解析并缓存，播放时直接传 IP 地址（需修改 FFmpeg 底层以支持 IP 直连）；②调整缓冲策略——第一帧渲染出来之前不做任何主动缓冲，直接送入解码器；③调小 `probesize` 和 `analyzeduration` 缩短 `avformat_find_stream_info()` 耗时（太小会导致只有音频没视频或解析失败）；④服务端做关键帧（GOP）缓冲，让拉流一开始就拿到 IDR；⑤CDN 就近调度降低 RTT；⑥mp4 用 `-movflags +faststart` 把 moov 前置；⑦推流端保证 I 帧间隔 1~2 秒，避免首帧等待过久。

**Q22：Android Automotive 和 Android Auto 的区别？车载做音视频要注意什么？**

Android Auto 运行在用户手机上，通过 USB 把体验投射到车机，只支持专为车载设计的应用；Android Automotive 是**直接运行在车载硬件上的操作系统**，不是 Android 的分支（与手机同一代码库），可定制程度极高、全栈开源，支持为 Android 和 Android Auto 打造的应用，能通过 Vehicle HAL 访问 CAN/LIN/MOST/汽车以太网从而控制空调等整车子系统。架构：App → Car API（`car-lib`）→ CarService（`packages/services/Car`）→ Vehicle HAL → 物理总线。车载音视频注意：①音频焦点必须严格遵守（非强制机制也要遵守，否则导航音被压制可能引发事故）；②必须实现 `MediaBrowserService` + `MediaSession`，否则车机 Launcher/方向盘按键/语音助手无法控制你的 App；③后台播放 + WakeLock（各主机厂休眠策略不统一）；④`CarAudioManager` 的 audio zone 与音量组（导航 vs 媒体分属不同 usage/音量组）；⑤多屏（App 启动在哪个屏幕）与多用户（驾驶员 profile）处理；⑥`CarUxRestrictionsManager`——行车中限制 UI，视频画面通常被禁。

---

> 参考源文档：`05-NDK-JNI/**`（JNI基础知识、NDK-C语言基础、Android_C++高级编程、Android_so库兼容性、01-NDK开发介绍、02-ndkbuild、03-cmake、音视频、OPenSL-ES使用说明、ubuntu ffmpeg编译）、`JNI/**`、`音视频/**`、`AndroidArticle/音视频基础/**`（H264压缩技术、h264、常见图像格式、音视频基础原理）、`AndroidArticle/音视频-Multi-Media/**`（Camera、FFmeng-Format、直播App开发、PlayMedia）、`AndroidArticle/音视频ffmpeg/**`（ffmpeg、ffmpeg命令详解、常用命令）、`AndroidArticle/安卓2023面试题/docs/音视频开发高频面试题.md`、`安卓车载大合集，从零开始一起学.pdf`。

---

## 面试追问补充：13-音视频与NDK-JNI

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：13-音视频与NDK-JNI 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：原理、边界条件、工程实践与可验证性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

