# 零基础进阶Android音视频：多媒体系统基础

> 原文链接：https://mp.weixin.qq.com/s/lhaK7wRguF0K4OuARCf1-Q
> 公众号：图解Android开发
> 发布时间：2026-06-10

---

Android多媒体技术是移动端音视频APP、短视频、直播、影音播放等核心应用的底层支撑，也是Android开发进阶与技术面试的核心重难点，相较于常规应用开发，多媒体开发涉及系统底层架构、Linux跨进程通信、音视频专业编码封装、网络流媒体协议、多版本系统权限适配、数字版权保护等多领域交叉知识，体系庞大、知识点细碎且版本适配性极强，多数开发者日常仅停留在API调用的表层开发，对底层运行原理、系统机制、版本兼容问题、播放异常根源认知不足，极易出现开发适配报错、问题排查低效、面试知识点断层等问题，本文系统性整合Android多媒体开发六大核心板块，涵盖系统底层架构原理、媒体存储与权限适配、音视频专业基础概念、流媒体网络协议、播放实战与异常排查、DRM数字版权机制，囊括行业高频问题、核心原理、实战技巧与适配方案，全方位搭建从底层逻辑到上层实战的完整知识体系，既适合开发者夯实多媒体技术基础、解决项目实战痛点，也可作为面试刷题、技术进阶的专属参考资料。

## 知识点汇总：

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/01-100002415.png)

## 一、多媒体系统架构与底层原理

### 1.1、Android整体多媒体系统分层架构包含哪几层？

Android多媒体系统采用自上而下的分层解耦架构，共分为四层，层与层之间通过接口通信，互不直接依赖，保证了架构的扩展性、兼容性和硬件适配性。

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/02-100002416.png)

图解：

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/03-100002417.png)

### 1.2、系统MediaServer进程的作用是什么？

一、核心原理

media.service是Android系统核心守护进程，由init.rc脚本开机自动启动，是整个多媒体系统的服务中枢，所有多媒体核心服务都运行在该进程中。

二、核心作用

2.1、承载系统多媒体核心服务

运行所有关键服务：MediaPlayerService（音视频播放服务）、AudioFlinger（音频混音/输出）、AudioPolicyService（音频策略管理）、CameraService（相机服务）、DRM服务等。

2.2、跨进程提供多媒体能力

通过Binder为所有第三方App、系统App提供音视频播放、录制、音频管理的底层能力。

2.3、管理硬件编解码器

统一调度硬件解码器（HWCodec），管理Codec资源分配与释放。

2.4、音频系统核心调度

AudioFlinger负责音频流混音、音量控制、音频设备切换（听筒/扬声器/耳机）。

三、项目实战意义

我们在代码中调用new MediaPlayer()，本质是通过Binder向MediaServer进程中的MediaPlayerService请求创建播放器实例，App本身不承载底层播放逻辑。

**四、图解**

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/04-100002419.png)

### 1.3、MediaServer崩溃会造成哪些多媒体异常现象？

一、原理

MediaServer是单进程架构，一旦崩溃/重启，所有依赖它的多媒体服务会全部中断，系统会自动重启该进程，但重启期间所有多媒体功能失效。

二、实战异常表现（项目中高频遇到）

2.1、音视频播放完全失效

所有App播放音视频直接报错（-1004、-2147483648错误码），无声音、无画面。

2.2、音频相关功能异常

手机无声、通话无声、录音失败、音量调节失效、蓝牙耳机无法播放音频。

2.3、相机功能不可用

相机无法打开、预览黑屏、录制视频失败。

2.4、应用层崩溃/ANR

调用MediaPlayer的App会触发IllegalStateException，甚至ANR。

2.5、系统级异常

媒体扫描暂停、系统相册无法加载、DRM加密视频无法播放。

2.6、临时恢复机制

MediaServer自动重启后，多媒体功能恢复，但正在播放的任务会中断。

### 1.4、什么是Binder跨进程，多媒体API为何大量依赖Binder？

一、什么是Binder跨进程？

Binder是Android专用的IPC（进程间通信）机制，替代传统Linux管道、Socket，具备高性能、高安全、低开销的特点。

架构：C/S模式（客户端=App，服务端=MediaServer系统进程）

原理：通过内核层的Binder驱动实现内存拷贝，实现不同进程之间的函数调用、数据传输。

二、多媒体API必须依赖Binder的核心原因

2.1、进程隔离设计

App运行在独立沙箱进程（用户空间），多媒体核心服务运行在MediaServer系统进程（系统空间），必须通过Binder跨进程通信。

2.2、资源统一管理

硬件编解码器、音频设备是系统独占资源，由MediaServer统一管理，App通过Binder申请/释放资源，避免冲突。

2.3、系统安全管控

Binder提供权限验证，防止恶意App直接操作硬件、非法访问媒体服务。

2.4、架构解耦

上层Java API（MediaPlayer）只做代理，底层逻辑放在系统进程，方便系统升级、硬件适配。

三、项目代码体现

我们调用mediaPlayer.start()，Java层通过JNI → Binder → 调用MediaServer中MediaPlayerService的start()方法。

**四、图解**

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/05-100002418.png)

### 1.5、系统原生多媒体底层依赖哪些开源项目？

Android原生多媒体（Stagefright引擎）底层深度依赖大量开源库，是音视频编解码、封装、协议的核心支撑。

一、编解码核心库

libav/FFmpeg：AOSP内置，音视频解封装、软解码核心

libaac：AAC音频编码/解码

libvpx：VP8/VP9视频编解码

libopus/libspeex：语音音频编解码

libx264：H.264软编码（部分版本）

二、硬件编解码标准

OpenMAX (IL)：硬件编解码统一标准接口，连接Native层与硬件HAL

三、网络与加密

OpenSSL：HTTPS、加密流媒体、DRM安全通信

libcurl：网络流媒体下载

四、图像/渲染

Skia：系统图像渲染、缩略图生成

FreeType：字体渲染（字幕、视频封面）

五、音频相关

libFLAC：FLAC无损音频编解码

libvorbis：OGG/Vorbis音频编解码

1.6、Android定制ROM厂商对系统多媒体框架常见改动点？

华为、小米、OPPO、vivo等厂商会深度修改AOSP原生多媒体框架，适配自家硬件、优化体验、增加私有功能，实战开发中常遇到兼容性问题。

一、硬件编解码适配（最核心改动）

1、自定义Hardware Codec，增加私有编码器（如华为H.265硬解增强）

2、裁剪原生Codec，修改支持的分辨率、码率上限

二、音频系统深度定制

1、集成私有音效：杜比、Hi-Res、空间音频

2、修改AudioFlinger混音策略、音频延迟参数

3、自定义耳机、蓝牙音频适配逻辑

三、权限与存储策略修改

1、定制分区存储、MediaStore权限规则（比原生更严格）

2、私有目录、SD卡访问限制差异化

四、MediaServer服务裁剪/增强

1、增加私有媒体服务，删除原生冗余服务

2、优化MediaServer崩溃重启机制

五、DRM与版权模块替换

1、替换原生DRM，适配厂商自有视频版权保护

2、加密视频播放白名单限制

六、性能与功耗优化

1、视频播放帧率、功耗调度策略定制

2、降低音视频播放延迟（游戏、直播场景）

七、相机/媒体扫描定制

1、自定义相册扫描规则、缩略图生成逻辑

2、私有相机HAL，修改预览/录制参数

1.7、多媒体系统架构与底层原理总结

这是Android多媒体开发的底层基石，核心考察如下。

1、四层架构的分层逻辑与职责。

2、MediaServer作为服务中枢的核心作用与故障影响。

3、Binder在多媒体跨进程通信中的必要性。

4、系统底层开源依赖与厂商ROM定制的实战差异。

吃透这部分内容，是理解上层播放、编码、权限适配的核心前提。

## 二、媒体存储、权限适配与媒体库

### 2.1、Android应用层多媒体常用原生API有哪些？

一、核心分类（项目开发高频使用，按功能划分）

Android应用层多媒体API均位于android.media、android.widget、android.provider包下，是开发者直接调用的上层接口。

1.1、音视频播放类

```
MediaPlayer：基础音视频播放（支持本地/网络，最常用）
VideoView：封装好的视频播放控件（基于MediaPlayer）
ExoPlayer：谷歌官方增强型播放器（支持HLS、DASH、fMP4，项目主流）
SoundPool：短音频播放（音效、提示音）
AudioTrack：PCM裸流音频播放
```

1.2、音视频录制类

```apache
MediaRecorder：系统原生音视频录制
MediaProjection：屏幕录制（Android 5.0+）
```

1.3、媒体文件管理（核心）

```
MediaStore：系统媒体库访问（音视频/图片查询、插入、删除）
ContentResolver：配合MediaStore操作媒体数据
```

1.4、音视频编解码

```
MediaCodec：硬件/软件编解码（自定义播放器、转码核心）
MediaExtractor：音视频解封装（分离音频流、视频流）
MediaMuxer：音视频封装（合成音视频）
```

1.5、辅助类API

```
ExifInterface：读取媒体EXIF信息（分辨率、时长、拍摄信息）
AudioManager：音频管理（音量、音频模式、设备切换）
DrmManagerClient：DRM数字版权管理
SAF框架：Intent.ACTION_OPEN_DOCUMENT外置存储访问
```

二、项目代码示例（基础播放+媒体查询）

```java
// 1. MediaPlayer播放音频
val mediaPlayer = MediaPlayer()
mediaPlayer.setDataSource(context, audioUri)
mediaPlayer.prepareAsync()
mediaPlayer.start()
// 2. MediaStore查询本地MP3
val projection = arrayOf(MediaStore.Audio.Media.DISPLAY_NAME, MediaStore.Audio.Media.DURATION)
val cursor = context.contentResolver.query(
    MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, projection, null, null, null
)
```

### 2.2、简述MediaStore的核心作用

一、核心定义

MediaStore是Android系统内置的ContentProvider内容提供者，是系统媒体文件的统一管理中枢。

二、核心作用（原理+实战）

2.1、媒体文件索引

系统会将手机内部存储、SD卡的音视频、图片、下载文件自动扫描，录入MediaStore数据库，生成唯一Uri和文件信息（名称、路径、时长、分辨率）。

2.2、统一访问接口

为所有应用提供跨应用、跨版本的媒体文件访问方式，替代直接操作文件路径。

2.3、CRUD操作

支持应用查询、新增、修改、删除媒体文件（受权限管控）。

2.4、适配分区存储

Android 10+分区存储后，唯一官方推荐的公共媒体文件访问方式。

2.5、系统相册/音乐APP数据来源

系统相册、音乐播放器的数据，全部读取自MediaStore。

### 2.3、Android 6.0之后存储权限变更对MediaStore访问的影响？

一、核心原理

Android 6.0（API 23）引入动态权限机制，彻底改变了之前的「安装时授权」模式。

二、具体影响

2.1、权限拆分

访问MediaStore必须申请READ\_EXTERNAL\_STORAGE（读）/ WRITE\_EXTERNAL\_STORAGE（写）权限。

2.2、动态申请

不能在清单文件声明后直接使用，必须在代码中运行时动态申请，用户同意后才能访问媒体库。

2.3、权限拒绝后果

用户拒绝权限，ContentResolver.query(MediaStore) 查询返回空数据，无法读取任何音视频。

2.4、兼容逻辑

项目中必须做版本判断：API < 23 直接使用，API ≥23 动态申请权限。

三、项目代码示例（动态权限申请）

```kotlin
// 清单文件声明
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
// 代码动态申请
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
    if (ContextCompat.checkSelfPermission(this, Manifest.permission.READ_EXTERNAL_STORAGE)
        != PackageManager.PERMISSION_GRANTED
    ) {
        ActivityCompat.requestPermissions(this, arrayOf(Manifest.permission.READ_EXTERNAL_STORAGE), 100)
    }
}
```

### 2.4、Android10分区存储(Scoped Storage)对本地音视频读取带来什么限制？

Android 10（API 29）是多媒体存储变革最大的版本，分区存储强制生效，核心是「应用沙箱隔离」。

一、核心限制（项目必踩坑点）

2.1、禁用File路径直接访问

禁止使用new File("/sdcard/Music/xxx.mp3") 直接读写公共媒体目录，File类访问失效。

2.2、访问范围隔离

应用只能访问自己创建的媒体文件 + 用户主动选择的文件，无法直接遍历其他应用的媒体文件。

2.3、修改/删除权限收紧

只能修改/删除自己创建的媒体文件，修改其他应用文件需要申请WRITE\_EXTERNAL\_STORAGE且用户授权。

2.4、强制使用MediaStore/SAF

读取音视频必须通过ContentResolver + MediaStore，外置SD卡必须用SAF框架。

2.5、MediaStore.Downloads限制

下载目录无法直接遍历，只能通过SAF访问。

二、适配代码（分区存储读取视频）

```java
// 正确：MediaStore访问（兼容分区存储）
val uri = MediaStore.Video.Media.EXTERNAL_CONTENT_URI
val cursor = contentResolver.query(uri, null, null, null, null)
// 错误：File路径访问（Android10+ 报错/无权限）
val file = File(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MOVIES), "test.mp4")
```

### 2.5、Android13访问媒体文件需要区分哪些细分媒体权限？

一、核心变革

Android 13（API 33）废弃了旧的存储权限，用细粒度媒体权限替代，保护用户隐私。

二、细分权限（必须按类型申请）

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/06-100002420.png)

三、补充规则

3.1、写权限无需申请

无需WRITE\_EXTERNAL\_STORAGE，通过MediaStore插入媒体文件自动授权。

3.2、授权粒度更细

用户可以单独授权「仅允许访问音频」，不授权图片/视频。

3.3、兼容逻辑

API 33+用细分权限，API 29-32用旧存储权限，API <29无动态权限。

四、项目代码示例

```javascript
// Android13+ 申请音频权限
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    requestPermissions(arrayOf(Manifest.permission.READ_MEDIA_AUDIO), 101)
} else {
    requestPermissions(arrayOf(Manifest.permission.READ_EXTERNAL_STORAGE), 101)
}
```

### 2.6、Android中Uri和File路径访问媒体文件的区别？

这是分区存储适配核心面试题，也是项目开发必懂知识点。

一、本质区别

File路径：文件系统绝对路径（如/sdcard/Music/xxx.mp3），直接操作文件IO。

Uri：内容标识符（如content://media/external/audio/media/100），通过ContentResolver间接访问。

二、兼容性差异（核心）

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/07-100002423.png)

三、项目代码对比

```java
// 1. File路径（仅私有目录可用，公共目录失效）
val file = File(filesDir, "test.mp3")
// 2. Uri访问（全版本通用，公共媒体必用）
val uri = MediaStore.Audio.Media.getContentUri("external", audioId)
val inputStream = contentResolver.openInputStream(uri)
```

### 2.7、应用卸载后保存在公共目录的媒体文件是否会被系统删除？

一、不会删除，原理+分类说明

1.1、公共目录文件

保存在系统公共目录：DCIM、Music、Movies、Pictures等目录的媒体文件，属于用户公共数据，应用卸载后保留。

1.2、应用私有目录文件

保存在 /data/data/包名/、/sdcard/Android/包名/ 的文件，属于应用私有数据，卸载后自动删除。

二、实战场景

1、应用录制视频保存到DCIM，卸载APP，视频仍在系统相册。

2、应用缓存音频到Android/data/包名/，卸载后缓存全部清空。

### 2.8、什么是媒体扫描器MediaScanner，工作时机是什么？

一、核心定义

MediaScanner是Android系统后台服务，负责扫描存储设备中的音视频/图片，将文件信息录入MediaStore数据库，让系统相册、应用能识别到新文件。

二、工作原理

扫描文件 → 解析文件头（获取格式、时长、分辨率）→ 写入MediaStore数据库 → 生成Uri。

三、工作时机（系统自动+手动触发）

3.1、系统自动触发

1、手机开机启动时

2、USB连接/断开、SD卡挂载/卸载时

3、系统检测到存储目录文件变化时

3.2、应用主动触发（项目常用）

新增媒体文件后，手动触发扫描，让文件立刻显示在相册。

四、项目代码（主动触发媒体扫描）

```kotlin
// 方法一：发送广播（兼容所有版本）
val file = File(Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MOVIES), "test.mp4")
val intent = Intent(Intent.ACTION_MEDIA_SCANNER_SCAN_FILE)
intent.data = Uri.fromFile(file)
sendBroadcast(intent)
// 方法二：MediaScannerConnection（推荐）
MediaScannerConnection.scanFile(
    this, arrayOf(file.absolutePath), null
) { path, uri -> }
```

### 2.9、Android如何主动触发媒体库刷新扫描？

一、核心原理

媒体文件写入存储后，系统不会实时更新MediaStore，必须主动触发MediaScanner扫描，才能让文件被系统相册/应用识别，Android 10（API 29）是分水岭，旧版广播被废弃，分区存储下优先使用官方推荐方案。

二、三种实现方案（按推荐优先级排序）

3.1、MediaScannerConnection（全版本兼容，首选）

官方标准API，无废弃警告，适配所有Android版本。

3.2、MediaStore插入数据（分区存储最优）

直接向媒体库写入数据，无需扫描，一步到位（Android 10+推荐）。

3.2、广播触发（Android 9及以下，已废弃）

Android 10+发送该广播无效果，仅兼容老版本。

三、项目实战代码

```kotlin
// 方案一：MediaScannerConnection（通用推荐）
val filePath = "/sdcard/Music/test.mp3"
MediaScannerConnection.scanFile(
    applicationContext,
    arrayOf(filePath),  // 要扫描的文件路径
    arrayOf("audio/mpeg"), // 文件MIME类型（可选）
) { path, uri ->
    // 扫描完成回调：uri为媒体库生成的唯一地址
    Log.d("Media", "扫描完成：$uri")
}

// 方案二：Android10+ 直接插入MediaStore（无需扫描）
val values = ContentValues().apply {
    put(MediaStore.Audio.Media.DISPLAY_NAME, "test.mp3")
    put(MediaStore.Audio.Media.MIME_TYPE, "audio/mpeg")
    put(MediaStore.Audio.Media.RELATIVE_PATH, "Music/") // 公共目录
}
// 插入媒体库，系统自动生成文件
val uri = contentResolver.insert(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, values)

// 方案三：废弃广播（仅Android 9及以下可用）
val intent = Intent(Intent.ACTION_MEDIA_SCANNER_SCAN_FILE)
intent.data = Uri.fromFile(File(filePath))
sendBroadcast(intent)
```

四、实战踩坑

1、Android 10+ 绝对不要用广播，完全失效。

2、私有目录文件无需扫描，只有公共目录文件需要触发扫描。

### 2.10、第三方应用创建的音视频如何在系统相册中显示？

一、核心原理

系统相册仅读取MediaStore数据库中的数据，让文件显示的两个必要条件：

1、文件保存到系统公共媒体目录（DCIM/Movies/Pictures/Music）。

2、文件信息被录入MediaStore（自动扫描/主动触发）。

二、实战实现步骤（全版本适配）

1、写入文件到公共目录（禁止写入私有目录）。

2、主动触发媒体扫描或直接通过MediaStore创建文件。

3、系统相册刷新后即可显示。

三、项目代码（保存视频到相册）

```java
// 1. 定义保存路径（公共目录Movies）
val relativePath = Environment.DIRECTORY_MOVIES + "/MyAppVideo/"
val contentValues = ContentValues().apply {
    put(MediaStore.Video.Media.DISPLAY_NAME, "record.mp4")
    put(MediaStore.Video.Media.MIME_TYPE, "video/mp4")
    put(MediaStore.Video.Media.RELATIVE_PATH, relativePath)
}
// 2. 通过MediaStore创建文件（自动录入相册，无需扫描）
val uri = contentResolver.insert(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, contentValues)
// 3. 写入视频数据
val outputStream = contentResolver.openOutputStream(uri!!)
outputStream?.write(videoBytes) // 写入视频二进制数据
outputStream?.close()
```

四、关键结论

1、写入应用私有目录的文件，永远不会显示在系统相册。

2、Android 10+必须通过MediaStore操作公共目录，禁止直接用File类。

### 2.11、Android不同系统版本（8/9/10/12）多媒体权限改动点？

一、核心梳理（API 26=8.0 / API 28=9.0 / API 29=10 / API 31=12）

项目适配核心，按版本分点记忆：

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/08-100002422.png)

二、实战总结

8.0/9.0：自由开发，File+权限即可。

10+：彻底抛弃File，强制MediaStore。

12+：隐私管控更严格，仅能操作自有媒体文件。

### 2.12、如何通过MediaStore查询手机内所有MP3音频文件？

一、核心原理

通过ContentResolver访问MediaStore.Audio，按MIME类型筛选：audio/mpeg（MP3标准MIME），需要权限：Android 13+ READ\_MEDIA\_AUDIO / 12- READ\_EXTERNAL\_STORAGE。

二、项目实战代码

```kotlin
// 1. 权限判断（略）
// 2. 要查询的字段（文件名、时长、路径、歌手）
val projection = arrayOf(
    MediaStore.Audio.Media.DISPLAY_NAME, // 文件名
    MediaStore.Audio.Media.DURATION,     // 时长(ms)
    MediaStore.Audio.Media.SIZE,         // 文件大小
    MediaStore.Audio.Media.ARTIST,       // 歌手
    MediaStore.Audio.Media._ID           // 媒体ID
)
// 3. 筛选条件：仅查询MP3文件
val selection = "${MediaStore.Audio.Media.MIME_TYPE} = ?"
val selectionArgs = arrayOf("audio/mpeg")
// 4. 执行查询
val cursor = contentResolver.query(
    MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, // 外部存储音频Uri
    projection,
    selection,
    selectionArgs,
    null // 排序规则
)
// 5. 遍历结果
cursor?.use {
    while (it.moveToNext()) {
        val name = it.getString(it.getColumnIndexOrThrow(MediaStore.Audio.Media.DISPLAY_NAME))
        val duration = it.getLong(it.getColumnIndexOrThrow(MediaStore.Audio.Media.DURATION))
        Log.d("MP3", "文件名：$name，时长：$duration")
    }
}
```

三、关键知识点

1、EXTERNAL\_CONTENT\_URI：查询外部存储（SD卡/共享存储）。

2、cursor.use{}：自动关闭游标，避免内存泄漏。

3、MP3的MIME类型固定为audio/mpeg。

### 2.13、如何通过MediaStore筛选指定时长范围的视频？

一、核心原理

视频时长字段：MediaStore.Video.Media.DURATION，单位：毫秒(ms)，通过WHERE条件筛选：时长 > 最小值 AND 时长 < 最大值。

二、项目实战代码（筛选10秒 ~ 60秒的视频）

```kotlin
// 目标：筛选 10秒(10000ms) ~ 60秒(60000ms) 的视频
val minDuration = 10 * 1000L
val maxDuration = 60 * 1000L
// 筛选条件
val selection = "${MediaStore.Video.Media.DURATION} BETWEEN ? AND ?"
val selectionArgs = arrayOf(minDuration.toString(), maxDuration.toString())
// 执行查询
val cursor = contentResolver.query(
    MediaStore.Video.Media.EXTERNAL_CONTENT_URI,
    arrayOf(MediaStore.Video.Media.DISPLAY_NAME, MediaStore.Video.Media.DURATION),
    selection,
    selectionArgs,
    null
)
// 遍历结果（同上）
cursor?.use {
    while (it.moveToNext()) {
        val name = it.getString(0)
        val duration = it.getLong(1)
        Log.d("Video", "$name 时长：${duration/1000}秒")
    }
}
```

三、拓展写法

// 等价写法：大于且小于

val selection = "${MediaStore.Video.Media.DURATION} >= ? AND ${MediaStore.Video.Media.DURATION} <= ?"

### 2.14、存储外置SD卡的媒体文件在高版本Android如何访问？

一、核心原理

Android 10+分区存储：

1、禁用File路径直接访问外置SD卡。

2、外置SD卡属于外部存储扩展，应用无直接读写权限。

3、唯一官方方案：SAF（存储访问框架）。

二、访问步骤

1、调用SAF Intent，让用户手动选择SD卡目录/文件。

2、系统授权后，获取Uri。

3、通过ContentResolver读写文件。

三、项目代码

```kotlin
// 1. 打开SAF文件选择器，选择外置SD卡的视频
val intent = Intent(Intent.ACTION_OPEN_DOCUMENT)
intent.addCategory(Intent.CATEGORY_OPENABLE)
intent.type = "video/*" // 筛选视频文件
startActivityForResult(intent, 100)
// 2. 回调中获取Uri，读取文件
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    if (requestCode == 100 && resultCode == RESULT_OK) {
        val uri = data?.data!!
        // 通过Uri读取SD卡视频（全版本兼容）
        val inputStream = contentResolver.openInputStream(uri)
        // 播放/解析视频...
    }
}
```

四、关键限制

1、高版本无法直接遍历外置SD卡，必须用户手动授权。

2、授权后仅能访问用户选择的文件/目录，不能访问整个SD卡。

2.15、SAF文档访问框架在多媒体场景的使用场景？

一、核心定义

SAF（Storage Access Framework）是Android提供的统一文件访问框架，用于访问系统限制的存储位置，是分区存储的核心补充。

二、多媒体开发核心使用场景

2.1、访问外置SD卡的媒体文件

高版本无法直接读写SD卡，必须通过SAF授权后读取音视频。

2.2、访问系统Download目录

Android 10+ 禁止直接遍历Download，SAF是唯一访问方式。

2.3、读取其他应用创建的媒体文件

应用无权限直接访问其他App的媒体文件，用户通过SAF授权后可读取。

2.4、编辑/保存非自有媒体文件

例如：剪辑系统相册中其他应用创建的视频，需要SAF授权。

2.5、访问云存储中的多媒体文件

支持访问谷歌云、第三方网盘的音视频（系统统一接口）。

2.6、批量选择相册/本地音视频

替代自定义相册，调用系统SAF选择多文件，简化开发。

三、代码场景（批量选择音频）

```java
// 多选音频文件
val intent = Intent(Intent.ACTION_OPEN_DOCUMENT)
intent.putExtra(Intent.EXTRA_ALLOW_MULTIPLE, true) // 开启多选
intent.type = "audio/*"
```

2.16、媒体存储、权限适配与媒体库总结

Android多媒体开发最核心的适配考点，核心要点如下。

1、全版本权限演进：6.0动态权限 → 10分区存储 →13细分媒体权限。

2、分区存储后：放弃File路径，强制使用MediaStore+Uri。

3、MediaStore是系统媒体库唯一入口，MediaScanner负责更新媒体库。

4、公共目录文件卸载不删除，私有目录文件卸载即删。

5、媒体扫描：Android 10+废弃广播，优先用MediaScannerConnection/MediaStore插入。

6、相册显示：必须保存到公共目录+录入MediaStore，私有目录不显示。

7、版本权限：10+强制分区存储、禁用File，12+强化隐私，8/9兼容传统方式。

8、MediaStore查询：按MIME\_TYPE/DURATION筛选，全版本通用。

9、外置SD卡/受限目录：SAF框架是高版本唯一官方解决方案。

## 三、音视频核心基础概念

### 3.1、什么是音视频封装格式与编码格式，二者本质区别？

一、核心定义

1.1、编码格式（Codec）

对原始音视频裸数据（YUV视频、PCM音频）进行压缩/解压缩的算法标准，目的是减小文件体积，是音视频数据的内容核心。

1.2、封装格式（Container）

将编码后的视频流、音频流、字幕流打包在一起的文件格式，目的是统一存储、传输、播放，是音视频数据的容器外壳。

二、本质区别

1、编码 = 压缩数据（处理内容，变小），封装 = 打包数据（处理格式，收纳）。

2、编码决定画质/音质、解码性能，封装决定文件后缀、传输方式、兼容性。

3、一个封装格式可以容纳多种编码（如MP4可装H.264视频+AAC音频）。

4、编码是二进制数据，封装是带格式头、索引、轨道的完整文件。

三、Android项目关联

MediaCodec：处理编码/解码

MediaExtractor：处理解封装（拆包）

MediaMuxer：处理封装（打包）

### 3.2、列举五种常见视频封装容器格式

封装格式 = 文件后缀对应的容器，Android开发/流媒体最常用五种。

MP4：最通用，兼容性拉满，本地播放首选

FLV：体积小、加载快，早期直播/网页视频专用

MKV：支持多音轨/多字幕，开源无版权，全能容器

TS：流式传输专用，直播、HLS协议核心封装

MOV：苹果原生格式，高清视频、剪辑行业常用

补充：AVI（老旧）、WMV（微软）也属于封装格式。

### 3.3、列举五种常见音频编码格式

音频编码 = 音频压缩算法，Android多媒体开发高频使用。

AAC：Android/iOS原生默认音频编码，音质优、体积小

MP3：最普及的有损编码，兼容性极强

FLAC：无损音频编码，音质无损失，体积较大

WAV：PCM裸流封装，无压缩，原生音频采集格式

OPUS：低延迟高音质，直播、语音通话专用编码

补充：Vorbis（OGG）、AMR（通话录音）也为常用编码。

### 3.4、H.264/H.265属于封装还是编码格式？

属于视频编码格式（压缩算法）

一、补充原理

1、H.264（AVC）：目前最主流的视频编码，Android全版本硬解支持。

2、H.265（HEVC）：H.264升级版，同等画质下体积小50%，高版本Android支持硬解。

3、它们必须被装进MP4、MKV、FLV等封装容器中才能播放。

二、Android实战

1、MediaCodec支持video/avc(H.264)、video/hevc(H.265)硬编硬解。

2、所有Android播放器（MediaPlayer/ExoPlayer）默认支持这两种编码。

### 3.5、MP4和FLV的封装结构差异简单说明？

一、封装结构核心差异

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/09-100002424.png)

二、极简总结

MP4：先存数据，后存索引，适合本地存储，不适合直播。

FLV：边传边播，音视频打包成小包，适合实时流媒体。

### 3.6、什么是码率（Bitrate），CBR与VBR码率区别？

一、码率定义

码率 = 单位时间内音视频数据量，单位：kbps（千位每秒）、Mbps，公式：文件大小 = 码率 × 时长，码率直接决定文件体积、画质/音质上限。

二、CBR与VBR核心区别

2.1、CBR（固定码率）

全程数据量恒定，编码速度快

缺点：复杂画面浪费码率，简单画面画质浪费

适用：直播、实时推流（稳定传输）

2.2、VBR（可变码率）

复杂画面用高码率，简单画面用低码率

优点：同等体积下画质最优

适用：本地视频存储、转码、点播

三、Android项目关联

MediaCodec编码时可配置BITRATE\_MODE\_CBR / BITRATE\_MODE\_VBR。

### 3.7、什么是帧率FPS，帧率高低对视频的影响？

一、帧率定义

FPS（Frames Per Second）= 每秒播放的画面数量，视频本质是连续图片，帧率越高，画面越流畅。

二、帧率高低的影响

低帧率（≤15FPS）：画面卡顿、闪烁，观感差

标准帧率（24/30FPS）：电影/短视频通用，流畅且体积小

高帧率（60FPS）：极致流畅，适合游戏、运动视频

超高帧率（120FPS）：高端设备支持，功耗/性能消耗大

三、Android实战

1、录制视频：默认30FPS，60FPS需硬件支持

2、播放高帧率视频：低端机可能出现掉帧、发热、解码延迟

### 3.8、分辨率与码率、画质的关联关系？

一、核心公式

在编码格式不变的前提下：

1、分辨率固定 → 码率越高，画质越好（上限阈值内）

2、码率固定 → 分辨率越高，画质越差（拉伸模糊）

3、画质固定 → 分辨率越高，需要的码率越高

二、实战适配（Android设备分级）

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/10-100002421.png)

三、踩坑点

盲目提高分辨率但码率不足，会出现马赛克、模糊、色块，画质反而下降。

### 3.9、什么是音画同步，音画不同步的常见诱因？

一、音画同步定义

音画同步 = 音频和视频的播放时间戳（PTS）完全一致，Android播放器核心逻辑：以音频时钟为基准，视频追赶音频时间戳渲染。

二、音画不同步的常见诱因（项目高频问题）

2.1、时间戳错误

视频/音频PTS/DTS时间戳错乱、不连续（录制/转码导致）

2.2、解码性能不足

低端机硬解失败、软解卡顿，视频解码慢于音频

2.3、缓冲区差异

音频缓冲区、视频缓冲区大小不一致，播放延迟不同

2.4、渲染延迟

视频渲染（SurfaceView/TextureView）耗时过长

2.5、流媒体网络波动

音视频数据包下载速度不一致，直播场景高发

2.6、封装格式问题

无索引、音视频轨道交错异常

三、Android实战

ExoPlayer/MediaPlayer会自动做音画同步，自定义播放器用AudioTrack时钟做基准。

### 3.10、什么是音视频索引（Index），无索引MP4会出现什么问题？

一、音视频索引定义

索引（Index）是封装文件中记录音视频数据位置、时间戳的元数据，以MP4为例：索引存储在moov box中，记录每帧数据的偏移量、时长。

二、无索引MP4的致命问题（Android播放器必现）

无法拖动进度条：播放器不知道指定时间对应的数据位置

加载极慢：必须下载完整个文件才能播放

无法获取时长：MediaPlayer/ExoPlayer获取视频时长失败

播放异常：黑屏、只有声音无画面、直接报错

无法快进快退：完全丧失交互能力

三、解决方案

用FFmpeg/MP4Parser将moov box移到文件头部（快速启动），或重新生成索引。

### 3.11、什么是转码，转码过程包含哪两个核心步骤？

一、转码定义

转码 = 将一种音视频编码/封装格式，转换为另一种格式，目的：适配设备、减小体积、兼容播放器、修改参数（码率/分辨率）。

二、转码两大核心步骤（不可逆）

2.1、解码（解封装+解码）

第一步：解封装（MediaExtractor）→ 拆分音视频流

第二步：解码（MediaCodec）→ 编码数据 → 原始裸数据（YUV/PCM）

2.2、编码（编码+封装）

第一步：编码（MediaCodec）→ 原始数据 → 新编码格式

第二步：封装（MediaMuxer）→ 新音视频流 → 新封装文件

三、Android项目代码（转码核心流程）

```java
// 1. 解封装：读取源文件
val extractor = MediaExtractor()
extractor.setDataSource("input.mp4")
// 2. 解码：获取原始数据
val decoder = MediaCodec.createDecoderByType("video/avc")
// 3. 编码：压缩为新格式
val encoder = MediaCodec.createEncoderByType("video/hevc")
// 4. 封装：生成新文件
val muxer = MediaMuxer("output.hevc", MediaMuxer.OutputFormat.MUXER_OUTPUT_MPEG_4)
```

### 3.12、无损音频与有损音频编码的区别？

一、核心定义

音频编码的本质是压缩原始PCM音频数据，根据压缩时是否丢失声音数据，分为无损编码和有损编码。

二、核心区别（面试标准答案+实战）

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/11-100002425.png)

三、项目实战

录音保存：普通场景用AAC（有损），专业录音用FLAC（无损）。

系统原生支持：Android全版本支持FLAC、AAC、MP3解码。

### 3.13、WAV格式音频特点，为何体积普遍偏大？

一、WAV格式核心特点

1、微软/IBM开发的基础音频封装格式，Android原生全版本支持。

2、无压缩，直接封装原始PCM音频裸流，不做任何数据压缩。

3、仅包含简单文件头+原始音频数据，无复杂索引/元数据。

4、兼容性拉满，是音频采集、编辑的中间格式。

二、体积偏大的根本原因

WAV存储的是未经过任何压缩的PCM原始音频数据，直接保存了声波的全部采样信息，没有通过编码算法减小体积。

体积计算公式：文件大小(字节) = （采样率 × 位深 × 声道数 × 时长(s)）/ 8

例：44.1kHz、16bit、双声道、1分钟WAV = 44100×16×2×60/8 = 10.5MB，无任何压缩。

三、Android实战

AudioRecord录制的原始音频就是PCM裸流，直接保存为WAV即可播放，是音频开发的基础格式。

### 3.14、什么是采样率，音频常用采样率有哪些？

一、核心定义

采样率（Sample Rate）：将模拟音频信号转换为数字音频信号时，每秒采集的样本数量，单位：Hz（赫兹），采样率越高，还原的声音越接近原始模拟信号，音质越好，采样率越低，声音失真越明显，细节丢失越多。

二、行业标准常用采样率（Android开发固定配置）

44.1kHz：CD音质标准，音乐、短视频最常用。

48kHz：视频、电影、录音棚、Android系统默认录制采样率。

16kHz / 8kHz：语音通话、电话录音（低带宽场景）。

96kHz+：HiFi无损音乐（高端设备支持）。

三、Android项目代码（AudioRecord配置采样率）

```java
// 音频录制：48kHz 采样率（系统推荐）
val sampleRate = 48000
val audioRecord = AudioRecord(
    MediaRecorder.AudioSource.MIC,
    sampleRate, // 采样率
    AudioFormat.CHANNEL_IN_MONO,
    AudioFormat.ENCODING_PCM_16BIT,
    bufferSize
)
```

### 3.15、音频位深（比特深度）含义，16bit和32bit区别？

一、核心定义

音频位深（Bit Depth）：描述每个音频采样点的精度/动态范围，单位：bit，代表声音的音量细节，位深越高，能记录的声音强弱层次越丰富。

二、16bit vs 32bit核心区别

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/12-100002428.png)

三、实战结论

Android 99%的多媒体场景（录音、播放、视频）使用16bit，兼顾音质与体积，32bit仅用于专业音频工具。

### 3.16、单声道、双声道、多声道音频区别？

一、核心定义

声道：独立的音频信号通道，决定声音的空间感/方位感。

二、三者区别

2.1、单声道（Mono，1声道）

1、所有声音混合在一个通道输出。

2、无空间感，体积最小。

3、适用：电话录音、语音播报、老旧音频。

2.2、双声道（Stereo，立体声，2声道）

1、左、右两个独立通道，模拟真实空间方位。

2、手机、耳机、音箱标准配置。

3、适用：音乐、视频、短视频（Android主流）。

2.3、多声道（环绕声，5.1/7.1声道）

1、5.1：前左/前右/中置/后左/后右 + 低音炮。

2、空间沉浸感极强。

3、适用：家庭影院、高清电影，手机极少使用。

三、Android实战

MediaPlayer/ExoPlayer自动适配声道，录制时CHANNEL\_IN\_MONO（单声道）、CHANNEL\_IN\_STEREO（双声道）。

### 3.17、什么是PCM裸流，PCM和AAC的关系？

一、PCM裸流

PCM（脉冲编码调制）：未压缩、无封装、无格式头的原始音频数字信号。

1、是音频采集的最原始数据（AudioRecord直接输出）。

2、无法直接播放，必须封装为WAV或编码为压缩格式。

3、体积大，无法直接用于存储/传输。

二、PCM和AAC的关系

1、PCM是源头：原始音频数据。

2、AAC是编码格式：对PCM进行有损压缩后的格式。

关系：PCM裸流 → AAC编码（压缩）→ 封装为MP4/M4A。

AAC是Android系统默认的音频压缩格式，用于视频、录音、流媒体。

三、Android项目代码（PCM编码为AAC）

```java
// 音频编码器：将PCM裸流编码为AAC
val encoder = MediaCodec.createEncoderByType("audio/mp4a-latm") // AAC格式
val format = MediaFormat.createAudioFormat(
    "audio/mp4a-latm",
    48000,  // 采样率
    2       // 双声道
)
encoder.configure(format, null, null, MediaCodec.CONFIGURE_FLAG_ENCODE)
encoder.start()
// 输入PCM裸流 → 编码器输出AAC压缩数据
```

### 3.18、什么是关键帧I帧、P帧、B帧，各自作用？

一、核心原理

视频编码为了减小体积，会将连续帧分为I/P/B三种帧，是H.264/H.265的核心压缩技术。

2.1、I帧（Intra Frame，关键帧）

独立帧，无需参考任何帧，可单独解码出完整画面。

体积最大，是视频随机访问、拖动播放的基础。

作用：解码起点、修复丢包、快进快退。

2.2、P帧（Predictive Frame，预测帧）

参考前一帧（I/P帧）生成，仅记录与前帧的差异数据.

体积远小于I帧，压缩率高。

作用：减小视频体积，保证流畅解码。

2.3、B帧（Bi-directional Frame，双向预测帧）

参考前后帧生成，记录双向差异数据。

体积最小，压缩率最高

作用：极致压缩体积，缺点是解码延迟高。

二、极简总结

I帧=独立完整画面，P帧=向前抄作业，B帧=前后抄作业。

### 3.19、只有I帧的视频文件有什么优缺点？

只有I帧的视频也叫全帧视频（All-Intra），无P/B帧，纯关键帧序列。

一、优点

解码速度极快：无需参考帧，低端机也能流畅播放。

随机访问能力拉满：任意位置拖动、快进、快退无延迟。

抗网络丢包：直播/流媒体中丢包不影响其他帧，不会花屏。

编辑友好：视频剪辑、拼接无需重新编码。

二、缺点

体积极大：无压缩，同等画质下体积是普通视频的5~10倍。

码率极高：占用大量存储空间/网络带宽。

传输效率低：不适合在线流媒体、短视频传播。

三、实战场景

安防监控、视频剪辑、直播低延迟场景使用，手机短视频/在线视频绝对不会用。

### 3.20、什么是EXIF信息，视频/图片EXIF包含哪些字段？

一、核心定义

EXIF（可交换图像文件格式）：媒体文件中存储的元数据信息，记录文件的拍摄、参数、设备信息，图片/音视频均支持。

二、核心包含字段

2.1、基础媒体信息

分辨率、时长、文件大小、创建时间、修改时间。

2.2、拍摄设备信息

手机型号、厂商、相机参数、GPS定位。

2.3、音视频参数

编码格式、码率、帧率、采样率、声道数。

2.4、自定义信息

拍摄模式、旋转角度、白平衡。

三、实战注意

Android 10+ 分区存储后，获取GPS等隐私EXIF需要额外权限。

### 3.21、Android读取媒体EXIF信息有哪些原生方案？

Android提供两套原生API，分别适配图片和音视频，无需第三方库。

方案一：ExifInterface（专用读取图片EXIF）

用于JPG/PNG图片，读取旋转、设备、GPS信息。

```java
// 读取图片EXIF
val exif = ExifInterface(context.contentResolver.openInputStream(imageUri)!!)
val model = exif.getAttribute(ExifInterface.TAG_MAKE) // 手机型号
val rotation = exif.getAttributeInt(ExifInterface.TAG_ORIENTATION, 0) // 旋转角度
```

方案二：MediaMetadataRetriever（读取音视频/图片EXIF，全能）

Android多媒体开发首选，支持MP4/MP3/FLAC/JPG，读取全量元数据。

```java
// 读取视频EXIF/元数据
val retriever = MediaMetadataRetriever()
retriever.setDataSource(context, videoUri)
// 获取关键信息
val duration = retriever.extractMetadata(MediaMetadataRetriever.METADATA_KEY_DURATION) // 时长
val resolution = retriever.extractMetadata(MediaMetadataRetriever.METADATA_KEY_VIDEO_SIZE) // 分辨率
val codec = retriever.extractMetadata(MediaMetadataRetriever.METADATA_KEY_MIMETYPE) // 编码格式
retriever.release()
```

总结：

1、图片：ExifInterface

2、音视频/通用媒体：MediaMetadataRetriever

### 3.22、什么是多路流，一个MP4能否内嵌多音轨？

一、多路流（多轨道）

多路流：一个封装文件中包含多个独立的音视频/字幕轨道。

视频轨道：1条（主画面）。

音频轨道：多条（国语、粤语、英语、背景音乐）。

字幕轨道：多条（中文字幕、英文字幕）。

二、MP4能否内嵌多音轨？

完全支持，MP4是标准化封装容器，原生支持多音频轨道、多字幕轨道，是最常用的多音轨封装格式。

三、Android实战

1、系统MediaPlayer：支持播放多音轨视频，但不支持切换音轨。

2、ExoPlayer：Android开发主流播放器，完美支持多音轨切换、多字幕切换。

3、录制/合成：MediaMuxer支持将多条音频流封装进MP4。

3.23、音视频核心基础概念总结

基础核心：编码=压缩数据，封装=打包容器，H.264/H.265是编码。

参数关系：码率决定体积画质，帧率决定流畅度，分辨率需匹配码率。

播放关键：索引保证拖动播放，音画同步依赖时间戳对齐。

核心流程：转码 = 解码（拆包解压）+ 编码（压缩打包）。

Android关联：MediaExtractor解封装、MediaCodec编解码、MediaMuxer封装。

音频核心：PCM是原始数据，AAC是压缩编码，WAV体积大因为无压缩，采样率/位深/声道决定音质。

视频帧：I帧独立解码，P/B帧压缩体积，纯I帧解码快但体积爆炸。

EXIF：媒体元数据，用ExifInterface/MediaMetadataRetriever原生读取。

多路流：MP4完美支持多音轨，ExoPlayer可实现音轨切换。

编码分类：无损（FLAC/WAV）保真体积大，有损（AAC/MP3）压缩体积小，是移动端主流。

## 四、流媒体技术与网络播放协议

### 4.1、什么是流媒体，本地文件与流媒体播放本质区别？

一、流媒体定义

流媒体（Streaming Media）是指将音视频数据分割成连续的小数据块，通过网络**边下载、边解析、边播放**的技术，无需等待整个文件下载完成即可播放，是Android在线音视频/直播的核心技术。

二、本地文件vs流媒体播放本质区别

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/13-100002429.png)

三、核心本质总结

本地播放 = 完整文件读取 + 全量解析

流媒体播放 = 网络流式传输 + 分段实时解析

### 4.2、HTTP、HLS、RTMP分别属于哪种流媒体协议？

**一、HTTP（超文本传输协议）**

类型：渐进式下载流媒体协议（非标准实时流媒体协议）

原理：基于HTTP下载完整音视频文件，边下载边播放，不支持动态码率切换

场景：普通在线MP4播放、短视频基础播放

Android：全版本原生支持（MediaPlayer/ExoPlayer直接播放）

**二、HLS（HTTP Live Streaming）**

类型：基于HTTP的自适应码率流媒体协议（ABR）

原理：苹果开发，将视频切分为小分片（.ts/.m3u8），支持多码率自适应切换

场景：移动端点播、直播（最主流）

Android：Android 3.0+ 原生支持，ExoPlayer深度优化

**三、RTMP（Real-Time Messaging Protocol）**

类型：基于TCP的实时流媒体传输协议

原理：Adobe开发，低延迟直播专用，默认端口：1935

场景：低延迟直播推流/拉流

Android：无原生支持，需ExoPlayer集成扩展库（rtmp-extension）

**四、极简记忆**

HTTP：普通下载式播放

HLS：移动端主流直播/点播（自适应）

RTMP：低延迟直播专用

### 4.3、什么是分片MP4（fmp4），适用什么场景？

一、分片MP4（Fragmented MP4，简称fmp4）定义

普通MP4：moov索引（尾部）+ mdat数据，必须下载完整文件才能播放。

fmp4：将MP4文件分割为多个独立的小分片（Fragment），每个分片包含独立的moof(分片头)+mdat(分片数据)，无需等待完整文件、无需全局索引，下载一个分片即可播放。

**二、核心特点**

1、兼容标准MP4解码，无需修改播放器。

2、支持流式实时播放，解决传统MP4不能直播的问题。

3、支持加密、多音轨、自适应码率。

**三、适用场景（Android流媒体核心）**

低延迟HLS（LL-HLS）：替代传统TS分片，降低直播延迟

DASH自适应流媒体：国际标准点播/直播协议

实时视频传输：WebRTC、摄像头实时推流

短视频/直播：抖音、快手底层流媒体格式

**四、Android实战**

ExoPlayer原生完美支持fmp4播放，是当前Android直播的首选格式。

### 4.4、HLS协议m3u8索引文件包含哪些关键信息？

**一、核心定义**

m3u8是纯文本格式的索引文件，HLS协议的核心，指导播放器下载、播放音视频分片。

**二、关键信息（核心标签+含义）**

2.1、基础声明

EXTM3U：文件开头，标识这是HLS协议

EXT-X-VERSION：HLS协议版本

2.2、分片配置

EXT-X-TARGETDURATION：单个分片最大时长（秒）

EXT-X-MEDIA-SEQUENCE：分片起始序号（直播专用）

2.3、加密信息

EXT-X-KEY：分片加密密钥（DRM版权保护）

2.4、分片数据

EXTINF：当前分片时长 + 分片文件路径（.ts/.m4s）

2.5、结束标记

EXT-X-ENDLIST：点播文件结束标记（直播无此标记）

**三、m3u8极简示例**

```apache
EXTM3U
EXT-X-VERSION:3
EXT-X-TARGETDURATION:5
EXTINF:5.0,
video_0.ts
EXTINF:5.0,
video_1.ts
EXT-X-ENDLIST
```

### 4.5、HLS分片大小设置对播放体验有什么影响？

HLS分片大小行业标准：2s~10s，直播推荐1s~2s，点播推荐3s~5s，大小直接决定播放体验。

**一、分片过小（<2s）**

优点：首屏加载快、延迟低、码率切换灵敏

缺点：HTTP请求次数暴增、网络开销大、弱网下更容易卡顿、服务器压力大

**二、分片过大（>10s）**

优点：请求次数少、网络开销小

缺点：首屏加载慢、直播延迟高、弱网抗抖动能力差、码率切换不及时

**三、实战最优配置**

直播场景：1~2s（低延迟优先）

点播场景：3~5s（平衡首开与稳定性）

**四、Android开发关联**

ExoPlayer会根据分片大小自动调整缓冲策略，分片大小直接影响播放器的LoadControl缓冲参数。

### 4.6、网络播放时Http缓存与本地预缓存原理差异？

**一、核心定义（Android ExoPlayer标准实现）**

1.1、Http缓存（磁盘缓存）

原理：将网络下载的完整音视频分片持久化存储到手机磁盘，下次播放同一地址直接读取磁盘，不再请求网络。

实现：CacheDataSourceFactory + SimpleCache

特点：持久化、跨会话复用、节省流量

1.2、本地预缓存（内存缓冲）

原理：播放前提前将几秒的音视频数据加载到内存Buffer中，平滑网络波动，避免播放卡顿。

实现：ExoPlayer LoadControl内存缓冲机制

特点：临时存储、仅当前播放有效、抗网络抖动

**二、原理差异**

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/14-100002426.png)

**三、项目代码（ExoPlayer配置Http缓存）**

```java
// 配置磁盘缓存（Http缓存）
val cache = SimpleCache(context.cacheDir, LeastRecentlyUsedCacheEvictor(512 * 1024 * 1024)) // 512M缓存
val dataSourceFactory = CacheDataSource.Factory()
    .setCache(cache)
    .setUpstreamDataSourceFactory(DefaultHttpDataSource.Factory())
// 创建播放器
val exoPlayer = ExoPlayer.Builder(context)
    .setMediaSourceFactory(DefaultMediaSourceFactory(dataSourceFactory))
    .build()
```

### 4.7、预加载缓冲buffer的作用，缓冲过大过小分别有什么问题？

**一、预加载缓冲buffer的核心作用**

预加载缓冲是播放器的抗卡顿核心机制：

1、提前加载网络数据到内存缓冲区，避免网络抖动、卡顿。

2、保证音视频解码、渲染的数据连续性。

3、实现音画同步、流畅播放。

**二、缓冲过大的问题**

1、首屏播放延迟高（用户等待时间长）

2、内存占用飙升，低端机出现OOM

3、进度条拖动、切换卡顿，响应慢

4、浪费带宽与内存资源

**三、缓冲过小的问题**

1、抗网络抖动能力极差，弱网下频繁卡顿、加载

2、音视频解码数据中断，出现黑屏、无声

3、播放流畅度完全依赖实时网络质量

**四、Android实战配置（ExoPlayer缓冲参数）**

```java
// 自定义缓冲大小（默认：最小600ms，最大5s，播放缓冲250ms）
val loadControl = DefaultLoadControl.Builder()
    .setBufferDurationsMs(
        250,   // 最小缓冲：播放需要的最小数据
        5000,  // 最大缓冲：预加载最大数据
        250,   // 播放缓冲：开始播放需要的缓冲
        500    // 重试缓冲：卡顿后重新加载的缓冲
    ).build()
// 绑定到播放器
val exoPlayer = ExoPlayer.Builder(context).setLoadControl(loadControl).build()
```

4.8、流媒体技术与网络播放协议总结

流媒体核心：边下载边播放，与本地播放的本质是数据获取+解析方式不同。

协议分类：HTTP=渐进式、HLS=移动端主流、RTMP=低延迟直播。

fmp4：分片MP4，解决传统MP4无法流式播放的问题，是直播标配。

HLS关键：m3u8是索引，分片大小决定首开/延迟/卡顿，2-5s最优。

缓存机制：Http磁盘缓存=省流量复用，内存预缓存=抗卡顿。

缓冲buffer：平衡首开延迟与播放流畅度，过大/过小都会影响体验。

## 五、音视频播放、处理与异常问题

### 5.1、Android中如何区分本地视频、网络在线视频、加密视频？

**一、区分本地视频 / 网络视频（核心：URI协议头+路径特征）**

通过视频数据源的Scheme（协议类型）、路径前缀判断，是最直接的方式。

1.1、本地视频

特征：file:// 开头（文件路径）、content://media/开头（MediaStore Uri）、绝对路径：/storage/emulated/0/

1.2、网络在线视频

特征：http:// / https:// / rtmp:// / rtsp:// 开头

**二、区分加密视频（核心：DRM标识+播放校验+文件特征）**

DRM加密视频：携带Widevine/PlayReady加密信息，MediaDrm可检测到加密方案UUID。

私有加密视频：文件头被篡改、无法正常解封装、播放器报解密错误

HLS加密视频：m3u8索引包含EXT-X-KEY加密标签

**三、项目实战代码（三合一判断）**

```kotlin
fun judgeVideoType(uri: Uri): String {
    return when (uri.scheme) {
        "file", "content" -> {
            // 进一步判断是否加密：尝试解封装
            val retriever = MediaMetadataRetriever()
            try {
                retriever.setDataSource(context, uri)
                retriever.extractMetadata(METADATA_KEY_DURATION)
                "本地普通视频"
            } catch (e: Exception) {
                "本地加密视频"
            } finally {
                retriever.release()
            }
        }
        "http", "https" -> {
            // 判断HLS是否加密
            if (uri.toString().endsWith("m3u8")) {
                "网络HLS视频(可能加密)"
            } else {
                "网络普通视频"
            }
        }
        "rtmp" -> "网络RTMP直播流"
        else -> "未知类型"
    }
}
```

### 5.2、系统相册缩略图生成原理是什么？

**一、核心原理**

系统相册缩略图由**MediaScanner + MediaStore + 系统缩略图引擎**联合生成，是多媒体文件的微型预览图。

1.1、触发时机：媒体扫描时（文件新增/开机/挂载存储）

1.2、生成规则

1、提取视频第一关键帧(I帧) / 图片压缩采样

2、生成固定尺寸缩略图（96×96、128×128等）

1.3、存储机制

1、缩略图数据存入MediaStore.Images.Thumbnails/Video.Thumbnails数据库

2、缓存到系统目录：

```swift
/storage/emulated/0/Android/data/com.android.providers.media/
```

**二、Android原生生成代码（开发者复用）**

```java
// 1. 生成视频缩略图（系统API）
val bitmap = ThumbnailUtils.createVideoThumbnail(
    videoPath,
    MediaStore.Video.Thumbnails.MINI_KIND // 缩略图规格
)
// 2. 生成图片缩略图
val imageBitmap = ThumbnailUtils.extractThumbnail(
    BitmapFactory.decodeFile(imagePath), 200, 200
)
```

### 5.3、多音轨视频切换音轨的实现原理？

**一、核心原理**

多音轨切换的本质是：播放器动态选择音频轨道（Track），切换解码数据源

1、封装文件（MP4/MKV）包含多个独立音频轨道（国语/英语/粤语）

2、MediaExtractor遍历所有轨道，筛选出音频轨道

3、切换时：释放旧音频解码器 → 选中新音频轨道 → 初始化新解码器 → 同步时间戳

**二、Android实战（ExoPlayer标准实现，项目主流）**

```java
// 1. 获取所有音轨
val tracks = exoPlayer.currentTracks
val audioTrackGroups = tracks.groups.filter { it.type == C.TRACK_TYPE_AUDIO }

// 2. 切换指定音轨（选中第2条音轨）
val trackSelectionParams = TrackSelectionParameters.Builder()
    .setTrackTypeDisabled(C.TRACK_TYPE_AUDIO, false)
    .build()
exoPlayer.trackSelectionParameters = trackSelectionParams

// 3. 强制切换轨道
exoPlayer.setTrackSelectionParameters(
    exoPlayer.trackSelectionParameters.buildUpon()
        .setOverrideForType(
            TrackSelectionOverride(audioTrackGroups[0], 1) // 切换索引为1的音轨
        ).build()
)
```

原生MediaPlayer不支持音轨切换，项目必须用ExoPlayer。

### 5.4、字幕分为内嵌字幕和外挂字幕，二者区别？

![图片](assets/52-lingjichujinjie-android-yinshipin-duomeitixito/15-100002427.png)

极简总结：

内嵌：文件一体，硬字幕永久显示，软内嵌可开关。

外挂：独立文件，按需加载，灵活修改。

### 5.5、Android原生播放器默认支持哪些字幕格式？

**一、系统原生MediaPlayer支持格式（极少）**

1、WebVTT（.vtt）：Android官方标准字幕格式

2、内置的CEA-608 closed captions：电视隐藏字幕

**二、ExoPlayer（行业标准播放器）扩展支持**

1、SRT（最常用）、ASS/SSA（特效字幕）、TTML、DFXP

2、项目中几乎不会用原生MediaPlayer，均采用ExoPlayer兼容全格式字幕

### 5.6、什么是硬封装、软封装？

**一、核心定义**

封装：将音视频流打包成MP4/FLV/TS文件的过程，分为硬件封装和软件封装。

1.1、软封装（Software Muxing）

纯CPU运算实现封装逻辑（FFmpeg、系统MediaMuxer）

通用、兼容性拉满，不依赖硬件

缺点：CPU占用高，大文件/高分辨率效率低

1.2、硬封装（Hardware Muxing）

依赖硬件编码器/芯片加速封装，由GPU/Codec芯片处理

速度极快、低功耗、低CPU占用

缺点：依赖硬件，格式支持有限

**二、Android实战**

1、系统API MediaMuxer：默认软封装

2、高端芯片（骁龙/麒麟）：支持硬封装，配合MediaCodec硬编使用

### 5.7、媒体文件损坏会造成哪些播放异常？

媒体文件损坏**（头丢失、帧残缺、索引损坏、数据截断）**会触发全场景播放异常。

1、无法获取时长、分辨率，进度条异常

2、只有声音无画面 / 只有画面无声音

3、播放黑屏、绿屏、花屏、马赛克

4、拖动进度条失效、快进卡顿闪退

5、播放器直接报错（-1002/-1004/解析失败）

6、音画严重不同步、频繁卡顿

7、文件无法打开、提示格式无效

### 5.8、如何快速判断一个视频文件是损坏还是播放器兼容问题？

五步快速排查法（开发/测试标准流程）

**步骤一：交叉播放验证**

用系统相册播放器、VLC播放器、第三方播放器打开。

1、全部不能播放 → 文件损坏

2、仅你的App不能播放 → 播放器兼容问题

**步骤二：查看文件特征**

文件大小为0、尾部截断、无索引 → 损坏

**步骤三：日志分析**

Android Logcat查看错误：

MediaExtractor failed、Parse error → 文件损坏

Codec not found、Unsupported format → 兼容问题

**步骤四：工具检测**

用FFmpeg命令检测文件完整性：

```nginx
ffmpeg -v error -i test.mp4 -f null -
```

**步骤五：播放其他正常视频**

你的播放器能播放其他视频 → 排除播放器问题

### 5.9、多媒体开发中OOM异常高发场景有哪些？

**一、OOM（内存溢出）是多媒体开发最高发异常，核心原因：大分辨率图像、YUV裸数据、连续解码：**

大图/缩略图处理：直接加载4K原图、批量生成缩略图未回收Bitmap。

视频解码裸数据缓存：YUV视频帧、RGB渲染数据未及时释放，内存堆积。

连续播放/循环播放：未释放MediaPlayer/ExoPlayer、解码器复用失败。

音频PCM数据处理：大段PCM裸流加载到内存，未分块处理。

自定义渲染泄漏：Surface/TextureView、OpenGL资源未释放。

游标/流未关闭：MediaStore查询Cursor、文件输入流未关闭。

**二、防OOM核心代码**

```go
// 1. Bitmap主动回收
bitmap?.recycle()
// 2. 播放器及时释放
exoPlayer.release()
// 3. 关闭流/游标
cursor.close()
inputStream.close()
```

5.10、音视频播放、处理与异常问题总结

1、视频类型通过URI协议+解封装异常区分，加密视频依赖MediaDrm检测

2、相册缩略图=系统扫描+I帧提取+MediaStore存储

3、多音轨/字幕：原生MediaPlayer不支持，ExoPlayer是行业标准

4、媒体损坏=全播放器失效，兼容问题=仅你的App失效

5、多媒体OOM核心诱因：Bitmap未回收、解码裸数据堆积、资源未释放

## 六、数字版权管理（DRM）

### 6.1、什么是DRM数字版权，Android原生DRM相关API？

**一、DRM 核心定义**

DRM（Digital Rights Management，数字版权管理）：对音视频进行加密保护，防止盗版、录屏、非法传播，只有授权设备才能解密播放，Android主流DRM方案：Widevine（谷歌，全球通用）、PlayReady（微软）。

**二、DRM工作原理**

视频服务商加密视频 → 播放器请求许可证 → 授权服务器下发密钥 → 硬件解密播放

**三、Android原生DRM核心API（android.media包下）**

3.1、MediaDrm

核心类，管理DRM会话、获取加密方案、请求许可证

3.2、CryptoConfig

解密配置类，将DRM密钥绑定到MediaCodec解码器

3.3、MediaCrypto

解密工具，配合硬件解码器完成音视频解密

3.4、DrmSession

封装DRM会话，ExoPlayer底层依赖

**四、项目实战代码（DRM初始化核心片段）**

```java
// 1. 创建MediaDrm实例（Widevine UUID）
val widevineUuid = UUID(-0x3061387065701006L, -0x61672E766F6964L)
val mediaDrm = MediaDrm(widevineUuid)
// 2. 创建解密会话
val sessionId = mediaDrm.openSession()
// 3. 绑定解码器（硬解+DRM解密）
val crypto = MediaCrypto(widevineUuid, sessionId)
mediaCodec.configure(format, surface, crypto, 0)
```

**四、Android DRM分级**

Widevine L1：最高安全级，硬件解密，支持1080P/4K（旗舰机）

Widevine L3：软件解密，仅支持480P（低端机/模拟器）

**五、DRM总结**

1、DRM是视频加密版权保护，Android核心方案Widevine

2、原生API：MediaDrm+MediaCrypto+CryptoConfig

3、必须配合硬件解码器实现安全解密播放

七、Android多媒体系统基础总结

本文全面、系统地梳理了Android多媒体开发的全维度核心知识，层层递进完成了从底层原理到上层实战、从基础概念到问题落地的完整拆解，首先深入剖析了**Android多媒体分层架构、MediaServer核心进程、Binder跨进程通信、底层开源依赖及厂商定制改造**等底层核心原理，厘清了系统多媒体的运行根基，其次针对Android各版本迭代带来的**存储权限、分区存储、媒体权限细分**等关键变更，详解了**MediaStore媒体库、媒体扫描机制、Uri与文件访问、SD卡及SAF框架适配**等实战必备技能，解决了多版本兼容适配的核心痛点，同时，完整科普了**音视频封装编码、码率帧率、分辨率、音画同步、I/P/B帧、采样位深、PCM裸流**等专业基础概念，补齐了音视频开发的专业理论短板，此外，聚焦流媒体核心技术，解析了**HLS、RTMP、HTTP**等主流协议、分片媒体格式及缓冲预加载机制，覆盖网络播放核心逻辑，最后结合实战场景，梳理了**音视频播放区分、音轨字幕处理、文件损坏排查、OOM异常解决、DRM数字版权保护**等高频问题与解决方案，全文兼顾理论深度与实战实用性，覆盖入门、进阶、面试、排错全场景，完整填补了Android多媒体开发的知识盲区，能够有效帮助开发者建立系统化的技术认知，高效解决项目开发中的各类多媒体适配与异常问题，同时全面掌握行业核心面试考点。
