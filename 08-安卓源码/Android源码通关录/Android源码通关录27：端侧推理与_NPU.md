原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247485053&idx=1&sn=144a1fcd2ff9bf9d361e6986847460fd&chksm=fb64de93cc13578540a5e2808f96b1a4ff551848706d5a703944a4b9e3ff32155d4ca034a9e6

# Android源码通关录27：端侧推理与 NPU

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-25 17:23

![封面图](Android源码通关录27：端侧推理与_NPU_img_05.jpg)

一个模型算出了正确结果，就能证明手机的 NPU 工作了吗？不能。相同的输入、模型和输出，可以由 CPU 软件执行器完成，也可以交给设备驱动。**结果正确、选择了什么设备、真实工作落在哪个后端，是三个需要分别确认的问题。**

本章先让普通 App 计算一个小到可以心算的模型：[1,2,3,4] + [10,20,30,40]。预期输出是 [11,22,33,44]。我们明确选择 NNAPI 的 CPU 设备，读通 Java、JNI、Native Runtime 与输出返回；再看硬件设备分支怎样跨越 NeuralNetworks HAL，以及本版 NpuManager 如何管理加载预算、调度与内存分配。

NpuManager 并不是 NNAPI 每次计算的必经服务。本版 NPU HAL 的 IScheduling 负责优先级和工作事件，也不提供统一的“把模型传进来计算”方法。把名字里带 NPU 的模块都串成一条箭头，会混淆它们的职责。

## 27.1 用一次 ADD 分清模型、tensor 和执行设备

模型在这里是一份计算关系：两个输入做 ADD，再产生一个输出。tensor 是带有数据类型和形状的数据；例子中类型是 FLOAT32，形状是 [4]，因此每个输入和输出都包含 4 个 float。它没有训练过程，也不需要下载权重。这样的模型适合检查调用链，不能据此评价大模型推理性能。

NNAPI（Neural Networks API）提供 C 语言 NDK 接口，普通 Java App 需要自己写 JNI 包装或使用上层推理库。不存在一个公共的 android.nnapi.NpuManager.run() 可以包办这些步骤。

NNAPI 在 Android 15 已弃用，但弃用并不等于所有现有接口立刻消失。本章把它用作固定 AOSP 源码与后端边界的学习对象；新产品的推理方案应另按当前 Runtime、硬件和官方迁移资料选择，不能把这个教学例子当成新项目的选型结论。 NNAPI 官方说明 · 迁移说明

下列代码来自本章完整 JNI 示例的连续步骤；前面已经建立并结束模型描述，cpu 是通过设备枚举找到且 type 为 ANEURALNETWORKS_DEVICE_CPU 的设备，h 统一持有并释放本轮句柄：

```
const ANeuralNetworksDevice* devices[] = {cpu};
check(ANeuralNetworksCompilation_createForDevices(
        h.model, devices, 1, &h.compilation), "explicit CPU compilation");
check(ANeuralNetworksCompilation_finish(h.compilation), "compilation finish");
check(ANeuralNetworksExecution_create(h.compilation, &h.execution), "execution create");
const float a[] = {1, 2, 3, 4}, b[] = {10, 20, 30, 40};
float output[4] = {};
check(ANeuralNetworksExecution_setInput(h.execution, 0, nullptr, a, sizeof(a)), "input A");
check(ANeuralNetworksExecution_setInput(h.execution, 1, nullptr, b, sizeof(b)), "input B");
check(ANeuralNetworksExecution_setOutput(
        h.execution, 0, nullptr, output, sizeof(output)), "output");
check(ANeuralNetworksExecution_compute(h.execution), "compute");
```

check() 在每一步状态非成功时抛出包含阶段与状态码的异常；完整示例在 JNI 出口把它变成可见的失败文字。**compute() 成功返回以后才读取 output。** 指针对应的数组一直活到同步计算结束，不能在提交后提前离开作用域。

显式选 CPU 是有意的对照条件。没有真实硬件设备时，普通模拟器仍可帮助学习计算和生命周期；输出正确不再被误写成“模拟器验证了 NPU 驱动”。完整文件和 Android Studio 跟做方法在 27.8。

## 27.2 整体架构把执行链和管理链分开

![端侧推理整体架构，区分CPU执行、NeuralNetworks HAL硬件路径与NpuManager管理路径](Android源码通关录27：端侧推理与_NPU_img_01.png)

先沿左侧普通 App 往下读。Java 的按钮事件把任务交给工作线程，经本章自写 JNI 进入 libneuralnetworks.so。Runtime 形成模型、编译计划与本次执行。选 CPU 时，执行器在 App 进程里计算；进入 Linux 的是普通进程调度和内存管理，没有一个专属“NPU ioctl”必经步骤。

改选 Runtime 能识别的硬件设备时，中间的 Driver 适配可以通过 NeuralNetworks HAL 与厂商进程交互。HAL 的 IDevice、IPreparedModel 描述能力、模型准备和执行协议；HAL 实现再决定使用什么设备、驱动、固件与同步方式。**NeuralNetworks HAL 的 driver 通常指用户空间实现，不能直接等同于 Linux 内核驱动。**

右侧是另一条管理链。客户端进程中的 NpuManager 持有服务代理和回调 Executor；跨 Binder 后，system_server 的 NpuManagerServiceImpl 接收请求并执行管理策略。它在本版提供加载建议、预算策略、应用优先级以及分配器等能力。系统服务和 NPU 调度 HAL 交换优先级与工作事件；buffer 分配路径另经 JNI 到 DMA heap、wrapfd 等接口。这些能力可以帮助匹配的推理 Runtime 管理资源，但不能替代 Runtime 实际提交模型。

图中橙色虚线表示需要目标厂商实现和设备证据的段落。本章不猜一个所有设备都共有的 /dev/npu0，也不把 DMA buffer 已分配当成 NPU 已完成运算。

## 27.3 全章时序保留两条独立场景

![端侧推理全章时序，上半为显式CPU的ADD，下半为独立NpuManager加载与调度](Android源码通关录27：端侧推理与_NPU_img_02.png)

上半段是本章可跟做的 ADD。编译先取得准备对象，计划持有它，才能建立后续执行。输入、输出和句柄由同一次 JNI 调用持有，Java 工作线程等同步计算完成后，再把文字结果投递到 UI 线程。Runtime 内部可以有工作线程；调用方等待，不表示计算始终占用同一条 Java 线程。

下半段是系统客户端使用 NpuManager 的独立场景。请求“能否加载”，等到可加载建议，客户端再调用自己选定的 Runtime 装载模型。实际加载完成以后才回报 notifyModelLoaded()。预算不足时，系统可能先请求其他客户端卸载并让当前请求等待。这些状态不能和一次 tensor 计算的成功状态混用。

## 27.4 模型句柄怎样变成执行计划

### C 句柄来自 App 进程中的 Native 对象

本地 NeuralNetworks 模块固定在提交 a44a9032ab9a8438c0e13aca765d6ee4edebba2c。创建模型时，NDK 入口实际分配的是一个 ModelBuilder：

```
// ANeuralNetworksModel_create() 的分配与返回片段，删节
ModelBuilder* m = new (std::nothrow) ModelBuilder();
if (m == nullptr) {
    *model = nullptr;
    return ANEURALNETWORKS_OUT_OF_MEMORY;
}
*model = reinterpret_cast<ANeuralNetworksModel*>(m);
return ANEURALNETWORKS_NO_ERROR;
```

ANeuralNetworksModel* 是对内部对象的 C 接口包装。它属于调用进程，不是从 NPU 芯片拿回来的模型物理地址。调用方逐个声明 operand 的类型、维度与常量值，添加 ADD 操作，再指定哪些 operand 是模型的输入和输出。Model_finish() 之后才能进入编译阶段。

本例中的 operand 编号和执行输入编号也不同：模型里 A、B、activation、output 编号为 0、1、2、3；执行时两个输入按模型输入列表编号为 0、1，唯一输出编号为 0。把模型 output 的 operand 编号 3 直接传给 Execution_setOutput()，就会混淆两套索引。

来源：模型对象分配

### 显式设备列表会改变回退条件

设备枚举从 DeviceManager 取得 Runtime 认识的设备列表，再读设备名称、类型和版本。CPU、GPU 和 ACCELERATOR 是类型标签；单靠设备名称里有厂商字符，不能确定每个算子最终执行在何处。

ANeuralNetworksCompilation_createForDevices() 核对传入句柄属于有效设备集合后，把选择交给 ModelBuilder：

```
// ANeuralNetworksCompilation_createForDevices()，末尾摘录
ModelBuilder* m = reinterpret_cast<ModelBuilder*>(model);
CompilationBuilder* c = nullptr;
// No CPU fallback when user specifies the list of devices manually.
int result = m->createCompilation(&c, selectedDevices, /* explicitDeviceList */ true);
*compilation = reinterpret_cast<ANeuralNetworksCompilation*>(c);
return result;
```

**显式传设备列表时，Runtime 不会为了掩盖失败偷偷追加 CPU 回退。** 本例传的是 CPU，本来就要走 CPU；硬件对照则应选择具体硬件设备，并先查模型操作支持情况。相反，使用默认设备选择时，Runtime 的分区策略和允许回退的条件会影响结果，一张图也可能切成多个执行步骤。

CompilationBuilder::finish() 在允许的场景下调用模型的 partitionTheWork()。它会结合设备支持、偏好和计划选择执行步骤；明确的用户请求错误与可恢复设备错误，处理规则不同。不能把“失败就总会回 CPU”当成通用保证。

来源：设备枚举与类型 · 显式设备编译 · 分区与有条件回退

### 准备好的模型从哪里来

编译时，执行计划要取得所选设备准备后的对象，并保留它供后续执行。以单步骤计划为例，ExecutionPlan::SimpleBody::finish() 把成员 mPreparedModel 的地址交给 compile()；后者真正调用设备的准备入口，并把返回对象写回这个持有项：

```
// ExecutionPlan.cpp 的 compile()，连续摘录
const auto [n, returnedPreparedModel] =
        device.prepareModel(makeModel, preference, priority, deadline, cacheInfo, cacheToken,
                            metaData, extensionNameAndPrefix);
*preparedModel = returnedPreparedModel;
return n;
```

device 在本例是 CpuDevice，它校验模型和准备条件后调用 CpuPreparedModel::create(model)，取得本地软件执行对象。硬件设备则进入 DriverDevice::prepareModel()：有合适缓存时可以从缓存准备，否则走完整模型准备。下面沿完整准备的 AIDL 分支读，不能把它理解为本例 CPU 也要跨 HAL。

AIDL 的 Device 适配先把模型中的指针数据迁移到适合 IPC 的表示，建立 PreparedModelCallback。feature level 8 及以上调用 prepareModelWithConfig()；较早的分支如下：

```
// AIDL Device::prepareModel()，较早 feature level 分支原文
const auto aidlToken = NN_TRY(convert(token));
const auto ret = kDevice->prepareModel(aidlModel, aidlPreference, aidlPriority, aidlDeadline,
                                       aidlModelCache, aidlDataCache, aidlToken, cb);
HANDLE_ASTATUS(ret) << "prepareModel failed";
return cb->get();
```

这里的 ret 是准备请求的事务结果，**cb->get() 取得的才是准备完成结果**。厂商端通过 callback 回报状态与 IPreparedModel Binder 接口；回调适配在成功时用 PreparedModel::create() 包装接口，失败则保留错误。下面两个短方法分别写入与取出同一份结果：

```
// AIDL PreparedModelCallback，原文
ndk::ScopedAStatus PreparedModelCallback::notify(
        ErrorStatus status, const std::shared_ptr<IPreparedModel>& preparedModel) {
    mData.put(prepareModelCallback(status, preparedModel, kFeatureLevel));
    return ndk::ScopedAStatus::ok();
}
```

```
// AIDL PreparedModelCallback::get()，原文
PreparedModelCallback::Data PreparedModelCallback::get() {
    return mData.take();
}
```

适配还用 death handler 保护这次等待，设备死亡会给 callback 写入 DEAD_OBJECT 错误，设备死亡不能当成准备成功。结果返回到 Runtime 的 DriverDevice::prepareModel() 后，它检查错误与空对象，再创建 DriverPreparedModel(this, preparedModel)。这个 Runtime 包装在成员 mPreparedModel 中持有 HAL 适配对象；执行计划再持有这个包装。

等到创建执行步骤，单步骤计划把自己的 mPreparedModel 传给 StepExecutor。27.5 中的 preparedModel->execute() 因此有了可追溯的来源：CPU 分支用本地 CpuPreparedModel；硬件分支用持有 HAL 适配的 DriverPreparedModel。准备失败要按状态结束或进入明确允许的回退，不能把空对象交给后续计算。

来源：计划接住准备对象 · 单步骤计划的成员持有与执行交接 · 创建执行步骤 · Runtime 硬件准备与包装 · DriverPreparedModel 的持有字段 · AIDL 准备请求 · 准备完成回调与错误 · CPU 本地准备

### Execution 绑定的是本轮数据

模型描述计算关系，Compilation 保存准备后的执行安排，Execution 绑定这一轮输入输出。NDK 创建 Execution 时，先从 CompilationBuilder 取得内部 ExecutionBuilder，再包装成外部句柄：

```
// ANeuralNetworksExecution_create()，省略空指针校验
CompilationBuilder* c = reinterpret_cast<CompilationBuilder*>(compilation);
ExecutionBuilder* r = nullptr;
int result = c->createExecution(&r);
*execution = reinterpret_cast<ANeuralNetworksExecution*>(r);
return result;
```

因此句柄之间存在依赖。本例在同步调用完成后，按 Execution → Compilation → Model 的顺序释放，异常路径也使用同一套清理器。它没有给这些对象跨线程并发改输入的能力；要复用或并发执行，需另按对应 API 的状态约束组织。

来源：Execution 的来源与释放条件

## 27.5 同步 compute 怎样得到输出

ANeuralNetworksExecution_compute() 把 C 句柄转回 ExecutionBuilder，再调用 computeSynchronously()。这个包装方法最终进入 compute(nullptr)；同步分支调用 computeInternal()，等计划执行完成后返回状态和输出形状。

```
// ExecutionBuilder::compute()，同步分支核心片段
const auto [n, outputShapes, timing] = computeInternal(deadline, burstBuilder);
if (mMeasureTiming) {
    mTimingWithoutFencedExecutionCallback = timing;
}
return finishComputation(n, outputShapes, mode);
```

计划中的 StepExecutor::compute() 又把本步骤的输入、输出和内存池交给准备好的模型执行。**同一个 C API 入口，内部可以接住不同的 PreparedModel 实现。** 因此，只看上层调用日志还不能判断实际执行后端。

### CPU 分支在进程内进入算子执行器

CpuDevice 的类型固定返回 ANEURALNETWORKS_DEVICE_CPU。它准备出的 CpuPreparedModel 先组织 CPU 请求与内存池，再进入 computeOnCpu()。本版根据 syncExecCpu() 条件，可以直接计算，也可以新建线程并 join() 等待；不能把“同步 API”解释为内部绝不切线程。

```
// computeOnCpu()，保留真正开始计算和取结果的片段
CpuExecutor executor;
// 此间按可用条件设置 deadline 和 loop timeout。
int err = executor.run(model, request, modelPoolInfos, requestPoolInfos);
const auto& outputShapes = executor.getOutputShapes();
return {err, outputShapes, {}};
```

CpuExecutor 按模型操作执行 ADD，把结果写入本轮输出。普通 Linux 调度器安排这些线程，页表和内存系统支持它们的访存；本段没有 NeuralNetworks HAL IPC，也没有独立 NPU 驱动提交。要理解运行慢在哪里，应先确定执行后端，再观察 CPU 时间、线程等待和数据准备，不能把耗时全部归给某个加速器。

来源：C API 的同步入口 · 同步计算分支 · 步骤执行交接 · CPU 请求与线程条件 · CPU 算子执行器

### 硬件 HAL 分支先把指针变成跨进程描述

![tensor和内存原理，区分进程内CPU指针路径与HAL共享内存描述](Android源码通关录27：端侧推理与_NPU_img_03.png)

硬件分支的 DriverPreparedModel::execute() 转到对应的 HAL 适配。以本地 hardware/interfaces 提交 0162af698935100a590b7359581ac8b1b80693e5 的 AIDL 实现为例，PreparedModel::execute() 先将指针请求转换为可跨 IPC 的共享内存形式，再交给 executeInternal()：

```
// AIDL PreparedModel::execute()，请求准备片段
std::optional<nn::Request> maybeRequestInShared;
hal::utils::RequestRelocation relocation;
const nn::Request& requestInShared = NN_TRY(hal::utils::convertRequestFromPointerToShared(
        &request, nn::kDefaultRequestMemoryAlignment, nn::kDefaultRequestMemoryPadding,
        &maybeRequestInShared, &relocation));
const auto aidlRequest = NN_TRY(convert(requestInShared));
```

普通进程指针不能让远端厂商进程直接读取。转换后传的是共享池描述、索引、偏移和长度等信息；对端以自己的地址映射读取。executeInternal() 在适用时刷新输入迁移区，再按 feature level 调用 executeSynchronouslyWithConfig() 或 executeSynchronously()，最后处理结果和输出迁移。

这个转换说明了为什么使用共享内存不自动等于整条链零拷贝。数据可能需要从调用方数组搬到共享区域，厂商实现也可能需要进一步重排、量化或设备侧复制。同步 API 返回、异步 event 完成、fence 信号和 Runtime 的输出可读条件，要按实际采用的接口分别核对。

厂商 HAL 怎样提交到具体 NPU/GPU 内核驱动，需要目标实现、设备节点、buffer 协议、固件和运行证据。本章能确认公共 AIDL 边界，不能从一个标准接口推出所有芯片的 ioctl 名称。普通模拟器的 CPU ADD 也不覆盖这条硬件路径。

来源：DriverPreparedModel 的执行交接 · AIDL 请求迁移与执行 · IPreparedModel 契约

## 27.6 NpuManager 先决定何时适合加载

本地 NpuManager 固定在提交 d194f8ada2cab31b8487fb3aaac6fd383fc7e07f。它是受 feature flag 控制的 SystemApi，加载管理接口要求 ACCESS_NPU_MODEL_MANAGER_API；普通 SDK App 的实验不依赖它，也不通过反射绕过这些条件。

系统客户端构造一个带独立 ID、模型大小分档和优先级的请求，再调用 requestCanLoadModel()。这个对象描述的是管理请求，不包含本次 ADD 的 tensor，更不是通用模型二进制。

```
// 系统 API 调用形状；callback、executor 由客户端持有并管理。
ModelLoadRequest request = new ModelLoadRequest.Builder(requestId)
        .setSize(NpuManager.NPU_MODEL_SIZE_LESS_THAN_1GB)
        .setPriority(NpuManager.NPU_MODEL_PRIORITY_NORMAL)
        .build();
npuManager.requestCanLoadModel(request, callback, executor);
```

Java 包装调用 INpuManagerService.canLoadModel(requestParcelable, callbackWrapper)，system_server 中的服务把请求交给当前加载策略。callback wrapper 在客户端构造时创建 ModelLoadStatusListener；收到服务建议后，把请求、状态和这个 listener 一起投递到调用者的 Executor：

```
// 客户端 NpuManager.ModelLoadCallbackWrapper.onCanLoadModel()，原文
public void onCanLoadModel(@NpuModelLoadStatus int status) {
    mExecutor.execute(
            () -> {
                mCallback.onCanLoadModel(mRequest, status, mListener);
            });
    Trace.endAsyncSection("NpuManager#requestLoadModel", mRequest.getId());
}
```

因此客户端从 onCanLoadModel(request, status, listener) 取得回报工具。异步加载时，按对应 request 保存 listener；实际加载成功才通知 loaded，后续同一请求的卸载完成再通知 unloaded。不同 request 的状态和回报对象不能混用。下面三个状态是加载建议，不是推理结果：

| 状态 | 客户端此时做什么 | 不能据此宣称什么 |
| --- | --- | --- |
| CAN_LOAD_NOW | 按已选 Runtime 加载，完成后通知 loaded | 不代表模型已加载或已计算 |
| WAIT_FOR_UNLOAD | 等待系统协调释放资源后的更新 | 不代表本次加载已经失败 |
| NOT_PRIORITIZED | 当前优先级不足，按业务状态等待或取消 | 不代表模型格式不支持 |

本版服务初始化时采用 StatusQuoModelLoadingPolicy；预算策略是可选择的策略，不能把它写成所有设备的默认行为。以 BudgetModelLoadingPolicy 展开原理：它按预算和应用优先级选择理想请求，必要时要求低优先级客户端卸载。若还在等待卸载，就返回 WAIT_FOR_UNLOAD，否则可返回 CAN_LOAD_NOW。

```
// BudgetModelLoadingPolicy 的状态选择，原文片段
int statusForIdealModels =
        requestsToUnload.isEmpty()
                ? NPU_MODEL_LOAD_STATUS_CAN_LOAD_NOW
                : NPU_MODEL_LOAD_STATUS_WAIT_FOR_UNLOAD;
```

只给“可以加载”的建议，不能替客户端完成装载。客户端只有确认实际 Runtime 的加载成功后才调用 listener 的 notifyModelLoaded(request)；收到 onRequestUnloadModel() 后，先释放自己持有的模型和资源，再回报卸载。只更新管理状态而不释放 Runtime，对资源预算没有实际帮助。

回调的 Java wrapper 使用客户端传入的 Executor 投递，因此要防止慢推理直接占住同一个回调线程。取消管理请求也不能自动推导为厂商异步计算已取消；它们由不同对象和协议控制。任务完成、取消与 Activity 销毁时，应分别处理管理请求、计算句柄、buffer 和 Executor。

来源：SystemApi、flag 与回调线程 · 请求与 loaded/unloaded 回报 · 默认策略 · 预算策略的允许与等待

### NPU HAL 回报工作，不替 Runtime 解释模型

hardware/interfaces/npu 的 README 对当前职责写得很明确：系统向 NPU 下发应用优先级，并接收设备工作状态。它的 AIDL 接口只有这一类调度方法：

```
// IScheduling.aidl，接口方法摘录
void setSchedulingConfigs(in SchedulingConfig[] schedulingConfigs);
void updateSchedulingConfigs(in SchedulingConfig[] configs);
void setCallback(in @nullable ISchedulingCallback callback);
```

ISchedulingCallback 回报 work requested、started、ended 等事件。system_server 据此维护相关状态与指标。模型实际怎样提交，可以由目标厂商 Runtime 或 SDK 完成；这不是上面三个方法包含的能力。

这也解释了两个名称相近却不能互换的 HAL。NeuralNetworks HAL 的 IDevice/IPreparedModel 描述模型与执行；NPU HAL 的 IScheduling 描述优先级与工作事件。后者并未取代前者的全部接口。源码目录里还提供 run-test-inference 测试工具约定，正因为调度测试仍需要另一个真实产生设备工作的方法。

来源：NPU HAL 职责与测试工具约定 · IScheduling 接口 · 服务接收工作事件

## 27.7 分配到 buffer 以后还差一次真实执行

NpuManager 中另有 NpuAllocator。它接收 buffer 请求后，把重操作投递到后台 Executor，避免在当前 Binder 接收线程上长时间做分配和文件加载：

```
// NpuAllocator.getBuffers()，完整方法
public void getBuffers(NpuBufferGetRequest[] requests) {
    for (NpuBufferGetRequest request : requests) {
        mExecutor.execute(() -> backgroundHandleGetRequestAndReply(request));
    }
}
```

后台按请求 ID 登记 BufferEntry，分配失败时移除并关闭相应记录；完成后通过 callback 带回 appReqId、FD 与 errno。使用同一 request ID 可以关联这次分配，不能用日志时间接近就把另一个模型的 buffer 当成本轮输入。

JNI 对应的 Rust 代码先按设备号和 buffer type 查询 heap 配置，向 DMA heap 分配，再经 wrapfd 包装访问保护：

```
// alloc_wrapped_buf()，关键调用摘录
let heap_name = get_heap_name(device_number, buffer_type).map_err(ErrnoException::from)?;
let allocator = BufferAllocator::new();
let buf = allocator.alloc(&heap_name, size).map_err(|e| {
    ErrnoException::new("Cannot allocate on DMA-buf heap. BufferAllocator::alloc", e)
})?;
// 此间设置 buffer 名称并取得已初始化的 WRAPFD_DRIVER。
let wrapped_buf = wrapfd_driver.wrap(buf.as_fd(), wrap_prot).map_err(|e| {
    ErrnoException::new("Can't wrap buffer. WrapfdDriver::wrap", Errno(e as i32))
})?;
```

libwrapfd 的 WrapfdDriver::new() 打开 /dev/wrapfd，相应 wrapper 调用 ioctl；acquire/release ownership 则使用专门的所有权操作。DMA heap 分配解决“从哪里拿一块设备可使用的内存”，wrapfd 解决这条协议内的访问与所有权包装。两者都不回答“模型已经把这块数据算完了吗”。

Rust 的 OwnedFd 负责原生句柄的释放，BorrowedFd 表达当前调用借用。返回到 Java 时转换成受管理的 FD；通过 Binder 送给客户端后，接收方的 FD 数值属于接收进程自己的句柄表，不是复制了同一个整数地址。服务端还通过 BufferRegistry 跟踪请求，putBuffers() 等入口结束相应资源记录；客户端也要关闭自己拥有的描述符。

本章核到用户空间 allocator、wrapfd 库和设备节点接口；目标 Kernel 对 wrapfd、DMA heap 及 NPU Driver 的配置、版本和实际绑定仍需设备材料。**分配成功、模型加载成功、硬件工作结束与输出可读，分别取证。** 排查时沿这些状态分别追踪，才能区分内存分配、模型加载与执行故障。

来源：分配器与错误回调 · 分配与 wrapfd JNI · wrapfd 设备与所有权

## 27.8 用普通 Android Studio 工程跟做

![端侧推理验收流程，从设备选择到编译执行、核输出与资源释放](Android源码通关录27：端侧推理与_NPU_img_04.png)

用 Android Studio 建立一个 Java 的 Empty Views Activity 工程，使用 API 29 或更高的专用模拟器或测试设备。最低 SDK 设为 29，本例使用该级别提供的设备枚举与显式设备编译入口。安装 SDK Manager 中的 NDK 和 CMake；如果选择 Native C++ 模板，也可以保留它已有的构建连接，再替换为本章文件。

本章不是发布一个预训练识别模型，而是运行固定 ADD。代码没有网络依赖，不需要相机、文件存储或系统签名权限。设备上的 NNAPI 如不可用，程序显示失败阶段；不要把失败隐藏成 Java 自己计算出的相同结果。

### 文件位置与构建连接

将附录中的文件保存到同一个 app 模块：

| 文件 | 放置位置 |
| --- | --- |
| MainActivity.java | app/src/main/java/dev/aosp/nnapiadd/MainActivity.java |
| nnapi_add.cpp | app/src/main/cpp/nnapi_add.cpp |
| CMakeLists.txt | app/src/main/cpp/CMakeLists.txt |

模块的 Kotlin Gradle 配置中，沿用当前工程已有的插件和 SDK 版本，确认下面几项；不要重复添加第二个 android 块：

```
android {
    namespace = "dev.aosp.nnapiadd"
    defaultConfig {
        applicationId = "dev.aosp.nnapiadd"
        minSdk = 29
    }
    externalNativeBuild {
        cmake {
            path = file("src/main/cpp/CMakeLists.txt")
            version = "3.22.1"
        }
    }
}
```

CMake 版本与 SDK Manager 中安装的版本对应。清单保留 Application 和 launcher Activity，Activity 的名称是 .MainActivity、exported="true"；若模板使用其他包名，要同时改 namespace、Java 包声明和 JNI 导出函数名。这里沿用 dev.aosp.nnapiadd 可以避免三处不一致。

也可以在工程根目录用命令构建、安装和打开页面；这里的 app 是新建工程的模块名，设备应只连接一台测试目标，多设备时给 adb 加 -s SERIAL：

```
./gradlew :app:assembleDebug &&
test -s app/build/outputs/apk/debug/app-debug.apk &&
adb install -r app/build/outputs/apk/debug/app-debug.apk &&
adb shell am start -n dev.aosp.nnapiadd/.MainActivity
```

构建成功并确认本轮 APK 非空后，才继续安装；安装成功后再打开页面。启动命令只负责打开 Activity，真正计算仍由按钮触发。以上命令供读者跟做，本轮没有执行。

Android Studio 同步工程后也可以选择目标，点击 Run。页面初始为“尚未执行”，点击“运行 CPU ADD”，应先变为“执行中”，随后列出设备名称与类型，并显示：

```
selected=CPU
output=[11,22,33,44]
PASS
```

这是一份**预期输出形状**，不是本轮设备截图或实测日志。完整示例要求每一步 API 都成功、每个输出值都在容差内，才显示 PASS。本轮只检查了源文件、API 对应关系与资源路径，没有运行 Android 构建或模拟器。

### 结果不符合预期时按阶段查

| 页面或错误 | 检查入口 | 判据 |
| --- | --- | --- |
| Native 库无法装载 | CMake 目标名、ABI、打包结果、System.loadLibrary | 先确认 JNI 库已进入本次 APK |
| No NNAPI CPU device | 当前设备和 Runtime 枚举结果 | 此目标未提供本例要求的 CPU 设备，不继续伪造成功 |
| model / compilation 失败 | 错误码、operand 编号、模型是否 finish | 计算尚未成功，不读取旧输出 |
| compute 失败 | 本轮输入输出长度、状态码与目标后端 | 保留错误阶段，不自动切换设备掩盖失败 |
| 输出不匹配 | 当前模型、输入值、数据类型与 shape | 正确返回码也要继续验内容 |
| 想证明 NPU 工作 | 显式硬件设备、算子支持、厂商 Runtime/调度及 Driver 证据 | CPU PASS 不满足这项验收 |

硬件对照时保留 ADD、输入、输出和容差，只改变明确选定的设备；先读支持情况和编译结果。可能没有可选硬件设备，也可能该设备不支持这份模型。这样的失败是条件差异，不应该通过给 Java 兜底一个答案来消除。性能比较还要另控制编译缓存、预热、线程和测量区间，本例不输出性能排名。

## 附录：同一个 ADD 的完整示例

以下文件对应 27.8 的工程，包含完整的页面、JNI 和 CMake 配置。调用归属、返回和使用边界见前面各节。

### Java 页面把工作与 UI 线程分开

保存为 MainActivity.java。任务执行过程中关闭页面，已开始的同步计算会自行结束并释放原生对象，页面销毁后不再更新 TextView。这里没有把 Java 线程中断当成底层推理取消。

```
package dev.aosp.nnapiadd;

import android.app.Activity;
import android.os.Bundle;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/** 普通应用的同步 NNAPI 调用放在工作线程；界面仅显示本轮返回。 */
public final class MainActivity extends Activity {
    static { System.loadLibrary("nnapi_add"); }
    private final ExecutorService worker = Executors.newSingleThreadExecutor();
    private volatile boolean destroyed;
    private native String runAdd();
    @Override public void onCreate(Bundle state) {
        super.onCreate(state);
        LinearLayout root = new LinearLayout(this);
        root.setOrientation(LinearLayout.VERTICAL);
        Button run = new Button(this);
        run.setText("运行 CPU ADD");
        TextView result = new TextView(this);
        result.setText("尚未执行");
        root.addView(run);
        root.addView(result);
        setContentView(root);
        run.setOnClickListener(v -> {
            run.setEnabled(false);
            result.setText("执行中");
            worker.execute(() -> {
                String text = runAdd();
                runOnUiThread(() -> {
                    if (!destroyed) {
                        result.setText(text);
                        run.setEnabled(true);
                    }
                });
            });
        });
    }
    @Override public void onDestroy() {
        destroyed = true;
        // 不把线程中断当成底层推理已取消，已开始任务自行返回并释放原生对象。
        worker.shutdown();
        super.onDestroy();
    }
}
```

### JNI 检查每一阶段并逆序释放

保存为 nnapi_add.cpp。设备句柄由 Runtime 管理，示例不对枚举到的 Device 调用不存在的 free；本次创建的 Model、Compilation、Execution 由 Handles 释放。

```
#include <jni.h>
#include <android/NeuralNetworks.h>
#include <cmath>
#include <cstdint>
#include <sstream>
#include <stdexcept>
#include <string>

/** 本次调用独占三个句柄，异常和正常返回均按依赖逆序释放。 */
struct Handles {
    ANeuralNetworksModel* model = nullptr;
    ANeuralNetworksCompilation* compilation = nullptr;
    ANeuralNetworksExecution* execution = nullptr;
    ~Handles() {
        if (execution) ANeuralNetworksExecution_free(execution);
        if (compilation) ANeuralNetworksCompilation_free(compilation);
        if (model) ANeuralNetworksModel_free(model);
    }
};
static void check(int code, const char* phase) {
    if (code != ANEURALNETWORKS_NO_ERROR) {
        throw std::runtime_error(std::string(phase) + ": status=" + std::to_string(code));
    }
}
extern "C" JNIEXPORT jstring JNICALL
Java_dev_aosp_nnapiadd_MainActivity_runAdd(JNIEnv* env, jobject) {
    try {
        uint32_t count = 0;
        check(ANeuralNetworks_getDeviceCount(&count), "device count");
        ANeuralNetworksDevice* cpu = nullptr;
        std::ostringstream report;
        for (uint32_t i = 0; i < count; ++i) {
            ANeuralNetworksDevice* device = nullptr;
            const char* name = nullptr;
            int32_t type = 0;
            check(ANeuralNetworks_getDevice(i, &device), "get device");
            check(ANeuralNetworksDevice_getName(device, &name), "device name");
            check(ANeuralNetworksDevice_getType(device, &type), "device type");
            report << name << " type=" << type << "\n";
            if (!cpu && type == ANEURALNETWORKS_DEVICE_CPU) cpu = device;
        }
        if (!cpu) throw std::runtime_error("No NNAPI CPU device is exposed on this target");
        Handles h;
        check(ANeuralNetworksModel_create(&h.model), "model create");
        const uint32_t dims[] = {4};
        ANeuralNetworksOperandType tensor{ANEURALNETWORKS_TENSOR_FLOAT32, 1, dims, 0.0f, 0};
        ANeuralNetworksOperandType scalar{ANEURALNETWORKS_INT32, 0, nullptr, 0.0f, 0};
        check(ANeuralNetworksModel_addOperand(h.model, &tensor), "operand A");
        check(ANeuralNetworksModel_addOperand(h.model, &tensor), "operand B");
        check(ANeuralNetworksModel_addOperand(h.model, &scalar), "activation");
        check(ANeuralNetworksModel_addOperand(h.model, &tensor), "operand output");
        const int32_t activation = ANEURALNETWORKS_FUSED_NONE;
        check(ANeuralNetworksModel_setOperandValue(h.model, 2, &activation, sizeof(activation)),
              "activation value");
        const uint32_t opInputs[] = {0, 1, 2}, opOutputs[] = {3};
        check(ANeuralNetworksModel_addOperation(h.model, ANEURALNETWORKS_ADD,
              3, opInputs, 1, opOutputs), "ADD operation");
        const uint32_t modelInputs[] = {0, 1};
        check(ANeuralNetworksModel_identifyInputsAndOutputs(h.model,
              2, modelInputs, 1, opOutputs), "model I/O");
        check(ANeuralNetworksModel_finish(h.model), "model finish");
        const ANeuralNetworksDevice* devices[] = {cpu};
        check(ANeuralNetworksCompilation_createForDevices(h.model, devices, 1,
              &h.compilation), "explicit CPU compilation");
        check(ANeuralNetworksCompilation_finish(h.compilation), "compilation finish");
        check(ANeuralNetworksExecution_create(h.compilation, &h.execution), "execution create");
        const float a[] = {1, 2, 3, 4}, b[] = {10, 20, 30, 40};
        float output[4] = {};
        check(ANeuralNetworksExecution_setInput(h.execution, 0, nullptr, a, sizeof(a)), "input A");
        check(ANeuralNetworksExecution_setInput(h.execution, 1, nullptr, b, sizeof(b)), "input B");
        check(ANeuralNetworksExecution_setOutput(h.execution, 0, nullptr, output,
              sizeof(output)), "output");
        check(ANeuralNetworksExecution_compute(h.execution), "compute");
        const float expected[] = {11, 22, 33, 44};
        for (int i = 0; i < 4; ++i) {
            if (!std::isfinite(output[i]) || std::fabs(output[i] - expected[i]) > 1e-5f) {
                throw std::runtime_error("ADD output mismatch");
            }
        }
        report << "selected=CPU\noutput=[" << output[0] << "," << output[1]
               << "," << output[2] << "," << output[3] << "]\nPASS";
        return env->NewStringUTF(report.str().c_str());
    } catch (const std::exception& error) {
        return env->NewStringUTF((std::string("FAIL: ") + error.what()).c_str());
    }
}
```

### CMake 连接公共 NDK 库

保存为 CMakeLists.txt。nnapi_add 是本例生成的 JNI 库，对应 Java 的 System.loadLibrary("nnapi_add")。它通过 target_link_libraries() 链接 NDK 系统库 neuralnetworks，运行时由目标 Android 提供该库。

```
cmake_minimum_required(VERSION 3.22.1)
project(nnapi_add LANGUAGES CXX)
add_library(nnapi_add SHARED nnapi_add.cpp)
target_compile_features(nnapi_add PRIVATE cxx_std_17)
target_link_libraries(nnapi_add PRIVATE neuralnetworks)
```

计算出 [11,22,33,44] 以后，仍要保留“显式 CPU”这个条件。换成硬件时，继续核所选设备、HAL/Runtime、驱动与完成信号；接入 NpuManager 时，再分别核加载建议、实际加载、工作事件与资源归还。这样的记录能回答“结果从哪里来”，也能在下一次结果正确却速度异常时，找到该查的那一段。

## 参考资料

• Android · NNAPI 概念与弃用状态

• Android · NNAPI 迁移说明

• Android · Neural Networks NDK 接口

• AOSP · NNAPI Runtime 模块

• 本章固定版 · NeuralNetworks Runtime

• 本章固定版 · NpuManager 系统 API

• 本章固定版 · NPU HAL
