原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247485052&idx=1&sn=5672af1b392eb3d35737009ae1c8a248&chksm=fb64de92cc13578464725dc17036d51c9b12d0ded0892ef864e48719f7f5a0f25b6f72228dd2

# Android源码通关录26：AVF 与 pKVM

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-25 17:23

![封面图](Android源码通关录26：AVF_与_pKVM_img_05.jpg)

调用 VirtualMachine.run() 返回了，虚拟机里的程序就能接请求了吗？还不能。宿主先创建 VM 的远端句柄，再启动 crosvm；guest 完成自己的启动和载荷准备后，才把 ready 通知送回应用。**run()、onPayloadReady()、业务返回值分别回答“发起了没有”“载荷声明就绪了没有”“这次工作完成了没有”。**

AVF（Android Virtualization Framework）把这段启动和通信组织成 Android 可管理的能力。pKVM 则在支持的 Arm 设备上约束宿主对受保护 VM 内存的访问。前者管理“怎么启动和收尾”，后者决定“谁能访问哪一页”。创建普通 KVM 虚拟机，并不能证明已经获得 pKVM 的保护。

本章用同一个 Microdroid 载荷的启动、ready 和停止串起这些关系。遇到“VM 已启动但业务连不上”，先找本次 CID 对应的 ready 通知；CID 是 VM 的 vsock 通信标识，不是宿主进程 PID。具体诊断入口见 26.7。

## 26.1 从宿主调用和 guest 载荷认识 AVF

Microdroid 是供虚拟机内运行载荷的精简 Android 环境；这里的 VM 不是 ART 执行 Java 字节码时所说的 Java 虚拟机。App 中的 Java 对象管理另一套 guest 系统。它可以有自己的 Linux 内核、进程和地址空间。

AVF 的 VirtualMachineManager 在本章版本标为 **SystemApi**，要求设备声明 virtualization framework 特性。它不能直接当成普通 Android Studio 公共 SDK API 使用。下例说明已有系统应用如何组织调用，省略了宿主界面与错误展示；它要求相应系统 API 编译环境、MANAGE_VIRTUAL_MACHINE 权限、支持 AVF 的镜像，以及本 App APK 中真实存在的 payload 库。

```
// 系统应用中的调用形状，放到工作线程执行。
VirtualMachineManager manager =
        context.getSystemService(VirtualMachineManager.class);
VirtualMachineConfig config = new VirtualMachineConfig.Builder(context)
        .setPayloadBinaryName("libchapter26_payload.so")
        .setProtectedVm(true)
        .build();
VirtualMachine vm = manager.getOrCreate("chapter26", config);
if (!vm.getConfig().isProtectedVm()) {
    throw new IllegalStateException("已有实例不是 protected VM；请先核对实例配置");
}
vm.setCallback(callbackExecutor, callback);
vm.run();
```

getOrCreate() 的名称用于找本 App 私有目录里的实例配置和相关文件。**同名实例已存在时，它直接返回原实例，新 Builder 的 config 不会覆盖旧配置。** 因此片段核对返回对象的实际保护模式；更改载荷等配置也要核对实际实例。不要为使示例跑通自动删除旧实例，删除会丢失持久数据与实例身份。setProtectedVm(true) 要求设备支持受保护 VM；不支持时 Builder 就可能抛出异常。**不能在失败后悄悄改成 false，再把软件跑通称为受保护 VM 验证。** 调试级别也影响保护边界：本版 API 注释明确指出，开启调试的 protected VM 仍可能经调试通道暴露内部数据。

来源：管理器的 API 与私有实例说明 · protected 与调试条件

guest 的载荷则是原生程序入口，不是宿主 Activity 的一个方法。AOSP 自带 EmptyPayloadApp 的核心代码如下；删去了信号处理与标准输出配置：

```
// EmptyPayloadApp/empty_binary.cpp，AVmPayload_main() 摘录
printf("Hello Microdroid\n");
AVmPayload_notifyPayloadReady();
for (;;) {
    pause();
}
```

这里先通知 ready，再等待。Hello Microdroid 能说明载荷入口运行到了打印位置；ready 需要后面的通知链也成功。载荷一直等待，因此这个示例不会自己产生正常业务返回；主动停止时也不要期待它像自然返回那样给出成功退出码。

来源：EmptyPayloadApp 载荷入口

## 26.2 整体架构把宿主和 guest 分开

![AVF整体架构，区分宿主应用、virtmgr、crosvm、guest与pKVM边界](Android源码通关录26：AVF_与_pKVM_img_01.png)

先沿左侧看宿主管理链。Java 框架包装位于调用 App 进程中，通过 JNI 准备连接，向私有 virtmgr 进程发送 AIDL 调用。virtmgr 创建 VM 记录和配置，启动另一个 crosvm 进程。crosvm 是虚拟机监控器，负责 vCPU 的运行组织和虚拟设备后端；它通过 KVM 驱动接口请求内核进入 guest。

右侧是 Microdroid。guest 有自己的内核与用户空间，microdroid_manager 负责载荷准备及其生命周期通知。它和宿主之间使用 vsock。vsock 为虚拟机提供套接字地址空间，连接使用 CID 和端口；guest 不必先取得一个普通局域网 IP。

**本章的 VM 控制主路没有一个“Virtualization HAL”必经层。** Java 到 virtmgr 使用 Binder RPC，crosvm 到内核使用 KVM ioctl。设备直通、厂商服务和其他功能可能带来额外接口，不能把这些可选能力串成本例的统一调用层。

在 Arm protected 分支，pKVM 的关键保护逻辑位于 EL2。EL2 是 Arm 的一个异常级别，在这里承载 Hypervisor，负责虚拟化控制；宿主 Linux 与 guest Linux 的相关内存访问受其约束。Arm 异常级别与 pKVM 架构说明了这层关系。图中的层带表达软件职责，进程名称表达运行归属，不能把 Java、JNI、Native 理解成三个必然换线程的执行地点。

## 26.3 全章时序区分启动、ready 和停止

![AVF全章时序，从宿主创建VM到guest通知ready并完成停止清理](Android源码通关录26：AVF_与_pKVM_img_02.png)

前三次交接先准备服务连接、VM 句柄和回调。启动之后，crosvm 的 vCPU 线程才通过 KVM 运行 guest。guest 用户空间负责验证与装载载荷，并在符合条件时发出 ready。图中把自然结束与主动 stop() 分列为两种收尾路径，不能按图的纵向位置理解为“自然结束后还一定要 stop”。

这也解释了调用线程的变化。宿主工作线程调用 run()，virtmgr 的 RPC 接收线程处理配置和启动，crosvm 的 vCPU 线程运行虚拟 CPU；guest 内核再调度自己的载荷。通知回宿主之后，Java 包装把业务回调投递到应用提供的 Executor。**Executor 决定最终回调在哪个宿主线程执行，guest 的载荷线程不会直接执行 App 的 Java 回调。**

## 26.4 Java 对象怎样取得真正的 VM 句柄

### 服务对象先经 JNI 创建连接

本章阅读的 Virtualization 模块固定在提交 22f1c9ee92b146e10c8f5e71338618f77ab1631e。它的 Java VirtualizationService 与全局系统服务名称相近，本节先看 App 内的连接包装。

```
// VirtualizationService 构造函数，删节
int clientFd = nativeSpawn();
if (clientFd < 0) {
    throw new VirtualMachineException("Could not spawn Virtualization Manager");
}
mClientFd = ParcelFileDescriptor.adoptFd(clientFd);
IBinder binder = nativeConnect(mClientFd.getFd());
mBinder = IVirtualizationService.Stub.asInterface(binder);
```

nativeSpawn() 最终调用 libvmclient，创建 socket pair 并启动 virtmgr。返回的 FD 是宿主这一端的 Unix domain socket（UDS）连接。adoptFd() 表示 Java 包装接管这个 FD 的关闭责任；它不是 guest 内存地址。

JNI 的连接部分使用 Binder RPC：

```
// VirtualizationService_nativeConnect() 摘录
RpcSessionHandle session;
ARpcSession_setFileDescriptorTransportMode(
        session.get(), ARpcSession_FileDescriptorTransportMode::Unix);
ARpcSession_setMaxIncomingThreads(session.get(), VIRTMGR_THREADS);
auto client = ARpcSession_setupUnixDomainBootstrapClient(session.get(), clientFd);
return AIBinder_toJavaBinder(env, client);
```

**AIDL 描述方法，不自动规定底层一定经过 /dev/binder。** 这里 Binder RPC 把事务放在 socket 上。virtmgr 还会联系宿主全局 virtualizationservice 处理跨实例资源与权限等事务，那是另一条关系，不应省略成“App 直接从 system_server 拿到同一个 VM 对象”。

来源：Java 服务连接 · JNI 的 UDS Binder RPC · libvmclient 启动 virtmgr

### run 把配置换成远端句柄，再登记回调

已有 VirtualMachine Java 实例，不表示 crosvm 已存在。run() 先把应用配置转换成 AIDL 配置，打开并传递载荷及实例所需的文件，再调用服务：

```
// VirtualMachine.run() 中创建并启动远端 VM 的连续片段，删节
mVirtualMachine =
        service.createVm(vmConfigParcel, consoleOutFd, consoleInFd, mLogWriter, null);
mCid = mVirtualMachine.getCid();
mCallbackTranslator =
        new CallbackTranslator(this, service, mConfiguredCallback, mConfiguredCallbackExecutor);
mVirtualMachine.registerCallback(mCallbackTranslator);
// 此间还登记服务与 VM 的死亡接收器。
mVirtualMachine.start();
```

在这段摘录之前，createVirtualMachineConfigForAppFrom() 已把应用配置转换为 vmConfigParcel；其中描述 APK、载荷和实例配置。服务收到文件描述符后操作的是自己进程中有效的句柄，跨进程不共享 Java 对象的地址。mVirtualMachine 则是返回给宿主的 AIDL 代理，CID 由下文的全局服务分配，再由这个代理读回。

回调必须在启动前登记，否则 guest 很快启动时，宿主可能还没有接收 ready 的对象。随后登记的死亡接收器处理服务异常消失，不能拿正常 payload 的退出码代替服务死亡原因。

服务端 createVm() 转入 create_vm_internal()，提取调用方身份、配置、实例标识。普通分支会调用下面的 create_vm_context()，向宿主的**全局 virtualizationservice 进程**申请上下文：

```
// 私有 virtmgr 中 create_vm_context() 的完整方法
fn create_vm_context(&self) -> binder::Result<(Cid, PathBuf)> {
    let vm_context = global_service().unwrap().allocateVmContext()?;
    let cid = vm_context.cid as Cid;
    let temp_dir: PathBuf = vm_context.tempDir.clone().into();
    Ok((cid, temp_dir))
}
```

全局服务分配 CID 与临时目录，并在分配上下文时检查管理权限。virtmgr 接住这两个值后才继续组织本次 VM；Java 稍后读到的 CID 来源于这里。early_virtmgr 是启动期的另一分支，它使用 create_early_vm_context()，不能把普通 App 场景的全局服务请求照搬过去。 上下文分配与两条分支

对 AppConfig，virtmgr 还要求宿主侧 VirtualMachineService 监听 guest 的生命周期通知。创建成功返回的只是可启动对象，真正运行仍由下一次 start() 触发。

来源：run 中的配置、对象与调用顺序 · createVm 入口 · 内部 VM 记录的形成

## 26.5 crosvm 怎样把一次启动交给 KVM

virtmgr 的 IVirtualMachine.start() 先为需要的 VM 准备宿主生命周期服务。它按 CID 建立 vsock RPC server，再调用 VmInstance.start()。后者只允许从合适的状态启动，启动失败会留下失败状态。

```
// VmState::start()，保留决定执行路径的片段
let state = mem::replace(self, VmState::Failed);
if let VmState::NotStarted { config } = state {
    let mut config = *config;
    // 省略设备后端与清理器准备。
    let child = Arc::new(run_vm(config, &instance.crosvm_control_socket_path)?);
    // 后续登记退出监视等任务。
}
```

run_vm() 根据配置形成 crosvm 命令，保留 APK、镜像、控制 socket 等必要 FD，SharedChild::spawn() 启动子进程。protected 选项也在这一步转换为 crosvm 参数。这里既有宿主普通文件，也有 guest 将要使用的虚拟磁盘；**把一个镜像 FD 传给 crosvm，不等于宿主和 guest 可以任意互读私有 RAM。**

来源：启动监听与 VM · 状态转换与 crosvm 创建 · crosvm 进程及 FD

### VM FD、vCPU FD 和一次 KVM_RUN

本地 crosvm 固定在提交 c7dd8d6950912fa5e6fde7ec2d1616e0ddc090f8。在 KVM 后端，KvmVm::new() 向 /dev/kvm 对应的 KVM FD 发出创建请求：

```
// KvmVm::new() 摘录
let ret = unsafe {
    ioctl_with_val(
        kvm,
        KVM_CREATE_VM,
        kvm.get_vm_type(cfg.protection_type)? as c_ulong,
    )
};
if ret < 0 {
    return errno_result();
}
let vm_descriptor = unsafe { SafeDescriptor::from_raw_descriptor(ret) };
```

ioctl 是向设备文件发送带命令号的控制请求。这里返回的整数成为 **VM FD**。再向 VM FD 请求 KVM_CREATE_VCPU，取得某个虚拟 CPU 的 FD。它们都是内核对象句柄，和 Java VirtualMachine 的对象地址、CID 各不相同。

vCPU 的运行方法把控制权交到驱动：

```
// KvmVcpu 的 Vcpu::run()，摘录
let ret = unsafe { ioctl(self, KVM_RUN) };
if ret != 0 {
    return errno_result();
}
let run = unsafe { &mut *(self.run_mmap.as_ptr() as *mut kvm_run) };
```

调用者此时是宿主的 vCPU 线程。进入内核后执行虚拟 CPU，遇到需要用户态处理的退出条件再返回；crosvm 根据 kvm_run 中的退出信息继续处理设备或其他事件。一次 KVM_RUN 返回不代表“整个虚拟机任务已结束”。宿主线程还会受 Linux 调度影响，guest 里的进程也由 guest 内核独立调度。

来源：VM 创建 ioctl · vCPU 创建 · KVM_RUN 与退出区

### 内核怎样接住这些 ioctl

本章另取 kernel/common 提交 3ec022196c4e9d5c1434599cdda63f622dd6f586 的实现说明内核交接。它是阅读基线，未证明与某台 Arm 实验设备的运行镜像匹配。通用 kvm_dev_ioctl() 将 KVM_CREATE_VM 转入 kvm_dev_ioctl_create_vm(arg)，再由 VM 创建过程调用架构初始化。vCPU FD 的 ioctl 则进入另一套分派：

```
/* kvm_vcpu_ioctl() 的 KVM_RUN 分支，省略 PID 与状态处理 */
case KVM_RUN: {
    /* 检查参数并记录正在执行该 vCPU 的宿主线程。 */
    r = kvm_arch_vcpu_ioctl_run(vcpu);
    /* 后续恢复运行标记并解锁。 */
```

上面的代码是分支摘要，省略了分支尾部。**kvm_arch_vcpu_ioctl_run() 才把通用 KVM 分派交给 CPU 架构实现。** 在 Arm 的 VM 初始化中，pkvm_init_host_vm(kvm, type) 接收类型，再建立相应 stage-2 管理结构。不能把 x86 的 KVM 成功运行当成执行了这段 Arm 初始化。

来源：通用设备 ioctl · vCPU RUN 分派 · Arm 初始化

### pKVM 约束的是内存访问权

Arm 的 get_vm_type() 根据 protection_type.isolates_memory() 添加 KVM_VM_TYPE_ARM_PROTECTED。这个标志随 KVM_CREATE_VM 进入相应内核分支。普通 KVM 模式和 Arm protected 模式共享一部分管理接口，安全边界却不同。

![pKVM内存原理，区分宿主视图、guest私有页和显式共享页](Android源码通关录26：AVF_与_pKVM_img_03.png)

从右侧私有页开始看。pKVM 管理页的所有权和 stage-2 映射，限制宿主访问受保护 guest 的私有页。需要与宿主 I/O 后端交换数据时，guest 按协议共享指定内存；共享之后的那部分内容具有不同的可见性。回收给宿主的页也要满足安全清理约束。固定内核中的 __pkvm_guest_share_host() 先检查 guest 当前持有页的状态，再将 guest 侧变为 PKVM_PAGE_SHARED_OWNED、host 侧变为 PKVM_PAGE_SHARED_BORROWED；不是只把某个指针传给 host。对应的 unshare 路径撤销共享。 共享页状态转换 · 撤销共享

从这条路径可以看出，若只靠宿主进程的普通访问权限隔离，宿主内核仍在信任范围里；把保护放到 EL2，可以收窄这一信任范围。代价是页状态转换、共享协议及启动信任链都更复杂。**这保护不了宿主拒绝提供 CPU 时间或 I/O 的可用性，也不等于载荷可以无条件信任来自宿主的数据。** 这些是安全模型的边界，不能用一次成功启动证明全部安全性质。

pvmfw 是受保护 VM 的启动固件，承担早期启动信任链中的职责；Microdroid 的载荷校验再建立自己的执行条件。它们与运行时内存访问控制配合，不应把 pKVM 简化成“启动时检查一次签名”。本节解释选定的 Arm 路径；本机 SDK Emulator 的 x86_64 镜像和 Kernel 记录不构成这条 protected 路径的运行证据。

来源：Arm VM 类型 · AVF 内存与启动架构 · AVF 安全模型

## 26.6 ready 怎样回到宿主回调线程

载荷调用 AVmPayload_notifyPayloadReady()，libvm_payload 把请求交给 guest 内的 payload service。这个服务由 microdroid_manager 提供。本版还支持多任务：它先累计准备好的任务数，所有任务都 ready 时才向宿主通知。

```
// guest VmPayloadService::notifyPayloadReady()，删节
let tasks_ready = self.shared.tasks_ready.fetch_add(1, Ordering::SeqCst) + 1;
if tasks_ready == self.shared.total_tasks {
    self.shared.virtual_machine_service.notifyPayloadReady()
} else {
    Ok(())
}
```

virtual_machine_service 对应宿主 virtmgr 中的生命周期服务，通信使用前面建立的 vsock Binder RPC。宿主接收后把该 VM 的 payload 状态改为 Ready，并遍历已登记回调：

```
// 宿主 VirtualMachineService::notifyPayloadReady() 摘录
let vm = &self.vm_instance;
let cid = vm.cid;
vm.update_payload_state(PayloadState::Ready)
    .or_binder_exception(ExceptionCode::ILLEGAL_STATE)?;
vm.callbacks.notify_payload_ready(cid);
```

Java 的 CallbackTranslator.onPayloadReady() 再调用 executeCallback()。真正决定应用代码执行线程的是下面的投递：

```
// CallbackTranslator.executeCallback()，省略快照读取
if (callback == null || executor == null || vm == null) {
    return;
}
final long restoreToken = Binder.clearCallingIdentity();
try {
    executor.execute(() -> fn.apply(callback, vm));
} finally {
    Binder.restoreCallingIdentity(restoreToken);
}
```

选择单线程 Executor 时，前一个回调占住线程，ready 的业务处理就可能继续排队。底层已通知和应用回调已执行，仍是两个可分开的时间点。UI 更新应按宿主 UI 线程规则处理，不能因为回调来自系统就直接在任意 Executor 中改 View。

ready 只代表载荷声明的就绪点。若它实际提供一个 vsock 业务服务，服务实现应在可接请求后再通知；宿主在 ready 之后通过约定端口连接，并以业务协议的结果验收。生命周期服务的 CID/端口与业务服务端口也应分开记录，不能把生命周期通知当成业务响应。

来源：payload 通知入口 · guest 累计 ready · 宿主更新状态 · Java 回调投递

## 26.7 在支持设备上区分能力、启动与完成

普通 SDK 模拟器适合观察 App 生命周期，不保证提供本章的系统 API、AVF APEX、嵌套虚拟化或受保护 VM 能力。先在已有的专用测试设备查询条件，暂时不要刷机或修改 Bootloader。以下命令在宿主 Linux 终端执行，SERIAL 来自 adb devices -l：

```
adb devices -l
SERIAL=your-test-device
adb -s "$SERIAL" shell pm list features | grep virtualization
adb -s "$SERIAL" shell getprop ro.hypervisor.vm.supported
adb -s "$SERIAL" shell getprop ro.hypervisor.protected_vm.supported
adb -s "$SERIAL" shell ls /apex/com.android.virt/bin/vm
adb -s "$SERIAL" shell /apex/com.android.virt/bin/vm --help
```

特性、属性和二进制分别说明不同配置，任一项存在都不能单独证明 protected VM 能启动。还要核对目标镜像、CPU 架构、内核配置、权限及实际运行结果。本版 getting_started 文档明确说明所列 Cuttlefish 场景仅支持 non-protected VM；不要把它的成功日志借给 Arm pKVM。

### 用系统自带载荷看一次 ready

在明确支持 AVF、允许启动实验 VM 的专用设备上，可使用本版自带 EmptyPayloadApp。先读该设备 vm run-microdroid --help，确认当前版本的选项。下面是本地源码对应的 protected 场景教学命令，会创建临时工作文件并启动一个新 VM，**不是本轮已执行的记录**：

```
# 终端 A：保持运行，观察同一次启动的控制台和 CID。
adb -s "$SERIAL" shell \
    /apex/com.android.virt/bin/vm run-microdroid --protected --debug full
```

--debug full 只用于调试观察，不能把这个配置的调试通道当成生产隔离证明。只支持 non-protected 的测试目标，应在独立记录中按它的能力运行 non-protected 场景，而不要声称完成了本节 protected 验证。

新开终端 B 时重新设置设备变量：

```
SERIAL=your-test-device
adb -s "$SERIAL" shell /apex/com.android.virt/bin/vm list
adb -s "$SERIAL" logcat -T 300 -s virtmgr crosvm microdroid_manager
```

将终端 A 打印的 CID 与 VM 列表和日志对应。预期先出现 VM 创建/启动证据，guest 输出 Hello Microdroid，再出现包含 reported payload is ready 的宿主通知。不同镜像日志级别和 tag 可能不同；没有看到某个 tag 的日志，不能直接判定 VM 没有执行。

| 现象 | 先检查什么 | 能判断到哪里 |
| --- | --- | --- |
| Builder 报不支持 protected | 实际设备能力、架构、镜像配置 | 请求尚未到载荷执行 |
| 权限异常或 virtmgr 无法启动 | 系统 API 编译范围、MANAGE_VIRTUAL_MACHINE、SELinux 拒绝 | 连接或授权失败，不是 guest 崩溃 |
| crosvm 出现但没有 ready | 本次 CID、guest 控制台、载荷校验与启动错误 | 宿主监控器存在不等于 payload 就绪 |
| ready 已通知，应用还没收到 | CallbackTranslator、应用 Executor 是否阻塞或已关闭 | 区分底层事件与 Java 业务回调 |
| onStopped 到了但没有正常结果 | 停止原因、onError、是否主动 stop 或服务死亡 | 停止不代表业务成功 |

本章只做了源码与教学命令的静态核对，没有在设备启动 VM，也没有采集 protected guest 内存访问或性能数据。成功判据是读者在自己的匹配设备上取得对应证据，不是照抄一份历史输出。

## 26.8 停止以后，哪些东西需要归还

![AVF生命周期流程，区分配置失败、ready、正常退出、主动停止与异常清理](Android源码通关录26：AVF_与_pKVM_img_04.png)

onPayloadFinished(exitCode) 由载荷结束通知产生，描述载荷的返回结果；onStopped() 则描述 VM 停止。主动 stop()、服务死亡或 VM 启动失败，都可能没有正常的业务结束结果。

Java 的 stop() 在工作线程上调用远端停止，再执行 dropVm() 清理本地运行句柄。virtmgr 的 stop() 进入 VmInstance.kill()；crosvm 子进程退出后，监视器清理临时资源并通知客户端。持久的实例文件仍可能保留，供以后按同名恢复；删除实例是另外一个动作。

```
// VirtualMachine.stop() 中运行状态分支，删节
if (getStatus() == STATUS_RUNNING) {
    mVirtualMachine.stop();
    dropVm();
    return;
}
```

关闭连接、释放 VM 和结束 Executor 也要按所有权处理。先让需要的停止通知与清理有机会执行，再关闭应用自己创建的 Executor；不要在等待同一 Executor 上的回调时把它阻塞死。Java 连接包装持有的 client FD 和 Cleaner 负责服务连接生命周期，不应把 GC 当成业务层明确停止的可靠时钟。

如果使用前面的 shell 实验，在终端 A 按 Ctrl+C 结束本次控制命令后，再通过 vm list 回查本次 CID。本版 vm 没有按 CID 停止 VM 的子命令，stop-adbd 只停止 guest adbd。正常收尾依赖控制端释放 VM 引用；按下本地 Ctrl+C，并不能单独证明远端控制端已经退出。若 CID 仍在，先保存本次 CID、列表和终端 A 的状态，核对控制端是否确已退出，暂不启动下一轮实验。仍未完成清理时，应由实际持有这一实例的管理客户端调用 stop()，或使用目标设备已核实的专用管理入口；不能用宽泛的 killall crosvm 清理其他实验。本版命令定义与控制端持有 VM 的生命周期给出对应依据。

需要自然完成、退出码或 vsock 业务返回时，换成会自然结束或真正提供业务服务的载荷，并单独记录测试范围。EmptyPayloadApp 的等待循环不能替代它们。

来源：Java stop 与工作线程约束 · 服务端 stop · 退出监视与资源清理

回到最初的问题：run() 返回，只能说明宿主侧启动调用走过了对应阶段。要接业务，看本次 CID 的 ready；要确认工作完成，看业务协议或 payload 的结果；要归还运行资源，看 VM 的停止与清理。将这几个信号分开，再沿对应进程和线程找证据，AVF 的管理链与 pKVM 的保护边界就不会混在一起。

## 参考资料

• AOSP · Android Virtualization Framework

• AOSP · AVF 架构

• AOSP · AVF 安全模型

• 本章固定版 · AVF getting_started

• 本章固定版 · Microdroid 与载荷

• 本章固定版 · VM 生命周期接口

• Linux · KVM API
