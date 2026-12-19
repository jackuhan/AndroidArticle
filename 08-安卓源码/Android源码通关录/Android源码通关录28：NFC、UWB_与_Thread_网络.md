原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247485054&idx=1&sn=a5286b2a0e4287ee9017648c9f49ce1f&chksm=fb64de90cc135786933157227890ce7fb1ba11acea0315a3c3c939d5d2022c6294bb96e55143

# Android源码通关录28：NFC、UWB 与 Thread 网络

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-30 10:12

![封面图](Android源码通关录28：NFC、UWB_与_Thread_网络_img_05.jpg)

手机能读 NFC 卡、测出另一台设备的距离，还可能成为 Thread 网络的一部分。三个功能都叫“近距离通信”，程序接到的结果却完全不同：一个 Tag、一份测距报告、一组网络状态。**它们有三套独立的服务、协议栈与 HAL；看到发送成功，还要继续等各自的业务证据。**

先把问题落到一个具体动作：前台应用读到一张自己的测试标签。沿这条 NFC 链认识“注册、发现、交换、退出”，再用同样的观察方法读 UWB 会话与 Thread 加网。读到控制器的边界时，也要知道现在连接的是实体芯片，还是一个能收协议帧的模拟进程。

## 28.1 先从应用能做什么开始

NFC 的 Reader Mode 允许前台 Activity 接收标签。最小用法是在界面恢复时注册，在离开时撤销，拿到标签后再按它支持的 technology 选择操作。

```
// Activity 中的调用形状；NFC 是普通权限，需写入 AndroidManifest.xml。
NfcAdapter adapter = NfcAdapter.getDefaultAdapter(this);
if (adapter != null && adapter.isEnabled()) {
    adapter.enableReaderMode(this, tag -> {
        byte[] uid = tag.getId();
        runOnUiThread(() -> showTagId(uid));
    }, NfcAdapter.FLAG_READER_NFC_A | NfcAdapter.FLAG_READER_NFC_B, null);
}
// Activity.onPause() 中：adapter.disableReaderMode(this);
```

showTagId() 代表你的界面代码，后面会给出一份不依赖它的完整示例。ReaderCallback 来自框架回调，**不能默认它就在 UI 线程**；更新 View 要显式投递到主线程。标签 ID 也不是业务数据或安全身份凭据，识别了标签不等于完成了 APDU 交互。需要 IsoDep 时，先检查 IsoDep.get(tag) 是否为空，再在工作线程执行 connect()、transceive() 与 close()。

UWB 和 Thread 的上层权限边界不同。本文追踪的 android.uwb.UwbManager 标为 @SystemApi，普通应用应使用适用版本的 Jetpack UWB 接口，并按设备要求取得测距权限和协商参数。ThreadNetworkManager 同样是系统 API，加入网络的 join() 需要 THREAD_NETWORK_PRIVILEGED。**把类名复制到普通 SDK 工程里，不能自动获得系统能力。**

| 功能 | 本文选定的上层操作 | 要等到的结果 | 普通应用入门方式 |
| --- | --- | --- | --- |
| NFC | enableReaderMode()，可选 IsoDep.transceive() | 发现标签、协议响应或明确失败 | 用前台 Activity 读取自己的测试标签 |
| UWB | 系统 API 的 open、start、stop、close | 会话状态与 RangingReport | 先查 feature，实际测距使用 Jetpack UWB 与兼容对端 |
| Thread | ThreadNetworkController.join() 与状态订阅 | 操作结果、设备角色及连接证据 | 先查 feature；普通应用数据通信继续走网络/socket API |

Reader Mode 入口 · UwbManager 的 API 身份 · Thread API 与权限

## 28.2 整体架构：共用 Android 机制，各自解释无线协议

![NFC、UWB 与 Thread 整体架构，分别列出应用、Java API、系统服务、原生协议栈、HAL、内核与真实或模拟后端](Android源码通关录28：NFC、UWB_与_Thread_网络_img_01.png)

从每列往下读。应用通过 Java API 跨 Binder 到对应服务，服务管理权限、会话、调用者与状态。NFC 的 Java 服务在 com.android.nfc，Native 协议栈通过 JNI 留在该进程；UWB 的 Java 服务与其 JNI/Rust 路径在本版系统服务实现中协作；Thread 的 Java 服务通过 IOtDaemon 把工作交给独立 ot-daemon，OpenThread 再访问 Thread HAL。

标准 Android 分层描述职责，进程名描述执行空间，两者要同时看。JNI 是语言边界，Binder 是跨进程机制，不能把二者都画成新的 Android 软件层。最下方也没有统一的“无线通信驱动”：实体产品可能使用 UART、SPI 或其他总线，必须核它自己的 HAL 与设备树。

本章用可查的 Cuttlefish 实现解释 NFC/UWB 传输：NFC HAL 的启动参数指定 /dev/hvc12，UWB 产品属性指定 /dev/hvc9，它们通过 virtio-console 到宿主后端。Thread 参考服务可按 URL 选择 SPI、HDLC 或 socket；无参数的参考入口会构造 spinel+hdlc+forkpty URL 并启动模拟 RCP。RCP 是 Radio Co-Processor，负责相应无线接口行为，主机的 OpenThread 负责网络协议。**这些是选定源码里的实现路径，不能据产品文件存在认定当前设备已经启用了该后端。**

虚拟 NFC 设备参数 · Cuttlefish UWB 与 Thread 配置 · Thread 参考服务选择模拟后端

## 28.3 用全章时序区分调用返回和业务完成

![三条通信链的全章时序，分别覆盖注册或创建、协议下发、内核传输、事件回调和退出](Android源码通关录28：NFC、UWB_与_Thread_网络_img_02.png)

三段是独立场景，不要求先刷 NFC 再测 UWB。NFC 先把前台 Activity 与 callback 关联，发现标签后再把一个可访问服务的 Tag 交给应用。UWB 则必须区分“会话打开”“已经开始”“收到测量报告”。Thread 的请求返回、网络角色变化和 IPv6 数据送达也应分开确认。

图中跨层长箭头折叠了已经标明的中间路径，并不表示控制器直接调用 Java。事件仍要经 HAL callback、Native 解析和服务里的对象或会话表回到原调用方。下面逐段展开这些交接。

## 28.4 NFC：Tag 是怎样回到应用手里的

### Activity token 把前台读卡请求关联起来

NfcAdapter.enableReaderMode() 委派到 NfcActivityManager。它在进程内找到当前 Activity 的状态，保存 readerCallback、flags、extras 及 Binder token。Activity 已 resumed 才立即通知服务；生命周期回调也会更新读卡配置。交给服务的 callback 是管理器这个 Binder 对象，应用的 Java lambda 留在本进程。

```
// NfcActivityManager.setReaderMode()，原文
NfcAdapter.callService(() -> NfcAdapter.sService.setReaderMode(
        token, this, flags, extras, mAdapter.getContext().getPackageName()));
```

这里的 this 把服务的发现事件接回管理器。服务保存的 reader 参数归属于相应调用者；Native 栈与控制器负责执行发现。等标签激活，Native 事件进入 Java 服务的 Handler 路径，NfcService 根据 TagEndpoint 创建 Java Tag，注册服务侧标签对象，再向 reader callback 发送它。

```
// NfcService.dispatchTagEndpoint() 内普通标签路径，摘录
// tagEndpoint 已由发现流程提供；省略 gesture 分支。
tag = new Tag(tagEndpoint.getUid(), tagEndpoint.getTechList(),
        tagEndpoint.getTechExtras(), tagEndpoint.getHandle(),
        mCookieUpToDate, mNfcTagService);
```

**传到应用的不是硬件指针。**Tag 带 UID、technology、服务句柄及 INfcTag Binder 接口。应用后续用 handle 让 NFC 服务找到本进程维护的 TagEndpoint。应用不能拿它直接访问设备节点。

服务调用 readerParams.callback.onTagDiscovered(tag)，应用的 NfcActivityManager.onTagDiscovered() 取出 resumed Activity 的 callback 后再执行。该方法没有把业务 callback 自动投递到主 Looper，这就是开头代码显式 runOnUiThread() 的原因。

Activity 状态与 callback 交接 · 创建 Tag 与回调 · 应用管理器接回事件

### transceive 的响应在 Native 收发等待处汇合

读取 UID 只需要发现事件。若测试标签支持 ISO-DEP，应用可进一步交换它定义的 APDU。APDU 是卡片应用层的请求/响应格式，不是 Android Binder 数据包，也不是所有 NFC 标签都支持的命令。

```
// 教学方法：仅在工作线程调用，apdu 来自你自己的测试卡协议。
static byte[] exchangeIsoDep(Tag tag, byte[] apdu) throws IOException {
    IsoDep tech = IsoDep.get(tag);
    if (tech == null) throw new IOException("标签不支持 ISO-DEP");
    try (IsoDep closeable = tech) {
        closeable.connect();
        return closeable.transceive(apdu);
    }
}
```

所需类型为 android.nfc.Tag、android.nfc.tech.IsoDep 和 java.io.IOException。这里没有“所有卡通用”的 APDU：参数要来自自有测试卡，响应也应按同一协议核对。

IsoDep 的基础实现通过 mTag.getTagService().transceive(mTag.getServiceHandle(), data, raw) 跨 Binder。NfcService 先核权限与 NFC 状态，再用 handle 查标签、检查最大长度，进入 TagEndpoint.transceive()。Java 的 NativeNfcTag 包装将请求交给 JNI 的 nativeNfcTag_doTransceive()。

```
// NativeNfcTag.cpp，正常发送后的连续核心片段；删去特殊激活分支
status = NFA_SendRawFrame(buf, bufLen,
                          NFA_DM_DEFAULT_PRESENCE_CHECK_START_DELAY);
// 省略发送失败处理和特定帧标记，随后等待：
waitOk = sTransceiveEvent.wait(timeout);
```

NFA_SendRawFrame() 把数据交进 libnfc-nci，协议栈再经过 NfcAdaptation::HalWrite() 调用 HAL 的 write()。**Java 的同步收发等待的是标签响应，不是 HAL 写入动作结束。** 控制器回包经 HAL 的 sendData() 进入栈，nativeNfcTag_doTransceiveStatus() 更新接收状态和缓冲区，通知 sTransceiveEvent；等待线程醒来后仍要判断超时、激活状态与接收结果。

因此，HAL 已打印“写成功”，应用仍可能超时；标签离开后，服务可把相应结果转换为 TagLostException，不能用重复写同一 APDU 代替会话恢复。

应用到服务的收发调用 · 服务查句柄并转发 · JNI 收发及等待 · 收到数据后的唤醒 · HAL 写入口

### Cuttlefish 的 NCI 字节穿过哪个内核接口

NCI（NFC Controller Interface）是主机与 NFC 控制器之间的协议；前面的 APDU 则是卡片应用层的命令与响应。先区分这两层，再看 HAL 怎样读写 NCI 帧，就不会把每次控制器收帧都当成应用已经收到卡片响应。

Cuttlefish 的 NFC HAL 用 Tokio 文件对象打开启动参数指定的 /dev/hvc12，配置 raw 模式，并为接收复制文件描述符。写入口如下。

```
// Cuttlefish NfcService::write()，核心原文
let mut status = self.status.lock().await;
let (writer, _) = status.ensure_opened_mut()?;
writer.write_all(data).await.expect("Failed to write virtio-console device");
```

另一接收任务先读 3 字节 NCI header，再按 header 中的长度读 payload，交给当前 HAL client callback。这个任务需要持续读流；随意取消半包读取会破坏帧边界，所以代码专门保留读任务。

/dev/hvc* 是该虚拟设备配置的 tty/hvc 路径。Linux 的 virtio-console put_chars() 把待发字节组织成 scatter-gather，调用 __send_to_port() 进入 virtqueue，宿主从虚拟通道获得字节。它不是“内核实现了 NCI”；NCI 的解释仍在两端协议实现中。这里引用固定内核源码说明接口机制，尚未证明它就是某台运行镜像的匹配内核。

NFC HAL 读写与回调 · 内核 hvc 写入 · QEMU 设备通道对应

## 28.5 UWB：一份测距报告怎样找回原会话

### 会话先在应用进程中创建，再送到服务

UWB 测距需要两端约定角色、地址、channel 和安全参数；支持库负责按协议生成参数。下面读系统 API 的底层路径，不把一个空 PersistableBundle 当成能成功测距的示例。

UwbManager.openRangingSession() 委派给 RangingManager.openSession()，后者在 App 内创建 SessionHandle、RangingSession，把 handle 到对象的映射存入表，然后调用 IUwbAdapter.openRanging()。

```
// RangingManager.openSession()，连续摘录
SessionHandle sessionHandle =
        new SessionHandle(sNextSessionId++, attributionSource, Process.myPid());
RangingSession session =
        new RangingSession(executor, callbacks, mAdapter, sessionHandle, chipId);
mRangingSessionTable.put(sessionHandle, session);
```

这个 handle 让后面的 Binder callback 找回原 session。返回的 CancellationSignal 会把取消转成 session.close()，它不是测距结果。服务侧 UwbServiceImpl 核权限，把请求交给 UwbServiceCore 解析协议参数，再由 UwbSessionManager 建立自己的会话状态。Java handle、协议 sessionId、控制器 session token 是不同层次的关联标识，不要把任何一个当成跨进程内存地址。

打开会话的任务通过事件处理器执行，再在任务执行上下文调用 NativeUwbManager.initSession()。JNI 经 Dispatcher 取得相应芯片的 Rust UciManagerSync，进入 UCI session 初始化。服务随后还要等待 session 状态通知并配置参数，不能仅凭 Native 方法返回成功就提前发出“已开始测距”。

应用创建与保存会话 · 服务接收 open 请求 · 初始化任务与状态等待

### start、UCI response 和 ranging notification 分别说明什么

open 完成时会话先进入 IDLE，只表示已经可用，还没有开始测距。onOpened(session) 交给应用的是这份会话；应用之后必须显式调用 session.start(params)。

```
// RangingSession.onRangingOpened()，状态与回调原文
mState = State.IDLE;
executeCallback(() -> mCallback.onOpened(this));
```

start() 只接受 IDLE 状态，再通过 adapter 发起第二次请求。开始失败会回 onStartFailed，不能沿图继续把“没有报告”当成无线测量失败；开始成功回 onStarted 后，才有等待测量报告的前提。关闭和停止也不同：stop 的结果由 onStopped 或 onStopFailed 表达，close 最终交付 onClosed。

open 后的 IDLE 与回调 · 显式 start 请求

调用 RangingSession.start() 后，服务的 start 任务经 NativeUwbManager.startRanging() 到 JNI，再进入 Rust 管理器的 range_start()。

```
// native_ranging_start()，原文
let uci_manager = Dispatcher::get_uci_manager(env, obj, chip_id)?;
uci_manager.range_start(session_id as u32)
```

Rust 栈把 UCI command 编码后通过 UciHalAndroid::send_packet() 调用 IUwbChip.sendUciMessage()，并校验返回的写入长度。参考 HAL 用打开的设备文件写全帧。

```
// UwbChip::sendUciMessage()，成功写入部分原文
service_state
    .writer
    .write_all(data)
    .await
    .map(|_| data.len() as i32)
    .map_err(|_| binder::StatusCode::UNKNOWN_ERROR.into())
```

在本文 Cuttlefish 配置中，文件来自 ro.vendor.uwb.dev=/dev/hvc9。HAL 接收任务先读 4 字节 UCI header，按消息类型和长度补齐帧，通过 onUciMessage() 交还 Rust 栈。UCI response 回答某条命令的处理，session status notification 报告会话状态，ranging notification 才携带测量。Java 服务收到测量数据时按 sessionId 查原会话，再构造应用的测距报告。

```
// UwbSessionManager.onRangeDataNotificationReceived()，摘录
long sessionId = rangingData.getSessionId();
UwbSession uwbSession = getUwbSession((int) sessionId);
if (uwbSession != null) {
    mSessionNotificationManager.onRangingResult(uwbSession, rangingData);
    processRangeData(rangingData, uwbSession);
    handleRangingResultErrorStreakTimers(rangingData, uwbSession);
}
```

随后跨 Binder 回到 App 的 RangingManager，用 SessionHandle 找 RangingSession；它通过创建时保存的 Executor 执行 onReportReceived()。因此 UI 是否切线程由 Executor 决定。报告中还要检查每条 measurement 的状态，不能只看“有报告”就把数值当有效距离。

停止、关闭、权限变化和超时都可能产生不同回调。应用要在退出业务时关闭自己持有的 session，处理 onClosed() 与失败 reason；服务侧还维护调用者死亡与会话回收。HAL 里一个共享 chip client 的关闭，不能等同于每个 App 的单个会话关闭。参考 HAL 的 Binder death recipient 将 client state 复位为 Closed，也不意味着可以随意关掉持续接收的设备文件。

JNI 到 Rust 管理器 · UCI 到 AIDL HAL · 参考 HAL 的串行文件与接收任务 · 测量回到服务会话 · App Executor 收到报告

## 28.6 Thread：加入网络以后，数据还要怎样走

### Dataset 先跨 Binder 进入 OpenThread

Thread 是基于 IEEE 802.15.4 的低功耗 IPv6 Mesh 网络。这里的 Thread 是网络名称，不是 Java 的 Thread 类。Active Operational Dataset 包含网络的关键配置与凭据；它必须来自被授权加入的试验网络，不能在文章、日志或截图中公开真实 Network Key。

Java 的 ThreadNetworkController.join() 把 Dataset 与结果 receiver 交到服务。服务在 Binder 入口检查 THREAD_NETWORK_PRIVILEGED，用 mHandler.post() 切到 Thread Handler 执行，避免由多个 Binder 线程并发修改它的网络状态。

```
// ThreadNetworkControllerService.join()，核心原文
OperationReceiverWrapper receiverWrapper = new OperationReceiverWrapper(receiver);
mHandler.post(() -> joinInternal(activeDataset, receiverWrapper));
```

joinInternal() 将 Dataset 转为 Thread TLV 字节，通过 IOtDaemon.join() 交给 Native daemon。OtDaemonServer::join() 再把工作投递到自己的 task runner。**两次 post 是不同进程中的调度，不能画成同一个 Looper。** Native 侧先处理旧网络状态，再调用 OpenThread 设置 Active Dataset、启用 IPv6 接口和 Thread 栈。

```
// OtDaemonServer::joinInternal()，原文的三项核心操作；错误仍由 SuccessOrExit 处理
SuccessOrExit(error = otDatasetSetActiveTlvs(GetOtInstance(), &aNewDatasetTlvs),
              message = "Failed to set Active Operational Dataset");
SuccessOrExit(error = otIp6SetEnabled(GetOtInstance(), true),
              message = "Failed to bring up Thread interface");
SuccessOrExit(error = otThreadSetEnabled(GetOtInstance(), true),
              message = "Failed to bring up Thread stack");
```

这里保留的是调用及错误分支，未展开原文件里的布局空格。若已有不同 Dataset，源码会先离开旧网络并清理内存状态，再重新进入 join。已有相同网络时可直接完成。正常进行中的 join 保存 receiver；Native 观察到 attached 且活动 Dataset 非空时调用 onSuccess()。Java API 文档仍要求通过状态订阅观察网络变化，后续失联或重新附着也不是一次成功回调能够永远保证的。

getOtDaemon() 在初始化时传入 TUN fd、服务回调和网络配置，并登记 daemon 的 Binder death。daemon 退出后，服务把重建工作放回自己的 Handler；不能拿旧 fd 或旧 callback 的一次成功，证明新实例已经恢复网络。

Java join 与 Handler · Native join 调度与网络启用 · attached 后完成 join · TUN 与 daemon 初始化

### Spinel 的终点是 RCP，IPv6 的终点是对端

OpenThread 的 radio 路径用 Spinel 与 RCP 交换控制、状态与无线帧。Android 的 HalInterface 连接 IThreadChip/chipN，SendFrame() 调用 sendSpinelFrame()。HAL 的 ThreadChip 再按创建时的 URL 选择 SPI、HDLC 或 socket 实现。

```
// ThreadChip::sendSpinelFrame()，发送动作原文
error = mSpinelInterface->SendFrame(reinterpret_cast<const uint8_t*>(in_frame.data()),
                                    in_frame.size());
```

与 NFC/UWB 相同，HAL 正常返回只说明这段提交通过，并不等于已连上远端网络。收到 Spinel frame 后，HAL 的 handleReceivedFrame() 调用 onReceiveSpinelFrame()，OpenThread 更新协议与网络状态，daemon 再把状态通知 Java 服务。最后 OperationReceiverProxy 清除 Binder calling identity，并经请求者保存的 Executor 执行 OutcomeReceiver.onResult() 或 onError()。

参考默认入口会启动 ot-rcp 模拟进程，HDLC 把 Spinel frame 编码后通过 PTY 的 write() 发送；这是 Linux tty/伪终端之间的字节流。选择实体 UART/SPI URL 时则要继续查对应驱动与 GPIO/中断/固件。**模拟 RCP 走通，不证明实体天线和 802.15.4 射频已经通过验证。**

从普通应用看，用户数据仍从 IPv6 socket 发出；选择 Thread Network 后，Linux 的路由/TUN 与 OpenThread 协作，再经无线链到对端。不要把每个应用 UDP 包都画成 ThreadNetworkController.join() Binder 请求。Java 服务的 NetworkAgent/链路属性与 TUN 建立数据面，join 管配置和生命周期，socket 管后续业务流。

成功记录至少分三行：本次 join 操作结果；当前角色、网络和地址；指定 IPv6 对端是否收到带本轮标记的数据。只看到 Leader 或 Router 角色，不能证明上游可达；只看到 write() 成功，也不能证明收到了无线确认。

OpenThread 连接 AIDL 与发送 Spinel · HAL 接收与传输选择 · HDLC 编码与 write · Java 回调切 Executor

## 28.7 认出协议帧，才知道哪一个“成功”值得等

![Tag 和会话身份留在各自进程，NCI、UCI、Spinel 分别封装不同控制与数据，返回后再关联原对象](Android源码通关录28：NFC、UWB_与_Thread_网络_img_03.png)

从左侧 Android 对象看向中间的协议帧。Tag handle 用来查 NFC 服务中的标签；UWB 的 Java SessionHandle 用来查 App/服务会话，协议 sessionId 或 token 再关联控制器会话；Thread 的 Dataset 维护网络配置，操作 receiver 维护结果归属。**Binder 传对象引用或可序列化参数，设备传协议字节，两套身份不能混为一谈。**

这也说明了服务设计的取舍。让每个应用直接打开 UART，看似少了服务与 Binder，却会让发现策略、权限、帧边界、超时和共享控制器仲裁落到多个应用里。本版实现把这些责任集中在服务及协议栈，代价是更多异步交接。这是根据当前职责划分做的工程分析，未引用源码作者的设计动机。

正常退出也按拥有的资源分开处理：NFC Activity 撤销 Reader Mode，technology 收发结束关闭连接；UWB 关闭自己持有的 session；Thread 管理方有意离网时调用 leave，单纯注销状态观察者不应让整个网络离网。进程死亡由服务和 HAL 各自的 Binder death 逻辑兜底，不能依赖 Java finalizer。

![从功能与权限检查，经服务HAL、协议响应到业务证据和资源收尾的排查流程](Android源码通关录28：NFC、UWB_与_Thread_网络_img_04.png)

按图从上往下定位。如果失败在 feature 或权限，保留“此设备不能做这项实验”的结论；请求已到 HAL 后，才去看设备文件、模拟进程和协议超时。重复创建新的 App session 往往会掩盖原来的关联 ID，先保留这一轮的 handle、sessionId 和错误原因。

## 28.8 在普通应用里先完成一次可观察的 NFC 实验

### 建立能运行的探针

在 Android Studio 新建 Java 的 Empty Views Activity 工程，包名设为 dev.aosp.nearprobe，最低 SDK 23。使用工程已有的 Gradle/AGP 配置，保留现有主题，把清单中的 Activity 改为下面的 ProbeActivity，增加 NFC 权限和可选 feature。feature 的 required="false" 允许它安装到没有 NFC 的模拟器，应用会显示“不支持”，不会伪装读卡成功。

```
<uses-permission android:name="android.permission.NFC" />
<uses-feature android:name="android.hardware.nfc" android:required="false" />
<!-- 放在已有 application 内，移除原启动 Activity 的 MAIN/LAUNCHER 过滤器 -->
<activity android:name=".ProbeActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

保存 app/src/main/java/dev/aosp/nearprobe/ProbeActivity.java。这份探针仅识别标签与技术列表，不发送未知 APDU，不使用 UWB/Thread 隐藏 API。

```
package dev.aosp.nearprobe;

import android.app.Activity;
import android.content.pm.PackageManager;
import android.nfc.NfcAdapter;
import android.os.Bundle;
import android.widget.TextView;
import java.util.Arrays;

/** 读取自有测试标签，明确区分功能不存在、未开启和已发现。 */
public final class ProbeActivity extends Activity {
    private TextView result;
    private NfcAdapter adapter;

    @Override public void onCreate(Bundle state) {
        super.onCreate(state);
        result = new TextView(this);
        result.setPadding(32, 48, 32, 32);
        setContentView(result);
        PackageManager pm = getPackageManager();
        result.setText("UWB feature=" + pm.hasSystemFeature("android.hardware.uwb")
                + "\nThread feature="
                + pm.hasSystemFeature("android.hardware.thread_network"));
        adapter = NfcAdapter.getDefaultAdapter(this);
    }

    @Override protected void onResume() {
        super.onResume();
        if (adapter == null) {
            result.append("\nNFC：设备不支持，停止读卡实验");
            return;
        }
        if (!adapter.isEnabled()) {
            result.append("\nNFC：尚未开启，请在系统设置开启后返回");
            return;
        }
        result.append("\nNFC：等待自有 NFC-A/B 测试标签");
        adapter.enableReaderMode(this, tag -> {
            byte[] id = tag.getId();
            StringBuilder hex = new StringBuilder();
            if (id != null) for (byte b : id) hex.append(String.format("%02X", b & 0xff));
            String text = "\n发现标签：" + hex + "\n" + Arrays.toString(tag.getTechList());
            runOnUiThread(() -> result.append(text));
        }, NfcAdapter.FLAG_READER_NFC_A | NfcAdapter.FLAG_READER_NFC_B, null);
    }

    @Override protected void onPause() {
        if (adapter != null) adapter.disableReaderMode(this);
        super.onPause();
    }
}
```

在宿主终端、工程根目录执行。把 SERIAL 换成 adb devices -l 中已授权的专用试验设备；安装会新增或更新本示例，启动会打开它的界面。

```
adb devices -l
SERIAL=your-test-device
APK=app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:assembleDebug && \
    test -s "$APK" && \
    adb -s "$SERIAL" install -r "$APK" && \
    adb -s "$SERIAL" shell am start -W -n dev.aosp.nearprobe/.ProbeActivity
```

命令按条件推进：本轮构建成功、APK 非空且安装成功后才启动。任一步失败就停在该步，先处理错误，不继续用旧 APK 或旧安装包作本轮证据。

成功判据是 Activity 正常打开、功能状态与设备一致。实体 NFC 设备上，开启 NFC、保持 Activity 在前台，把自己的 NFC-A/B 测试标签靠近天线区域，应出现本轮标签 ID 与技术列表。移到后台并撤销 Reader Mode 后，再次靠近标签，不应继续由这个页面接收新的发现事件；撤销前已在途的回调或排队中的 UI 更新仍可能迟到，要按本轮标签和时刻区分。没有 NFC 的标准模拟器显示“不支持”是正确的失败分支，不能据此判断源码链有缺陷。此实验只验发现和生命周期，不验安全身份、数据交换、UWB 测距或 Thread 组网。

### 看系统状态，不把诊断入口当通用命令

在同一宿主终端初始化设备变量后做只读检查。cmd ... help 先看当前版本支持什么，不直接套用另一个版本的 start/join 参数。

```
SERIAL=your-test-device
adb -s "$SERIAL" shell pm list features
adb -s "$SERIAL" shell service list
adb -s "$SERIAL" shell dumpsys nfc
adb -s "$SERIAL" shell dumpsys uwb
adb -s "$SERIAL" shell dumpsys thread_network
adb -s "$SERIAL" shell cmd uwb help
adb -s "$SERIAL" shell cmd thread_network help
```

Can't find service、权限错误、没有 feature，是不同结果，分别记录。对照本章选定的 Cuttlefish 后端，还可以读取 ro.vendor.uwb.dev 和产品声明；普通 shell 看不见受保护设备文件时先核权限，不靠修改 SELinux 来“验证”。

UWB 的完整验证需要有支持的两端、同一套会话参数与相应测试权限。顺序是 open 成功、start 成功、收到有效 measurement、stop、close；记录这一轮的会话标识及失败 reason。虚拟设备即使能回应 UCI，也不能用它的数值证明实体测距精度。

Thread 的完整验证需要启用该模块与 HAL 的镜像、有管理权限的测试调用方、授权的 Dataset 及可达的测试对端。先订阅状态，再 join，核角色与地址，最后在已确认的网络上发送带轮次标记的 IPv6 数据，由对端确认接收。离网测试会改变设备当前网络，只在专用环境执行；注销回调和离网是两项不同操作。

本章完成的是固定源码路径与静态示例整理，未在此处执行 Android 构建、安装、射频测量或组网。命令与成功判据供读者复做，实际运行记录需写入自己的实验记录。

## 28.9 再遇到“靠近了却没反应”，先找丢在哪一段

NFC 先区分没发现、发现后 technology 不匹配、收发超时与标签离场；UWB 先区分没开会话、没开始、报告无效；Thread 先区分权限与配置、附着状态、应用数据是否送达。把当前操作的关联标识保留下来，再沿服务、协议栈、HAL 和真实后端去查，就能判断下一份证据应该来自哪里。

三个功能的共同点在 Android 的服务与进程协作，差别留在协议和设备。看到一条 write() 成功时，最值得接着问的是：**哪一种响应，才表示我刚才那件事真的完成了？**

## 参考资料

• Android NFC 概览

• AOSP UWB 架构与系统/应用 API

• Jetpack UWB

• 本章 NFC 固定源码

• 本章 UWB 固定源码

• Thread 的 Java 与服务实现

• OpenThread 的 Android HAL 适配

• Thread daemon 实现
