原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247484968&idx=1&sn=96afcd156fefffeb42b8cb185672668a&chksm=fb64dec6cc1357d0c07afe39d2e34265eebd90fa5633072909da5f799e83c6752bdd1e8034e5

# Android源码通关录18：Permission、AppOps 与 SELinux——录音被拒

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-18 11:35

![封面图](Android源码通关录18：Permission、AppOps_与_SELinux——录音被拒_img_06.jpg)

用户已经点了「允许使用麦克风」，录音接口也开始工作，读出来的却全是零。另一次，应用试着打开音频设备文件，得到 Permission denied。它们都像权限问题，排查入口却差得很远。

先看请求停在哪里。运行时 Permission 管应用获准使用的能力，AppOps 管具体操作及其使用状态。SELinux 则在进程通信、文件和设备访问等位置约束系统中的主体。一次录音可以同时受到这些机制影响。每处检查使用的身份、对象和返回方式各有来源。

这一章用一个前台录音小程序反复对照。先不授予权限，再授予，随后只改变 AppOps，最后检查一次应用直接打开设备文件的结果。

![手机上的麦克风授权与桌面上的麦克风](Android源码通关录18：Permission、AppOps_与_SELinux——录音被拒_img_01.jpg)

## 18.1 用一次录音，分清三种授权对象

| 机制 | 这次主要回答什么 | 识别对象的依据 |
| --- | --- | --- |
| Permission | 当前应用在指定用户下是否获准录音？ | 包、UID、用户及权限状态 |
| AppOps | 本次录音操作是否允许，何时开始、结束？ | UID、包名、操作码和归因信息 |
| SELinux | 当前进程域能否向目标通信或访问目标对象？ | 源域、目标类型、对象类别和操作权限 |

理解入口时，可以把 Permission 看作应用获准使用的能力，把 AppOps 看作具体操作的检查与记账。源码中它们会在数据交付处协作。申请 Permission 会涉及单独的授权界面；AppOps 的动态状态也会受前后台、隐私控制及系统策略影响。SELinux 的检查位置覆盖整个调用过程，应用发出的 Binder 事务在到达服务之前就可能受到它约束。

### 把三种机制放回 Android 软件栈

![应用授权、音频服务和内核 SELinux 检查的整体架构](Android源码通关录18：Permission、AppOps_与_SELinux——录音被拒_img_02.png)

图的左侧是授权和录音控制，右侧是权限状态与操作检查。普通应用的 Java AudioRecord 经 JNI 和 Native 客户端向 audioserver 发起 Binder 请求，AudioFlinger 与 AudioPolicyService 协作准备音轨、检查身份并启动输入。PermissionChecker 和 AppOps 的服务位于 system_server。

下面的 HAL 和 Driver 属于音频资源链。采用 ALSA 后端时，HAL 或其后端使用音频设备节点。SELinux 分别约束应用到音频服务的 Binder 通信，以及 HAL 进程访问设备的行为。图中两条路径的主体不同，后面用身份示意图展开。

## 18.2 写一个能看见失败位置的前台实验

Android Studio 新建 Java 的 Empty Views Activity，包名设为 com.example.permissiontrace，Min SDK 设为 29。Manifest 的 <manifest> 下加入下面一行，保留模板生成的启动 Activity。

```
<uses-permission android:name="android.permission.RECORD_AUDIO" />
```

先把 18.9 的完整代码复制到 MainActivity.java，运行安装到模拟器或测试机。实验期间保持 Activity 可见。示例只统计三秒内的 PCM 样本数和峰值，采样留在内存中。三个按钮依次用于申请权限、尝试录音，以及在存在相应节点时尝试只读打开设备文件。先点「尝试录音」观察未授权分支，再点「申请录音权限」并选择允许。

完整代码见文末 18.9，也保存在 MainActivity.java。下面先认识按钮路径，后面的源码沿同一对象展开。

```
// MainActivity 的权限按钮。REQUEST_AUDIO 为本例定义的请求码。
requestPermissions(new String[]{Manifest.permission.RECORD_AUDIO}, REQUEST_AUDIO);

// 录音按钮在工作线程创建 AudioRecord。
recorder = new AudioRecord.Builder()
        .setAudioSource(MediaRecorder.AudioSource.MIC)
        .setAudioFormat(new AudioFormat.Builder()
                .setSampleRate(16000)
                .setChannelMask(AudioFormat.CHANNEL_IN_MONO)
                .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
                .build())
        .setBufferSizeInBytes(bufferBytes)
        .build();
recorder.startRecording();
```

**申请权限和开始录音是两次独立动作。** 权限回调只报告用户选择。真正录音时，服务还要使用当时的授权与策略状态。Builder 创建失败可能抛出 UnsupportedOperationException，调用失败还可能表现为状态没有进入 recording 或 read 返回负数。示例把这些信号分别打印出来。

打开终端 A 持续查看应用日志。在终端 B 先记录设备版本，后面的命令也放在终端 B 执行。

```
# 终端 A
adb logcat -s 'PermissionTrace:I' '*:S'
```

```
# 终端 B
adb shell getprop ro.build.fingerprint
adb shell uname -r
adb shell getenforce
```

先看 permissionResult、beforeBuild、afterBuild、recordingState、samples 和 silenced。这些字段分别对应授权、创建、启动和数据交付。权限结果中，0 是 PERMISSION_GRANTED，-1 是 PERMISSION_DENIED；录音状态中，RECORDSTATE_RECORDING 为 3，RECORDSTATE_STOPPED 为 1。代码按常量判断，日志显示对应数值。afterBuild state=1 则是另一组初始化状态中的 STATE_INITIALIZED，要与 recordingState=1 分开读。模拟器还要在自身设置与宿主系统中允许麦克风输入；即使框架全部放行，虚拟输入源也可能提供静音。

## 18.3 沿总时序找到检查发生的位置

![从申请权限到创建录音、开始数据交付和停止归因的完整时序](Android源码通关录18：Permission、AppOps_与_SELinux——录音被拒_img_03.png)

上半段先完成授权界面与结果回调，再进入录音创建。创建阶段会校验请求身份、权限和参数。启动阶段再次检查录音操作，并登记开始使用。图中的「软拒绝」可以继续进入音轨静音路径，「硬拒绝」则在对应检查处返回失败。

音频输入和缓冲区细节在第十四章继续查阅。这一章追踪的终点是授权决定怎样影响请求与数据，以及 stop、release 如何结束这次使用。ALSA 是 Linux 的音频子系统。这一部分展示一种源码可查的后端，实际设备使用哪个 HAL 和 Driver 需按设备确认。

## 18.4 用户点「允许」以后，系统改了什么？

### 从 requestPermissions 进入 PermissionController

Activity 发起权限申请时，先做参数和当前请求状态检查。本文本地基线的普通可请求分支构造授权 Intent，再通过 Activity 结果机制启动授权界面。下面是 Activity.requestPermissions(...) 的后续摘录。

```
final PackageManager packageManager = context.getPackageManager();
final Intent intent = packageManager.buildRequestPermissionsIntent(permissions);
startActivityForResult(REQUEST_PERMISSIONS_WHO_PREFIX, intent, requestCode, null);
mHasCurrentPermissionsRequest = true;
```

**这时启动的是授权交互。** PermissionController 根据权限组、用户选择、target SDK 和当前状态处理请求。正常交互结束后，结果通过 Activity 的回调回到应用主线程。本例记录 onRequestPermissionsResult()，随后仍由用户点录音按钮开始采集。已有授权、不可请求等分支可以提前返回结果，看到回调并不代表一定展示过弹窗。

PermissionController 发起系统授权操作后，权限服务校验调用者能否管理权限，再更新对应应用、用户和权限的状态。本文基线中的实现包含 PermissionService.kt 与 AppIdPermissionPolicy.kt，与旧版全部集中在 Java PermissionManagerServiceImpl 的文章在目录上有所区别。

Activity.java · requestPermissions 第 5905 行

### 先分清声明和授予

Manifest 中的 uses-permission 声明应用准备使用的权限。是否授予还要看权限的保护级别及系统规则。常见的 normal 权限通常在安装阶段授予，dangerous 权限按运行时授权规则处理，signature 权限关联签名等条件；privileged 等标志还有对应的安装与允许列表要求。本例的 RECORD_AUDIO 属于 dangerous 权限。

API 上的 @RequiresPermission 帮助工具和开发者识别调用契约，真正的访问仍需在运行时校验。用户授予后再撤销、一次性授权结束或进程状态变化，都可能让后一次请求遇到不同条件。

### checkSelfPermission 只能回答当前的 Permission 状态

本例在 build 前执行：

```
int permission = checkSelfPermission(Manifest.permission.RECORD_AUDIO);
Log.i(TAG, "beforeBuild permission=" + permission
        + " uid=" + Process.myUid() + " pid=" + Process.myPid());
```

**这个结果可以帮助解释失败，服务端还会做自己的检查。** 如果只信应用自己上报「已经有权限」，任何绕开这行代码的客户端都可能继续请求。服务应依据可信身份查询权限，应用的预检查用于界面和错误处理。

普通应用获得 RECORD_AUDIO 后，它的 Linux UID 和 SELinux 域仍依创建进程时的身份规则确定。授权改变的是应用权限状态。应用不会因此获得直接打开所有音频设备的能力。

## 18.5 应用身份怎样跟着 AudioRecord 到达服务？

### Java 对象的归因信息在哪里形成？

AudioRecord 构造时从 Context 或当前进程建立 AttributionSource。它携带 UID、包名、可选的 attribution tag、token，以及可能存在的下一段归因链。下面摘取 Java AudioRecord 构造阶段的两处连续处理，参数准备仍在同一个方法中。

```
AttributionSource attributionSource = (context != null)
        ? context.getAttributionSource() : AttributionSource.myAttributionSource();
```

```
try (ScopedParcelState attributionSourceState = attributionSource.asScopedParcelState()) {
    int initResult = native_setup(new WeakReference<AudioRecord>(this), mAudioAttributes,
            sampleRate, mChannelMasks, mAudioFormat,
            mNativeBufferSizeInBytes, session, attributionSourceState.getParcel(),
            0 /*nativeRecordInJavaObj*/, maxSharedAudioHistoryMs, mHalInputFlags);
    // 按 initResult 更新初始化结果，后续分支省略
}
```

**归因信息在这里被转换成 Native 可读取的 Parcel。** JNI 从中还原 AttributionSourceState，创建 Native AudioRecord。在初始化成功后，JNI 通过 setFieldSp() 把 Native 对象关联到 Java 对象的 mNativeAudioRecordHandle 字段。JNI 中的 nativeRecorderInJavaObj 缓存对应的 jfieldID。后面的 start、stop 使用 getAudioRecord() 取得同一份关联。release 时清理 Native 引用与回调数据。

Native AudioRecord 的初始化路径调用 AudioFlinger 的 createRecord()。Binder 把请求交给 audioserver 的接收线程。进入 JNI 仍由发起线程执行；跨进程的交接发生在 Binder 通道。本例的录音按钮主动把操作安排到了工作线程。

AudioRecord JNI · 对象关联与 start

### AudioFlinger 怎样校验归因，防止拿别人的 UID 来请求？

AudioFlinger 收到请求后先取得 Binder 调用身份，再处理调用方传来的归因信息。本文的普通应用路径进入 validateAttributionFromContextOrTrustedCaller() 的非受信调用者分支。

```
return ValidatedAttributionSourceState::createFromBinderContext(std::move(attr), provider);
```

在 createFromBinderContext() 里，普通应用传入的 PID 与 UID 被真实 Binder 调用方覆盖。

```
attr.pid = ::android::IPCThreadState::self()->getCallingPid();
attr.uid = ::android::IPCThreadState::self()->getCallingUid();
return createFromTrustedUidNoPackage(std::move(attr), provider);
```

随后 createFromTrustedUidNoPackage() 在包名存在的分支调用 provider.validateUidPackagePair(attr.uid, attr.packageName.value())，确认包和 UID 的对应关系。

**客户端填写的身份需要与 Binder 上下文和包归属相互核对。** 对音频服务、system_server 等受信调用者，系统允许它们按约定代其他应用请求。对于本例普通应用，校验必须依据真实 Binder 调用方。通过检查的 adjAttributionSource 随后交给 AudioSystem::getInputForAttr()，并用于后续音频客户端的归因记录。

这解释了为什么服务代理场景里会同时出现两套身份。一个是正在执行系统调用的进程凭据，另一个是这次数据使用应归因到哪个应用。两者都要追踪。

![应用归因 UID 与 HAL 进程 SELinux 域在同一次录音中的对应关系](Android源码通关录18：Permission、AppOps_与_SELinux——录音被拒_img_04.png)

## 18.6 Permission 通过后，AppOps 还怎样改变结果？

### 创建输入与启动输入各查一次什么？

AudioFlinger 经 AudioSystem 调到 AudioPolicyService 的 getInputForAttr()，由策略决定可用输入、配置和 portId。本文普通默认设备的 MIC 分支在 checkPermissionForInput() 里检查 RECORD_AUDIO。虚拟设备等分支的实现另有差异。

```
// AudioPolicyClient::checkPermissionForInput()，普通设备的后续分支。
if (isRecordOpRequired(legacySource)) {
    permRes = check_perm(RECORD_AUDIO, attrSource.uid);
    PROPAGATE_FALSEY(permRes);
}
return true;
```

这一版的 check_perm() 通过 NativePermissionController 检查授权映射。system_server 的 AudioServerPermissionProvider 推送 UID、包与相关权限状态，创建阶段可以在 Native 侧查询。运行时授权会变，映射也有更新路径。后面启动输入的数据交付检查，则会通过 PermissionChecker 的 Binder 服务完成。

成功创建输入以后，服务按 portId 记录 AudioRecordClient，保存已校验的归因信息、source 等数据。这个 portId 让下一阶段找到同一次录音。它和 Linux fd、应用 UID 分属不同的标识空间。

应用 startRecording() 经 JNI 调用 Native AudioRecord 的 start()，再通过 IAudioRecord.start() 到 AudioFlinger 的 RecordTrack。RecordThread 启动外部音轨时调用 AudioSystem::startInput(portId)。AudioPolicyService 在 startInput() 中按 portId 取回客户端，调用：

```
const auto permitted = startRecording(client->attributionSource, client->virtualDeviceId,
        String16(msg.str().c_str()), client->attributes.source);
```

**这里使用的是创建阶段保存的客户端归因信息。**startRecording() 位于 ServiceUtilities.cpp，内部用 Native PermissionChecker 先做 preflight，符合条件时再开始数据交付检查。Native PermissionChecker 经 IPermissionChecker 进入 system_server 的 PermissionCheckerService。Permission 与 AppOps 在这里合在一次使用检查中，结果再交回音频服务。

AudioPolicyInterfaceImpl.cpp · startInput 第 960 行

### 从 AppOps mode 到硬拒绝或软拒绝

PermissionCheckerService 的运行时权限路径先检查权限和归因链，再调用 performOpTransaction() 处理对应的 AppOp。对于普通 MIC，关联的操作是 RECORD_AUDIO。连续使用会走 start 系列的操作接口，结束时与 finish 配对；一次性使用则有 note 等不同语义。

PermissionManagerService.java 内部 PermissionCheckerService 的 checkRuntimePermission() 在得到操作结果后，有下面的分支。

```
switch (opMode) {
    case AppOpsManager.MODE_ERRORED: {
        // 个别权限的诊断日志省略
        return PermissionChecker.PERMISSION_HARD_DENIED;
    }
    case AppOpsManager.MODE_IGNORED: {
        return PermissionChecker.PERMISSION_SOFT_DENIED;
    }
}
```

**mode 的含义还要看具体服务怎样消费。**MODE_FOREGROUND 表示操作受 UID 状态等条件约束，服务会根据当时状态求出有效模式。PermissionChecker 还要验证包与 UID、可信归因链等条件；单独读取一个 mode 无法推导本次 API 的全部结果。

回到 AudioPolicyService 的 startInput()。这是它消费 permitted 的两个后续分支。

```
if (permitted == PERMISSION_HARD_DENIED) {
    // 错误日志省略
    return binderStatusFromStatusT(PERMISSION_DENIED);
}
```

```
if (permitted == PERMISSION_GRANTED) {
    setAppState_l(client, APP_STATE_TOP);
} else {
    setAppState_l(client, APP_STATE_IDLE);
}
client->active = true;
```

**软拒绝会进入受限制的音频客户端状态，后续可以向该音轨交付静音。** 因而 AudioRecord.read() 返回正的采样数，也可能读到全零。运行期间，AppOps、应用状态和传感器隐私的变化还会触发策略更新。本例注册 AudioRecordingCallback 记录客户端静音状态，结束时解除注册。

Java AudioRecord.startRecording() 只有在 native_start() 返回 SUCCESS 时才把状态改为 RECORDSTATE_RECORDING。它对初始化状态有异常检查，Native 启动失败时也可能保留未录音状态。因此本例在调用之后打印 getRecordingState()，再决定是否进入 read 循环。

PermissionCheckerService · checkRuntimePermission 第 1249 行

### stop 和 release 怎样结束使用？

普通停止路径从 Java stop 经 JNI、Native IAudioRecord 返回服务端，音轨停止时调用 AudioSystem::stopInput()。AudioPolicyService 停止相应输入，并在活跃客户端的收尾中调用 finishRecording()，经 PermissionChecker 结束数据交付。release 再归还关联对象和音轨资源。创建、启动或停止失败时，同样要按当前状态清理。

本例退出页面时先置停止标志，工作线程随后结束非阻塞 read 循环，并在 finally 中注销回调、stop、release。采样和释放在同一个工作线程完成。若应用进程退出，服务还会通过 Binder 对象等生命周期清理客户端。

## 18.7 SELinux 在哪些位置检查，怎样读一条 AVC？

VFS 是 Linux 文件系统的公共入口，DAC 根据属主、用户组和文件模式等判断访问。LSM 是内核提供的安全检查接口，SELinux 实现其中一组检查。文件访问会经过这些公共入口和权限检查，下面分别从 Binder 与文件打开两个入口看。

### Binder 通信也要经过 Kernel 检查

Android 权限服务处理请求之前，Binder Driver 已经根据事务和对象执行了自己的校验。本文对照的 Kernel binder.c 在事务处理路径调用 security_binder_transaction()。SELinux 实现根据调用方与目标进程的安全上下文检查 binder call 等权限。

```
/* selinux_binder_transaction() 的普通调用检查。 */
return avc_has_perm(fromsid, tosid,
                   SECCLASS_BINDER, BINDER__CALL, NULL);
```

**这里的 source 和 target 来自 Kernel 的安全凭据。** Binder 对象传递和 fd 传递还有独立 hook。用户态 servicemanager 对服务查找也有相应的 SELinux 检查。应用能查到服务、能建立 Binder 通信以及业务是否获准录音，是各自有检查位置的事实。

Kernel · SELinux Binder 检查第 2044 行

### HAL 打开设备时，Kernel 看谁的凭据？

采用 ALSA 音频后端时，服务把输入流交给 HAL 或其设备代理。参考实现中，StreamAlsa 经 openDeviceProxies() 准备设备代理，采集通过 proxy_read_with_retries() 读取。代理位于 system/media 的 alsa_utils，继续经 tinyalsa 打开 /dev/snd/pcmC…D…c 并使用相关 ioctl。VFS 在路径遍历、inode 权限与文件打开等阶段执行 DAC 和 LSM 检查，通过后才有机会进入设备驱动的 open 或后续操作。ALSA 的捕获节点对应 snd_pcm_capture_open()，进入 snd_pcm_open(..., SNDRV_PCM_STREAM_CAPTURE)。后续才是该声卡的打开、配置和采集流程。

```
/* fs/open.c，do_dentry_open() 的部分控制流。 */
error = security_file_open(f);
if (error)
    goto cleanup_all;
/* 随后才调用设备所提供的 open 等处理。 */
```

**这次访问的 SELinux 主体是执行 open 的 HAL 或后端进程。** 应用自己的 RECORD_AUDIO 授权通过，仍无法替 HAL 域取得缺少的设备访问许可。反过来，HAL 具备设备权限，也无法替应用满足业务层的录音授权。

本文 policy 基线的 hal_audio.te 中有对音频 HAL server 域的音频设备访问规则。

```
allow hal_audio_server audio_device:dir r_dir_perms;
allow hal_audio_server audio_device:chr_file rw_file_perms;
```

hal_audio_server 是策略属性，具体进程域由实现与构建配置决定；audio_device 是设备对象类型。宏要结合定义展开。file_contexts 把 /dev/snd(/.*)? 对应到 audio_device；实际标注用 ls -Z 查。应用域与 HAL 域的允许关系可以分别审阅。

本例选择 ALSA 参考实现说明设备终点。模拟器或具体产品也可使用虚拟音频、其他 HAL 实现或不同驱动。仅凭接口名无法确定当前镜像的硬件路径。

音频 HAL 的 SELinux 访问规则

### 用字段拆开一条拒绝记录

下面是教学格式示例，尖括号内容要换成同一次失败实际采集到的字段。

```
avc: denied { open } for pid=<实际PID> comm="<实际进程>"
path="<实际路径>" scontext=<源安全上下文>
tcontext=<目标安全上下文> tclass=chr_file permissive=0
```

• scontext 帮你确认谁在访问，例如具体应用域或音频 HAL 域。

• tcontext 与 tclass 确认访问哪个类型和哪类对象。

• { open } 指这次被拒的 SELinux 权限，其他记录可能出现 read、ioctl 或 binder call。

• permissive=0 表明此条记录对应强制模式下的拒绝。仍需按 PID、时间和操作关联到本次错误。

安全上下文常见 u:r:某进程域:s0:类别 或 u:object_r:某对象类型:s0 这样的结构，包含 SELinux 用户、角色、类型和安全级别。定位本例先看类型与域，再结合完整上下文及实际规则判断。

AVC 是 Access Vector Cache，SELinux 利用它缓存访问判定，记录里的 denied 表明一次相关检查未被允许。遇到 EACCES，先核对是否在 DAC 或更早的路径上失败，再找关联的 AVC。日志限流、dontaudit、读取权限不足，或请求在触达该 hook 前已失败，都可能让当前窗口看不到拒绝日志。

### 策略从哪里来？

seapp_contexts 参与应用进程域和数据目录标签的选择，file_contexts 描述文件对象标注，service_contexts 等提供服务名对应的类型信息。*.te 中的 allow 规则经宏展开和构建形成策略。Android 的平台与 vendor 策略还有兼容和版本约束，按本机 policy 与构建材料核对。

neverallow 在策略构建阶段用于约束禁止出现的允许关系，运行时检查使用已加载的策略。看见一条 AVC 后，应先确认访问设计、对象标签、调用身份和已有规则。给应用开放整个 audio_device 类型，会破坏由服务集中代理硬件访问的边界。

## 18.8 做三轮对照，确定错误来自哪里

![权限、AppOps、音频静音和底层 AVC 的排查流程](Android源码通关录18：Permission、AppOps_与_SELinux——录音被拒_img_05.png)

### 第一轮，未授权与已授权各录一次

新安装本例后先不申请权限，点录音按钮，记录首次失败的阶段。随后申请权限并选择允许，保持应用在前台再录一次。可以在应用系统设置里恢复为未授权，或在专用测试设备用 pm 命令撤销本例权限。撤销可能终止进程，重开应用再测试。

```
adb shell pm revoke com.example.permissiontrace android.permission.RECORD_AUDIO
adb shell dumpsys package com.example.permissiontrace
```

先核对 Runtime permissions 中的授予状态，再看本次 UID、PID 和 build、start 日志。Builder 失败也可能因为设备或音频配置不可用，必须结合服务日志确认错误来源。授权后仍失败时，再查 AppOps 和输入资源。

### 第二轮，保持 Permission，单独限制 AppOps

先正常授权并跑通一次录音，保存原始的操作状态。用宿主终端对专用测试应用设置 ignore，再回到可见的 Activity 点录音。命令中的 RECORD_AUDIO 是 AppOps 的操作名。

```
adb shell cmd appops get com.example.permissiontrace RECORD_AUDIO
adb shell cmd appops set com.example.permissiontrace RECORD_AUDIO ignore
```

此时对照三个信号。应用的 Permission 检查是否仍为 granted，read 是否继续返回数据，AudioRecordingCallback 或活跃配置的 isClientSilenced() 是否为 true。若获得的数据全零，单凭峰值无法确定是策略静音还是输入源本身无声。以这轮操作状态、回调与服务端日志共同判断。

记录完成后恢复第一条命令所见的模式，例如原来为 foreground 时使用下面的恢复命令，再重录对照。若原来显示其他模式，填写当时记录的值。

```
adb shell cmd appops set com.example.permissiontrace RECORD_AUDIO foreground
adb shell cmd appops get com.example.permissiontrace RECORD_AUDIO
```

allow 也无法凭空补齐未授予的 Permission。将 UID 级 override、包级模式与当前有效模式对照，不要只看一个列表字段。操作命令的帮助与实际输出由目标版本确定。

### 第三轮，观察应用直接打开设备文件的结果

先在终端 B 查目标设备实际存在的节点，选一个捕获节点，并把路径填入示例页面。页面默认路径只是常见形态，若设备未提供就替换成实际值。

```
adb shell ls -lZ /dev/snd
adb shell ps -AZ | grep -E 'audioserver|audio.*service|permissiontrace'
```

按钮让当前应用进程尝试 new FileInputStream(path)，成功时立即关闭。直接打开行为与通过 AudioRecord 录音分别采样。它可能遇到路径不存在、DAC 拒绝、SELinux 拒绝或设备驱动错误。不要用 adb shell 的进程身份代替应用身份推断结果。

```
// 设备打开按钮在应用工作线程中执行。
try (FileInputStream stream = new FileInputStream(path)) {
    Log.i(TAG, "directOpen success fd=" + stream.getFD().valid());
} catch (IOException error) {
    Log.i(TAG, "directOpen failed " + error);
}
```

在有权限的调试环境，按操作时间保存系统日志并检索 AVC。量产设备可能隐藏这些信息，下面的查询也可能无法读取。没有可关联记录时，把这次实验记为文件打开失败，原因继续待查。

```
adb logcat -b all -d -v threadtime | grep -E 'avc: denied|PermissionTrace|AudioRecord|AudioPolicy'
```

如果音频 API 失败的同一时刻出现的是 HAL 域对 audio_device 的 AVC，应该转向该 HAL 后端、节点标签和驱动接口。若应用只是在初始化阶段遇到 RECORD_AUDIO 的硬拒绝，可能根本还没触发这轮硬件访问。一个已经打开并被复用的输入流，也未必在每次录音时再次执行设备 open。

| 看到的现象 | 下一步查什么 |
| --- | --- |
| Permission 未授予，Builder 创建失败 | 授权交互、运行时状态与录音创建检查 |
| Permission 已授予，AppOps ignore，客户端静音 | 操作有效模式、录音回调及 UID 状态 |
| Permission、AppOps 都允许，采样数为正但全零 | 全局麦克风开关、并发录音、输入路由和模拟器宿主输入 |
| 应用直接打开设备得到 EACCES | 先核对路径和 DAC，再查同一操作的 AVC |
| HAL 域对设备类型出现可关联 AVC | HAL 进程域、设备标签、策略与实际驱动后端 |

本章以本地 android17-release 用户空间源码作阅读基线，Kernel 使用固定提交 ccafb60de224d35a8bc14de33e1cd47caaaa786b 对照。示例提供跟做步骤和预期判据，本轮未运行模拟器或真机录音，也没有本轮设备 AVC。ALSA 参考路径与实际设备后端需分别验证。

## 18.9 完整前台实验代码

在 Android Studio 中用下面的代码替换 MainActivity.java，权限声明仍按 18.2 添加。退出页面会请求工作线程停止，正常释放路径会打印 recordingResourcesReleased。

```
package com.example.permissiontrace;

import android.Manifest;
import android.app.Activity;
import android.content.pm.PackageManager;
import android.media.AudioFormat;
import android.media.AudioManager;
import android.media.AudioRecord;
import android.media.AudioRecordingConfiguration;
import android.media.MediaRecorder;
import android.os.Bundle;
import android.os.Process;
import android.os.SystemClock;
import android.util.Log;
import android.widget.Button;
import android.widget.EditText;
import android.widget.LinearLayout;
import android.widget.TextView;

import java.io.FileInputStream;
import java.io.IOException;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicBoolean;

public class MainActivity extends Activity {
    private static final String TAG = "PermissionTrace";
    private static final int REQUEST_AUDIO = 18;

    private final ExecutorService worker = Executors.newSingleThreadExecutor();
    private final AtomicBoolean busy = new AtomicBoolean();
    private final AtomicBoolean stopRequested = new AtomicBoolean();
    private TextView status;
    private EditText devicePath;

    @Override
    public void onCreate(Bundle state) {
        super.onCreate(state);
        LinearLayout panel = new LinearLayout(this);
        panel.setOrientation(LinearLayout.VERTICAL);
        status = new TextView(this);
        status.setText("先尝试录音，再申请权限并对照 Logcat。");
        devicePath = new EditText(this);
        devicePath.setSingleLine(true);
        devicePath.setText("/dev/snd/pcmC0D0c");
        panel.addView(status);
        addButton(panel, "申请录音权限", () -> requestPermissions(
                new String[]{Manifest.permission.RECORD_AUDIO}, REQUEST_AUDIO));
        addButton(panel, "尝试录音三秒", this::submitRecording);
        panel.addView(devicePath);
        addButton(panel, "只读打开上面的设备路径", () -> {
            String path = devicePath.getText().toString().trim();
            if (busy.get()) {
                event("先等本次录音结束");
                return;
            }
            worker.execute(() -> directOpen(path));
        });
        setContentView(panel);
    }

    private void addButton(LinearLayout panel, String label, Runnable action) {
        Button button = new Button(this);
        button.setText(label);
        button.setOnClickListener(view -> action.run());
        panel.addView(button);
    }

    @Override
    public void onRequestPermissionsResult(int requestCode, String[] permissions,
                                           int[] grantResults) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
        if (requestCode == REQUEST_AUDIO) {
            event("permissionResult=" + (grantResults.length > 0
                    ? grantResults[0] : "empty"));
        }
    }

    private void submitRecording() {
        if (!busy.compareAndSet(false, true)) {
            event("本次录音尚未结束");
            return;
        }
        stopRequested.set(false);
        worker.execute(() -> {
            try {
                recordOnce();
            } finally {
                busy.set(false);
            }
        });
    }

    private void recordOnce() {
        AudioRecord recorder = null;
        boolean callbackRegistered = false;
        AudioManager.AudioRecordingCallback callback =
                new AudioManager.AudioRecordingCallback() {
                    @Override
                    public void onRecordingConfigChanged(
                            List<AudioRecordingConfiguration> configs) {
                        for (AudioRecordingConfiguration config : configs) {
                            event("callback silenced=" + config.isClientSilenced());
                        }
                    }
                };
        try {
            int permission = checkSelfPermission(Manifest.permission.RECORD_AUDIO);
            event("beforeBuild permission=" + permission
                    + " uid=" + Process.myUid() + " pid=" + Process.myPid());
            int minimum = AudioRecord.getMinBufferSize(16000,
                    AudioFormat.CHANNEL_IN_MONO, AudioFormat.ENCODING_PCM_16BIT);
            if (minimum <= 0) {
                event("unsupportedFormat result=" + minimum);
                return;
            }
            int bufferBytes = Math.max(minimum, 4096);
            recorder = new AudioRecord.Builder()
                    .setAudioSource(MediaRecorder.AudioSource.MIC)
                    .setAudioFormat(new AudioFormat.Builder()
                            .setSampleRate(16000)
                            .setChannelMask(AudioFormat.CHANNEL_IN_MONO)
                            .setEncoding(AudioFormat.ENCODING_PCM_16BIT)
                            .build())
                    .setBufferSizeInBytes(bufferBytes)
                    .build();
            event("afterBuild state=" + recorder.getState());
            if (stopRequested.get()) {
                return;
            }
            recorder.registerAudioRecordingCallback(getMainExecutor(), callback);
            callbackRegistered = true;
            recorder.startRecording();
            event("recordingState=" + recorder.getRecordingState());
            if (recorder.getRecordingState() != AudioRecord.RECORDSTATE_RECORDING) {
                return;
            }
            short[] pcm = new short[1024];
            long samples = 0;
            int peak = 0;
            long deadline = SystemClock.elapsedRealtime() + 3000L;
            while (!stopRequested.get() && SystemClock.elapsedRealtime() < deadline) {
                int count = recorder.read(pcm, 0, pcm.length, AudioRecord.READ_NON_BLOCKING);
                if (count < 0) {
                    event("readError=" + count);
                    break;
                }
                samples += count;
                for (int index = 0; index < count; index++) {
                    peak = Math.max(peak, Math.abs((int) pcm[index]));
                }
                Thread.sleep(20L);
            }
            AudioRecordingConfiguration config = recorder.getActiveRecordingConfiguration();
            event("samples=" + samples + " peak=" + peak
                    + " silenced=" + (config == null
                    ? "unavailable" : config.isClientSilenced()));
        } catch (InterruptedException error) {
            Thread.currentThread().interrupt();
            event("recordingInterrupted");
        } catch (RuntimeException error) {
            event("recordingFailed " + error.getClass().getSimpleName()
                    + " " + error.getMessage());
        } finally {
            if (recorder != null) {
                if (callbackRegistered) {
                    recorder.unregisterAudioRecordingCallback(callback);
                }
                try {
                    if (recorder.getRecordingState() == AudioRecord.RECORDSTATE_RECORDING) {
                        recorder.stop();
                    }
                } finally {
                    recorder.release();
                }
            }
            event("recordingResourcesReleased");
        }
    }

    private void directOpen(String path) {
        try (FileInputStream stream = new FileInputStream(path)) {
            event("directOpen success fd=" + stream.getFD().valid());
        } catch (IOException error) {
            event("directOpen failed " + error);
        }
    }

    private void event(String message) {
        Log.i(TAG, message + " elapsed=" + SystemClock.elapsedRealtime());
        runOnUiThread(() -> {
            if (!isDestroyed()) {
                status.setText(message);
            }
        });
    }

    @Override
    protected void onPause() {
        stopRequested.set(true);
        super.onPause();
    }

    @Override
    protected void onDestroy() {
        stopRequested.set(true);
        worker.shutdown();
        super.onDestroy();
    }
}
```

回看开头的两次失败。录音读到全零，应该沿 Permission、AppOps、客户端静音和输入状态继续定位。应用直接打开设备被拒，则需要回到这次 open 的进程凭据和路径检查。把失败阶段、请求身份、返回结果和同轮日志对上，才能确认是哪处检查决定了结果。

## 参考资料

• Android 运行时权限申请

• AudioRecord API 与创建失败条件

• 麦克风隐私控制

• Android 音频输入共享与静音

• AOSP SELinux 概念

• AOSP SELinux 日志验证

• Activity.java · requestPermissions 第 5905 行

• PermissionService.kt · checkPermission 与授权

• AudioRecord.java · 归因与初始化第 463 行

• AudioRecord.java · startRecording 第 1501 行

• AudioRecord JNI · 对象关联与 start

• Native AudioRecord · start 第 436 行

• AudioFlinger.cpp · 归因校验第 128 行

• ValidatedAttributionSourceState.cpp · Binder 身份第 30 行

• NativePermissionController.cpp · 权限映射第 190 行

• AudioServerPermissionProvider.java · 状态推送

• AudioPolicyInterfaceImpl.cpp · 输入权限检查第 736 行

• AudioPolicyInterfaceImpl.cpp · startInput 第 960 行

• ServiceUtilities.cpp · checkRecordingInternal 第 150 行

• PermissionCheckerService · checkRuntimePermission 第 1249 行

• AppOpsService.java · startOperationImpl 第 3916 行

• 音频 HAL 参考实现 · ALSA 目录

• ALSA 设备代理 · alsa_device_proxy.c

• tinyalsa · PCM 设备打开

• 音频 HAL 的 SELinux 访问规则

• 音频节点的 file_contexts 标注第 155 行

• Kernel · SELinux Binder 检查第 2044 行

• Kernel · VFS 打开文件第 908 行

• Kernel · ALSA PCM 设备处理
