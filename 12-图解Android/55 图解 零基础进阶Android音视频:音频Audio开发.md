# 零基础进阶Android音视频：音频Audio开发

> 原文链接：https://mp.weixin.qq.com/s/vMlGmRnA-ULxkMvhvUt5PQ
> 公众号：图解Android开发
> 发布时间：2026-06-17

---

音频开发是Android多媒体开发的核心分支，也是移动端面试、项目实战中的高频重难点技术模块，区别于常规基础开发，Android音频体系繁杂，涵盖原生API调用、系统权限管控、音频编解码算法、高版本系统适配、实时音频优化、蓝牙/车载外设兼容、线上问题排查等多个维度，且不同机型、系统版本的碎片化适配问题，一直是开发者的核心痛点。

为帮助开发者系统化梳理音频开发知识体系、高效备战面试、解决项目实战难题，本文按照基础采集播放API、系统音频管理适配、高级音频框架、音频编解码算法、音频特效开发、性能问题排查、外设音频适配八大核心模块精细化分类，覆盖从初级API使用到高阶实时音频、低时延开发、机型适配的全层级考点，条理清晰、重点突出，可作为Android音频开发专属学习手册与面试刷题宝典。

## 知识点汇总：

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/01-100002459.png)

## 一、基础音频采集API（AudioRecord / MediaRecorder）

### 1.1、MediaRecorder是Android原生录音API，简述基础使用流程？

MediaRecorder是Android封装好的高阶录音API，无需手动处理PCM裸数据，直接输出编码后的音频文件，使用遵循固定状态机流程，顺序不可颠倒。

创建实例：new MediaRecorder()

配置音频源：设置麦克风输入（MediaRecorder.AudioSource.MIC）

配置输出格式：设置文件封装格式（如MP4、3GP）

配置音频编码：设置音频压缩格式（如AAC、AMR）

配置输出文件路径：指定录音保存地址

准备录制：prepare()同步初始化资源

开始录制：start()

停止/重置：stop()停止，reset()恢复初始状态

释放资源：release()释放麦克风等硬件资源

一、项目实战代码

```typescript
// 1. 创建实例
MediaRecorder mRecorder = new MediaRecorder();
try {
    // 2. 设置音频源：麦克风
    mRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
    // 3. 设置输出封装格式
    mRecorder.setOutputFormat(MediaRecorder.OutputFormat.MPEG_4);
    // 4. 设置音频编码
    mRecorder.setAudioEncoder(MediaRecorder.AudioEncoder.AAC);
    // 5. 设置输出文件路径
    String filePath = getExternalFilesDir("audio").getAbsolutePath() + "/test.aac";
    mRecorder.setOutputFile(filePath);
    // 6. 准备录制
    mRecorder.prepare();
    // 7. 开始录制
    mRecorder.start();
} catch (IOException e) {
    e.printStackTrace();
}
// 停止录制（项目中点击按钮调用）
public void stopRecord() {
    if (mRecorder != null) {
        mRecorder.stop();    // 停止
        mRecorder.reset();  // 重置
        mRecorder.release();// 释放资源（必须调用，否则麦克风被占用）
        mRecorder = null;
    }
}
```

二、核心原理

MediaRecorder基于Android底层OpenMAX框架实现，封装了音频采集、编码、封装全流程，开发者无需处理底层PCM数据，适合简单录音场景（如备忘录、语音消息）。

### 1.2、MediaRecorder录音需要哪些运行时权限？

一、核心必选权限

android.permission.RECORD\_AUDIO：麦克风录音权限，Android 6.0+必须动态申请，无此权限直接崩溃/无声音。

二、存储权限（按需）

Android 6.0~9.0：android.permission.WRITE\_EXTERNAL\_STORAGE（写入文件到外部存储）

Android 10+：分区存储，无需申请存储权限，直接使用应用专属目录（getExternalFilesDir()）

三、后台录音权限（Android 12+）

应用退后台录音需申请 android.permission.RECORD\_AUDIO\_BACKGROUND，且需要用户授权。

四、项目配置

```xml
<!-- 清单文件声明 -->
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="28" />
```

1.3、MediaRecorder常见报错：start failed的排查方向？

start failed -1/start failed -2147483648是开发最常见报错，核心原因：状态错误、资源占用、参数非法。

一、权限未申请/被拒绝

无RECORD\_AUDIO权限，麦克风硬件无法调用，直接启动失败。

二、配置顺序错误

必须按照：音频源 → 输出格式 → 音频编码 → 输出文件的顺序配置，颠倒直接报错。

三、麦克风资源被占用

其他App正在使用麦克风（如微信语音、通话），Android系统麦克风独占，无法同时使用。

四、参数不兼容

编码格式与输出格式不匹配（如用AAC编码搭配3GP格式）、采样率设备不支持。

五、API状态异常

未调用prepare()直接start()、重复调用start()、资源未释放就重新创建实例。

六、硬件/系统问题

设备无麦克风、Android系统音频服务崩溃。

### 1.4、MediaRecorder支持哪些原生输出音频编码格式？

一、MediaRecorder.AudioEncoder定义的原生编码

AMR\_NB：窄带AMR，语音压缩，低音质，适用于老式语音通话

AMR\_WB：宽带AMR，比NB音质好，仍为语音专用

AAC：低延迟高音质，最常用（MP4/3GP封装）

HE\_AAC：高效AAC，低码率下音质更优

AAC\_ELD：超低延迟AAC，适用于实时通话

OPUS：Android 10+支持，开源高音质编码，适合语音/音乐

二、配套输出格式

AAC系列 → MPEG\_4/THREE\_GPP

AMR系列 → THREE\_GPP

OPUS → OGG/MPEG\_4

**三、录音实现原理图**

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/02-100002460.png)

### 1.5、AudioRecord是音频采集核心API，使用生命周期？

AudioRecord是低阶采集API，直接输出PCM裸数据流，生命周期严格对应状态机，且必须与Android组件生命周期绑定。

初始化状态：new AudioRecord(...) → 校验参数合法性

准备状态：初始化成功，等待采集

采集状态：startRecording() → 开始读取PCM数据

停止状态：stop() → 停止采集，不再输出数据

销毁状态：release() → 释放麦克风硬件资源（必须调用）

一、项目实战（生命周期绑定）

```typescript
public class RecordActivity extends AppCompatActivity {
    private AudioRecord mAudioRecord;
    // 采集线程
    private Thread mRecordThread;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // 初始化AudioRecord（权限申请后调用）
        initAudioRecord();
    }

    // 开始采集
    private void startRecord() {
        mAudioRecord.startRecording();
        // 子线程读取PCM（避免主线程阻塞）
        mRecordThread = new Thread(this::readPCMData);
        mRecordThread.start();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        // 生命周期销毁：停止+释放资源
        if (mAudioRecord != null) {
            mAudioRecord.stop();
            mAudioRecord.release();
            mAudioRecord = null;
        }
    }
}
```

二、核心原理

AudioRecord直接访问Android音频驱动层，获取未编码的PCM数据，适合实时音频处理（变声、降噪、波形图），是高阶音频开发的核心API。

### 1.6、AudioRecord最小缓冲区计算规则？

一、官方API计算

Android提供静态方法直接计算最小缓冲区，禁止手动硬编码：

```cs
int bufferSize = AudioRecord.getMinBufferSize(
       44100,        // 采样率
       AudioFormat.CHANNEL_IN_MONO, // 声道
       AudioFormat.ENCODING_PCM_16BIT // 位深
);
```

二、计算原理

缓冲区大小 = 采样率 × 位深 × 声道数 × 采集周期（系统底层固定值），作用：保证音频采集不丢帧，是AudioRecord初始化的必填参数。

三、使用规则

初始化AudioRecord时，传入的缓冲区大小必须 ≥ getMinBufferSize的返回值。

### 1.7、AudioRecord采集PCM数据出现丢帧原因？

丢帧 = 音频数据不连续、卡顿、杂音，核心原因：数据读取速度 < 采集速度。

一、缓冲区太小

仅使用最小缓冲区，数据处理不及时导致缓冲区溢出，系统丢弃旧数据。

二、读取线程阻塞

在UI线程读取PCM、线程被锁、网络/IO操作阻塞读取逻辑。

三、数据处理耗时过长

实时编码、降噪、波形计算等操作耗时，占用读取线程时间。

四、CPU调度问题

系统低电量、后台进程过多，导致采集线程优先级过低，无法及时执行。

五、硬件/权限问题

麦克风硬件延迟、权限被系统回收、音频路由切换（插耳机）。

六、优化方案

1、使用大于最小缓冲区的自定义大小

2、开启独立高优先级线程读取PCM

3、数据处理放入队列，异步消费

### 1.8、安卓不同品牌机型麦克风硬件差异带来的适配问题？

Android碎片化严重，小米、华为、OPPO、vivo、三星麦克风硬件/系统策略差异极大。

一、采样率支持差异

部分低端机仅支持8000/16000Hz，高端机支持48000Hz，强制设置不支持的采样率会无声音。

二、麦克风增益差异

华为/小米增益高，录音声音大，三星/OV增益低，声音小，无统一API调节增益。

三、回声消除（AEC）适配

原生AEC仅高通芯片支持，联发科/麒麟芯片需厂商私有API，否则录音有回声。

四、权限策略差异

华为/小米后台录音限制严格，OPPO/VIVO需要开启「后台弹出界面」白名单。

五、声道支持差异

部分机型仅支持单声道采集，不支持双声道。

六、项目适配方案

1、动态获取设备支持的采样率，不硬编码

2、提供增益调节UI，兼容不同机型

3、针对芯片平台做差异化处理

### 1.9、USB外接麦克风音频采集适配要点？

USB麦克风属于外部音频设备，适配比内置麦克风复杂，核心要点如下。

一、权限配置

清单文件添加：

<uses-feature android:name="android.hardware.usb.host" />，无需额外录音权限。

二、音频路由自动切换

Android 6.0+ 系统会自动切换音频路由，插入USB麦克风后，AudioRecord默认使用外设采集。

三、设备检测与监听

注册BroadcastReceiver监听USB设备插拔事件，动态重建AudioRecord。

四、参数适配

USB麦克风采样率/声道可能与内置麦不同，必须用getMinBufferSize重新计算缓冲区。

五、Android版本限制

Android 8.0以下USB音频支持不完善，易出现兼容问题。

六、核心代码（插拔监听）

```java
// 监听USB设备插拔
private final BroadcastReceiver mUsbReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        String action = intent.getAction();
        if (UsbManager.ACTION_USB_DEVICE_ATTACHED.equals(action)) {
            // USB麦克风插入：重新初始化AudioRecord
            initAudioRecord();
        } else if (UsbManager.ACTION_USB_DEVICE_DETACHED.equals(action)) {
            // 拔出：切换回内置麦克风
        }
    }
};
```

1.10、基础音频采集API总结

MediaRecorder：适合简单录音，流程固定、无需处理PCM，缺点是灵活性差。

AudioRecord：适合实时音频开发，直接获取PCM，是高阶音频核心，需注意缓冲区、线程、丢帧优化。

适配问题：Android麦克风碎片化严重，核心适配思路是动态参数、生命周期管理、外设路由切换。

## 二、基础音频播放API（AudioTrack / MediaPlayer / SoundPool）

### 2.1、AudioTrack和MediaRecorder二者使用场景区别？

两者是完全对立的音频基础API，无任何功能交集，核心区别如下。

一、功能定位

AudioTrack：Android底层音频播放API，仅支持播放PCM裸数据流，负责将数字音频信号输出到扬声器/耳机。

MediaRecorder：Android高阶音频采集API，负责麦克风采集音频、自动编码、封装成文件，仅用于录音。

二、数据处理

AudioTrack：输入未编码的PCM数据，无编解码能力。

MediaRecorder：输出编码后的音频文件（AAC/AMR），自动完成采集+编码+封装。

三、使用场景

AudioTrack：实时音频播放（直播连麦、变声播放、PCM裸流播放、自定义音效）。

MediaRecorder：常规录音（语音备忘录、聊天语音、简单录音功能）。

四、层级差异

AudioTrack：Native层接近音频驱动，低时延、高灵活。

MediaRecorder：Framework层封装，易用性高、灵活性差。

### 2.2、AudioTrack两种播放模式：STREAM和STATIC区别？

AudioTrack通过setMode()设置播放模式，是内存管理+数据传输方式的核心区别：

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/03-100002458.png)

一、项目代码（模式设置）

```java
// 静态模式：短音效
int mode = AudioTrack.MODE_STATIC;
// 流模式：长音频/实时PCM
int mode = AudioTrack.MODE_STREAM;
// 初始化AudioRecord
AudioTrack audioTrack = new AudioTrack(
        AudioManager.STREAM_MUSIC,
        44100,
        AudioFormat.CHANNEL_OUT_MONO,
        AudioFormat.ENCODING_PCM_16BIT,
        bufferSize,
        mode
);
```

二、核心原理

STATIC模式：系统将音频数据一次性拷贝到硬件缓冲区，硬件直接循环播放。

STREAM模式：应用持续向硬件缓冲区写入PCM数据，缓冲区空则等待，适配实时数据流。

2.3、AudioTrack播放PCM裸流的基础步骤？

AudioTrack是低阶API，必须配合子线程播放PCM，流程固定不可颠倒，具体如下。

1、配置PCM核心参数（采样率、声道、位深）。

2、计算最小缓冲区大小。

3、初始化AudioTrack实例。

4、切换播放状态（play()）。

5、子线程循环读取PCM数据并写入AudioTrack。

6、播放结束后停止、释放资源。

一、项目实战代码

```cs
public class PCMPlayer {
    private AudioTrack mAudioTrack;
    private Thread mPlayThread;
    private boolean isPlaying = false;
    // 初始化Player
    private void initAudioTrack() {
        int sampleRate = 44100;
        int channel = AudioFormat.CHANNEL_OUT_MONO;
        int format = AudioFormat.ENCODING_PCM_16BIT;

        // 计算最小缓冲区
        int bufferSize = AudioTrack.getMinBufferSize(sampleRate, channel, format);
        // 初始化AudioTrack（流模式）
        mAudioTrack = new AudioTrack(
                AudioManager.STREAM_MUSIC,
                sampleRate,
                channel,
                format,
                bufferSize,
                AudioTrack.MODE_STREAM
        );
    }

    // 开始播放PCM
    public void startPlay(InputStream pcmStream) {
        isPlaying = true;
        mAudioTrack.play();
        // 子线程写入PCM数据
        mPlayThread = new Thread(() -> {
            byte[] buffer = new byte[1024];
            try {
                while (isPlaying && pcmStream.read(buffer) != -1) {
                    // 写入PCM数据到音频硬件
                    mAudioTrack.write(buffer, 0, buffer.length);
                }
            } catch (IOException e) {
                e.printStackTrace();
            }
        });
        mPlayThread.start();
    }

    // 停止播放+释放资源
    public void stopPlay() {
        isPlaying = false;
        if (mAudioTrack != null) {
            mAudioTrack.stop();
            mAudioTrack.release();
            mAudioTrack = null;
        }
    }
}
```

二、核心原理

write()方法是核心：将应用层的PCM数据拷贝到AudioFlinger音频服务，最终传输到音频驱动播放。

2.4、AudioTrack为什么需要配置采样率、声道、位深三个参数？

这三个参数是PCM音频的三要素，是音频硬件解码数字信号的唯一依据，缺一不可。

一、采样率

定义：1秒采集的音频点数（如44100Hz）。

作用：决定音频音质，驱动必须按采样率时钟频率播放数据，不匹配会导致变速、失真。

二、声道

定义：单声道/双声道（CHANNEL\_OUT\_MONO/STEREO）。

作用：决定数据排列格式（单声道：数据连续，双声道：左→右→左→右交替），驱动需按声道解析数据。

三、位深

定义：每个音频点的二进制位数（如16BIT）。

作用：决定音频动态范围，16BIT=2字节，驱动需按位深读取数据长度，不匹配会出现杂音、爆音。

四、底层原理

Android音频驱动只能识别标准PCM数据流，采样率/声道/位深定义了PCM的数据格式协议，AudioTrack必须将参数同步给驱动，否则无法解析二进制数据。

### 2.5、应用内背景音乐和音效混音实现思路？

混音本质：将多路PCM音频数据数值叠加后，输出到AudioTrack播放，Android原生无直接混音API，提供三种落地方案。

方案一：原生PCM手动混音（推荐，低延迟）

背景音乐：解码为PCM流。

短音效：解码为PCM数据。

实时计算：两路PCM数据相加后做音量衰减（避免溢出爆音）。

输出：将混合后的PCM写入AudioTrack。

适用：游戏、直播、自定义音频场景。

方案二：SoundPool + MediaPlayer混合使用（简易方案）

背景音乐：MediaPlayer循环播放。

短音效：SoundPool播放。

原理：Android系统AudioFlinger服务自动混音，无需手动处理数据。

适用：简单App（如工具类、短视频），开发成本最低。

方案三：第三方音频库（ExoPlayer/FFmpeg）

基于FFmpeg编解码器实现多路混音，支持多音轨、音效处理。

适用：复杂音频业务（K歌、音频编辑）。

核心代码：（PCM混音核心逻辑）

```cs
// 两路PCM混音（16BIT）
private byte[] mixPCM(byte[] bgMusic, byte[] soundEffect) {
    short[] bg = bytesToShort(bgMusic);
    short[] sound = bytesToShort(soundEffect);
    short[] mix = new short[bg.length];
    // 数值叠加，防止溢出
    for (int i = 0; i < bg.length; i++) {
        int value = bg[i] + sound[i];
        // 限制幅值（避免爆音）
        value = Math.max(Short.MIN_VALUE, Math.min(Short.MAX_VALUE, value));
        mix[i] = (short) value;
    }
    return shortToBytes(mix);
}
```

### 2.6、离线音频预解码缓存实现方案？

预解码：提前将MP3/AAC等编码音频解码为PCM数据，缓存到内存/文件，播放时直接加载PCM，消除解码耗时、降低卡顿，实战方案如下（三级缓存）。

一、内存缓存（首选）

短音效：解码后的PCM数据存入LruCache。

优点：零延迟，秒播放。

限制：仅适合小音频（<500KB）。

二、文件缓存

长音频：解码为PCM文件，存储到应用专属目录，播放时直接读取PCM文件，写入AudioTrack。

三、MediaPlayer 预准备（简易方案）

调用prepareAsync()预加载音频，setOnPreparedListener回调后待命，无需手动解码，适合简单业务。

四、项目代码（预解码核心）

```typescript
// 使用MediaCodec将AAC预解码为PCM，缓存到内存
public class PreDecodeManager {
    private LruCache<String, byte[]> mPCMCache;
    // 预解码音频
    public void preDecodeToPCM(String audioPath, String key) {
        new Thread(() -> {
            // MediaCodec解码AAC→PCM（底层硬解码）
            byte[] pcmData = decodeAudioToPCM(audioPath);
            // 缓存到内存
            mPCMCache.put(key, pcmData);
        }).start();
    }
    // 播放时直接获取缓存PCM
    public byte[] getCachePCM(String key) {
        return mPCMCache.get(key);
    }
}
```

五、核心原理

音频卡顿90%源于实时解码耗时，预解码将CPU密集型操作提前执行，播放时仅需数据传输，大幅降低时延。

### 2.7、短音效使用SoundPool原因，SoundPool局限性？

一、使用原因（优势+原理）

低延迟：音频提前加载到内存，播放时零延迟（对比MediaPlayer秒级延迟）。

多音轨并发：支持同时播放多个短音效（如游戏连击、按键音）。

内存优化：专为小音频设计，内存占用极低。

音量/循环控制：支持单音效音量调节、循环播放。

二、局限性（实战踩坑点）

大小限制：单音频建议<100KB，超过易内存溢出、播放失败。

格式限制：仅支持MP3/AAC/OGG，不支持无损格式。

版本兼容：Android 5.0以下存在bug，多音效并发崩溃。

无编解码：不支持长音频、实时音频。

资源释放：忘记release会导致内存泄漏、音频占用。

2.8、SoundPool和MediaPlayer播放短音频优劣对比？

一、核心对比

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/04-100002457.png)

二、总结

1、短音频（<100KB）必选SoundPool，追求低延迟、高并发。

2、长音频/背景音乐必选MediaPlayer/ExoPlayer，稳定性优先。

### 2.9、MediaPlayer播放音频时异步加载原理？

MediaPlayer是状态机驱动的高阶播放器，同步prepare()会阻塞主线程，因此必须用异步加载。

一、异步加载核心API

prepareAsync()：异步初始化音频资源（解码、文件读取）。

setOnPreparedListener()：异步加载完成回调，回调后调用start()播放。

二、底层原理

1、系统开启独立工作线程执行耗时操作（文件解析、音视频解码、缓冲区初始化）。

2、主线程不阻塞，避免ANR。

3、加载完成后，通过Handler回调主线程通知就绪。

三、异步加载流程

```nginx
new MediaPlayer() → setDataSource() → prepareAsync() → 子线程加载 → onPrepared() → start()
```

四、项目实战代码

```typescript
MediaPlayer mediaPlayer = new MediaPlayer();
try {
    // 设置音频源
    mediaPlayer.setDataSource("/sdcard/test.mp3");
    // 异步加载监听
    mediaPlayer.setOnPreparedListener(mp -> {
        // 加载完成，立即播放
        mp.start();
    });
    // 异步加载（不阻塞主线程）
    mediaPlayer.prepareAsync();
} catch (IOException e) {
    e.printStackTrace();
}
// 释放资源
@Override
protected void onDestroy() {
    super.onDestroy();
    if (mediaPlayer != null) {
        mediaPlayer.stop();
        mediaPlayer.release();
        mediaPlayer = null;
    }
}
```

五、总结

绝对禁止在主线程调用prepare()，会导致UI卡顿、ANR异常，所有正式项目必须使用prepareAsync()异步加载。

**2.10、音频相关原理图**

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/05-100002461.png)

2.11、基础音频播放API总结

AudioTrack：底层播放API，仅支持PCM，灵活度最高，是实时音频、混音、自定义播放的核心。

SoundPool：短音效专用，低延迟、多并发，不适合长音频。

MediaPlayer：全功能播放器，易用稳定，适合背景音乐，必须异步加载。

混音/预解码：音频优化核心手段，解决卡顿、延迟、多音效并发问题。

开发原则：短音效用SoundPool，长音效用MediaPlayer，实时/自定义音效用AudioTrack。

## 三、系统音频管理与权限/版本适配

### 3.1、AudioManager的核心功能有哪些？

一、原理概述

AudioManager是Android系统提供的音频管理核心服务类，负责App与系统音频服务（AudioFlinger）的交互，是所有音频操作的系统入口，运行在Framework层，通过Binder通信调用底层音频驱动。

二、核心功能（分模块+项目代码）

音量控制：调节媒体、通话、闹钟、铃声音量，获取音量最大值/当前值。

音频焦点管理：申请/放弃/监听音频焦点，处理多App音频抢占。

音频设备路由：监听耳机、蓝牙、USB麦克风插拔，切换播放/采集设备。

音频模式管理：设置正常模式、通话模式、铃声模式（MODE\_NORMAL/MODE\_IN\_CALL）。

音效管理：调用系统均衡器、低音增强、环绕音效。

音频状态监听：监听电话状态、音频播放状态、设备连接状态。

静音/扬声器控制：通话时切换扬声器、控制全局静音。

三、项目代码：获取AudioManager实例

```java
// 全局单例获取系统音频服务
AudioManager mAudioManager = (AudioManager) getSystemService(Context.AUDIO_SERVICE);
```

### 3.2、AudioManager如何控制媒体音量、通话音量、闹钟音量？

一、核心原理

Android系统将音频分为独立的流类型（StreamType），不同音量互不干扰，通过AudioManager针对流类型调节。

二、核心流类型对应

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/06-100002463.png)

三、项目实战代码（调节+获取音量）

```cs
// 1. 获取音量最大值
int maxMusicVolume = mAudioManager.getStreamMaxVolume(AudioManager.STREAM_MUSIC);
int maxCallVolume = mAudioManager.getStreamMaxVolume(AudioManager.STREAM_VOICE_CALL);
int maxAlarmVolume = mAudioManager.getStreamMaxVolume(AudioManager.STREAM_ALARM);
// 2. 获取当前音量
int currentMusicVolume = mAudioManager.getStreamVolume(AudioManager.STREAM_MUSIC);
// 3. 调节音量（FLAG_SHOW_UI：显示系统音量弹窗）
// 调大媒体音量
mAudioManager.adjustStreamVolume(AudioManager.STREAM_MUSIC, AudioManager.ADJUST_RAISE, AudioManager.FLAG_SHOW_UI);
// 直接设置闹钟音量
mAudioManager.setStreamVolume(AudioManager.STREAM_ALARM, 5, AudioManager.FLAG_SHOW_UI);
```

四、关键注意事项

1、禁止直接调节STREAM\_SYSTEM（系统音量），会影响手机铃声。

2、通话音量仅在通话模式下生效，普通模式调节无效。

### 3.3、安卓系统音频焦点是什么，申请音频焦点的目的？

一、定义（底层原理）

音频焦点是Android系统设计的音频资源独占协调机制，由AudioManager统一管理，同一时间只有一个App能持有音频焦点，避免多个App同时播放音频导致混音混乱。

二、申请音频焦点的目的

用户体验优先：避免音乐、导航、视频、通知音同时播放。

系统规则强制：Android 8.0+不申请音频焦点，音频会被系统强制静音。

生命周期联动：焦点丢失时自动暂停播放，焦点恢复时自动继续，实现系统级音频联动。

三、项目代码：标准音频焦点申请

```java
// Android 8.0+ 推荐使用 AudioFocusRequest
AudioFocusRequest mFocusRequest = new AudioFocusRequest.Builder(AudioManager.AUDIOFOCUS_GAIN)
        .setOnAudioFocusChangeListener(focusChangeListener) // 焦点变化回调
        .build();
// 申请音频焦点
int result = mAudioManager.requestAudioFocus(mFocusRequest);
if (result == AudioManager.AUDIOFOCUS_REQUEST_GRANTED) {
    // 申请成功，可以播放音频
}
```

### 3.4、音频焦点丢失回调的几种场景？

一、核心分类（三种标准场景+处理逻辑）

通过OnAudioFocusChangeListener回调监听，是音频播放的核心适配逻辑：

```java
private final AudioManager.OnAudioFocusChangeListener focusChangeListener = focusChange -> {
    switch (focusChange) {
        // 1. 永久丢失焦点（必须暂停播放，释放资源）
        case AudioManager.AUDIOFOCUS_LOSS:
            stopPlay();
            break;

        // 2. 暂时丢失焦点（暂停播放，焦点恢复后继续）
        case AudioManager.AUDIOFOCUS_LOSS_TRANSIENT:
            pausePlay();
            break;

        // 3. 短暂丢失焦点（低音量播放，不暂停，如通知音）
        case AudioManager.AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK:
            setVolume(0.2f);
            break;

        // 焦点恢复（恢复播放/音量）
        case AudioManager.AUDIOFOCUS_GAIN:
            resumePlay();
            setVolume(1.0f);
            break;
    }
};
```

二、具体触发场景

永久丢失：其他App开始播放音乐/视频（如网易云音乐、抖音）。

暂时丢失：来电、闹钟响起、微信语音通话。

短暂丢失：收到短信通知、系统提示音。

### 3.5、Android12之后麦克风权限新增哪些管控规则？

一、核心管控规则（Android12+，API31+）

1.1、后台录音专属权限

新增RECORD\_AUDIO\_BACKGROUND权限，App退后台录音必须动态申请，否则系统直接拦截。

1.2、单次授权

麦克风权限支持仅本次允许，授权仅对当前会话有效，退出后自动失效。

1.3、麦克风隐私指示

状态栏显示麦克风绿点，用户可实时查看哪个App正在使用麦克风。

1.4、权限分组收紧

麦克风权限与电话、存储权限分离，必须单独申请。

1.5、限制后台采样率

后台录音时，系统会强制降低采样率（如48kHz→16kHz），减少资源占用。

二、清单文件配置

```xml
<!-- 基础录音权限 -->
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<!-- Android12+ 后台录音权限 -->
<uses-permission android:name="android.permission.RECORD_AUDIO_BACKGROUND" />
```

### 3.6、后台录音被系统拦截的原因与适配方案？

一、拦截原因（原理）

1、未申请RECORD\_AUDIO\_BACKGROUND后台权限。

2、系统电池优化/后台限制，杀死录音进程。

3、用户拒绝后台麦克风权限。

4、Android12+无前台服务，后台录音被强制停止。

二、适配方案（项目实战）

1、动态申请后台录音权限（Android12+）。

2、启动前台服务（FOREGROUND\_SERVICE），绑定录音进程，避免被杀死。

3、添加电池优化白名单，关闭系统电量限制。

4、监听音频路由变化，防止麦克风切换导致录音中断。

三、核心代码：前台服务保活

```java
// 启动前台服务，防止后台录音被杀死
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    NotificationChannel channel = new NotificationChannel("audio_record", "录音服务", NotificationManager.IMPORTANCE_LOW);
    NotificationManager manager = getSystemService(NotificationManager.class);
    manager.createNotificationChannel(channel);
    startForeground(1001, new Notification.Builder(this, "audio_record").build());
}
```

### 3.7、多App同时录音，安卓系统麦克风抢占规则？

一、核心原理

Android麦克风硬件是独占资源，同一时间仅允许一个App采集音频，抢占规则由系统AudioService统一调度。

一、优先级规则

系统通话 > 闹钟 > 系统录音 > 第三方App录音。

二、抢占机制

高优先级App会强制抢占麦克风，低优先级App立即停止录音，抛出start failed异常。

三、Android 10+规则

后台App无法抢占前台App的麦克风权限。

四、无回调机制

麦克风被抢占时，AudioRecord/MediaRecorder无系统回调，只能通过异常捕获判断。

### 3.8、通话录音在安卓高版本系统为什么受限？

一、核心原因（隐私+系统限制）

1.1、政策合规

全球隐私政策收紧，Google/国内厂商禁止非授权通话录音，保护用户隐私。

1.2、系统API屏蔽

Android 10+系统屏蔽了通话音频流（VOICE\_CALL）的采集权限，MediaRecorder/AudioRecord无法读取通话声音。

1.3、音频流加密

通话音频通过底层硬件加密，App无法访问通话下行音频。

1.4、厂商限制

华为、小米、OPPO等国产手机，仅系统电话App支持通话录音，第三方App无权限。

1.5、法律风险

未经允许的通话录音违反法律，系统主动拦截。

二、结论

第三方App无法在Android10+实现通话录音，无官方原生方案。

### 3.9、系统来电打断正在播放的音乐的处理逻辑？

一、完整处理流程（原理+代码）

系统触发：来电时，系统广播PHONE\_STATE，并永久/暂时回收音频焦点。

App响应：通过音频焦点回调/电话状态监听，暂停音乐播放。

通话结束：系统恢复音频焦点，App自动恢复音乐播放。

资源保护：通话期间释放音频硬件，避免冲突。

二、项目代码：电话状态监听

```java
// 注册电话状态监听
TelephonyManager telephonyManager = (TelephonyManager) getSystemService(Context.TELEPHONY_SERVICE);
telephonyManager.listen(phoneStateListener, PhoneStateListener.LISTEN_CALL_STATE);
private final PhoneStateListener phoneStateListener = new PhoneStateListener() {
    @Override
    public void onCallStateChanged(int state, String phoneNumber) {
        super.onCallStateChanged(state, phoneNumber);
        switch (state) {
            case TelephonyManager.CALL_STATE_RINGING: // 来电响铃
            case TelephonyManager.CALL_STATE_OFFHOOK: // 通话中
                pausePlay(); // 暂停音乐
                break;
            case TelephonyManager.CALL_STATE_IDLE: // 通话结束
                resumePlay(); // 恢复音乐
                break;
        }
    }
};
```

### 3.10、音频后台播放被系统休眠杀死优化方案？

一、核心方案（Android 6.0+ 全版本适配）

1.1、前台服务（首选）

启动前台服务，显示通知，提升进程优先级，系统不会杀死。

1.2、申请音频焦点

持续持有音频焦点，系统会豁免音频进程。

1.3、电池优化白名单

引导用户关闭App的电池优化（REQUEST\_IGNORE\_BATTERY\_OPTIMIZATIONS）。

1.4、WakeLock锁

申请CPU唤醒锁，防止系统休眠（PowerManager）。

1.5、音视频模式豁免

系统对音乐播放类App有后台豁免，优先级高于普通App。

二、核心代码：电池优化白名单

```java
// 跳转到电池优化设置页面
Intent intent = new Intent(Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS);
intent.setData(Uri.parse("package:" + getPackageName()));
startActivity(intent);
```

### 3.11、Doze休眠模式对后台音频播放的限制？

一、Doze模式定义

Android 6.0+ 引入的深度休眠机制：手机息屏、静止时，系统限制App的CPU、网络、后台任务，降低功耗。

二、对音频播放的限制

常规限制：禁止后台网络请求、定时任务、CPU唤醒。

音频豁免：持有音频焦点+前台服务的音乐App，完全豁免Doze限制，可正常后台播放。

无焦点限制：未申请音频焦点的音频，会被系统静音、暂停。

Android 13+加强：Doze模式下，后台无前台服务的音频进程直接被杀死。

三、适配要点

后台播放必须：音频焦点 + 前台服务，即可绕过Doze限制。

### 3.12、什么是冷启动音频，首帧播放延迟优化？

一、定义

冷启动音频：应用首次启动、进程被杀死后重启时，第一次播放音频的场景。

首帧延迟：从调用播放API到扬声器发出声音的时间（核心优化指标）。

二、延迟原因（原理）

1、AudioTrack/MediaPlayer初始化耗时。

2、音频文件解码耗时。

3、系统音频服务（AudioFlinger）连接耗时。

4、硬件音频驱动启动耗时。

三、优化方案（项目实战）

预初始化：App启动时提前初始化AudioTrack/MediaPlayer。

预解码缓存：提前将音频解码为PCM，缓存到内存。

静音预播放：启动时播放一段静音音频，激活音频硬件。

使用静态模式：短音效用AudioTrack.STATIC\_MODE，零延迟。

避免主线程阻塞：所有音频操作放在子线程执行。

四、核心代码：静音预播放优化

```cs
// 冷启动优化：预播放静音音频，激活音频硬件
private void initAudioHardware() {
    new Thread(() -> {
        AudioTrack silentTrack = new AudioTrack(AudioManager.STREAM_MUSIC, 44100,
                AudioFormat.CHANNEL_OUT_MONO, AudioFormat.ENCODING_PCM_16BIT,
                AudioTrack.getMinBufferSize(44100, AudioFormat.CHANNEL_OUT_MONO, AudioFormat.ENCODING_PCM_16BIT),
                AudioTrack.MODE_STATIC);
        silentTrack.play();
        silentTrack.stop();
        silentTrack.release();
    }).start();
}
```

3.13、系统音频管理与权限/版本适配总结

AudioManager：系统音频总入口，核心负责音量、焦点、设备路由管理。

音频焦点：Android音频的核心规则，必须申请，否则无法正常播放。

高版本权限：Android12+后台录音必须申请专属权限+前台服务，通话录音第三方无法实现。

后台保活：前台服务+音频焦点是音频后台播放的唯一标准方案。

系统适配：来电、Doze模式、休眠杀死均有标准适配逻辑，是多媒体开发必备能力。

## 四、高级原生音频框架（AAudio / OpenSL ES）

### 4.1、AAudio相比OpenSL ES、AudioTrack优势是什么？

AAudio是Google在Android 8.0推出的新一代原生低时延音频框架，专门为实时音频、直播连麦设计，全面替代老旧的OpenSL ES，相比另外两者有压倒性优势。

一、对比OpenSL ES

1.1、API极简设计

OpenSL ES是嵌入式通用标准，API极其繁琐（需要创建引擎、混音器、播放器、队列等十余个对象），AAudio仅需创建流（AAudioStream）即可完成采集/播放，开发效率提升10倍。

1.2、无兼容性坑

OpenSL ES在不同芯片（高通/联发科）、品牌机型上存在大量碎片化bug，AAudio由谷歌统一维护，系统级优化，稳定性拉满。

1.3、官方主推，持续维护

OpenSL ES已被谷歌标记为废弃/不再更新，AAudio是当前官方唯一推荐的Native音频方案。

1.4、性能极致优化

CPU占用更低、缓冲区更小，时延比OpenSL ES再降低30%~50%。

二、对比Java层AudioTrack

2.1、彻底消除JNI开销

AudioTrack是Java层封装 API，底层通过JNI调用Native代码，存在数据拷贝、线程调度损耗，AAudio纯Native运行，无跨层开销。

2.2、超低时延

AudioTrack最小时延约50~100ms，AAudio可做到10~20ms级时延，满足实时音频要求。

2.3、精准的读写控制

支持阻塞/非阻塞双模式，可精准控制PCM数据读写，适配直播、连麦等实时场景。

三、总结（核心优势）

1、极致低时延

2、API简洁

3、稳定性强

4、官方维护

5、专为实时音频优化。

### 4.2、AAudio适用的Android最低系统版本？

AAudio是Android 8.0（API Level 26）及以上系统原生专属音频框架，低于Android 8.0的设备完全不支持，无法通过兼容库实现，低版本设备若需低时延音频，只能使用老旧的OpenSL ES。

项目适配策略：

```javascript
// Native层版本判断
if (android_get_device_api_level() >= 26) {
    // 高版本：使用AAudio（推荐）
} else {
    // 低版本：降级使用OpenSL ES
}
```

### 4.3、AAudio阻塞与非阻塞读写PCM数据区别？

一、核心原理

AAudio通过AAudioStream\_read()（采集）/AAudioStream\_write()（播放） 传输PCM数据，阻塞/非阻塞决定了线程的等待策略，是实时音频的核心配置。

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/07-100002464.png)

二、项目实战代码（Native层）

```cpp
// 1. 非阻塞模式播放PCM（直播连麦推荐）
aaudio_stream_set_bufferSizeInFrames(stream, AAUDIO_BUFFER_SIZE_MIN);
aaudio_stream_setPerformanceMode(stream, AAUDIO_PERFORMANCE_MODE_LOW_LATENCY);

// 非阻塞写入：立即返回，不等待
int32_t actualWrite = AAudioStream_write(stream, pcmData, frameCount, 0 /* 超时=0，非阻塞 */);
if (actualWrite < frameCount) {
    // 缓冲区已满，丢弃数据/缓存等待
}

// 2. 阻塞模式播放PCM
// 超时时间>0，缓冲区满则阻塞等待
int32_t actualWrite = AAudioStream_write(stream, pcmData, frameCount, 1000 /* 1ms超时 */);
```

三、关键结论

直播、连麦等实时场景必须用非阻塞模式，避免线程阻塞导致音频时延飙升。

### 4.4、OpenSL ES是什么，属于Java层还是Native层API？

全称：Open Sound Library for Embedded Systems（嵌入式系统开源音频库），是一款跨平台的嵌入式音频标准。

层级：纯Native（C/C++）层API，无Java层对应接口，必须通过JNI调用。

一、Android定位

Android 2.3（API 9）~ Android 7.0期间，官方唯一的低时延原生音频方案。

Android 8.0后被AAudio替代，现已停止维护。

核心能力：支持音频采集（AudioRecorder）、播放（AudioPlayer）、低时延PCM读写。

二、项目代码（获取OpenSL ES引擎）

```cpp
// OpenSL ES 初始化（Native层）
SLObjectItf engineObject;
SLEngineItf engineEngine;
// 创建引擎
slCreateEngine(&engineObject, 0, NULL, 0, NULL, NULL);
(*engineObject)->Realize(engineObject, SL_BOOLEAN_FALSE);
(*engineObject)->GetInterface(engineObject, SL_IID_ENGINE, &engineEngine);
```

### 4.5、OpenSL ES开发音频的优缺点？

一、优点（兼容低版本设备的唯一选择）

全版本兼容：支持Android 2.3（API9）以上所有设备，覆盖老旧机型。

低时延：Native层直接操作硬件，时延远低于Java层AudioTrack。

无JNI开销：纯C/C++运行，数据处理效率高。

功能完整：同时支持音频采集、播放、混音。

行业成熟：早期直播、语音通话均基于此方案，资料丰富。

二、缺点（致命痛点，已被淘汰）

API极度繁琐：开发流程复杂，需要创建引擎、混音器、播放器、数据队列等大量对象，开发成本极高。

官方废弃：谷歌不再维护更新，无新特性支持。

碎片化严重：高通、联发科、麒麟芯片适配差异大，易出现杂音、爆音、无声音等bug。

时延高于AAudio：同等硬件下，时延比AAudio高30%以上。

学习成本高：无简洁的官方文档，新手难以上手。

三、总结

OpenSL ES仅用于兼容Android 8.0以下老旧设备，新项目优先使用AAudio。

### 4.6、直播连麦场景为什么优先选用OpenSL/AAudio？

直播连麦的核心技术指标是超低时延（要求 < 150ms），同时需要稳定的实时PCM数据处理，这是Java层API无法满足的，OpenSL ES / AAudio是唯一原生解决方案，原因如下。

一、极致低时延（核心原因）

Java层API（AudioTrack/AudioRecord）：存在JNI跨层调用、数据多次拷贝、系统线程调度开销，时延普遍在50~200ms，无法满足连麦互动。

Native层框架（AAudio/OpenSL ES）：直接与系统音频服务AudioFlinger、硬件驱动交互，无跨层损耗、无冗余拷贝，AAudio时延可低至10ms，完美满足连麦要求。

二、精准的PCM实时读写

1、直播连麦需要实时采集→编码→网络传输→解码→播放，全程处理PCM裸流。

2、AAudio/OpenSL ES支持非阻塞读写，避免线程阻塞导致的时延累积。

3、可自定义最小缓冲区，进一步降低时延。

三、高性能、低CPU占用

1、连麦场景需要同时处理采集+播放+编码+网络，CPU资源紧张。

2、Native框架比Java层API降低30%+CPU占用，避免手机发热、卡顿。

四、音频路由/焦点稳定适配

直播中频繁切换蓝牙耳机、听筒、扬声器，Native框架的音频路由切换无卡顿、无断流，稳定性远高于Java层。

五、行业标准

市面上所有直播、连麦、语音聊天SDK（声网、腾讯云、融云）底层均基于AAudio+OpenSL ES实现。

六、技术选型总结

1、Android 8.0+：AAudio（首选，低时延+稳定）。

2、Android 8.0以下：OpenSL ES（兼容方案）。

3、绝对不使用AudioTrack/AudioRecord做连麦核心逻辑。

4.7、高级原生音频框架总结

框架定位：AAudio（新一代，API26+）、OpenSL ES（老旧兼容，API9+），均为Native低时延音频方案，替代Java层API。

核心优势：无JNI开销、极致低时延、高性能，是直播、连麦、实时音视频的唯一原生选择。

读写模式：AAudio非阻塞模式为实时场景标配，阻塞模式仅用于普通音频。

开发选型：新项目只用AAudio，老旧设备兼容用OpenSL ES，彻底淘汰Java层API做低时延业务。

## 五、音频数据编解码、格式与封装处理

### 5.1、实时变声（变速变调）音频开发有哪些实现思路？

一、核心原理

实时变声/变速变调的本质是修改PCM裸音频数据（改变采样率、幅值、相位、声道），Android无直接变声API，需基于PCM数据处理实现，分为三种主流实战方案。

二、基础实现思路（原生PCM算法，无第三方依赖）

2.1、音调变换（变声）

原理：修改PCM数据的采样率播放参数（升高采样率=音调变高，降低=音调变低），适合萝莉/大叔/机器人简单变声。

场景：语音聊天、短视频变声。

2.2、幅值修改（机器人音）

原理：对PCM采样点做阈值截断/方波化，生成机械音。

2.3、延时混响（回声变声）

原理：将PCM数据延迟叠加，实现混响效果。

三、进阶算法方案（变速不变调，专业级）

基于SOLA算法、相位声码器处理PCM数据，实现变速不改变音调（核心用于配音、音频剪辑）。

四、第三方库方案（开发效率最高，企业级）

FFmpeg Native：支持所有变声/变速/混响效果，行业标准。

SoundTouch：开源专门处理变速变调的库，轻量易用。

第三方音视频SDK（声网、腾讯云）：内置变声特效。

四、项目实战：简易音调变换代码（PCM处理）

```cs
/**
* 简易变声：修改PCM采样率实现音调升高
* @param pcmData 原始PCM数据
* @param pitch 音调系数 >1变高 <1变低
*/
public byte[] changePitch(byte[] pcmData, float pitch) {
    short[] origin = bytesToShort(pcmData);
    int newLen = (int) (origin.length / pitch);
    short[] target = new short[newLen];
    // 线性插值修改采样点
    for (int i = 0; i < newLen; i++) {
        int index = (int) (i * pitch);
        target[i] = origin[index];
    }
    return shortToBytes(target);
}
```

### 5.2、PCM数据变速不变调原理简述？

一、常规问题

直接修改播放采样率 = 变速+变调（声音失真）。

二、核心原理

时域切割 + 相位补偿 + 重叠叠加（主流：SOLA同步重叠叠加算法）。

三、算法流程

切割：将PCM数据切分成固定大小的音频帧。

调整：加速则删除部分帧，减速则重复插入部分帧。

补偿：对帧边缘做相位对齐/重叠混合，消除爆音、杂音。

输出：保持原始采样率/音调，仅改变播放速度。

四、本质

不修改音频的基频（音调），仅修改音频的时长（速度）。

五、关键结论

变速不变调不是简单修改采样率，而是通过算法对PCM帧做无损拼接，是音频剪辑、配音、播倍速播放的核心技术。

### 5.3、什么是WAV头，WAV头字段包含哪些关键音频参数？

一、定义（原理）

WAV是基于RIFF（资源交换文件格式）的无损音频封装格式，不压缩音频数据，仅存储PCM裸流+固定格式的文件头（WAV头）。

WAV头：固定44字节，位于文件开头，告诉播放器PCM数据的格式参数。

数据体：纯PCM裸音频数据。

二、核心字段（关键音频参数）

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/08-100002465.png)

三、核心总结

WAV头的三大核心参数：采样率、声道、位深，是PCM数据的唯一解析依据。

### 5.4、如何把PCM裸流封装成WAV文件？

一、核心原理

1、生成44字节标准WAV头，写入文件开头。

2、追加PCM裸数据到文件末尾。

3、自动填充文件大小、数据大小等动态字段。

二、项目实战代码（Java工具类，可直接使用）

```java
import java.io.FileOutputStream;
import java.io.IOException;
public class PCMToWAVUtil {
    /**
     * PCM封装为WAV文件
     * @param pcmData PCM裸数据
     * @param filePath 输出WAV路径
     * @param sampleRate 采样率
     * @param channels 声道数
     * @param bitDepth 位深
     */
    public static void pcmToWav(byte[] pcmData, String filePath, int sampleRate, int channels, int bitDepth) {
        try (FileOutputStream fos = new FileOutputStream(filePath)) {
            // 1. 写入44字节WAV头
            byte[] header = generateWAVHeader(pcmData.length, sampleRate, channels, bitDepth);
            fos.write(header);
            // 2. 写入PCM数据
            fos.write(pcmData);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    // 生成标准44字节WAV头
    private static byte[] generateWAVHeader(int pcmLength, int sampleRate, int channels, int bitDepth) {
        byte[] header = new byte[44];
        int byteRate = sampleRate * channels * bitDepth / 8;
        int blockAlign = channels * bitDepth / 8;
        // RIFF标识
        header[0] = 'R'; header[1] = 'I'; header[2] = 'F'; header[3] = 'F';
        // 文件大小
        writeInt(header, 4, 36 + pcmLength);
        // WAVE标识
        header[8] = 'W'; header[9] = 'A'; header[10] = 'V'; header[11] = 'E';
        // fmt 标识
        header[12] = 'f'; header[13] = 'm'; header[14] = 't'; header[15] = ' ';
        // PCM格式固定16
        writeInt(header, 16, 16);
        // 音频格式=1(PCM)
        writeShort(header, 20, 1);
        // 声道
        writeShort(header, 22, (short) channels);
        // 采样率
        writeInt(header, 24, sampleRate);
        // 码率
        writeInt(header, 28, byteRate);
        // 块对齐
        writeShort(header, 32, (short) blockAlign);
        // 位深
        writeShort(header, 34, (short) bitDepth);
        // data标识
        header[36] = 'd'; header[37] = 'a'; header[38] = 't'; header[39] = 'a';
        // PCM数据长度
        writeInt(header, 40, pcmLength);
        return header;
    }
    private static void writeInt(byte[] b, int offset, int value) {
        b[offset] = (byte) (value & 0xff);
        b[offset+1] = (byte) ((value >> 8) & 0xff);
        b[offset+2] = (byte) ((value >> 16) & 0xff);
        b[offset+3] = (byte) ((value >> 24) & 0xff);
    }
    private static void writeShort(byte[] b, int offset, short value) {
        b[offset] = (byte) (value & 0xff);
        b[offset+1] = (byte) ((value >> 8) & 0xff);
    }
}
```

### 5.5、如何通过原生API录制AAC编码音频？

一、核心方案（两种原生实现，企业级）

Android提供两种原生方式录制AAC，分别对应简单场景和实时场景。

方案一：MediaRecorder（极简，自动编码封装）

适合普通录音，一行代码配置AAC编码，推荐快速开发。

```java
MediaRecorder recorder = new MediaRecorder();
// 音频源：麦克风
recorder.setAudioSource(MediaRecorder.AudioSource.MIC);
// 输出封装格式：MP4
recorder.setOutputFormat(MediaRecorder.OutputFormat.MPEG_4);
// 音频编码：AAC（最常用）
recorder.setAudioEncoder(MediaRecorder.AudioEncoder.AAC);
// 输出文件
recorder.setOutputFile(getExternalFilesDir("audio") + "/record.aac");
recorder.prepare();
recorder.start();
```

方案二：AudioRecord + MediaCodec（硬编码，实时AAC）

适合直播、实时传输，手动采集PCM → 硬编码为AAC，灵活性拉满。

```java
// 核心：配置MediaCodec AAC编码器
MediaCodec codec = MediaCodec.createEncoderByType(MediaFormat.MIMETYPE_AUDIO_AAC);
MediaFormat format = MediaFormat.createAudioFormat(MediaFormat.MIMETYPE_AUDIO_AAC, 44100, 1);
format.setInteger(MediaFormat.KEY_BIT_RATE, 128000); // 码率
format.setInteger(MediaFormat.KEY_AAC_PROFILE, MediaCodecInfo.CodecProfileLevel.AACObjectLC);
codec.configure(format, null, null, MediaCodec.CONFIGURE_FLAG_ENCODE);
codec.start();
// 采集PCM后，输入编码器，输出AAC数据
```

### 5.6、什么是音频重采样，重采样使用场景？

一、定义（原理）

音频重采样：改变PCM音频的采样率、声道数、位深的过程，是音频格式兼容的核心技术。

升采样：低采样率→高采样率（插值算法补充数据）。

降采样：高采样率→低采样率（抽取算法删除数据）。

二、核心使用场景（面试+实战）

2.1、设备参数不兼容

手机硬件仅支持48000Hz，音频文件是44100Hz，必须重采样才能播放。

2.2、实时音频传输

网络传输降低采样率（48k→16k），减少流量消耗。

2.3、格式统一处理

多路音频混音前，统一采样率/声道。

2.4、兼容老旧设备

低端机不支持高采样率，降采样适配。

三、原生方案

Android 5.0+提供AudioResampler系统API，也可使用FFmpeg/Native算法实现。

### 5.7、44.1KHz转48KHz音频需要重采样吗？

必须重采样，核心原因如下：

采样率不匹配：44100Hz和48000Hz是完全不同的时钟频率，PCM数据的采样点数量/密度不同。

直接播放后果：不重采样直接播放，会出现变速+失真（速度变快/变慢、声音刺耳）。

底层机制：Android音频驱动必须严格按照采样率时钟播放，不兼容的采样率无法正常解析。

补充：44.1KHz和48KHz是整数倍不兼容，必须通过插值算法做升采样，无法简单跳过采样点。

### 5.8、MP3解码成PCM有哪些原生/第三方方案？

核心分类：原生API方案 + 第三方库方案

一、原生Android方案（无第三方依赖）

1.1、MediaCodec硬解码（官方推荐，Android 4.1+）

底层硬件解码，性能最高，支持所有标准MP3，企业级首选。

```java
// 初始化MP3解码器
MediaCodec codec = MediaCodec.createDecoderByType(MediaFormat.MIMETYPE_AUDIO_MPEG);
// 输入MP3数据 → 输出PCM裸数据
```

1.2、MediaPlayer + Visualizer（间接方案）

兼容性最强，但无法直接获取PCM数据，仅用于可视化。

二、第三方开源方案（开发效率高）

2.1、FFmpeg（Native）

行业标准，支持所有音频格式解码，功能最全，直播/剪辑必备。

2.2、JLayer（纯Java）

轻量MP3解码库，无需JNI，适合简单项目。

2.3、libmpg123（Native）

专门解码MP3的轻量库，性能优于JLayer。

三、方案选型总结

1、高性能/正式项目：MediaCodec硬解码/FFmpeg。

2、轻量纯Java项目：JLayer。

3、低时延/实时场景：FFmpeg Native。

### 5.9、AAC音频ADTS头作用，无ADTS裸AAC无法直接播放原因？

一、核心概念与原理

1.1、ADTS定义

ADTS（Audio Data Transport Stream）是AAC音频的帧头格式，固定7~9字节，每一个AAC编码帧前面都必须携带一个ADTS头，属于AAC的标准传输封装格式。

1.2、ADTS头核心作用

向解码器传递解码必需的关键参数，是AAC解码的"身份证"：

1、音频采样率、声道数

2、AAC编码规格（LC/ELD/HE）

3、当前AAC帧的总长度

4、帧标识与校验信息

二、无ADTS裸AAC无法播放的根本原因

裸AAC（仅AAC ES裸流）只包含编码后的音频数据，没有任何格式描述信息：

1、解码器无法识别音频的采样率、声道，不知道如何解析数据。

2、无法确定单帧数据长度，无法拆分音频帧。

3、底层音频驱动/播放器完全无法识别裸流，最终表现为无声音、杂音、播放失败。

三、项目实战：为裸AAC添加ADTS头（Java工具类）

```java
/**
* 为AAC裸数据添加ADTS头（7字节）
* @param packetLen AAC裸数据长度
* @param sampleRate 采样率
* @param channels 声道数
*/
public static byte[] addADTSHeader(int packetLen, int sampleRate, int channels) {
    int profile = 2; // AAC LC
    int freqIdx = getSampleRateIdx(sampleRate); // 采样率索引
    int fullLen = packetLen + 7; // ADTS头7字节 + 数据长度
    byte[] header = new byte[7];
    header[0] = (byte) 0xFF; // 同步头
    header[1] = (byte) 0xF9; // 帧标识
    header[2] = (byte) (((profile - 1) << 6) + (freqIdx << 2) + (channels >> 2));
    header[3] = (byte) (((channels & 3) << 6) + (fullLen >> 11));
    header[4] = (byte) ((fullLen & 0x7FF) >> 3);
    header[5] = (byte) (((fullLen & 7) << 5) + 0x1F);
    header[6] = (byte) 0xFC;
    return header;
}
```

### 5.10、Android原生支持哪些无损音频格式解码？

Android系统原生（MediaPlayer/MediaCodec）硬解码支持的无损音频格式。

一、WAV (PCM)

全Android版本支持，最基础的无损格式，存储原始PCM数据，无压缩。

二、FLAC

Android 4.1（API 16）及以上原生官方支持，最主流的开源无损格式，压缩比高、音质无损。

三、ALAC (Apple Lossless)

Android 7.0（API 24）及以上有限支持，仅部分机型兼容。

四、不支持的无损格式

APE、TAK、WavPack等小众无损格式，原生无解码能力，必须依赖第三方库（FFmpeg）。

五、核心原理

原生无损解码基于硬件编解码器，直接还原原始PCM数据，无音质损耗，CPU占用极低。

### 5.11、FLAC无损音频解码Java层可行方案？

FLAC是Android原生支持的无损格式，Java层无需编写Native代码即可实现解码。

方案一：原生MediaCodec硬解码（企业级首选，高性能）

直接调用系统硬件解码器，将FLAC解码为PCM裸流，支持实时处理。

```java
// 初始化FLAC解码器
MediaCodec codec = MediaCodec.createDecoderByType(MediaFormat.MIMETYPE_AUDIO_FLAC);
MediaFormat format = MediaFormat.createAudioFormat(MediaFormat.MIMETYPE_AUDIO_FLAC, 44100, 2);
codec.configure(format, null, null, 0);
codec.start();
// 输入FLAC数据 → 输出PCM裸数据
```

方案二：纯Java开源库JFLAC

无JNI、无第三方SO，纯Java实现FLAC解码，适合轻量项目。

优点：兼容性拉满、无依赖。

缺点：性能低于硬解码，不适合超长音频。

方案三：ExoPlayer框架（Google官方播放器）

内部封装了FLAC完整解码逻辑，一行代码实现播放/获取PCM，开发成本最低。

四、总结

高性能需求用MediaCodec，轻量项目用JFLAC，快速开发用ExoPlayer。

5.12、多音频文件（AAC/MP3/FLAC）拼接，PCM拼接还是编码后拼接？

必须先解码为PCM，再拼接PCM，最后重新编码，不能直接拼接编码后的音频（AAC/MP3/FLAC）。

一、核心原理

1.1、编码后拼接（错误方案）

AAC/MP3是压缩编码格式，包含帧头、时间戳、校验位、元数据，直接拼接会导致格式损坏、时间戳错乱、解码器无法解析，最终出现杂音、卡顿、播放失败。

1.2、PCM拼接（正确方案）

PCM是无格式的裸音频数据流，只要采样率、声道、位深完全一致，直接拼接二进制数据即可，无任何格式错误。

二、项目实战：PCM音频拼接代码

```cs
/**
* 拼接多个PCM数据（参数必须一致）
*/
public static byte[] mergePCM(List<byte[]> pcmList) {
    ByteArrayOutputStream bos = new ByteArrayOutputStream();
    for (byte[] pcm : pcmList) {
        try {
            bos.write(pcm);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    return bos.toByteArray();
}
```

三、标准拼接流程

音频1(AAC) + 音频2(MP3) → 统一解码为PCM → 拼接PCM → 编码为目标格式（AAC/MP3）

### 5.13、音频裁剪功能两种实现方案优缺点？

音频裁剪有编码域裁剪和PCM域裁剪两种方案，核心对比如下。

方案一：编码域直接裁剪（直接裁剪AAC/MP3文件）

原理：不解码，直接定位编码帧的起始/结束位置，截取完整帧数据。

优点：速度极快、无音质损耗、无需编解码。

缺点：精度低（只能裁剪到帧边界，无法毫秒级精准裁剪）、格式兼容性差、实现复杂。

适用场景：对精度要求低的批量音频处理。

方案二：PCM域裁剪（解码→裁剪→编码）

原理：将音频解码为PCM裸流，精准计算字节偏移量裁剪，再重新编码。

优点：毫秒级精准裁剪、兼容性100%、实现简单。

缺点：需要编解码，耗时稍长、压缩格式会有极小幅音质损耗。

适用场景：音频剪辑App、短视频、配音（企业项目首选）。

三、总结

项目开发99%场景使用PCM域裁剪，精准度是核心需求。

### 5.14、录制过程实时转码AAC的实现路径？

一、核心定义

实时转码：一边用AudioRecord采集PCM，一边硬编码为AAC，无缓存延迟，支持实时录制/直播推流，区别于MediaRecorder的封闭式录制。

二、完整实现路径（标准企业级流程）

2.1、初始化AudioRecord

采集麦克风PCM裸数据（子线程循环读取）。

2.2、PCM数据缓冲队列

解耦采集与编码，避免丢帧。

2.3、初始化MediaCodec AAC硬编码器

配置采样率、声道、码率、AAC规格。

2.4、实时编码

将PCM数据输入编码器，输出AAC裸流。

2.5、添加ADTS头

为每帧AAC添加ADTS头，保证可播放。

2.6、实时输出

写入文件/网络传输。

三、核心代码（编码关键逻辑）

```java
// 1. 初始化AAC编码器
MediaCodec codec = MediaCodec.createEncoderByType(MediaFormat.MIMETYPE_AUDIO_AAC);
MediaFormat format = MediaFormat.createAudioFormat(MediaFormat.MIMETYPE_AUDIO_AAC, 44100, 1);
format.setInteger(MediaFormat.KEY_BIT_RATE, 128000);
format.setInteger(MediaFormat.KEY_AAC_PROFILE, MediaCodecInfo.CodecProfileLevel.AACObjectLC);
codec.configure(format, null, null, MediaCodec.CONFIGURE_FLAG_ENCODE);
codec.start();
// 2. 实时读取PCM并编码
while (isRecording) {
    // 读取PCM数据
    int len = audioRecord.read(pcmBuffer, 0, bufferSize);
    // 输入编码器
    int inputIndex = codec.dequeueInputBuffer(0);
    ByteBuffer buffer = codec.getInputBuffer(inputIndex);
    buffer.put(pcmBuffer, 0, len);
    codec.queueInputBuffer(inputIndex, 0, len, 0, 0);
    // 获取编码后的AAC数据
    int outputIndex = codec.dequeueOutputBuffer(info, 0);
    ByteBuffer outBuffer = codec.getOutputBuffer(outputIndex);
    byte[] aacData = new byte[info.size];
    outBuffer.get(aacData);
    // 添加ADTS头并保存
    byte[] header = addADTSHeader(aacData.length, 44100, 1);
    fos.write(header);
    fos.write(aacData);
}
```

### 5.15、第三方so库音频开发相比原生API优势？

第三方SO库（FFmpeg、SoundTouch、libfaac等）是Android高阶音频开发的核心，对比原生API有压倒性优势。

一、格式支持全覆盖（核心优势）

原生：仅支持AAC/MP3/FLAC/WAV等标准格式。

第三方：支持所有音频格式（APE、OGG、AMR、AC3等），无兼容性死角。

二、算法功能丰富

原生：仅基础采集/播放，无变声、混音、重采样、音效。

第三方：内置变速不变调、降噪、混音、均衡器、回声消除等专业算法。

三、性能与低时延

原生：Java层有JNI开销，低时延场景受限。

第三方：纯Native运行，无跨层损耗，支持10ms级超低时延。

四、机型适配性更强

原生：不同品牌/芯片（高通/联发科）碎片化严重，杂音、爆音频发。

第三方：内部做了全机型适配，稳定性远超原生API。

五、功能扩展性强

支持直播推流、剪辑、音效处理、多轨道混音等原生无法实现的复杂业务。

六、跨平台复用

一套SO代码可在Android/iOS/Windows复用，降低开发成本。

七、总结

简单录音/播放用原生API，高阶实时音频、格式兼容、专业音效必须用第三方SO库。

5.16、音频数据编解码、格式与封装处理总结

变声/变速：核心是PCM数据处理，简单变声改采样率，专业级用SOLA/FFmpeg。

WAV封装：44字节固定头 + PCM数据，三大参数（采样率/声道/位深）必须正确。

AAC录制：MediaRecorder（简单）、AudioRecord+MediaCodec（灵活）。

重采样：格式兼容核心手段，44.1K转48K必须重采样。

MP3解码：原生用MediaCodec，第三方用FFmpeg/JLayer，覆盖所有开发场景。

AAC格式：ADTS头是解码必需参数，裸AAC无法直接播放。

无损音频：原生仅支持WAV/FLAC，FLAC可通过MediaCodec/JFLAC Java层解码。

音频编辑：拼接/裁剪必须基于PCM裸数据，编码格式操作会导致文件损坏。

实时转码：AudioRecord+MediaCodec是标准方案，支持边录边转AAC。

技术选型：原生API适合简单场景，第三方SO库是高阶音频开发的唯一选择。

## 六、音频特效、算法与可视化

### 6.1、什么是降噪录音，原生API能否实现基础降噪？

一、核心定义（原理）

降噪录音：通过噪声抑制（NS, Noise Suppression）算法，过滤环境底噪、电流声、风声等无效噪声，保留清晰人声的录音技术。

基础降噪：过滤稳态噪声（空调、电流声）。

高级降噪：过滤非稳态噪声（人声、风声），需第三方算法（如WebRTC）。

二、Android原生API支持能力

原生API可以实现基础系统级降噪，无法实现高级自定义降噪，Android系统在音频框架层内置了轻量化噪声抑制算法，通过音频源（AudioSource）自动开启。

MediaRecorder：AudioSource.MIC → 部分设备默认开启基础降噪。

AudioRecord：AudioSource.VOICE\_COMMUNICATION → 强制开启系统降噪+AEC（通话专用，降噪效果最强）。

底层依赖：系统音频服务AudioFlinger预处理，无单独降噪API调用。

三、项目实战代码（开启原生降噪）

```javascript
// 方案一：AudioRecord 开启系统降噪（推荐，实时录音）
mAudioRecord = new AudioRecord(
    // 关键：VOICE_COMMUNICATION 自动开启降噪+回声消除
    MediaRecorder.AudioSource.VOICE_COMMUNICATION,
    44100,
    AudioFormat.CHANNEL_IN_MONO,
    AudioFormat.ENCODING_PCM_16BIT,
    bufferSize
);
// 方案二：MediaRecorder 开启降噪
mRecorder.setAudioSource(MediaRecorder.AudioSource.VOICE_COMMUNICATION);
```

四、总结

1、原生支持基础稳态降噪。

2、无自定义降噪算法API。

3、高阶降噪：集成WebRTC NS算法（行业标准）。

### 6.2、麦克风增益调节原生API方案？

一、核心结论

1、Android没有公开的原生API直接调节硬件麦克风增益。

2、硬件增益：系统/厂商封闭，无官方接口（高通/联发科/华为私有API不开放）。

3、唯一通用方案：软件增益（修改PCM裸数据幅值，全设备兼容）。

二、软件增益实现原理

将采集到的PCM采样点乘以增益系数，实现音量放大/缩小，无硬件限制，全设备通用。

三、项目实战代码（PCM软件增益调节）

```cs
/**
* 麦克风增益调节（软件方案，通用所有设备）
* @param pcmData 原始PCM数据（16bit）
* @param gain 增益系数：0.5~3.0（1.0=原始音量，>1放大，<1缩小）
* @return 调节后的PCM数据
*/
public static byte[] adjustMicGain(byte[] pcmData, float gain) {
    // 16bit PCM：byte转short（一个采样点=2字节）
    short[] samples = new short[pcmData.length / 2];
    ByteBuffer.wrap(pcmData).order(ByteOrder.LITTLE_ENDIAN).asShortBuffer().get(samples);
    for (int i = 0; i < samples.length; i++) {
        // 幅值乘以增益系数
        int value = (int) (samples[i] * gain);
        // 限制幅值范围，防止溢出爆音
        value = Math.max(Short.MIN_VALUE, Math.min(Short.MAX_VALUE, value));
        samples[i] = (short) value;
    }
    // short转回byte
    ByteBuffer buffer = ByteBuffer.allocate(pcmData.length);
    buffer.order(ByteOrder.LITTLE_ENDIAN).asShortBuffer().put(samples);
    return buffer.array();
}
```

四、补充方案

厂商私有API（仅小米/华为/OV可用，无通用性），正式项目必用软件增益。

### 6.3、什么是回声消除AEC，手机通话音频为什么需要AEC？

一、核心定义

AEC（Acoustic Echo Cancellation）回声消除：音频预处理算法，消除麦克风采集到的本地播放回声，是实时通话的核心技术。

原理：系统记录本地播放的音频数据，从麦克风采集的声音中减去该部分数据，保留纯人声。

二、通话必须用AEC的原因

1、通话场景：扬声器播放对方声音 → 麦克风重新采集该声音 → 传回对方设备。

2、无AEC后果：对方听到自己的回声，严重影响通话体验。

3、免提通话、外放语音场景，回声问题最严重，强制依赖AEC。

三、Android原生AEC开启方案

```javascript
// 原生API：设置音频源为 VOICE_COMMUNICATION，自动开启系统AEC
// AudioRecord 开启回声消除
new AudioRecord(
    MediaRecorder.AudioSource.VOICE_COMMUNICATION, // 核心
    44100,
    AudioFormat.CHANNEL_IN_MONO,
    AudioFormat.ENCODING_PCM_16BIT,
    bufferSize
);
```

四、补充

原生AEC仅支持单声道，高阶场景用WebRTC AECM算法。

### 6.4、录音时采样率不匹配出现变速失真怎么解决？

一、失真原理（底层核心）

音频驱动严格按照采样率时钟播放/采集数据：设备硬件仅支持48000Hz，强制设置44100Hz → 时钟不匹配 → 变速+刺耳失真。

本质：采样点数量与时钟频率不匹配。

二、标准解决方案

1、动态获取设备支持的采样率（不硬编码）。

2、音频重采样：将不匹配的采样率转换为设备支持的采样率。

三、项目实战代码

3.1、获取设备最优采样率

```cs
// 获取设备支持的采样率列表（44100/48000/16000/8000）
private int getValidSampleRate() {
    int[] rates = {48000, 44100, 16000, 8000};
    for (int rate : rates) {
        int bufferSize = AudioRecord.getMinBufferSize(rate,
                AudioFormat.CHANNEL_IN_MONO, AudioFormat.ENCODING_PCM_16BIT);
        if (bufferSize > 0) return rate; // 返回设备支持的采样率
    }
    return 44100; // 默认值
}
```

3.2、系统重采样（Android 5.0+）

1、使用系统原生AudioResampler重采样，解决失真

2、输入：44100Hz PCM → 输出：设备支持的48000Hz PCM

3、终极方案：重采样是解决采样率不匹配的唯一方法。

### 6.5、什么是静音检测VAD，如何基于PCM实现简易VAD？

一、核心定义

VAD（Voice Activity Detection）静音检测：自动判断当前音频是否为静音/人声，用于节省流量、停止录音、降噪。

二、简易VAD实现原理（基于PCM）

计算PCM数据的能量值（幅值平方和），能量低于阈值=静音，高于阈值=人声。

三、项目实战代码（简易VAD）

```java
/**
* 简易静音检测（VAD）
* @param pcmData 16bit PCM数据
* @param threshold 静音阈值（经验值：500~2000）
* @return true=静音，false=有人声
*/
public static boolean isSilent(byte[] pcmData, int threshold) {
    short[] samples = new short[pcmData.length / 2];
    ByteBuffer.wrap(pcmData).order(ByteOrder.LITTLE_ENDIAN).asShortBuffer().get(samples);
    long totalEnergy = 0;
    for (short sample : samples) {
        totalEnergy += Math.abs(sample); // 计算总幅值
    }
    // 平均能量
    int avgEnergy = (int) (totalEnergy / samples.length);
    return avgEnergy < threshold;
}
```

四、进阶方案

WebRTC VAD（行业标准，低功耗、高准确率）。

### 6.6、实时音频波形图绘制原理，基于PCM数据计算音量峰值？

一、波形图绘制原理

1、波形图 = PCM采样点幅值的可视化。

2、音量峰值 = 一段PCM数据中最大采样点的绝对值。

3、自定义View：循环绘制峰值，形成动态波形。

二、项目实战代码

2.1、计算PCM音量峰值

```cs
/**
* 计算PCM数据音量峰值（波形图核心）
* @param pcmData 16bit PCM
* @return 峰值（0~32767）
*/
public static int getVolumePeak(byte[] pcmData) {
    short[] samples = new short[pcmData.length / 2];
    ByteBuffer.wrap(pcmData).order(ByteOrder.LITTLE_ENDIAN).asShortBuffer().get(samples);
    int max = 0;
    for (short sample : samples) {
        int abs = Math.abs(sample);
        if (abs > max) max = abs;
    }
    return max;
}
```

2.2、自定义View绘制波形图

```java
public class WaveformView extends View {
    private int mPeak; // 实时峰值
    private Paint mPaint = new Paint();
    public void setPeak(int peak) {
        this.mPeak = peak;
        invalidate(); // 刷新UI
    }
    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);
        int height = mPeak * getHeight() / 32767; // 归一化
        canvas.drawLine(getWidth()/2f, getHeight()/2f - height,
                getWidth()/2f, getHeight()/2f + height, mPaint);
    }
}
```

### 6.7、系统音效均衡器Equalizer使用条件？

一、核心使用条件

Equalizer是Android系统音效API，必须满足四个条件。

1、关联音频会话ID（SessionID）：必须绑定MediaPlayer/AudioTrack。

2、Android 2.3（API 9）及以上系统。

3、设备硬件支持音效（部分低端机无均衡器）。

4、先释放其他音效，避免冲突。

二、项目实战代码

```java
// 1. 获取播放器SessionID
int sessionId = mMediaPlayer.getAudioSessionId();
// 2. 初始化均衡器
Equalizer equalizer = new Equalizer(0, sessionId);
// 3. 开启均衡器
equalizer.setEnabled(true);
// 4. 调节频段（0~1000Hz）
equalizer.setBandLevel((short) 0, (short) 1000);
```

### 6.8、Bass低音增强、虚拟环绕音效API调用方式？

一、核心API

均为AudioEffect子类：低音增强：BassBoost，虚拟环绕：Virtualizer

二、统一调用代码（实战）

```java
// 1. 绑定音频SessionID
int sessionId = mAudioTrack.getAudioSessionId();
// 2. 低音增强（BassBoost）
BassBoost bassBoost = new BassBoost(0, sessionId);
bassBoost.setEnabled(true);
bassBoost.setStrength((short) 1000); // 强度：0~1000
// 3. 虚拟环绕音效（Virtualizer）
Virtualizer virtualizer = new Virtualizer(0, sessionId);
virtualizer.setEnabled(true);
virtualizer.setStrength((short) 800);
```

三、注意事项

使用完成必须release()释放资源，否则音频占用异常。

### 6.9、单声道PCM转双声道PCM算法思路？

一、核心算法原理

1、单声道：\[数据1, 数据2, 数据3\]。

2、双声道：\[左1, 右1, 左2, 右2, 左3, 右3\]。

3、转换规则：将单声道采样点复制一份，交替写入左/右声道。

二、项目实战代码

```cs
/**
* 单声道PCM → 双声道PCM
*/
public static byte[] monoToStereo(byte[] monoPcm) {
    short[] monoSamples = new short[monoPcm.length / 2];
    ByteBuffer.wrap(monoPcm).order(ByteOrder.LITTLE_ENDIAN).asShortBuffer().get(monoSamples);
    // 双声道长度=单声道*2
    short[] stereoSamples = new short[monoSamples.length * 2];
    for (int i = 0; i < monoSamples.length; i++) {
        stereoSamples[i*2] = monoSamples[i];   // 左声道
        stereoSamples[i*2+1] = monoSamples[i]; // 右声道
    }
    // short转byte
    ByteBuffer buffer = ByteBuffer.allocate(stereoSamples.length * 2);
    buffer.order(ByteOrder.LITTLE_ENDIAN).asShortBuffer().put(stereoSamples);
    return buffer.array();
}
```

### 6.10、音量标准化，把不同响度音频统一分贝的实现？

一、核心原理

音量标准化：计算音频的RMS（均方根）响度，通过增益系数将所有音频调整到目标分贝，解决声音忽大忽小。

公式：增益系数 = 目标响度 / 当前音频响度

二、项目实战代码

```cs
/**
* 音量标准化（统一响度）
* @param pcmData PCM数据
* @param targetRms 目标响度（经验值：1000~3000）
* @return 标准化后的PCM
*/
public static byte[] normalizeVolume(byte[] pcmData, int targetRms) {
    short[] samples = new short[pcmData.length / 2];
    ByteBuffer.wrap(pcmData).order(ByteOrder.LITTLE_ENDIAN).asShortBuffer().get(samples);
    // 1. 计算当前RMS响度
    long rms = 0;
    for (short s : samples) rms += s * s;
    rms = (long) Math.sqrt(rms / samples.length);
    // 2. 计算增益系数
    float gain = (rms == 0) ? 1 : (float) targetRms / rms;
    // 3. 应用增益
    for (int i = 0; i < samples.length; i++) {
        int val = (int) (samples[i] * gain);
        samples[i] = (short) Math.max(Short.MIN_VALUE, Math.min(Short.MAX_VALUE, val));
    }
    ByteBuffer buffer = ByteBuffer.allocate(pcmData.length);
    buffer.order(ByteOrder.LITTLE_ENDIAN).asShortBuffer().put(samples);
    return buffer.array();
}
```

6.11、音频特效、算法与可视化总结

音频预处理：原生仅支持基础降噪/AEC，麦克风增益无硬件API，软件调节PCM幅值是唯一通用方案。

失真解决：采样率不匹配 → 动态获取+重采样，彻底解决变速失真。

算法核心：VAD/波形图/声道转换/音量标准化，全部基于PCM裸数据计算。

系统音效：Equalizer/BassBoost必须绑定AudioSessionId，依赖设备硬件支持。

高阶能力：原生API仅满足基础需求，WebRTC是降噪/AEC/VAD的行业标准方案。

## 七、音频问题排查、性能与实时优化

### 7.1、音频采集时出现杂音、爆音常见原因？

一、核心原理

杂音/爆音本质是PCM采样数据异常：要么采样点幅值溢出（爆音），要么数据丢失/错乱（杂音/电流声），结合Android采集机制，分为六大核心原因+解决方案。

二、最常见：PCM幅值溢出（爆音）

原因：麦克风软件增益设置过大、环境声音过大，导致16bit PCM采样点超出Short.MIN~MAX范围，数值截断产生爆破声。

解决方案：增益调节时强制限制幅值，禁止溢出。

```javascript
// 修复爆音：限制PCM幅值（核心代码）
int value = (int) (samples[i] * gain);
// 必须做边界截断，这是爆音的根源
value = Math.max(Short.MIN_VALUE, Math.min(Short.MAX_VALUE, value));
```

三、缓冲区大小错误（杂音/断续）

原因：手动设置的缓冲区小于系统最小缓冲区，AudioRecord数据读取不及时，出现丢数据杂音。

解决方案：必须用getMinBufferSize获取系统推荐缓冲区。

```cs
// 正确写法：获取系统合法最小缓冲区
int bufferSize = AudioRecord.getMinBufferSize(sampleRate, channel, format);
mAudioRecord = new AudioRecord(source, sampleRate, channel, format, bufferSize);
```

四、采样率不匹配（变速杂音）

原因：硬编码设备不支持的采样率（如44100→设备仅支持48000），时钟不匹配导致失真杂音。

解决方案：动态遍历获取设备支持的采样率。

五、音频源配置错误（底噪/电流声）

原因：使用MIC默认音频源，未开启系统降噪，环境底噪、电流声被采集。

解决方案：录音/通话使用VOICE\_COMMUNICATION。

六、线程阻塞（断续杂音）

原因：在主线程执行audioRecord.read()，UI阻塞导致音频数据读取中断。

解决方案：独立子线程循环采集PCM数据。

七、硬件/系统问题

1、麦克风硬件损坏、权限异常。

2、设备厂商音频底层优化缺陷。

### 7.2、音频播放卡顿，从系统、代码、文件三个维度排查？

一、核心定义

播放卡顿 = 音频硬件缓冲区数据饥饿（无数据可播放），从系统、代码、文件三维度全量排查。

二、系统维度（上层调度问题）

音频焦点丢失：未申请音频焦点，系统静音/暂停音频。

排查：监听OnAudioFocusChangeListener，确保焦点持有。

Doze/后台休眠：息屏后系统杀死音频线程。

解决方案：启动前台服务+申请电池优化白名单。

AudioFlinger阻塞：系统音频服务繁忙（多App并发音频）。

解决方案：降低音频缓冲区大小，减少系统调度压力。

蓝牙/耳机路由切换：设备切换音频输出设备导致卡顿。

解决方案：监听ACTION\_AUDIO\_BECOMING\_NOISY广播，自动暂停。

三、代码维度（开发逻辑问题，占80%卡顿）

主线程写入数据：AudioTrack.write()在主线程执行，阻塞导致数据断流。

修复方案：子线程循环写入PCM数据。

缓冲区配置不合理：

修复方案：缓冲区过小：数据饥饿卡顿，缓冲区过大：时延高+累积卡顿。

频繁创建/释放播放器：反复new AudioTrack导致初始化卡顿。

修复方案：单例复用播放器

实时解码耗时：播放时边解码边播放，CPU不足导致卡顿。

修复方案：离线预解码为PCM缓存。

数据拷贝冗余：多次内存拷贝导致数据延迟。

修复方案：使用ByteBuffer零拷贝传输。

四、文件维度（音频源问题）

音频文件损坏：编码帧丢失，解码器解析失败卡顿。

码率过高：高码率无损FLAC，低端机解码性能不足。

网络音频加载慢：在线音频缓冲不足，断流卡顿，修复方案：预加载缓冲机制。

格式不兼容：设备不支持的编码格式，软解码性能拉胯，修复方案：使用系统原生支持的AAC/MP3格式。

### 7.3、什么是音频时延，低时延音频开发选型？

一、核心定义

音频时延：从音频采集/调用播放API → 扬声器/耳机发出声音的总耗时，是实时音视频核心指标。

1、普通音乐播放：时延≤500ms 无感知。

2、直播连麦/通话：要求时延≤150ms。

3、极致低时延：≤20ms（游戏语音）。

二、低时延音频开发选型（企业级标准）

2.1、框架选型（优先级从高到低）

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/09-100002462.png)

2.2、核心参数优化

性能模式：开启LOW\_LATENCY低时延模式。

缓冲区：使用系统最小缓冲区，减少数据等待。

音频参数：单声道、16bit位深、16000/48000Hz采样率。

读写模式：非阻塞模式，避免线程等待。

2.3、代码优化（AAudio低时延配置）

```javascript
// Native层 AAudio 极致低时延配置
AAudioStreamBuilder_setPerformanceMode(builder, AAUDIO_PERFORMANCE_MODE_LOW_LATENCY);
AAudioStreamBuilder_setBufferSizeInFrames(builder, AAUDIO_BUFFER_SIZE_MIN);
AAudioStreamBuilder_setSharingMode(builder, AAUDIO_SHARING_MODE_EXCLUSIVE); // 独占硬件
```

2.4、通用优化规则

1、禁止主线程操作音频。

2、预初始化音频引擎，消除冷启动时延。

3、零拷贝数据传输，减少JNI开销。

### 7.4、音频裸流网络传输时丢包补偿基础思路？

一、核心原理

网络丢包 = 音频PCM/AAC帧丢失 → 播放出现静音、爆音、卡顿。

丢包补偿（PLC，Packet Loss Concealment）：用算法填充丢失的音频数据，保证播放流畅。

二、四种基础补偿思路（从简单到专业）

2.1、静音填充（最简单，新手用）

直接用0填充丢失的帧，实现成本最低，缺点：会出现短暂静音。

2.2、重复上一帧（通用方案，推荐）

复制上一帧正常的PCM数据，替代丢包数据，人声场景无感知。

2.3、线性插值（平滑补偿）

根据上一帧+下一帧数据，线性计算生成中间数据，无杂音。

2.4、专业PLC算法（WebRTC，行业标准）

谷歌开源的丢包隐藏算法，适配人声/音乐，补偿效果最优。

三、实战代码：重复上一帧+插值补偿

```cs
/**
* 网络丢包补偿：重复上一帧PCM（基础方案）
* @param lastFrame 上一帧正常PCM数据
* @return 补偿后的PCM数据
*/
public static byte[] compensateLostPacket(byte[] lastFrame) {
    if (lastFrame == null) {
        return new byte[1024]; // 空数据：静音填充
    }
    // 重复上一帧，替代丢包数据
    return lastFrame.clone();
}
/**
* 线性插值补偿（进阶平滑方案）
*/
public static byte[] interpolateCompensate(byte[] prev, byte[] next) {
    short[] prevS = bytesToShort(prev);
    short[] nextS = bytesToShort(next);
    short[] res = new short[prevS.length];
    // 线性插值生成中间数据
    for (int i = 0; i < res.length; i++) {
        res[i] = (short) ((prevS[i] + nextS[i]) / 2);
    }
    return shortToBytes(res);
}
```

### 7.5、音频抖动buffer作用，直播音频jitter缓冲配置逻辑？

**一、核心概念**

网络抖动：直播音频包到达时间不均匀（有的快、有的慢），直接播放会卡顿。

抖动Buffer（Jitter Buffer）：专门解决网络抖动的缓存队列，是直播音频的核心组件。

**二、抖动Buffer的核心作用**

平滑数据：先缓存N帧音频，再匀速播放，消除网络波动。

防卡顿：缓冲区储备数据，避免短暂网络波动导致数据饥饿。

配合丢包补偿：有序排列音频帧，为丢包补偿预留时间。

**三、直播音频Jitter缓冲配置逻辑（企业级标准）**

3.1、核心原则：动态缓冲，平衡时延与卡顿

固定缓冲：抖动小→时延高，抖动大→仍卡顿。

动态缓冲：根据实时网络抖动大小自动调整缓冲区大小。

3.2、标准配置参数

最小缓冲：1~2帧（保证基础流畅，降低时延）。

最大缓冲：5~8帧（防止时延过高，超过则丢包）。

目标时延：直播场景≤150ms。

3.3、配置逻辑流程

初始启动：使用最小缓冲播放。

检测抖动：统计音频包到达时间差，计算抖动值。

动态调整：

抖动增大 → 增加缓冲大小（防卡顿）。

抖动减小 → 减小缓冲大小（降时延）。

超限处理：缓冲超过最大值 → 丢弃旧数据，避免时延累积。

**四、简易JitterBuffer代码框架**

```java
public class JitterBuffer {
    private final Queue<byte[]> mQueue = new LinkedList<>();
    private static final int MIN_BUFFER = 2; // 最小缓冲帧数
    private static final int MAX_BUFFER = 6; // 最大缓冲帧数
    // 入队：网络接收音频帧
    public void enqueue(byte[] frame) {
        if (mQueue.size() < MAX_BUFFER) {
            mQueue.offer(frame);
        }
    }
    // 出队：播放获取音频帧
    public byte[] dequeue() {
        // 未达到最小缓冲，等待数据（防卡顿）
        if (mQueue.size() < MIN_BUFFER) {
            return null;
        }
        return mQueue.poll();
    }
}
```

7.6、音频问题排查、性能与实时优化总结

杂音爆音：90%源于PCM幅值溢出+缓冲区错误，强制限制采样点幅值、使用系统合法缓冲区即可修复。

播放卡顿：优先排查代码线程/缓冲区，其次系统焦点/休眠，最后文件格式/网络。

低时延选型：AAudio > OpenSL ES > AudioTrack，开启低时延模式+最小缓冲区是核心。

网络优化：丢包用重复帧/插值补偿，抖动用动态JitterBuffer平滑，是直播音频标配。

优化核心：低时延场景永远遵循**子线程、零拷贝、复用对象、动态参数**四大原则。

## 八、蓝牙/车载音频与外设交互

### 8.1、蓝牙A2DP音频协议，App如何播放音频到蓝牙耳机？

**一、A2DP核心原理**

A2DP（Advanced Audio Distribution Profile）是蓝牙官方定义的**高级音频分发协议**，专为高质量立体声媒体音频传输设计，是蓝牙耳机播放音乐/视频的标准协议。

传输特性：单向传输（手机 → 蓝牙耳机）、支持立体声双声道、低延迟、高音质。

编码支持：SBC（默认）、AAC、aptX、LDAC等高规格编码。

系统定位：Android系统将其归类为媒体音频通道，仅用于音乐/视频播放，不支持通话。

**二、App播放音频到蓝牙耳机的实现**

Android系统默认自动路由：只要蓝牙耳机成功建立A2DP连接，MediaPlayer/AudioTrack会自动将音频输出到蓝牙设备，无需复杂配置，若需强制指定，可通过原生API实现。

2.1、必备权限（AndroidManifest.xml）

```xml
<!-- 蓝牙基础权限 -->
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
<!-- Android 12+ 蓝牙连接权限 -->
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
<!-- 音频权限 -->
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

2.2、核心代码：主动强制输出到 A2DP 蓝牙设备

```java
private void playToBluetoothA2DP() {
    AudioManager audioManager = (AudioManager) getSystemService(Context.AUDIO_SERVICE);
    // 1. 检查蓝牙A2DP是否已连接
    if (audioManager.isBluetoothA2dpOn()) {
        // 2. 强制音频路由到蓝牙A2DP（兼容全版本）
        audioManager.setBluetoothA2dpOn(true);

        // 3. 正常初始化播放器，自动输出到蓝牙耳机
        MediaPlayer mediaPlayer = MediaPlayer.create(this, R.raw.test_audio);
        mediaPlayer.setAudioStreamType(AudioManager.STREAM_MUSIC); // 媒体流对应A2DP
        mediaPlayer.start();
    }
}
```

**三、关键总结**

1、A2DP是媒体音频专属协议，自动路由无需手动处理。

2、仅需申请蓝牙连接权限，系统完成底层传输。

3、音质远优于通话用的SCO协议。

### 8.2、蓝牙SCO通话音频和A2DP媒体音频区别？

**一、核心对比（面试/开发必背）**

![图片](assets/55-lingjichujinjie-android-yinshipin-yinpin-audio/10-100002466.png)

**二、系统自动切换规则**

1、手机通话/微信语音启动 → 系统强制断开A2DP，切换为SCO通道。

2、通话结束 → 系统自动切回A2DP媒体通道。

### 8.3、手机切换蓝牙耳机/有线耳机，音频路由切换监听方案？

**一、核心需求**

监听有线耳机插拔、蓝牙耳机连接/断开，自动暂停音频、避免外放，是音频App必备体验优化。

**二、原生监听方案（分版本兼容）**

Android提供两套方案：传统广播（全版本兼容）+ AudioDeviceCallback（Android 8.0+ 精准监听）。

**方案一：**广播监听（兼容所有Android版本，推荐基础场景）

注册广播：（监听有线+蓝牙）

```cs
private void registerAudioDeviceReceiver() {
    IntentFilter filter = new IntentFilter();
    // 1. 有线耳机插拔广播（核心）
    filter.addAction(Intent.ACTION_HEADSET_PLUG);
    // 2. 蓝牙设备连接/断开广播
    filter.addAction(BluetoothDevice.ACTION_ACL_CONNECTED);
    filter.addAction(BluetoothDevice.ACTION_ACL_DISCONNECTED);
    registerReceiver(mAudioDeviceReceiver, filter);
}
```

广播接收器实现：

```java
private final BroadcastReceiver mAudioDeviceReceiver = new BroadcastReceiver() {
    @Override
    public void onReceive(Context context, Intent intent) {
        String action = intent.getAction();
        if (Intent.ACTION_HEADSET_PLUG.equals(action)) {
            // 有线耳机状态：state=1 插入，0 拔出
            int state = intent.getIntExtra("state", 0);
            if (state == 1) {
                // 有线耳机插入：继续播放
                resumePlay();
            } else {
                // 有线耳机拔出：自动暂停，防止外放
                pausePlay();
            }
        } else if (BluetoothDevice.ACTION_ACL_CONNECTED.equals(action)) {
            // 蓝牙耳机连接成功
            pausePlay();
        } else if (BluetoothDevice.ACTION_ACL_DISCONNECTED.equals(action)) {
            // 蓝牙耳机断开：自动暂停
            pausePlay();
        }
    }
};
```

**方案二：**AudioDeviceCallback（Android 8.0+ 官方推荐，精准）

直接监听系统音频路由变化，支持所有外设（蓝牙/有线/USB）：

```java
@RequiresApi(api = Build.VERSION_CODES.O)
private void registerAudioDeviceCallback() {
    AudioManager audioManager = (AudioManager) getSystemService(Context.AUDIO_SERVICE);
    AudioManager.OnAudioDeviceChangedCallback callback = new AudioManager.OnAudioDeviceChangedCallback() {
        @Override
        public void onAudioDeviceChanged(int audioDeviceType, int deviceRole) {
            super.onAudioDeviceChanged(audioDeviceType, deviceRole);
            // 监听所有音频设备切换
            switch (audioDeviceType) {
                case AudioManager.DEVICE_OUT_BLUETOOTH_A2DP: // 蓝牙耳机
                case AudioManager.DEVICE_OUT_WIRED_HEADSET: // 有线耳机
                    resumePlay();
                    break;
                case AudioManager.DEVICE_OUT_SPEAKER: // 切换到外放
                    pausePlay();
                    break;
            }
        }
    };
    audioManager.registerAudioDeviceCallback(callback, null);
}
```

### 8.4、车载Android音频多分区音量控制原理？

**一、核心背景**

车载Android（AAOS：Android Automotive OS）专为车机设计，支持多音频分区（Audio Zone）独立控制，解决导航、媒体、通话、主/副/后排音量互不干扰的需求。

**二、多分区音量控制核心原理**

2.1、分区隔离架构

系统音频服务为每个音频分区独立维护：音量堆栈、音频路由、混音器、音效配置，分区之间完全隔离。

2.2、音频分区定义

车机标准分区：主驾、副驾、后排、导航、媒体、电话、报警提示。

2.3、流-分区绑定

App播放音频时，将音频会话（SessionID）绑定到指定分区，系统仅对该分区进行混音、音量调节。

2.4、独立音量控制

每个分区拥有独立的音量值，调节导航音量不会影响音乐音量，主驾音量不影响副驾。

**三、车载多分区音量核心 API（AAOS专属）**

```java
// 1. 获取车载音频管理器（Android Automotive专属）
CarAudioManager carAudioManager = CarAudioManager.getInstance(context);
// 2. 获取所有音频分区 ID
int[] zones = carAudioManager.getAudioZoneIds();
// 3. 为指定分区设置独立音量（例：导航分区）
carAudioManager.setVolumeForZone(
    CarAudioManager.ZONE_NAVIGATION, // 导航分区
    AudioManager.STREAM_MUSIC,
    8, // 音量值
    0
);
// 4. 将播放器绑定到指定分区
mediaPlayer.setAudioAttributes(
    new AudioAttributes.Builder()
        .setLegacyStreamType(AudioManager.STREAM_MUSIC)
        .setAudioZoneId(CarAudioManager.ZONE_DRIVER) // 绑定主驾分区
        .build()
);
```

**四、典型应用场景**

1、导航提示音音量独立调节，不遮挡音乐。

2、主驾/副驾/后排多媒体音量独立控制。

3、报警、电话等系统级分区优先级最高。

8.5、蓝牙/车载音频与外设交互总结

蓝牙协议：A2DP负责媒体播放（高音质、单向），SCO负责通话（低音质、双向），系统自动切换。

路由监听：全版本用ACTION\_HEADSET\_PLUG广播，Android 8.0+用AudioDeviceCallback精准监听外设切换。

车载音频：AAOS基于多分区隔离架构，实现音量、路由、混音的独立控制，是车机音频的核心原理。

开发规范：蓝牙音频仅需申请基础权限，系统自动完成路由，无需手动处理底层传输。

## 九、Android音频Audio开发总结

本文完整构建了移动端音频开发的知识闭环，全面覆盖企业面试核心考察范围与项目实战核心需求，整套题库由浅入深，从基础的MediaRecorder、AudioRecord、AudioTrack、SoundPool等原生音视频API的使用流程、参数配置、生命周期入手，夯实音频采集与播放的基础能力，进一步延伸至AudioManager音频管理、音频焦点、高版本权限管控、后台录音、麦克风抢占等系统适配核心难点，解决安卓碎片化适配问题。

同时，深度覆盖高阶技术场景，包含AAudio、OpenSL ES低时延音频框架、PCM音频算法处理、编解码封装、变声降噪、音效优化等核心技术，兼顾直播连麦、实时音频传输、音频可视化、格式转换裁剪等业务场景，还涵盖了蓝牙音频、车载音频、外接麦克风等外设适配方案，以及音频卡顿、爆音、失真、时延异常等线上问题的排查优化思路。

整体内容兼顾理论原理与实战落地，既适配初级开发者夯实基础、应对常规面试，也适合中高级开发者攻克高阶音频开发、性能优化、机型适配等技术难点，帮助开发者彻底打通Android音频开发的知识壁垒，具备独立完成复杂音频业务开发与问题排查的能力。
