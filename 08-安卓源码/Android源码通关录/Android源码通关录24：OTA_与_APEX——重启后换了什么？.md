原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247485002&idx=1&sn=b2906547ad8429d3615401ef2dd9ad9a&chksm=fb64dea4cc1357b2d42a27ab46a9127907bb9e3b0ca86750fcef7615c51c3d11e93b33389ed7

# Android源码通关录24：OTA 与 APEX——重启后换了什么？

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-23 10:15

![封面图](Android源码通关录24：OTA_与_APEX——重启后换了什么？_img_06.jpg)

系统更新界面提示「可以重启」。手机还在运行旧系统。下一次开机，Virtual A/B OTA 会试用新槽里的系统内容。若这次准备的是 staged APEX，开机后变动的是 /apex/<name> 下的模块版本。

系统槽对应一套可供启动的系统内容。Virtual A/B 会在旧系统里准备目标槽和动态分区的快照视图。staged 则表示先验包和登记模块会话，开机再选包挂载。系统与模块都要等启动时才用上新内容，各自用什么来确认？

![一部正在显示等待进度的手机](Android源码通关录24：OTA_与_APEX——重启后换了什么？_img_01.jpg)

## 24.1 从调用方认清两个「重启后生效」

系统更新客户端用 UpdateEngine 交付 OTA payload 的位置和属性，监听下载、校验、完成与失败。下面是系统应用中的调用形状，省略了客户端的下载策略和权限配置。callback 用来接收进度和结果，handler 指定回调线程。普通第三方应用不能仅凭这段代码获得系统更新权限。

```
UpdateEngine engine = new UpdateEngine();
engine.bind(callback, handler);
engine.applyPayload(payloadUrl, payloadOffset, payloadSize, payloadProperties);
```

payloadOffset 和 payloadSize 让更新端定位实际 payload 数据，比如 OTA ZIP 内的 payload.bin 字节区间。applyPayload() 将请求交给 Native 服务，客户端要继续等 onPayloadApplicationComplete() 的结果。成功且安排切槽时，UPDATED_NEED_REBOOT 告知客户端还有一次重启要做。 UpdateEngine 入口与回调 · applyPayload 参数与远端调用

模块安装方则会使用 PackageInstaller 的会话。Shell 侧常见的入口是 adb install --apex。本文的 APEX 场景是默认 staged 的更新包，选用已有预装模块的配套版本；本章实验只读取产物，不执行安装。SessionInfo.isStagedSessionReady() 表示会话通过准备阶段，重启后要再看 isStagedSessionApplied() 和实际激活版本。 Shell 选择 staged APEX

| 要确认什么 | Virtual A/B OTA | staged APEX |
| --- | --- | --- |
| 重启前的承诺 | payload 应用完成，按本轮选项安排目标槽 | 会话已验包并可以在启动时激活 |
| 重启时的选择 | Bootloader 选择可尝试的 slot，Android 映射新视图 | apexd 处理 staged 会话并选模块版本 |
| 启动后的证据 | 当前 slot、启动成功标记、快照合并状态 | 会话结果、活动 APEX 版本、消费者的挂载视图 |

## 24.2 OTA 与 APEX 的整体架构

![OTA 与 APEX 整体架构图，展示客户端、系统服务、Native 组件、Boot Control HAL、内核和存储边界](Android源码通关录24：OTA_与_APEX——重启后换了什么？_img_02.png)

**OTA 这条线在平时的 Android 里准备数据。**update_engine 调用 Boot Control HAL 设置下次尝试的槽，还会调用 libsnapshot 管理快照。重启以后，Bootloader 读槽位元数据选择启动项，Android 的 first-stage init 再建立逻辑分区和快照映射。Boot Control HAL 管的是槽位和合并状态，payload 的字节经文件或块设备写下去。

**APEX 这条线在 PackageInstaller 登记会话，在 apexd 落实模块变更。** staged 会话由 system_server 协调，APEX 服务在 Native 进程负责验证、准备、激活和挂载。常规文件型版本可由 loop 把 apex_payload.img 暴露为块设备，再视来源叠加 dm-verity。APEX 没有专属安装 HAL，这条数据链从 apexd 经 VFS 与块层到存储。

图中两侧共享底部的 Linux 块层与设备后端。以 Cuttlefish 的 QEMU 配置为例，Guest 的存储请求可经 virtio-blk 到宿主虚拟机后端。量产设备的 UFS、eMMC、Bootloader 和安全存储实现各有差异，读层次关系时以目标设备为准。 Cuttlefish QEMU virtio-blk 配置 · 内核 virtio-blk 提交请求

## 24.3 全章时序图看清三个时间点

两列是独立场景，各自从上往下读。先看**旧系统准备完成、开机时选择新内容、启动后确认结果**这三个时间点。OTA 可能已经跑在目标槽但快照仍在合并，APEX 则可能已经挂载模块但 Java 会话还没确认成功。

![从应用 OTA 或 staging APEX 到重启、验证、合并或确认完成的全章时序图](Android源码通关录24：OTA_与_APEX——重启后换了什么？_img_03.png)

## 24.4 OTA 怎样把新系统写到可试启动的状态

### 从 Binder 进入更新动作队列

UpdateEngine 构造时从 ServiceManager 找 android.os.UpdateEngineService。Java 的 AIDL proxy 把 URL、区间与属性交到 Native Binder Service。BinderUpdateEngineAndroidService.applyPayload() 转给 UpdateAttempterAndroid。后者根据当前槽设置源槽与目标槽，创建 InstallPlan，安排动作队列。客户端的 Handler 只负责把状态回调转到指定线程，解包、写入和校验都在 Native 侧执行。 Binder 请求落点 · 计划记录源槽和目标槽

核心动作队列可简化为下面这一段。前置的启动标志与上次更新清理也在队列里，它们先于本轮 payload 写入。

```
// UpdateAttempterAndroid::BuildUpdateActions()，删节
processor_->EnqueueAction(std::move(install_plan_action));
processor_->EnqueueAction(std::move(download_action));
processor_->EnqueueAction(std::move(filesystem_verifier_action));
processor_->EnqueueAction(std::move(postinstall_runner_action));
```

**下载时就可以应用已收到的数据。**DownloadAction 将数据流交给 DeltaPerformer。后者解析并验证 payload 的元数据，按 manifest 中的 InstallOperation 对目标 extents 执行替换、复制或差分。一个 extent 表示从某个逻辑块开始的一段连续区间。payload 指明哪些位置要变、去哪里找新字节，DeltaPerformer 据此调用下一层的 writer。 动作队列 · 边下载边消费 · 解析操作并应用到分区

### 动态分区的字节写去哪儿

经典 A/B 可以直接写目标槽分区。Virtual A/B 还要处理由 super 提供空间的动态分区。DynamicPartitionControlAndroid 先请求 libsnapshot 建立更新快照。满足压缩快照条件的分区，writer 工厂返回 VABCPartitionWriter，它打开 COW writer，把数据及操作记入快照。COW 是 Copy-on-Write，在这里保留新视图需要的变化，尚未变化的块仍可读旧基底。boot 等物理槽分区可由普通 writer 走目标块设备。 快照准备 · writer 选择

```
// VABCPartitionWriter::Init()，删节
cow_writer_ =
    dynamic_control_->OpenCowWriter(install_part_.name, source_path, label);
```

**准备 COW 与在重启后服务快照读请求，是两件发生在不同时段的事。** 这里显式创建文件或块设备背后的 writer。目标系统运行时，snapuserd 再读取基底与 COW，向内核提供新视图。设备可以通过 dm-user 转送块请求，也可以在支持条件下用 ublk。本地 Cuttlefish 构建启用了 ro.virtual_ab.ublk.enabled。实际选择还受内核、功能开关和当次更新状态限制。 打开 COW writer · COW writer 到 libsnapshot · ublk 的启用条件 · 根据更新状态选快照后端

![Virtual A/B 原理图，对照合并前基底加 COW 的读取和合并后回到基底的读取](Android源码通关录24：OTA_与_APEX——重启后换了什么？_img_04.png)

从上往下看，分区的文件系统可经 dm-verity 读下层块设备。合并前，读到的新内容可能出自 COW，也可能由基底与 COW 一起重建。合并后，已应用的块留在基底设备，映射可以收回到普通的 dm-linear 路径。COW 可以在数据分区或其他分配位置上有持久后端，按设备和当前分配结果判断，不能把所有 COW 想成另一块物理盘。 ublk 上方的 dm-linear · 合并后的映射收拢

### 验完目标分区才安排下次切槽

下载完成时，DownloadAction::TransferComplete() 先按 payload 的期望长度和哈希调用 VerifyPayload()，并按适用条件检查 payload 签名。通过后，InstallPlan 才交给 FilesystemVerifierAction。后者从目标视图读数据，将得到的哈希与 manifest 中的目标哈希比较。元数据、整个 payload 和落盘后的目标数据，各有自己的检验点。开机时还要走下一节的 AVB。 全包校验与队列交接 · 目标哈希比对

PostinstallRunnerAction 按计划运行需要的 post-install。成功且允许切槽时，最后才请求 FinishUpdate() 和 SetActiveBootSlot()。

```
// PostinstallRunnerAction：成功且 switch_slot_on_reboot 时，删节
if (!boot_control_->GetDynamicPartitionControl()->FinishUpdate(
        install_plan_.powerwash_required) ||
    !boot_control_->SetActiveBootSlot(install_plan_.target_slot)) {
  error_code = ErrorCode::kPostinstallRunnerError;
}
```

**active slot 说明下一次启动优先尝试哪个槽。current slot 说明这一刻从哪一个槽启动。** 两者可以在一次 OTA 成功以后短暂不同。Boot HAL 实现通过设备的 boot slot 元数据与 Bootloader 沟通。switch_slot_on_reboot=false 的路径不会在这里切槽，即使内容已准备好，客户端也应读实际返回码。 目标分区校验 · FinishUpdate 与设置目标槽 · Boot Control AIDL 契约

本章的 Cuttlefish 配置打包了 AOSP 参考 Boot Control AIDL 服务。它将目标槽的编号交给 SetActiveBootSlot()，后者更新 misc 中的槽优先级和剩余试启动次数。**更新这两项不会同时写下启动成功标记。** 所以即使下一次已经准备选目标槽，还要等这个槽真的启动再确认。 Cuttlefish 配置 · AIDL 服务转入实现 · 修改并保存槽位元数据

### 下次开机才试用并合并

Bootloader 依据槽位元数据与自身验证策略选择启动项。AVB（Android Verified Boot）校验 vbmeta 及其信任链，检查 rollback index 等约束。first-stage init 根据 slot 与持久快照状态选择是否启动 early snapuserd、映射逻辑分区及快照，随后配置相应的 dm-verity 并挂载。ublk 后端通过内核块驱动及 io_uring 交接，dm-user 后端通过 Device Mapper target 与用户态进程交接。两种情况中，把 COW 和基底组织成新视图的主体仍是 snapuserd。有的请求在 read_worker 中直接读基底，有的按 COW 操作重建。合并线程则将应保留的内容写回基底，并按进度做持久化。 AVB 根校验入口 · early snapuserd 模式选择 · first-stage 验证并挂载 · 内核 ublk 请求入口 · 内核 dm-user 路径 · snapuserd 读 COW 与基底 · 用户态合并写回

启动成功的判据比「开机动画结束」严格。update_verifier 按配置读取 care map 中的范围，通过已经启用的 dm-verity 触发校验。在支持文件系统 checkpoint 等条件下，标记当前槽成功也可能延后到 checkpoint 提交。CleanupPreviousUpdateAction 在正常系统等待 sys.boot_completed 和当前槽成功标记，再按状态推进 merge。SnapshotManager 还会核对更新状态与当前是否已启动到目标槽。 启动验证与成功标记 · vold checkpoint 提交 · 正常系统等待成功标记 · 合并前快照状态检查

## 24.5 APEX 怎样从一个会话变成系统看到的文件

### 在旧系统验包并登记待激活会话

APEX 包可以把 ZIP 外壳理解成安装容器，里面的 apex_payload.img 才是待挂载的文件系统。AndroidManifest.xml 和外层证书让安装框架识别包及其签名，apex_manifest.pb 则提供模块名、版本等元数据。**外层签名和 payload 签名是两个待确认对象。** PackageInstaller 校验外层包的签名关系，apexd 核对 payload 公钥是否匹配设备信任的预装基线，再验与 payload 关联的 AVB 元数据。 外层更新签名 · APEX 启动信任检查 · 校验 payload 的 AVB 元数据

提交 staged 会话后，PackageSessionVerifier 通过 ApexManager 把会话 ID 及参数发给 apexservice。apexd 验证候选文件，保存 Native 会话状态 VERIFIED。Java 侧完成检查后把自己的会话标成 ready，再让 Native 一侧标 STAGED。

```
// PackageSessionVerifier.endVerification()，保留 APEX 条件
session.setSessionReady();
if (session.isSessionReady()) {
    final boolean hasApex = session.containsApexSession();
    if (hasApex) {
        mApexManager.markStagedSessionReady(session.sessionId());
    }
}
```

这个顺序留了一个可处理的重启窗口。若 Java 已 ready、Native 还没 staged 就重启，apexd 不会激活该会话，Framework 可以报失败。若反过来先让 Native 可以激活，多包会话在这个窗口可能只生效 APEX 一部分。 提交 Native 会话 · 写入 VERIFIED 与 STAGED · 先写 Java ready 再通知 Native

### 开机选中模块，再挂到消费者能访问的位置

以文件型更新包为例，apexd 在激活 staged 会话时准备 /data/apex/active/<name>@<version>.apex 的文件入口，再在启动阶段从预装目录与活动目录中选包并挂载。Native 层的会话进入 ACTIVATED 表示这次会话的激活处理已做成，具体模块的可见版本还可回查最终挂载与活动列表。

MountPackageImpl() 配置块设备指向 payload 在 APEX 文件里的偏移和长度。常规文件路径用 loop，运行中覆盖自 /data 的版本通常额外叠 dm-verity。预装模块所在分区本身可以已受 verity 保护，因而省去独立一层，但仍会校验 APEX 签名。当前代码还有 pinned APEX 的 dm-linear 路径，以及特定条件下的 EROFS 文件挂载，需按代码开关和候选文件类型判断。 按会话激活 staged APEX · Native 选择 loop 或其他块映射 · Linux loop ioctl

文件系统先挂到带版本的 /apex/<name>@<version>。被选为活动版本的模块再 bind mount 到稳定路径 /apex/<name>，消费者通过这个稳定路径访问代码和资源。apex-info-list.xml 报告模块名、路径、版本和活动标记。仅看到带版本目录存在只能说明挂载过一个实例，判断消费者用哪个版本要看它所在的 mount namespace 或至少先核对当前 shell 的视图。 稳定路径 bind mount · 激活并发布模块列表

例如本文拆开的 com.android.adbd 模块。init 在 APEX 激活阶段读取模块配置，adbd.rc 将服务的可执行文件指到 /apex/com.android.adbd/bin/adbd。安装包内部是 bin/adbd，模块挂载后才有这个对外路径。运行设备上的消费者也会受各自的挂载命名空间与启动阶段约束。 init 加载 APEX 配置 · adbd 服务用稳定路径

### 启动后的两个会话状态各自确认什么

可见模块只是开机结果的一部分。StagingManager.restoreSessions() 会再向 Native 查询会话。对于已激活的会话，Framework 检查 APEX 内嵌 APK 以及同批其他 APK，恢复会话后把 Java 状态设为 APPLIED。Native 的 SUCCESS 要分两种情况：没有 checkpoint 时，恢复过程中直接通知 apexd；启用 checkpoint 时，成功会话进入队列，等 PHASE_BOOT_COMPLETED 再标 Native 成功。两种状态来自两份记录，用实际返回和活动版本一起判断。 还原会话并核对 Native 状态 · 恢复后的提交结果 · Java 会话转为 APPLIED · 放行 Native 成功状态

## 24.6 失败落在哪个阶段，恢复动作就去找谁

![更新与恢复流程图，分别展示 OTA 失败、试启动、合并和 APEX 会话校验、激活与回退](Android源码通关录24：OTA_与_APEX——重启后换了什么？_img_05.png)

### OTA 回旧槽及 APEX 恢复旧会话

• **OTA 尚未成功准备。** payload 验证、写入、目标分区校验或 post-install 出错，客户端应读完成结果码和本轮日志。当前运行槽通常仍在服务。完成结果比下载进度更能定位错误发生在哪一步。

• **已安排 OTA 试启动，但目标槽启动失败。** Bootloader 维护启动重试状态。未被写成 successful 的槽耗尽重试时，可改用仍可启动的槽。快照合并开始写回基底后，旧数据会逐步被替换。正常完成合并时，此实现还会把旧槽标为不可启动。 合并后的旧槽处理

• **APEX 验证或激活失败。** 旧系统中的验证失败会阻止会话进入待激活状态。开机激活失败会留下 Native 会话错误，StagingManager.restoreSessions() 在 Framework 恢复会话时读取失败原因。启动期遇到符合条件的原生进程崩溃或起机超时，apexd 的生命周期监视也可以启动会话恢复。文件型配置可以还原备份的活动文件。支持并启用 checkpoint 时，恢复可交给存储 checkpoint。 Framework 回查 APEX 会话与失败原因 · Native staged 会话恢复 · 启动超时与崩溃检测

### RollbackManager、checkpoint 和 Verified Boot 的分工

RollbackManager 对已经登记成可回滚的包或模块处理版本回滚。可用数据快照还受安装选项、版本、用户和数据策略影响。APEX 版本回退会在适用时创建带回滚原因的 staged 安装会话，从备份装回版本，并按策略安排数据恢复与重启。PackageWatchdog 与 CrashRecovery 的健康观察者能根据符合策略的失败触发已登记的回滚。StagingManager 则在恢复 staged 批次时核对结果、协调可用的模块数据恢复，并在相应时机标记会话成功。Recovery 在常规开机之外有擦除、恢复等入口。支持 A/B sideload 的 Recovery 还可以从 ZIP 读 payload_properties.txt 与 payload 偏移，再将数据交给 update_engine_sideload。正常 Android 的 OTA 路径在未进入 Recovery 的情况下也能准备更新。 观察者提交回滚 · 构建回滚安装会话 · Recovery 的 A/B sideload · staged 失败与 checkpoint · 恢复会话并确认完成

AVB 的 rollback protection 是启动信任策略。Bootloader 按设备存储的最小允许 rollback index 拒绝过旧的镜像，即使旧包的签名本身有效也要过这道检查。它和「选择上一个还能启动的槽」、以及「恢复一版模块和可用的数据」属于三种不同的处理。查问题时，记下谁拥有状态、更新了哪条记录、是否发生了下一次开机。 AVB rollback index 与设备实现

## 24.7 动手检查 OTA 与 APEX 制品

### 在宿主读取 Cuttlefish 的分区元数据

这组命令在 AOSP Linux 宿主的终端运行，假设已经有 out/host/linux-x86/bin 和本文章对应的构建产物。不同的产品目录可以替换变量。super_empty.img 是布局模板，适合先看分区名、元数据与属性，实际数据 extents 要看完整 super.img 的 raw 视图。若 file 显示 Android sparse，就先转换到临时文件再用 lpdump。直接交给它可能报 invalid geometry magic signature。

```
cd /path/to/aosp
HOST="$PWD/out/host/linux-x86/bin"
CF="$PWD/out/target/product/vsoc_arm64_only"
grep -E '^ro\.(build.ab_update|virtual_ab.ublk.enabled)=' "$CF/vendor/build.prop"
"$HOST/lpdump" --slot=0 "$CF/super_empty.img"
"$HOST/avbtool" info_image --image "$CF/vbmeta.img"
```

本次读取到 ro.build.ab_update=true、ro.virtual_ab.ublk.enabled=true、Header flags: virtual_ab_device、system_a 与 system_b。Metadata slot count: 3 统计的是逻辑分区元数据槽位数，每份有主副本与备份。它不代表设备有三个 Bootloader 启动槽。vbmeta.img 显示 SHA256_RSA4096、rollback index 和到 vbmeta_system 的 chain 描述符。这些是构建产物的属性，当前运行槽必须从正在运行的目标设备读取。

### 打开 APEX 的 ZIP 外层与 payload

同一个宿主终端读取已有 emu64x 构建中的 com.android.adbd.apex。它和上一段的 Cuttlefish 是两个不同构建。当前 emu64x 的 ro.build.ab_update 为 none，虽有动态分区，也不能用它证实 Virtual A/B OTA。下列命令只读构建文件，把 payload 暂存到独立目录。

```
(
    set -euo pipefail
    APEX="$PWD/out/target/product/emu64x/system/apex/com.android.adbd.apex"
    JAVA="$PWD/prebuilts/jdk/jdk21/linux-x86/bin/java"
    SIGNER="$PWD/prebuilts/sdk/tools/linux/lib/apksigner.jar"
    WORK="$(mktemp -d)"
    trap 'rm -rf -- "$WORK"' EXIT
    "$HOST/deapexer" info "$APEX"
    "$HOST/deapexer" --debugfs_path "$HOST/debugfs_static" list "$APEX" |
        grep -x './bin/adbd'
    "$JAVA" -jar "$SIGNER" verify --min-sdk-version 31 --print-certs "$APEX"
    unzip -p "$APEX" apex_payload.img > "$WORK/apex_payload.img"
    "$HOST/avbtool" verify_image --image "$WORK/apex_payload.img"
)
```

本次读到模块 com.android.adbd、版本码 370399999 与 payload 内的 ./bin/adbd。apksigner 校验了外层签名，avbtool 用镜像自带的公钥校验了 payload 的 AVB 元数据及哈希树。**用镜像自带公钥通过校验，证明的是该制品内部一致。** 是否由目标设备信任、是否装入活动目录以及启动时选中哪个版本，需要设备侧证据。已有本地脚本可一次运行上述只读检查。检查构建产物.sh

### 有已经运行的专用试验设备，再看启动状态

终端中把 SERIAL 换成 adb devices -l 所列的试验设备。以下是只读的诊断入口。Android 版本、镜像类型、权限和挂载命名空间都会影响结果。设备启用 Boot Control 且工具有权限时，再读当前槽、活动槽、启动成功标记和合并状态。

```
adb devices -l
SERIAL=your-test-device
adb -s "$SERIAL" shell getprop ro.boot.slot_suffix
adb -s "$SERIAL" shell getprop sys.boot_completed
adb -s "$SERIAL" shell bootctl get-active-boot-slot
if CURRENT_SLOT=$(adb -s "$SERIAL" shell bootctl get-current-slot) &&
    [[ "$CURRENT_SLOT" =~ ^[01]$ ]]; then
    printf '当前槽：%s\n' "$CURRENT_SLOT"
    adb -s "$SERIAL" shell bootctl is-slot-marked-successful "$CURRENT_SLOT"
else
    printf '未取得当前 A/B 槽号，跳过成功标记检查\n' >&2
fi
adb -s "$SERIAL" shell bootctl get-snapshot-merge-status
```

在运行镜像上，get-current-slot 与 get-active-boot-slot 取值不同时，可以解释「为什么还在旧系统」。上面的命令用实际读到的当前槽号查成功标记。is-slot-marked-successful 退出码为 0 表示该槽已标记成功，非 0 要结合错误输出区分「尚未标记」与调用失败。当前槽和活动槽一致、merge 为 none 也可能出现在从未更新的干净启动。判断本轮合并是否完成，要对照重启前记录的目标槽、版本与合并过程。合并期间用 get-snapshot-merge-status 和有权限的 snapshotctl dump 查更新状态。如果 bootctl 不存在、HAL 不可用或返回权限错误，先核对设备配置。 bootctl 命令与返回结果

```
adb -s "$SERIAL" shell cmd package list packages --apex-only --show-versioncode
adb -s "$SERIAL" shell pm list staged-sessions
adb -s "$SERIAL" shell cat /apex/apex-info-list.xml
adb -s "$SERIAL" shell cat /proc/self/mountinfo | grep '/apex/com.android.adbd'
```

有一次受控安装时，可记录同一个 sessionId，对照重启前的 isReady 与重启后的 isApplied、isFailed。再用 XML 中的活动标记、版本和 mountinfo 的挂载点核对运行版本。即使列表没有待处理会话，仍可能有正常预装的活动 APEX。普通 shell 看到的挂载只代表它所在的命名空间。 staged 会话输出字段

本次完成了宿主制品检查。隔离 Emulator 因宿主没有可用的 KVM 加速而未启动。以上设备命令供复做，实际 OTA、APEX 安装和回滚留待设备验证。

## 24.8 下次看到「可以重启」该查什么

OTA 先问「下一次尝试哪个槽」和「当前用的槽是哪一个」，启动后再看成功标记与合并。APEX 先问「这次会话准备到哪里」，启动后再看 /apex 实际挂了谁。用这样的顺序读状态，准备完成、启动成功和最后收尾就能分别找到证据。

## 参考资料

• AOSP · Virtual A/B 概览

• AOSP · 实现 Virtual A/B

• AOSP · A/B 系统更新

• AOSP · APEX 文件格式与激活

• AOSP · Verified Boot

• Cuttlefish Virtual A/B 和 ublk 构建配置

• Boot Control 实现入口
