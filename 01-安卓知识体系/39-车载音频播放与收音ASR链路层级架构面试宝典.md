# 车载音频播放 / 收音 / ASR 链路与层级架构
> 承接《高通车载音频技术栈与面试宝典》：回答「上次输出属于哪一部分」，补齐播放、采集、ASR 三条链路的层级关系与架构图。事实按 A 官方可验证 / B 源码或工程可验证 / C 工程推断分级，不臆造未公开实现。

## 一、结论先行：上次的内容属于哪部分
**上次输出约 85% 是「共享底座 + 播放侧框架」，采集侧只在 ECNR/mixer 里零星覆盖，ASR 与语音交互栈基本未展开。**具体判定：

|上次文档内容|归属|判定依据|
|---|---|---|
|AudioReach / AWE-Q、AGM/GSL/GPR/AML、SPF/ARE、ACDB|**共用底座**|同一 DSP 框架同时承载 playback graph 与 capture graph；高通官方明确 ADSP(aDSP) 负责 capture 与 playback，CDSP 可跑 KWS/远场/AEC/NS|
|PAL(Stream/Session/Device/ResourceManager)、`resourcemanager*.xml`|**共用控制面**|播放与采集各建自己的 usecase；上次举例全部是输出 usecase，方向偏播放|
|AHAL、AudioFlinger(PlaybackThread/MixerThread)、AudioPolicyService、CAP、CarAudioService 多音区/CarZonesAudioFocus/CarVolumeGroup|**播放侧为主**|AOSP 多音区官方定义是「一组输出 bus 设备 + 独立焦点/音量」，输入侧音区映射需 OEM 定制|
|mixer、channel mapping、TDM slot 映射|**播放侧**|下行混音与声道到物理通道的映射；上次把它写成「HAL 层算法」，语义上属于播放后处理|
|ECNR(AEC/NS/AGC)|**采集侧 / 语音前端**，但依赖播放 reference|唯一真正落在"收音→ASR"链路的部分；AEC 是播放与采集的交汇点|
|QACT/QXDM/AWE Designer/MATLAB/Visual Studio|**共用工具链**|既能调播放图也能调采集图（QACT 官方流程含 "Cancel echo and suppress noise"）|
|QNX/TinyALSA/virtio-snd/ASoC|**共用底座**|跨域既有播放也有采集（QNX 侧 chime、车外 mic、ANC 采样）|
|延迟分解/P99/实时线程/SCHED_FIFO|**共用质量属性**|采集侧更敏感：KWS 常开功耗、ASR 首字延迟、AEC 参考对齐|
|ASR / KWS / VAD / NLU / TTS / Sound Trigger / VoiceInteraction / barge-in / 多音区麦克风|**上次基本未覆盖**|本轮补齐，见 §5~§7、§10、§11|

**一句话定位**：上次写的是「声音怎么被送到喇叭、以及支撑它的平台架构」；这次补的是「声音怎么被拾取、怎么变成文本、以及两条链路在哪里交汇」。

## 二、术语澄清：「收音」的两种读法
|读法|对应英文|在架构中的位置|本文处理|
|---|---|---|---|
|① 麦克风采集 / 录音（与"播放"相对，且直接关联 ASR）|capture / record / input / uplink|`Mic → Codec → ASoC → DSP capture graph → PAL → AHAL → RecordThread → AudioRecord → ASR`|**主线**，§5~§7 完整展开|
|② 车载收音机（FM/AM/DAB/HD Radio）|radio tuner / broadcast radio|属于**播放的一个特殊输入源**：`Tuner → AUDIO_DEVICE_IN_FM_TUNER → HwAudioSource / audio patch → Android mixer → 输出`|§8 单列，避免混淆|

两者在 AOSP 里恰好共用一组概念：`AUDIO_SOURCE_FM_TUNER` 是虚拟音源，`AUDIO_DEVICE_IN_FM_TUNER` 是输入设备端口；Android 10 起并发捕获会忽略 FM_TUNER 这类虚拟来源，录制广播需 `CAPTURE_AUDIO_OUTPUT` 而非麦克风权限。这也是面试里最容易答混的一组。

## 三、L0~L7 层级关系总表
|层|名称|核心组件|播放链路|采集链路|ASR 链路|上次文档对应|
|---|---|---|---|---|---|---|
|L7|业务/应用|MediaPlayer/ExoPlayer、AudioTrack/AAudio、TTS、Nav、Chime；AudioRecord/AAudio(input)；VoiceInteractionSession、KWS、ASR/NLU/TTS|音源产生与用途声明|取 PCM 做前端与识别|语义与对话|未覆盖 ASR|
|L6|Java/Car Framework|AudioService、AudioFocus；CarAudioService、CarZonesAudioFocus、CarVolumeGroup、CarOccupantZoneService；VoiceInteractionManagerService、SoundTriggerService、AlwaysOnHotwordDetector|音区归属、焦点仲裁、音量组|音区归属需 OEM 定制|热词模型、VIA 选择、PTT|部分覆盖（输出侧）|
|L5|Native Framework|AudioPolicyService(CAP)、AudioFlinger(PlaybackThread/MixerThread/FastMixer)；RecordThread/FastCapture|混音、重采样、路由决策|输入路由、并发捕获策略|触发事件后开 AudioRecord|部分覆盖|
|L4|HAL|AIDL/HIDL Audio HAL、Audio Control HAL、SoundTrigger HAL(STHAL)、Broadcast Radio HAL、AudioEffect HAL|`openOutputStream`|`openInputStream(AudioSource)`|`loadSoundModel/startRecognition`|覆盖 AHAL，未覆盖 STHAL/Radio HAL|
|L3|平台抽象/图服务|PAL、AGM、GSL、GPR、AML/ResourceManager；AWE-Q 下 AWE Manager / AWE ALSA API|输出 usecase 与图|输入 usecase 与图|常开低耗图（hostless / SVA）|**重点覆盖**|
|L2|DSP 信号处理|SPF/ARE(APM+container+CAPI) 或 AWE Core；ACDB/GKV/CKV/TKV|mixer/EQ/mapping/limiter|HPF→AEC→NS→AGC→beamforming→KWS|KWS/远场/AI 降噪可跑 CDSP/NPU|重点覆盖（图机制）|
|L1|内核/驱动|ALSA/ASoC(Machine/Platform/Codec)、DAPM/DPCM、TinyALSA、TDM/I2S/SLIMBUS/A2B、virtio-snd|PCM 前端→后端→DMA|后端→PCM 前端→DMA|无直接对应|覆盖|
|L0|物理/声学|Codec/AMP、Speaker、Mic 阵列、A2B 节点、QNX Host 域|电→声|声→电|声学回声路径 Speaker→Mic|部分覆盖|

三条**横切面**（不占层，贯穿所有层）：
1. **数据面**：PCM/压缩码流，方向分下行(render)与上行(capture)，要求确定性延迟；
2. **控制面**：AudioAttributes/AudioSource → 路由/焦点/设备选择 → HAL → PAL → 图配置，走 Binder/HwBinder/AIDL 与 mixer control；
3. **配置面**：`car_audio_configuration.xml`（音区/context/bus）、`audio_policy_configuration.xml`（mixPort/devicePort/route）、`resourcemanager*.xml` + `mixer_paths*.xml`（PAL）、ACDB（DSP 图与标定）、AWE layout（AWE-Q）。**配置文件存在 ≠ 运行时选中 ≠ DSP 真的执行**，这条纪律对播放与采集同样成立。

## 四、架构图 A：三条链路与共享底座（总图）
```text
   [播放业务 Playback]        [采集业务 Capture]          [ASR / 语音业务]
 MediaPlayer/ExoPlayer      AudioRecord/AAudio(in)    VoiceInteractionService
 AudioTrack/AAudio(out)     SoundTrigger/AlwaysOn     KWS · VAD · ASR(端|云)
 TTS · Nav · Chime · Call   HOTWORD / VOICE_RECOG      NLU · Dialog · TTS
        │                          │                          ▲
        │ AudioAttributes(usage)   │ AudioSource               │ PCM 16k/48k
        ▼                          ▼                          │ mono|multi-ch
┌───────────────────────────────────────────────────────────────────────┐
│ L6/L5 Framework                                                        │
│ AudioService · CarAudioService · CarZonesAudioFocus · CarVolumeGroup     │
│ VoiceInteractionManagerService · SoundTriggerService                     │
│ AudioPolicyService(CAP: productStrategy→device) · AudioFlinger           │
│   PlaybackThread / MixerThread / FastMixer  ◄────  RecordThread/FastCapture │
└───────────────────────────────────────────────────────────────────────┘
   openOutputStream │                    │ openInputStream(AudioSource)
                    ▼                    ▼
┌───────────────────────────────────────────────────────────────────────┐
│ L4 HAL: AIDL Audio HAL · Audio Control HAL · SoundTrigger HAL(STHAL)     │
│         Broadcast Radio HAL · AudioEffect HAL                           │
└───────────────────────────────────────────────────────────────────────┘
                    │                    │
                    ▼                    ▼
┌───────────────────────────────────────────────────────────────────────┐
│ L3 平台层: PAL(Stream/Session/Device/ResourceManager) → AGM → GSL      │
│   AWE-Q: AWE Manager / AWE ALSA API / TDM·ALSA module（取代 AGM/GSL）    │
│   配置面: resourcemanager*.xml · mixer_paths*.xml · ACDB · AWE layout    │
└───────────────────────────────────────────────────────────────────────┘
                    │                    │
                    ▼                    ▼
┌───────────────────────────────────────────────────────────────────────┐
│ L2 DSP: SPF/ARE (APM + container + CAPI module) 或 AWE Core             │
│  播放图: decode → mixer → EQ → mapping → limiter → 输出                  │
│  采集图: HPF → AEC → NS → AGC → beamforming → KWS → 上行                 │
│  ★ 交汇点: 播放链路末端的 reference(EC_REF) 回灌采集图的 AEC             │
│  ADSP 负责 playback+capture；CDSP 可跑 KWS / 远场 / AEC / NS            │
└───────────────────────────────────────────────────────────────────────┘
                    │                    │
                    ▼                    ▼
┌───────────────────────────────────────────────────────────────────────┐
│ L1/L0 内核与物理: ALSA/ASoC(DAPM/DPCM) · TinyALSA · TDM/I2S/A2B        │
│   Codec/AMP · Speaker  ◄── 空气声学回声 ──►  Mic 阵列                    │
│   QNX Host(仪表/chime/AVAS) ⇄ virtio-snd ⇄ Android Guest(IVI)           │
│   CAN/VHAL 车速 → ANC/RNC/ESE；GPS/时间 → 时钟同步                       │
└───────────────────────────────────────────────────────────────────────┘
```
关键关系：**播放与采集不是两套系统，而是同一底座上方向相反的两张图**；ASR 不碰硬件，它消费采集图处理后的 PCM，并把 TTS 结果重新注入播放链路，从而构成一个闭环——这也是 barge-in（打断）必须做 AEC 与焦点协同的根因。

## 五、架构图 B：播放链路细分与时序
```text
App(AudioTrack + AudioAttributes USAGE_MEDIA/NAVIGATION/ASSISTANT)
  │  AudioFlinger: 按 strategy 选 output thread，混音/重采样/音量
  ▼
AudioPolicyService(CAP): AudioAttributes→ProductStrategy→Device→bus0_media_out
  │  CarAudioService: zoneId / volumeGroup / focus 交互矩阵(独占·拒绝·并发)
  ▼
AHAL openOutputStream → PAL Stream(PAL_STREAM_MEDIA / SYSTEM_SOUND / VOICE_CALL…)
  │  ResourceManager 查 resourcemanager*.xml 选图 + mixer_paths*.xml 拨控件
  ▼
[SessionAlsaPcm: tinyalsa pcm_write + mixer_ctl_set_array]  或  [SessionAgm: agm_session_*]
  ▼
DSP 播放图 → TDM slot / A2B → Codec → AMP → Speaker
                                    │
                                    └──► 空气回声 ──► Mic（进入采集链路）
                                    └──► EC_REF 数字回灌 ──► 采集图 AEC
```
时序（一次媒体起播）：
```text
App        AudioFlinger   AudioPolicy   CarAudioSvc   AHAL/PAL      DSP/ALSA
 │ set()        │              │             │            │            │
 │------------->| request route|             |            |            |
 │              |------------->| zone/focus  |            |            |
 │              |              |------------>|            |            |
 │              |<-------------| granted + bus address   |            |
 │              |--------------------------------------->| openOutputStream
 │              |              |             |            |----------->| 建图/开控件
 │ write(PCM)   |              |             |            |            |
 │------------->|--------------------------------------->| pcm_write ->| TDM → Speaker
```
要点：`CarAudioService` 不承载 PCM，它只做策略；PCM 走 `AudioFlinger → HAL`。混音可能在 Android 软件侧，也可能在多 bus 分离后由 DSP 硬件完成，两种位置不能混为一谈。

## 六、架构图 C：采集 → ASR 链路与时序（上次缺口）
```text
┌── 常开低功耗支路（永远在线，不经过 App） ─────────────────────────────┐
│ Mic → Codec → ADSP/CDSP hostless 图 → KWS/SVA 模型 → STHAL 事件        │
│   → SoundTriggerMiddleware → SoundTriggerService → AlwaysOnHotwordDetector │
└──────────────────────────────────────────────────────────────────────┘
                    │ 触发事件（只给事件 + handle，不给音频）
                    ▼
┌── 正常采集支路（触发后才打开） ──────────────────────────────────────┐
│ Mic 阵列 → Codec/ASoC → DSP 采集图                                     │
│   HPF → AEC(← EC_REF 播放参考) → NS → AGC → Beamforming → VAD         │
│   → PAL input usecase → AHAL openInputStream(AudioSource)              │
│   → AudioFlinger RecordThread → AudioRecord/AAudio(in)                 │
│   → 端侧 ASR / 云端 ASR → NLU → 动作执行 → TTS ──► 回到播放链路         │
└──────────────────────────────────────────────────────────────────────┘
```
时序（一次唤醒 + 识别 + 打断）：
```text
Mic   STHAL   SoundTriggerSvc   VIA/VIS   AudioRecord   ASR    TTS/Player
 │ KWS │            │              │           │          │         │
 │---->| loadSoundModel/startRecognition(注册时完成)        │         │
 │---->| 检测事件     │              │           │          │         │
 │     |------------>| onDetected    │           │          │         │
 │     |             |-------------->| show session / 请求焦点        │
 │     |             |               |--------->| open VOICE_RECOGNITION
 │     |<--------------------------------------| 读取事件前后音频(handle) │
 │     |             |               |--------->|--------->| 流式识别 │
 │     |             |               |          |          |-------->| TTS 播报
 │ 用户插话 ───────────────────────────────────>| barge-in: 停 TTS + AEC 抵消自身播报
 │     |             |               |          |--------->| 新一轮 turn(带 turnId)
```
工程约束（AOSP 官方）：`VOICE_RECOGNITION` 源要求**立体声麦克风流、带 AEC（如有）、不施加任何其他处理**；多麦（>2 声道）必须用 `setChannelIndexMask` 而非定位掩码；Sound Trigger 栈只交付离散事件，音频要由 App 用 `AudioRecord` 打开，STHAL 与 Audio HAL 底层相连且通常共享进程。

## 七、两条链路的四个交汇点
|交汇点|机制|失效后果|校验手段|
|---|---|---|---|
|AEC reference|播放链路末端数字信号（EC_REF）回灌采集图 AEC；legacy 高通 HAL 用 `platform_set_echo_reference()` + `mixer_paths*.xml` 使能 EC_REF path|参考不包含实际播出内容（如 App 绕过引擎播提示音）→ AEC 失效、ASR 把自己播的 TTS 识别成用户指令|灌已知序列，比对 reference 与 mic 的互相关峰值，检查延迟对齐|
|barge-in / 焦点|TTS 播放时仍开麦；用户插话需停 TTS、丢弃排队音频块、用 turnId 忽略过期 transcript|助手"听见自己"、对话串轮|注入 TTS+人声混合，检查是否产生自识别|
|时钟同步|播放与采集跨 DSP/AP/时钟域，AEC 要求参考与 mic 严格对齐；多 TDM 接口共用同一时钟源|偏移几毫秒会让 AEC 反而放大噪声、多通道相位差|脉冲注入 + 录音回放测互相关与相位，跨域先校时再看延迟数值|
|混音与 ducking|导航/语音播报时媒体降音量；AAOS 按 CarAudioContext 交互矩阵（并发/独占/拒绝）决定|语音提示被音乐盖住，或全车误 duck|`dumpsys car_service`、`dumpsys media.audio_policy` 看焦点与设备选择|

**顺序纪律**：采集前处理必须是 `HPF → AEC → NS → AGC → 编码/识别`。AEC 要在 NS 之前，因为自适应滤波需要"尽可能原始"的信号来估计声学路径；先降噪会让路径估计失真。这属于 B 级工程共识，具体模块顺序仍以厂商图配置为准。

## 八、架构图 D：「收音」= Radio Tuner 时的位置
```text
天线 → Tuner 芯片(AM/FM/DAB/HD Radio) → Broadcast Radio HAL (RadioManager/RadioTuner)
                                            │ 控制面: tune/seek/程序列表/交通公告
                                            ▼
  audio_policy_configuration.xml 声明 devicePort: AUDIO_DEVICE_IN_FM_TUNER(tuner0)
                                            │
              ┌─────────────────────────────┴──────────────────────┐
              ▼                                                      ▼
  HwAudioSource(软件 patch，推荐)                      createAudioPatch(硬件直连)
  adev_open_input_stream(AUDIO_SOURCE_FM_TUNER)       源端口→媒体 sink，绕过软件混音
  in_read 填充广播 PCM                                需硬件混音器合并 Android 与 FM
  可接媒体按键 / 被 Android 混音与路由               音量作用于 sink，同时影响两路
              └─────────────────────────────┬──────────────────────┘
                                            ▼
                          AudioFlinger mixer → 播放链路 → Speaker
```
要点：Radio 是**播放的一个源**，不是采集链路；`AUDIO_SOURCE_FM_TUNER` 是虚拟源，`AUDIO_DEVICE_IN_BUS` 是车载通用输入总线。Android 11 起录制 FM_TUNER 需要 `android.permission.CAPTURE_AUDIO_OUTPUT`，不再走只针对麦克风的 `OP_RECORD_AUDIO` 检查。

## 九、层级间接口契约
|边界|接口|载荷|方向|常见坑|
|---|---|---|---|---|
|App → Framework|`AudioTrack` / `AAudio` / `AudioRecord` / `SpeechRecognizer`|PCM 或压缩、`AudioAttributes`/`AudioSource`|双向|`USAGE_MEDIA` 不决定音区；`AudioRecord` 不用 `setPreferredDevice` 会走默认选源|
|Framework → HAL|AIDL `openOutputStream` / `openInputStream` / `createAudioPatch`；`ISoundTriggerHw`|`AudioConfig`、`AudioSource`、`AudioPatchHandle`、`SoundModel`|下行|输入流忘记传 `AudioSource` 会让 AEC/增益策略全错|
|HAL → 平台层|PAL API、`agm_session_*`、`awe_alsa_*`|usecase、GKV/CKV/TKV、布局配置|下行|配置写了图 ≠ 运行时 gkv 命中|
|平台层 → DSP|GSL → GPR → GLINK / SPF；AWE Core layout|图命令、标定数据、PCM|双向|控制面走 Binder，数据面绝不能走 Binder|
|DSP → Kernel|TinyALSA `pcm_read/pcm_write`、mixer control|PCM 帧、控件数组|双向|xrun、period 配置、DAPM 上下电 pop|
|Kernel → HW|TDM/I2S/SLIMBUS/A2B、DMA|TDM slot、时钟|双向|slot 映射错导致串音，多接口不共同时钟导致相位差|
|跨 OS 域|virtio-snd / 共享内存 / Audio Agent|PCM + 控制消息|双向|QNX 与 Android 采样率不一致导致失真；STR 唤醒后音频未恢复|

## 十、关键代码 Demo
### 10.1 AudioRecord 多麦采集（Kotlin，AOSP 官方约束写法）
```kotlin
val format = AudioFormat.Builder()
    .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
    .setSampleRate(48000)
    .setChannelIndexMask(0xF)          // 4 麦，>2 声道必须用 index mask
    .build()
val recorder = AudioRecord.Builder()
    .setAudioSource(MediaRecorder.AudioSource.VOICE_RECOGNITION) // 仅 AEC，不叠加其他处理
    .setAudioFormat(format)
    .setBufferSizeInBytes(48000 / 1000 * 10 * 4 * 2 * 2)        // 10ms 帧 × 2 buffer
    .build()
// 车载 AUDIO_DEVICE_IN_BUS 必须显式指定，绕过默认选源(A 级官方要求)
micDeviceInfo?.let { recorder.setPreferredDevice(it) }
recorder.startRecording()
val buf = ShortArray(480 * 4)
while (recording) { recorder.read(buf, 0, buf.size); frontend.push(buf) }
```
若同时设置 `setChannelMask` 与 `setChannelIndexMask`，Android 只采用 `setChannelMask`（最多 2 声道）——这是多麦采集最常见的静默错误。

### 10.2 AAudio 低延迟输入（C++，示意）
```cpp
AAudioStreamBuilder *b; AAudio_createStreamBuilder(&b);
AAudioStreamBuilder_setDirection(b, AAUDIO_DIRECTION_INPUT);
AAudioStreamBuilder_setPerformanceMode(b, AAUDIO_PERFORMANCE_MODE_LOW_LATENCY);
AAudioStreamBuilder_setSharingMode(b, AAUDIO_SHARING_MODE_EXCLUSIVE);
AAudioStreamBuilder_setSampleRate(b, 16000);      // 语音常用 16k
AAudioStreamBuilder_setChannelCount(b, 1);
AAudioStreamBuilder_setInputPreset(b, AAUDIO_INPUT_PRESET_VOICE_RECOGNITION);
AAudioStreamBuilder_setDataCallback(b, [](AAudioStream*, void *ud, void *data, int32_t n)->aaudio_data_callback_result_t {
    static_cast<FrontEnd*>(ud)->process(static_cast<int16_t*>(data), n); // 禁 malloc/锁/IO
    return AAUDIO_CALLBACK_RESULT_CONTINUE;
}, &frontend);
AAudioStream *s; AAudioStreamBuilder_openStream(b, &s);
AAudioStream_setBufferSizeInFrames(s, AAudioStream_getFramesPerBurst(s) * 2);
AAudioStream_requestStart(s);
```

### 10.3 AlwaysOnHotwordDetector（Kotlin，AAOS VIA 侧）
```kotlin
class CarVIA : VoiceInteractionService() {
    private lateinit var detector: AlwaysOnHotwordDetector
    override fun onReady() {
        detector = createAlwaysOnHotwordDetector("你好小汽", Locale.CHINESE,
            Executors.newSingleThreadExecutor(), object : AlwaysOnHotwordDetector.Callback() {
                override fun onAvailabilityChanged(status: Int) {
                    // STATE_HARDWARE_ENROLLED → DSP 常开可用；UNAVAILABLE → 退软件热词(HOTWORD 源)
                    if (status == AlwaysOnHotwordDetector.STATE_HARDWARE_ENROLLED) detector.startRecognition()
                }
                override fun onDetected(event: AlwaysOnHotwordDetector.EventPayload) {
                    startVoiceSession(event)   // 事件只含 handle，音频另用 AudioRecord 打开
                }
            })
    }
}
```
DSP 不支持时用软件热词，音频输入必须用 `MediaRecorder.AudioSource.HOTWORD`；AAOS 的 PTT 短按由 `CarInputService` 转 `KEYCODE_VOICE_ASSIST` 给 `VoiceInteractionManagerService`。

### 10.4 Sound Trigger HAL 会话状态机（C++ 伪代码）
```cpp
// loadSoundModel → startRecognition → 事件(停止检测) → 可重新 start → unloadModel
int32_t handle = 0;
sthal->loadSoundModel(model, cb, &handle);
sthal->startRecognition(handle);
// 检测发生后 detection 变为 inactive，不再产生回调；
// 资源被更高优先级 usecase 抢占也会 abort 并发 recognition event。
// App 侧凭 event 的 handle 打开 AudioRecord 读取触发前后音频。
sthal->stopRecognition(handle);
sthal->unloadModel(handle);
```
Android 11 起 STHAL 返回任何非成功错误码都视为编程错误，恢复手段是重启 HAL 进程——服务稳定性设计必须考虑这一点。

### 10.5 AEC reference 与前处理流水线（C，示意）
```c
// 播放侧：拿混音后、送 DAC 前的数字信号作为参考
static void on_render_done(const int16_t *render, int frames) {
    aec_feed_reference(render, frames);   // 对应高通 EC_REF / platform_set_echo_reference
}
// 采集侧：顺序不可颠倒
static void on_capture(int16_t *mic, int frames) {
    hpf_inplace(mic, frames);                 // 1 去风噪/低频
    aec_process(mic, frames);                 // 2 用 reference 消回声（双讲时冻结系数）
    ns_process(mic, frames);                  // 3 平稳噪声抑制 / AI 降噪
    agc_process(mic, frames);                 // 4 目标响度
    if (vad_is_speech(mic, frames)) asr_feed(mic, frames);
}
```
`AcousticEchoCanceler.create(sessionId)` 是绑定 `AudioRecord` session 的**硬件/驱动黑盒** AEC，只要设备支持就自动参考当前播放，不需要也无法显式传入参考 PCM；需声明 `MODIFY_AUDIO_SETTINGS`。它与自研/软件 AEC（如 WebRTC AEC3）机制不同，不能重复叠加。

### 10.6 HwAudioSource 接 FM Tuner（Java，AOSP 官方写法）
```java
HwAudioSource tunerPlayer = new HwAudioSource.Builder()
    .setAudioDeviceInfo(tunerDeviceInfo)      // AudioDeviceInfo.TYPE_FM_TUNER
    .setAudioAttributes(new AudioAttributes.Builder()
        .setUsage(AudioAttributes.USAGE_MEDIA).build())
    .build();
tunerPlayer.play();     // HAL: adev_create_audio_patch + in_read 填广播 PCM
```
`audio_policy_configuration.xml` 需声明 `AUDIO_DEVICE_IN_FM_TUNER` devicePort；录制广播需要 `CAPTURE_AUDIO_OUTPUT`。

### 10.7 PAL 采集 usecase（示意，配置形态按 baseline 核对）
```c
// 播放与采集共用 PAL，只是 Stream 类型 / 图不同
pal_stream_config_t cap = {
    .type = PAL_STREAM_VOICE_UI,   // 或 PAL_STREAM_VOICE_CALL / RAW_CAPTURE
    .samplerate = 16000, .in_channels = 4, .out_channels = 1,
    .buffer_size = 160, .period_count = 4, .flags = PAL_STREAM_FLAG_LOW_LATENCY
};
pal_stream_open(&cap, &stream);
pal_stream_set_param(stream, PAL_PARAM_ID_EC_REF, &ref_enable); // 播放参考回灌
pal_stream_start(stream);
pal_stream_read(stream, &buf);     // 已含 DSP 侧 HPF/AEC/NS/AGC
```

### 10.8 音区配置（输出侧官方；输入侧需 OEM 扩展）
```xml
<!-- car_audio_configuration.xml：zone→occupantZone→volumeGroup→bus 设备 -->
<zone name="primary zone" isPrimary="true" audioZoneId="0" occupantZoneId="0">
  <volumeGroups>
    <group>
      <device address="bus0_media_out"><context context="music" address="bus0_media_out"/></device>
      <device address="bus2_voice_command_out"/>
    </group>
  </volumeGroups>
</zone>
<!-- audio_policy_configuration.xml 必须存在同名 devicePort，否则地址只是字符串 -->
```

## 十一、面试宝典（30 题，全部附答案）
### A. 归属与分层
**Q1 车载音频开发为什么必须分成播放、采集、ASR 三条链路看？**
答：播放是下行 render（App→Speaker），采集是上行 capture（Mic→App），ASR 消费采集 PCM 并把 TTS 回注播放链路。三者共用底层框架但延迟预算、资源模型、调试手段不同：播放关注混音/路由/音区，采集关注前端算法与信噪比，ASR 关注首字延迟与识别率。只按一条链路设计会漏掉 AEC reference 与 barge-in 这两个闭环交汇点。
**Q2 上次那份技术栈（PAL/AGM/GSL/SPF/AWE-Q）属于播放还是采集？**
答：属于**共用底座**。高通官方明确 ADSP 负责 capture 与 playback，同一 SPF/ARE 框架按图分别承载两条方向相反的链路；AGM/GSL 管图，不区分方向。上次文档举例偏输出 usecase，容易误读成"播放专用"，这是表述偏差不是架构事实。
**Q3 AHAL / AudioFlinger / CarAudioService 属于哪一侧？**
答：AudioFlinger 同时有 PlaybackThread 与 RecordThread，是共用的；但 CarAudioService 的多音区、焦点、音量组在 AOSP 官方定义里是"一组输出 bus 设备 + 独立焦点/音量"，属播放侧为主。**麦克风按音区归属需要 OEM 定制**，AOSP 没有现成的对称输入音区映射。
**Q4 L0~L7 里哪层最容易在面试里答错？**
答：L3 平台层与 L4 HAL 的边界。PAL/AGM 在 HAL 之下、DSP 之上，属于 vendor 平台抽象，不是 Android 标准 HAL；AIDL Audio HAL 才是 framework 与 vendor 的契约。把 PAL 说成"Audio HAL 的一部分"是常见错误。
**Q5 数据面、控制面、配置面怎么区分？**
答：数据面是 PCM/压缩流，要求确定性延迟；控制面是 AudioAttributes/AudioSource → 策略 → 设备选择 → 图配置，走 Binder/mixer control；配置面是 XML 与 ACDB/AWE layout 等静态描述。面试加分点：强调"配置写了 ≠ 运行时命中 ≠ DSP 执行"，需要日志逐层验证。
**Q6 QNX 域在播放/采集里各承担什么？**
答：播放侧承担仪表 chime、AVAS、倒车雷达等安全相关提示音（Early Audio，Android 未起来就要出声）；采集侧可承担车外麦克风、ANC/RNC 采样。跨域通过 virtio-snd / 共享内存 / Audio Agent，需仲裁物理设备所有权与采样率一致性。

### B. 播放链路
**Q7 一条音乐的完整链路？**
答：`App/解码 → AudioTrack(AudioAttributes) → AudioFlinger(PlaybackThread 混音/重采样/音量) → AudioPolicyService(选 device) → AHAL openOutputStream → PAL Stream → (SessionAlsaPcm 或 SessionAgm) → DSP 播放图 → TinyALSA/ASoC → TDM/A2B → Codec/AMP → Speaker`。车载还要先经 CarAudioService 定音区。
**Q8 CarAudioService 处理 PCM 吗？**
答：不处理。它只做策略（音区归属、动态 AudioMix 注册、焦点矩阵、音量组），PCM 从 AudioFlinger 直接到 HAL。把 CarAudioService 画进 PCM 路径是最常见的架构图错误。
**Q9 多音区为什么不能只靠 USAGE_MEDIA 分流？**
答：usage 只说明"这是什么声音"，不说明"谁在听"。需要 `UserID → OccupantZone → AudioZone → 一组 bus 设备` 的映射，AOSP 用 `setUserIdDeviceAffinity`/`removeUserIdDeviceAffinity` 绑定；Android 14 起支持动态音区配置（头枕扬声器 ↔ 耳机切换）。
**Q10 车载为什么有多条 bus，bus 与 DSP slot 是一一对应吗？**
答：多条 bus（bus0_media_out / bus1_navigation_out / bus2_voice_command_out）让 DSP 分别做混音、增益与 ducking。bus 是 Android 侧逻辑设备地址，到 PCM 设备、DSP 通道、TDM slot、功放输出的映射由 HAL 决定，**不一定一一对应**，命名成 rear_left 不会自动把声音送到左后座。
**Q11 播放链路里 mixer / mapping 属于哪层？**
答：可以在 AudioFlinger 软件混音，也可以在 DSP 播放图里硬件混音；`mapping` 是声道到 TDM slot / 功放通道的映射，配置化在 `mixer_paths*.xml` 或 AWE layout。上次文档把它们归入"HAL 层算法"，更准确的说法是**播放侧后处理**，可在 HAL 用 CPU 实现，也可下沉到 DSP。

### C. 采集链路
**Q12 `openInputStream` 为什么一定要带 AudioSource？**
答：AOSP 明确规定 HAL 收到 `openInputStream` 时带 `AudioSource`，用来决定麦克风如何处理。典型：`VOICE_RECOGNITION` 要求**立体声、带 AEC（如有）、不施加任何其他处理**；`VOICE_COMMUNICATION` 走通话链路；`HOTWORD` 供软件热词。传错 source 会让 AEC/增益/降噪策略全错，直接影响识别率。
**Q13 4 麦阵列采集怎么写？**
答：必须用 `setChannelIndexMask(0xF)` 而非 `CHANNEL_IN_LEFT` 这类定位掩码；两者同时设置时 Android 只采用 `setChannelMask`（最多 2 声道）。车载 `AUDIO_DEVICE_IN_BUS` 设备还要 `AudioRecord.setPreferredDevice()` 绕过默认选源逻辑，否则可能选到错误输入设备。
**Q14 采集前处理的固定顺序是什么？为什么？**
答：`HPF → AEC → NS → AGC → 编码/VAD/ASR`。AEC 必须在 NS 之前，因为自适应滤波要基于"尽可能原始"的信号估计扬声器→麦克风的声学路径；先降噪会破坏路径估计。AGC 放最后避免把已处理信号拉到削波。
**Q15 AEC 的参考信号从哪来？漏了会怎样？**
答：从**播放链路末端、送 DAC 之前**取数字参考（高通 legacy HAL 的 `EC_REF` / `platform_set_echo_reference()`，AudioReach 下是采集图里的参考腿）。若参考不包含实际播出内容（例如 App 绕过音频引擎自行播提示音），AEC 失效，ASR 会把 TTS 自己播的内容识别成用户指令——这是"用户听到自己回声/助手自言自语"类工单的首要根因。
**Q16 AEC 三大工程难点？**
答：① 双讲（double-talk）：双方同时说话会让自适应滤波发散，需 DTD 冻结系数；② 非线性失真：扬声器大音量削波产生谐波，线性 AEC 建模不了，需 NLP 兜底；③ 延迟抖动：参考与 mic 必须严格时间对齐，偏移几毫秒反而放大噪声。车载还有舱内混响长、多扬声器串扰、多麦波束级联。
**Q17 `AcousticEchoCanceler` 怎么用？需要注意什么？**
答：`AcousticEchoCanceler.create(audioRecord.audioSessionId)` 绑定到采集 session，需 `MODIFY_AUDIO_SETTINGS` 权限并先 `isAvailable()`。它是**硬件/驱动黑盒** AEC，自动参考设备当前播放，不要求 AudioTrack 与 AudioRecord 共用 sessionId，也无法显式传入参考 PCM。与 WebRTC AEC3 等软件 AEC 机制不同，**不要重复叠加**。
**Q18 并发捕获有什么限制？**
答：Android 10 起支持并发捕获但有隐私限制；`AUDIO_SOURCE_FM_TUNER` 等虚拟来源被忽略，因此可与常规麦克风同时捕获；`HwAudioSource` 不属于并发捕获限制。车载多 App（语音助手 + 通话 + 录音）争抢麦克风时，策略由 AudioPolicy + vendor HAL 共同决定。

### D. ASR 与语音交互
**Q19 Sound Trigger 栈分几层？它传输音频吗？**
答：`STHAL(vendor) → SoundTriggerMiddleware(共享 HAL/权限/日志/兼容) → SoundTriggerService(声音模型库、电话与电池事件) → Assistant/App`。**只交付离散声学事件，不处理音频**；触发后 App 凭事件里的 handle 用 `AudioRecord` 打开音频流读取触发前后的数据。STHAL 与 Audio HAL 底层相连、通常共享进程。
**Q20 AlwaysOnHotwordDetector 的四种状态？**
答：`STATE_HARDWARE_UNAVAILABLE`（设备无 DSP，退软件热词）、`STATE_HARDWARE_UNSUPPORTED`（DSP 不支持该关键词/语言组合）、`STATE_HARDWARE_ENROLLED`（已就绪可 `startRecognition()`）、`STATE_HARDWARE_UNENROLLED`（需先注册声音模型）。软件热词必须走 `MediaRecorder.AudioSource.HOTWORD`。
**Q21 一次语音会话的触发方式有哪些？**
答：热词（DSP 常开，`SHOW_SOURCE_ASSIST_GESTURE`）、PTT 方向盘按键（AAOS 由 `CarInputService` 接 VHAL 输入，短按 `KEYCODE_VOICE_ASSIST` → `VoiceInteractionManagerService`，`SHOW_SOURCE_PUSH_TO_TALK`）、触屏"点击说话"（系统 UI 经 `AssistUtil`）。长按 PTT 优先给投影/蓝牙设备再回落本地 VIA。
**Q22 端侧 ASR 与云端 ASR 怎么取舍？**
答：端侧低延迟、无网可用、隐私好，适合唤醒、常用车控指令与离线兜底，代价是模型体积、算力（NPU/DSP）与词表受限；云端识别率与语义覆盖好，代价是 RTT、弱网与隐私。工程上常用**混合**：端侧唤醒 + 端侧小词表快响应，复杂查询走云端；关键指标是首字延迟与 P99，而非平均延迟。
**Q23 barge-in 为什么难？怎么处理？**
答：助手一边 TTS 一边开麦，麦克风会拾到自己的播报，容易自识别。处理策略：检测到人声立刻暂停/降低 TTS、取消排队音频块、每个会话带 `turnId` 丢弃过期 transcript、把 AEC 纳入链路、必要时降级半双工。还要与音频焦点协同（来电立刻停播并保存会话状态）。
**Q24 车载 ASR 为什么必须做波束形成与多音区麦克风归属？**
答：舱内有风噪/胎噪/乘客交谈，多麦波束可定向主驾或指定座位，提升 SNR；多音区场景要让"谁说的"与"对谁生效"一致（后排说"播放音乐"不应控制前排）。AOSP 官方多音区主要定义输出侧，**输入侧音区映射是 OEM 定制项**，这是面试里体现工程边界的好答案。
**Q25 KWS 该跑在哪个核？**
答：常开唤醒要求极低功耗，优先 ADSP/LPAI 上的 hostless 常开图或 SVA 硬件；高通官方也指出 CDSP 可用于 keyword detection、远场语音、AEC、NS 等高性能音频用例。跑在 AP 上会显著抬高休眠功耗，通常只作为 DSP 不支持时的软件兜底。

### E. Radio Tuner 与交汇排障
**Q26 「收音机」在 Android 音频架构里算输入还是输出？**
答：它对 HAL 是**输入设备端口**（`AUDIO_DEVICE_IN_FM_TUNER` + `AUDIO_SOURCE_FM_TUNER`），但业务上属于**播放的一个源**。通过 `HwAudioSource`（软件 patch）或 `createAudioPatch`（硬件直连）接到 Android mixer 后送往 Speaker。不要把它和麦克风采集混为一条链路。
**Q27 HwAudioSource 相比硬件 audio patch 的优势？**
答：HwAudioSource 是软件 patch，能接收 PLAY/PAUSE/STOP 媒体按键、且输出流可被 Android 混音与路由；纯硬件 patch 绕过 Android 音频栈，必须由硬件混音器把广播音频并入，音量控制作用于 sink 且需同时影响两路。AOSP 推荐 Radio App 使用 HwAudioSource。
**Q28 录广播需要什么权限？和录麦克风一样吗？**
答：不一样。Android 11 起录制 `FM_TUNER` 改为 `android.permission.CAPTURE_AUDIO_OUTPUT`，不再经过只针对麦克风的 `OP_RECORD_AUDIO` 检查；`FM_TUNER` 本身还需要 SYSTEM_API 级访问能力。
**Q29 「语音唤醒后 ASR 识别率低」怎么系统排查？**
答：按四层递进：① 物理/驱动：`tinycap` 录原始多麦 PCM 听底噪、查 TDM slot 与增益；② DSP 采集图：确认 HPF/AEC/NS/AGC 顺序与 ACDB 标定命中、EC_REF 是否接通；③ Framework：`dumpsys media.audio_flinger` / `media.audio_policy` 看 RecordThread、`AudioSource`、设备选择，`dumpsys soundtrigger` 看模型与事件；④ ASR：灌干净语料做基线对比，区分是前端失真还是模型问题。验证用唤醒率/误唤醒率/首字延迟 P50/P95/P99，并做噪声与车速场景注入。
**Q30 「助手把自己的 TTS 识别成用户指令」根因与修法？**
答：根因是 AEC 参考未覆盖实际播出内容，或播放/采集延迟未对齐，或 barge-in 未停 TTS。修法：把 TTS 播放纳入同一音频引擎并接通 EC_REF；用脉冲测 reference 与 mic 的互相关峰确定延迟补偿；TTS 期间做软件侧回声门控 + `turnId` 丢弃过期结果。校验用"纯 TTS 回放"注入，期望 ASR 输出为空。

## 十二、排障命令速查
```bash
# 播放侧
adb shell dumpsys media.audio_flinger | grep -A6 -iE 'output thread|underrun'
adb shell dumpsys media.audio_policy | grep -iE 'device|strategy|mix'
adb shell dumpsys car_service --services CarAudioService | grep -iE 'zone|group|focus'
# 采集 / 语音侧
adb shell dumpsys media.audio_flinger | grep -A6 -iE 'input thread|RecordThread'
adb shell dumpsys soundtrigger
adb shell dumpsys voiceinteraction
adb shell dumpsys audio | grep -iE 'record|source|active'
adb shell logcat -b all | grep -iE 'AudioRecord|AudioSource|SoundTrigger|EC_REF|ecns|fluence|aec|vad|asr'
# ALSA / 底层
adb shell cat /proc/asound/cards && adb shell cat /proc/asound/pcm
adb shell tinymix -D 0 | grep -iE 'EC_REF|DEC|TX|MIC|MUX'
adb shell tinycap /sdcard/mic_4ch.wav -D 0 -d 0 -c 4 -r 48000 -b 16
adb shell tinyplay /sdcard/ref.wav -D 0 -d 1
# 性能（必须看长尾）
adb shell atrace -b 16384 -t 10 audio sched freq binder_driver -o /sdcard/a.atrace
QXDM：ADSP 图加载、Fluence/ECNS 状态、cycle/MCPS；QACT：采集图与标定在线调优
```
验证纪律：性能报 P50/P95/P99；功能按"物理→DSP 图→Framework→ASR"四层逐层排除，每层留可复现证据（录原始 PCM、dump 图配置、打印设备地址与 AudioSource）。

## 十三、事实分级与来源
|级别|事实|来源|
|---|---|---|
|A 官方|`openInputStream(AudioSource)`；`VOICE_RECOGNITION` 要求立体声+AEC+不施加其他处理；多声道用 channel index mask；并发捕获忽略 FM_TUNER 等虚拟源；`AUDIO_DEVICE_IN_BUS` 需 `setPreferredDevice()`|AOSP《麦克风输入》|
|A 官方|Sound Trigger 四层栈、只交付事件、`loadSoundModel/startRecognition/unloadModel`、Android 11 错误码需重启 HAL|AOSP《Sound Trigger》|
|A 官方|AlwaysOnHotwordDetector 四态、软件热词用 `HOTWORD` 源、PTT 由 CarInputService 处理、VIA 经 RolesManager/VoiceInteractionManagerService|AOSP《语音交互指南》|
|A 官方|多音区 = 一组输出 bus + 独立焦点/音量、`setUserIdDeviceAffinity`、Android 14 动态音区配置|AOSP《多区音频路由》|
|A 官方|HwAudioSource、`AUDIO_DEVICE_IN_FM_TUNER`、`AUDIO_SOURCE_FM_TUNER`、`createAudioPatch`、`in_read`、Android 11 起 `CAPTURE_AUDIO_OUTPUT`|AOSP《在 AAOS 中连接输入设备》《实现电台》|
|A 官方|ADSP 负责 capture 与 playback；CDSP 可跑 KWS/远场/AEC/NS；AudioReach Config 2 含 SVA、Fluence ECNS、压缩卸载、SSMD/MSMD、QACT 实时调优；PAL source/sink 插件|Qualcomm Dragonwing 文档、Qualcomm 开发者专区|
|A 官方|SPF 多实例跨 CPU/MCU/DSP 分布、动态图、资源监控|Qualcomm Developer Blog《Open-sourcing AudioReach》|
|A 官方|AWE-Q 取代 AudioReach、Qualcomm voice processing 与 RNC 低延迟示例、TinyALSA/TinyMix、QXDM|DSP Concepts / audioXpress（上一轮已核验）|
|B 工程可验证|`platform_set_echo_reference()` + `mixer_paths*.xml` EC_REF path、Fluence 属性开关（各平台属性名不一致）；`HPF→AEC→NS→AGC` 顺序；`AcousticEchoCanceler` 硬件黑盒语义；`AcousticEchoCanceler` 需 `MODIFY_AUDIO_SETTINGS`|高通平台音频调试实践、音频前端工程资料|
|C 工程推断|车载端云 ASR 混合分工、barge-in 策略、多音区麦克风归属需 OEM 定制、具体 usecase 名与采样率配置|结合 A 级约束推导，**以项目 baseline 为准**|
**边界声明**：AOSP 多音区规范主要定义输出侧；输入侧麦克风到音区的映射、AWE-Q 下 Android 16 语音链路的内部实现，公开资料不足，本文按可验证接口描述，不写成公开规范。上次群聊里"HAL 层跑 ECNR/mapping/mixer"属 C 级一手信息，其中 mixer/mapping 归播放侧、ECNR 归采集侧，已在 §1 修正归类。

## 十四、延伸与关联
|延伸方向|关系|
|---|---|
|端侧大模型 / 小模型 ASR|KWS→VAD→端侧 ASR 的常开功耗与 NPU/DSP 算力预算，决定能否离线可用|
|RAG / 车控语义|NLU 后接车辆知识库与 VHAL，语音链路的"最后一公里"变成 CarPropertyManager 与权限映射|
|APM / 性能治理|采集侧指标（唤醒率、误唤醒/小时、首字延迟 P99、underrun）与播放侧指标共用同一套 Perfetto/QXDM 取证方法|
|功能安全|chime/AVAS 属安全相关播放，必须在 Android 启动前可用；语音不得干扰其优先级|
|声学设计|A2B 拓扑、麦克风布点、扬声器指向性决定前端算法上限，电子路由无法替代声学隔离|
