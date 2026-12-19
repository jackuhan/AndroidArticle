原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484175&idx=1&sn=173dd3e02f074fcd3fa1fa12171b3e0d&chksm=c3d6b64af4a13f5cda8b03e239f48bbb7e6cec084397016854da6b447376092a9cffa1021b1c

# Android Binder7- Binder主要组件（加强版）-2

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-16 07:00

![封面图](Android_Binder7-_Binder主要组件（加强版）-2_img_02.jpg)


## 引言

对于一个 Binder 对象，Java 层对应 Binder 和 BinderProxy，Native 层对应 BBinder 和 BpBinder，内核层对应 binder_node 和 binder_ref。本文以 `AddService` 为例，将 Binder 相关对象按五条链路自上而下串联：SM 注册链、获取 SM 服务链、服务注册链、客户获取服务链、客户调用服务链。每条链均从两个角度分析：构造完成后的结构链（对象之间的持有关系），以及这些对象的创建过程（链⑤除外，该链不创建新对象，仅发生数据流）。五个流程对应五条链：

- SM 注册时建立内核唯一对象本体（binder_node）
- 获取 SM 服务时建立 SM 基础代理链（BpBinder(0)）
- 服务注册时建立服务端链（AddService → ... → binder_node）
- 客户获取服务时建立客户端两条链（业务链 + 传输链）
- 客户调用服务时将已就绪的两条链经内核首次连通。

> 服务端 `AddService extends Stub extends Binder`，它同时承担业务与传输，因此是一条链；而客户端则分成 `IAddService.Proxy`（业务接口）+ `BinderProxy`（传输通道）两个对象。

## 背景说明

IAddService 是为 AddService 服务定义的 AIDL，位于 Binder 体系的业务接口层：

```
// IAddService.aidl
interface IAddService {
    int add(int a, int b);
}
```

编译时由 AIDL 编译器生成 `IAddService.java`，该接口继承 `IInterface`，内部包含两个关键类：

```
public interface IAddService extends IInterface {
int add(int a, int b);

// 服务端基类：继承 Binder + 实现接口
publicabstractstaticclass Stub extends Binder implements IAddService {
// 业务实现 AddService 继承此基类
    }

// 客户端代理：仅实现接口，持有 BinderProxy
staticclass Proxy implements IAddService {
private IBinder mRemote;   // 实际的传输通道
    }
}
```

`IInterface` 接口定义精简（`IInterface.java:23-30`），仅声明一个方法：

```
public interface IInterface {
    public IBinder asBinder();   // 返回该接口关联的 Binder 对象
}
```

由此可得：`IInterface` 是业务接口的根，`Binder` 是传输机制的根。服务端通过 `Stub`（继承 Binder 并实现 IInterface）将两者合一；客户端通过 `Proxy`（仅实现 IInterface）与 `BinderProxy`（实现 IBinder）将两者分离。

▍ `frameworks/base/core/java/android/os/IInterface.java:23` — `public interface IInterface`

## Binder对象全景图（以AddService为例）

![](Android_Binder7-_Binder主要组件（加强版）-2_img_01.png)

| 链 | 对象链 | 涉及进程 | 特点 |
| --- | --- | --- | --- |
| ① SM 注册 | ServiceManager(Native BBinder) → binder_node | SM | 仅 Native + Kernel 两层；handle=0 硬编码 |
| ② 获取 SM 服务 | ServiceManagerProxy → BinderProxy → BinderProxyNativeData → BpBinder(0) | 业务进程 | 不跨进程；不创建 binder_ref |
| ③ 服务注册 | 服务端 AddService → JavaBBinderHolder → JavaBBinder → binder_node；SM 侧 binder_ref(desc=1) | 服务端 + SM | 首次跨进程触发 JavaBBinder 创建 |
| ④ 客户获取服务 | 业务链 IAddService.Proxy；传输链 BinderProxy → BinderProxyNativeData → BpBinder(7) → binder_ref(desc=7) | 客户端 + SM | 内核按进程分配 desc |
| ⑤ 客户调用服务 | 复用链③、链④，经内核首次连通 | 客户端 + 服务端 | 不创建新对象 |

五条链中，服务端链为"本地对象链"（自上而下贯通四层），客户端链拆分为"业务链 + 传输链"两条。**服务端持有对象本体**（AddService 本体位于本进程内），故一条链贯通四层；客户端不持有对象本体，仅持有代理，故拆分为两条链：业务链 `IAddService.Proxy`（`add()` 仅负责参数编解码）与传输链 `BinderProxy`（实际发起事务），二者通过 `Proxy.mRemote` 委托关联。业务链负责参数编解码，不参与 IPC 传输；传输链负责事务传输，不感知业务语义。

中间双向箭头 = 注册 + 恢复. 服务端进程与内核 `binder_node` 之间为**双向通道**，而非单向连接：

- **向下（注册）**：`flattenBinder()` 将 AddService 编码为 `flat_binder_object(type=BINDER_TYPE_BINDER, ptr, cookie)`，内核据此创建 `binder_node` 并登记 `ptr/cookie`。该过程**仅发生一次**（首次跨进程传递时，即链③）。
- **向上（恢复）**：客户端每次调用 `add(1,2)` 时（链⑤），内核读取 `node->cookie`（即 `BBinder*` = JavaBBinder 地址）还原服务端对象，经 JNI 回调至 Java 层 `AddService.add()`。该过程在每次调用时发生。

服务端"业务和传输一体"与客户端"业务和传输分离"的结构差异:

- 服务端 `Stub extends Binder implements IAddService`，在继承传输基类（Binder）的同时实现业务接口（IAddService），二者合一。对象本体同时具备业务实现与跨进程传输两个属性，无需拆分。
- 客户端 `Proxy implements IAddService` 与 BinderProxy implements IBinder 分离为业务与传输两部分。客户端仅持有代理，不具备业务实现，需由业务代理（对外暴露 `add()` 调用）与传输代理（实际发起事务）组合提供完整能力。

> 编号`handle=7`（用户态视角）与 `desc=7`（内核视角）为**同一个值**，即该进程内为此 node 分配的 desc 编号。另一客户端进程可能获得 `desc=3`，但二者均指向同一个 `binder_node`。图中客户端标注 `handle=7`、内核标注 `desc=7`，对应同一编号的两个视角，并非两个对象。服务端进程挂接于 `proc->nodes`（**拥有**对象本体的节点），客户端进程挂接于 `proc->refs_by_desc`（**引用**其他进程对象本体的引用）。挂接位置决定拥有关系与引用关系。`binder_node` 为内核中的唯一对象本体，`binder_ref` 可有多个，全部指向同一 node。

---

## 链①：SM 注册时的对象/结构体链

### 结构链

该链仅涉及 Native 与 Kernel 两层，不包含 Java 层对象。ServiceManager（SM）为 Native 服务，直接继承 `BBinder`，不经过 Java `Binder`/`JavaBBinderHolder` 机制。构造完成后的对象关系如下：

```
Native: ServiceManager (extends BBinder)  ← servicemanager 进程的服务对象
          │ becomeContextManager() → ioctl(BINDER_SET_CONTEXT_MGR)
          ▼
Kernel: binder_node                       ← 内核为 SM 创建的唯一对象本体
        (handle=0 硬编码保留，挂在 context->binder_context_mgr_node)
```

### 创建过程

SM 服务在 servicemanager 进程启动时创建（`frameworks/native/cmds/servicemanager/main.cpp:146`）：

```
sp<ProcessState> ps = ProcessState::initWithDriver(driver);   // 打开 /dev/binder
sp<ServiceManager> manager = sp<ServiceManager>::make(...);   // 创建 SM 服务对象
IPCThreadState::self()->setTheContextObject(manager);         // 设为进程上下文对象
if (!ps->becomeContextManager()) {                            // 申请成为 context manager
    LOG(FATAL) << "Could not become context manager";
}
```

`becomeContextManager()`（`ProcessState.cpp:234`）执行 `ioctl(BINDER_SET_CONTEXT_MGR)`。内核 `binder_ioctl_set_ctx_mgr()`（`binder.c:4752`）的处理：

```
// binder.c:4782 — 为 SM 创建 binder_node
new_node = binder_new_node(proc, fbo);
...
new_node->local_weak_refs++;      // 4788
new_node->local_strong_refs++;    // 4789
new_node->has_strong_ref = 1;     // 4790
new_node->has_weak_ref = 1;       // 4791
context->binder_context_mgr_node = new_node;   // 4792
```

handle=0 为内核硬编码保留的特殊编号。`BINDER_SET_CONTEXT_MGR` 是**唯一不经过"先注册再分配 handle"流程**的通道：SM 不经过 `binder_ref` 的常规分配流程，而由内核直接指定为 context manager，并将 node 存入全局的 `context->binder_context_mgr_node`。此后任意进程向 SM 发起事务时携带 `handle=0`，内核直接读取 `context->binder_context_mgr_node` 定位 SM，**不查询 binder_ref**（`binder.c:2761-2763`）：

```
} else {
    mutex_lock(&context->context_mgr_node_lock);
    target_node = context->binder_context_mgr_node;   // handle=0 直接定位，不查 ref
    ...
}
```

`ServiceManager(BBinder) → binder_node(handle=0)`。这条链在系统启动时建立一次，是链②（获取 SM 服务）得以成立的前提。

---

## 链②：获取 SM 服务的对象/结构体链

### 结构链

**该链在本进程内完成，不跨进程、不产生内核对象。** 每个业务进程访问 SM 前，先建立一条 SM 代理链。调用方位于 Java 层，构造完成后的对象关系如下：

```
Java:   ServiceManagerProxy            ← 业务代理（implements IServiceManager）
          │ 由 ServiceManagerNative.asInterface() 封装
          ▼
Java:   BinderProxy                    ← 传输通道
          │ mNativeData (long)
          ▼
JNI:    BinderProxyNativeData          ← Native 堆上的桥梁
          │ mObject = sp<BpBinder>
          ▼
Native: BpBinder(0)                    ← 仅保存 handle=0
          │
Kernel: （不创建 binder_ref，handle=0 直接定位 context_mgr_node）
```

### 创建过程

这条链由 `ServiceManager.getIServiceManager()` 一次性建立（`ServiceManager.java`）：

```
sServiceManager = ServiceManagerNative
        .asInterface(Binder.allowBlocking(BinderInternal.getContextObject()));
```

该链的创建过程可分解为：

```
Java:   BinderInternal.getContextObject()
          ↓  Native 方法
JNI:    android_os_BinderInternal_getContextObject()        // android_util_Binder.cpp:1376
          ↓  ProcessState::self()->getContextObject(NULL)
Native: ProcessState::getContextObject()                    // ProcessState.cpp:183
          ↓  getStrongProxyForHandle(0)  ← 硬编码 handle=0
        BpBinder(0)
          ↓  javaObjectForIBinder() 封装为 BinderProxy
Java:   BinderProxy(handle=0)
          ↓  ServiceManagerNative.asInterface() → 业务层
        ServiceManagerProxy  (implements IServiceManager)
```

`BpBinder(0)` 不经过内核分配。`getStrongProxyForHandle(0)`（`ProcessState.cpp:339`）发现 handle=0 时直接创建 `BpBinder(0)`，不向内核发送任何 ioctl。这与链④（客户获取服务）的 `BpBinder(7)` 形成对比，后者由内核创建 `binder_ref` 后随 `BINDER_TYPE_HANDLE` 返回。

**`BinderProxy` 不通过 `new` 创建，由 JNI 从 Native 对象包装生成**（`javaObjectForIBinder()`，`android_util_Binder.cpp:962`）：

```
jobject javaObjectForIBinder(JNIEnv* env, const sp<IBinder>& val) {
// 如果 val 是本进程的 JavaBBinder（本地对象），直接返回其 Java 对象，不创建代理
if (val->checkSubclass(&gBinderOffsets)) {
returnstatic_cast<JavaBBinder*>(val.get())->object();
    }
// 否则（远端对象）：
    BinderProxyNativeData* nativeData = new BinderProxyNativeData();   // :976
    nativeData->mObject = val;                                        // 保存 BpBinder
    jobject object = env->CallStaticObjectMethod(                     // :981
            gBinderProxyOffsets.mClass, gBinderProxyOffsets.mGetInstance,
            (jlong) nativeData, (jlong) val.get());
return object;   // 返回 BinderProxy
}
```

**`BinderProxyNativeData` 中间层的作用**：`BinderProxy`（Java）无法直接持有 `sp<BpBinder>`（C++），仅能持有 `long mNativeData` 指针（`BinderProxy.java:808`）。`BinderProxyNativeData` 将 `sp<IBinder> mObject` 等 Native 数据聚合为单个对象（`android_util_Binder.cpp:938`），由 `NativeAllocationRegistry` 管理。Java GC 回收 `BinderProxy` 时一次性释放全部 Native 内存。

`javaObjectForIBinder()` 开头检查 `val->checkSubclass(&gBinderOffsets)`。若传入本进程的 `JavaBBinder`（本地对象），直接返回其对应的 Java 对象，不创建代理。该分支保证"同进程调用不经过 Binder 传输"，也是本链可完全在本进程内建立代理的基础。

`ServiceManagerProxy → BinderProxy → BinderProxyNativeData → BpBinder(0)`。这条链在链③（服务注册）和链④（客户获取服务）之前必须先就绪。

▍ `frameworks/base/core/java/android/os/ServiceManager.java:169` — `getService()` 先查缓存，未命中则调用 `rawGetService()`
▍ `frameworks/base/core/jni/android_util_Binder.cpp:1376` — `android_os_BinderInternal_getContextObject()`
▍ `frameworks/native/libs/binder/ProcessState.cpp:183` — `getContextObject()`，第 185 行 `getStrongProxyForHandle(0)`
▍ `frameworks/base/core/jni/android_util_Binder.cpp:962` — `javaObjectForIBinder()` 封装为 BinderProxy

---

## 链③：服务注册时的对象/结构体链

### 结构链

此处为**服务端本地对象链**建立的核心时刻。代码执行 `new AddService()`（该类 extends `IAddService.Stub`，Stub extends Binder），创建一个"本地对象"。构造完成后的对象关系如下，该对象自上而下有四个表示：

```
Java:   AddService / Binder            ← 通过 new 创建的 Java 对象
          │ mObject 是一个 long 字段，存 Native 指针
          ▼
JNI:    JavaBBinderHolder             ← new Binder() 时创建的占位容器
          │ get() 时才真正创建 JavaBBinder
          ▼
Native: JavaBBinder (extends BBinder)  ← 首次跨进程传递时才创建
          │ 内核依据它识别"这是本地对象"
          ▼
Kernel: binder_node                   ← 内核为这个对象创建的节点
        (挂在 binder_proc->nodes 红黑树上)
```

**该链同时包含 SM 侧的一个对象**：内核为 SM 进程创建 `binder_ref(desc=1)`，使 SM 可引用 AddService 的 node。链③结束后，服务端链与 SM 侧引用准备完毕。

### 创建过程

服务端链的建立分两个阶段：先 `new AddService()` 产生 Java 对象与 Native 占位，再在首次跨进程传递时创建 JavaBBinder 与 binder_node。

`new AddService()` 时，Java 对象 `AddService` 本身由 Java 堆管理（与普通对象相同）。关键在父类 `Binder` 的构造函数（`Binder.java:740-742`）：

```
public Binder(@Nullable String descriptor) {
    mObject = getNativeBBinderHolder();   // 关键步骤：初始化 Native 状态
    ...
}
```

`getNativeBBinderHolder()` 在 JNI 中执行 `new JavaBBinderHolder()`（`android_util_Binder.cpp:1249` 附近），返回一个 Native 指针，存入 `Binder` 的 `long mObject` 字段。

**`mObject` 保存 `JavaBBinderHolder*` 指针**。该 holder 是第一个通过 `new` 创建的 Native 对象，用于延迟持有真正的 JavaBBinder。Java 层仅识别 `mObject` 这个 long 值，经由它定位 Native 层对象。Java 层 Binder 对象的存储位置：**Java 层对象位于 Java 堆，Native 层对应状态通过 `mObject` 指针链建立关联。**

▍ `frameworks/base/core/java/android/os/Binder.java:304` — `private final long mObject;`

#### JavaBBinder 的延迟创建机制

`JavaBBinderHolder` 为仅持有引用计数指针的容器，调用 `get()` 时方创建 `JavaBBinder`（`android_util_Binder.cpp:467-480`）：

```
sp<JavaBBinder> get(JNIEnv* env, jobject obj) {
    b = mBinder.promote();     // 判断已有的 JavaBBinder 是否仍存活
    if (b) return b;           // 存活则直接复用
    b = sp<JavaBBinder>::make(env, obj);  // 否则创建新实例
    ...
}
```

**延迟创建的设计目的**：若 `new Binder()` 时即创建 `JavaBBinder`，从未跨进程使用的服务对象亦会产生 Native 层开销。延迟至首次跨进程使用时创建，后续同进程内调用（不跨进程）始终不触发创建。

#### 首次跨进程传递的内容

当 `AddService` 第一次被跨进程传递（即 `ServiceManager.addService("add", service)`），`Parcel::flattenBinder()` 会将其写入 `flat_binder_object`（`Parcel.cpp:328-330`）：

```
obj.hdr.type = BINDER_TYPE_BINDER;                              // 类型：本地对象
obj.binder = reinterpret_cast<uintptr_t>(local->getWeakRefs()); // ptr = weakref_type*
obj.cookie = reinterpret_cast<uintptr_t>(local);                // cookie = BBinder*
```

**跨进程传递的内容并非 Java 对象，亦非 JavaBBinder 指针本身**。二者均为用户态地址，无法被其他进程使用。实际传递的为描述结构：`type=BINDER_TYPE_BINDER` + 服务端进程中 `BBinder` 的弱引用计数地址（`ptr`）+ `BBinder*` 本体地址（`cookie`）。内核识别到 `BINDER_TYPE_BINDER` 后，判定该对象为服务端进程中的本地对象，据此创建 `binder_node`（`binder.c:863` 的 `binder_init_node_ilocked()`），并将 `ptr/cookie` 原样登记进 node。

**内核层**：`binder_node` 是内核中唯一的对象本体，挂在**服务端进程**（创建 AddService 的进程）的 `nodes` 红黑树上。核心字段：`ptr`（保存服务端 `BBinder` 的 `weakref_type*`，即弱引用计数结构）、`cookie`（保存 `BBinder*` 本体，反向路径依赖它恢复上层对象）、`proc`（所属进程，即服务端进程）、`refs`（所有客户端对它的引用列表）。

**SM 侧 `binder_ref(desc=1)` 的产生过程**：内核为 SM 进程创建引用时，调用 `binder_get_ref_for_node_olocked()`（`binder.c:1200`）。该函数先查询 `proc->refs_by_node` 红黑树，未命中则新建：

```
// binder.c:1232 — desc 分配
new_ref->data.desc = (node == context->binder_context_mgr_node) ? 0 : 1;
for (n = rb_first(&proc->refs_by_desc); n != NULL; n = rb_next(n)) {
    ref = rb_entry(n, struct binder_ref, rb_node_desc);
    if (ref->data.desc > new_ref->data.desc)
        break;
    new_ref->data.desc = ref->data.desc + 1;   // 递增查找空闲编号
}
```

新 ref 同时挂入 `proc->refs_by_node`（按 node 查）与 `proc->refs_by_desc`（按 desc 查），并将 `node_entry` 链入 node 的 `refs` 链表（`binder.c:1255-1256`）。node 的 `refs` 链表由此建立。

`AddService → JavaBBinderHolder → JavaBBinder(BBinder) → binder_node`，外加 SM 进程的 `binder_ref(desc=1)`。

▍ `frameworks/base/core/java/android/os/Binder.java:740-742` — 构造函数 `mObject = getNativeBBinderHolder()`
▍ `frameworks/base/core/jni/android_util_Binder.cpp:464` — `JavaBBinderHolder` 类，`get()` 在 467 行
▍ `frameworks/base/core/jni/android_util_Binder.cpp:337` — `class JavaBBinder : public BBinder`，`onTransact()` 在 391 行
▍ `frameworks/native/libs/binder/Parcel.cpp:328` — `flattenBinder()` 写 `BINDER_TYPE_BINDER`
▍ `drivers/android/binder.c:863` — `binder_init_node_ilocked()` 创建 node
▍ `drivers/android/binder.c:1200` — `binder_get_ref_for_node_olocked()` 创建 ref 并分配 desc

---

## 链④：客户获取服务的对象/结构体链

### 结构链

客户端不持有 AddService 本体，获得的为"代理"。与服务端"一条链贯通四层"不同，**客户端由两条相互关联的链路组成**，构造完成后的对象关系如下：

```
  [业务链]                                            
  Java:   IAddService.Proxy (implements IAddService)          └─ add(a,b) 仅打包参数，不负责传输                            mRemote 持有下方 BinderProxy           [传输链]                                              Java:   BinderProxy          ← 传输通道                          │ mNativeData (long)                                  ▼                                          JNI:    BinderProxyNativeData ← Native 堆上的桥梁               │ mObject = sp<BpBinder>                              ▼                                          Native: BpBinder(handle)     ← 仅保存一个 handle 号              ▼                                          Kernel: binder_ref           ← 进程内的引用                     (挂在 proc->refs_by_desc 红黑树上)          
```

- **业务链**：`IAddService.Proxy`。仅实现业务接口 `IAddService`，向业务代码暴露 `add(a,b)` 方法。该链不参与任何 IPC 传输，唯一的传输相关字段为 `mRemote`。
- **传输链**：`BinderProxy → BinderProxyNativeData → BpBinder → binder_ref`。负责实际的跨进程通信，向下直达内核的 `binder_ref`。
- **业务链与传输链的关联**：业务链 `Proxy` 的 `mRemote` 字段持有传输链的 `BinderProxy`。业务代码调用 `proxy.add(1,2)` 时，`Proxy` 仅负责参数编解码（写入 Parcel），实际传输动作委托给 `mRemote`（即 `BinderProxy`）执行。
- **职责划分**：业务链负责参数编解码，不参与传输；传输链负责事务传输，不感知业务语义。

### 创建过程

该链由客户端调用 `getService("add")` 建立。SM 返回 AddService 的 node；内核在**客户端进程**创建 `binder_ref(desc=7)`，并将 `flat_binder_object(type=BINDER_TYPE_HANDLE, handle=7)` 随事务返回客户端。随后自上而下逐层重建：

```
Kernel: binder_ref(desc=7)  ← 内核为当前客户端进程分配的引用
          │ flat_binder_object: type=HANDLE, handle=7
          ▼
Native: BpBinder(7)         ← Parcel::unflattenBinder() 创建（Parcel.cpp:461）
          │ sp<BpBinder>
          ▼
JNI:    BinderProxyNativeData ← javaObjectForIBinder() 创建，mObject = BpBinder(7)
          │ CallStaticObjectMethod → BinderProxy.getInstance()
          ▼
Java:   BinderProxy           ← 业务代码获得的对象
          ▼
Java:   IAddService.Proxy     ← asInterface() 最后封装，mRemote 持有 BinderProxy
```

#### BinderProxy 的创建方式

与链②相同，由 JNI 从 Native 层封装生成（`javaObjectForIBinder()`，`android_util_Binder.cpp:962`），调用 `BinderProxy.getInstance()`（`BinderProxy.java:456`）→ `new BinderProxy(nativeData)`（`BinderProxy.java:478`），保存 `mNativeData`。若传入的 `IBinder` 为本进程的 `JavaBBinder`（本地对象），`javaObjectForIBinder()` 直接返回其对应的 Java 对象，不创建代理；仅对跨进程的远端对象封装为 `BinderProxy`。

#### 客户端 handle 的分配来源

handle 由内核分配，非客户端自行确定。流程如下：

1. 服务端调用 `addService("add", service)` 时，内核为服务端进程创建 `binder_node`（对象本体），即链③
2. ServiceManager 进程持有该 node（SM 同样作为一方"客户端"），内核为其创建一个 `binder_ref`，分配一个 `desc` 编号（例如 1），即链③
3. 客户端进程调用 `getService("add")` 时，ServiceManager 将该 node 返回给客户端。内核为**客户端进程**再创建一个 `binder_ref`，**在该进程内分配新的 desc 编号**（例如 7），编号按进程独立计数
4. 内核将 `desc=7` 通过 `flat_binder_object`（`type=BINDER_TYPE_HANDLE, handle=7`）返回客户端
5. Native 层 `Parcel::unflattenBinder()` 识别到 `BINDER_TYPE_HANDLE`，创建 `BpBinder(7)`（`Parcel.cpp:461`）

**desc 的分配位置**：内核驱动中 `binder_get_ref_for_node_olocked()`（`binder.c:1200`）负责创建 `binder_ref`，并调用 desc 分配逻辑（`binder.c:1232-1238`）分配编号。需注意：**desc=0 保留给 context manager（ServiceManager）**，普通进程的 handle 从 1 开始。客户端获得的 handle 为 7 或 3 等大于 0 的整数，0 始终属于 ServiceManager 自身。

**handle=7 由内核在创建当前进程的 `binder_ref` 时分配，仅在该进程内有效。** 另一客户端进程获得的是其自身进程内的 desc（例如 3），二者均指向同一个 `binder_node`。`desc` 仅在本进程内唯一，不具备全局唯一性。

▍ `frameworks/base/core/java/android/os/ServiceManager.java:169` — `getService()` 先查缓存，未命中则调用 `rawGetService()`
▍ `frameworks/native/libs/binder/Parcel.cpp:461` — `case BINDER_TYPE_HANDLE` 创建 BpBinder
▍ `frameworks/base/core/jni/android_util_Binder.cpp:962` — `javaObjectForIBinder()` 包成 BinderProxy
▍ `frameworks/base/core/java/android/os/BinderProxy.java:456` — `getInstance(long nativeData, long iBinder)`
▍ `frameworks/base/core/java/android/os/BinderProxy.java:808` — `private final long mNativeData;`

`Java BinderProxy → BinderProxyNativeData → BpBinder(handle) → binder_ref`，外层再封装为 `IAddService.Proxy`。

---

## 链⑤：客户调用服务的对象/结构体链

### 结构链

**该链不创建任何新对象**。其结构为链③的服务端链（`AddService → JavaBBinderHolder → JavaBBinder(BBinder) → binder_node`）与链④的客户端链（`Proxy → BinderProxy → ... → binder_ref`），两链在此首次经内核连通。

### 数据流

前四条链描述"创建时"的数据流：Java 向下穿过 JNI/Native 进入内核。反向**数据从内核向上流动**时，同样穿过这些结构体，方向相反。本次调用沿已构造好的结构双向流动：

#### 向下方向：客户端发事务

```
Java:   IAddService.Proxy.add(1,2)   ← 仅打包参数
          │ mRemote
          ▼
Java:   BinderProxy.transact()       ← 传输通道入口
          │ android_os_BinderProxy_transact()
          ▼
Native: BpBinder(7).transact()       ← 持有 handle=7
          │ IPCThreadState::transact(handle=7)
          ▼
Kernel: binder_ref(desc=7)           ← 按 desc 定位引用
          │ 再定位到
          ▼
Kernel: binder_node                  ← 取出 cookie（BBinder* = JavaBBinder）
```

内核定位目标时，客户端进程的 `binder_ref(desc=7)` 指向 AddService 的 `binder_node`；取出 `node->cookie`（当初 `flattenBinder()` 写入的 `BBinder*`），据此恢复服务端对象。

#### 向上方向：服务端收到 `add(1,2)` 调用

```
Kernel: binder_node          ← 内核定位目标节点
          │ BR_TRANSACTION
          ▼
Native: BBinder::transact()  ← 借助 binder_node 的 cookie 字段定位 BBinder*
          │ 调用 virtual onTransact()
          ▼
JNI:    JavaBBinder::onTransact() → CallBooleanMethod  ← 回调至 Java
          │ Binder.execTransact(code, data, reply, flags)
          ▼
Java:   Binder.execTransact() → onTransact()  ← IAddService.Stub 依据 code 分发至 add()
```

内核发送 `BR_TRANSACTION`，驱动取出 `binder_node` 的 `cookie` 字段。该 cookie 即当初 `flattenBinder()` 写入的 `BBinder*`。Native 层据此恢复 `BBinder` 对象，调用虚函数 `onTransact()`，最终回调至 Java 的 `Binder.execTransact()`，再分发至 `AddService.add(a,b)` 计算结果，写入 reply 原路返回。

**cookie 的双重作用**：向下传递时作为对象标记，向上回溯时用于恢复上层对象。

**链⑤不产生新对象的依据**：服务端链（链③）与客户端链（链④）均已建立，链⑤仅**首次将两条链经内核连通**。`cookie` 恢复的为**已存在**的 `JavaBBinder`，非新建对象。该现象印证了全景图"两条链、一个对象本体"结论在动态视角的表现：**对象创建集中在前四条链，链⑤仅消费不产生。**

▍ `frameworks/native/libs/binder/BpBinder.cpp:394` — `BpBinder::transact()`
▍ `drivers/android/binder.c:2738-2779` — 事务定位 target：handle≠0 查 `binder_get_ref_olocked`，handle=0 直接定位 `binder_context_mgr_node`
▍ `drivers/android/binder.c` — `binder_thread_read()` 中 `BR_TRANSACTION` 分支，`cookie` 即 `BBinder*`
▍ `frameworks/base/core/jni/android_util_Binder.cpp:391` — `JavaBBinder::onTransact()`，通过 `CallBooleanMethod` 回调 `execTransact`

综上，结构体关系并非单向箭头，而是双向通道：向下为创建与注册，向上为数据接收。同一套结构体支持两个方向的数据流。

---

## binder_proc 与 binder_thread：对象的进程/线程归属

前述五条链中的每个对象均归属于某个进程或线程，内核以 `binder_proc` 与 `binder_thread` 两个结构体记录并管理这些归属关系。

`binder_proc`：每个使用 Binder 的进程对应一个，挂接于全局的 `binder_procs` 哈希表中。核心字段：

- `nodes`：本进程拥有的 `binder_node` 红黑树（服务端进程使用，链③的 node 挂在这里）
- `refs_by_desc`：本进程持有的 `binder_ref`（客户端进程使用，按 handle 号查询，链④的 ref 挂在这里）
- `refs_by_node`：本进程持有的 `binder_ref`（按 node 查询，链③/④分配 ref 时先查这里）
- `threads`：本进程中参与 binder 通信的线程红黑树

`binder_thread`：每个参与 Binder 通信的线程对应一个，挂接于 `binder_proc->threads`。核心字段：`todo`（待处理事务链表）、`transaction_stack`（事务调用栈，Binder 死锁检测的关键结构）。

▍ `drivers/android/binder.c` — `binder_proc`、`binder_thread` 结构体定义区

---

## 总结

四层结构体的对应关系如上所述。综合五条链的建立过程：

链①确定 SM 的固定身份（handle=0）；

链②为业务进程建立 SM 基础代理链；

链③建立服务端链 `AddService → JavaBBinderHolder → JavaBBinder(BBinder) → binder_node`，SM 侧得到 `binder_ref(desc=1)`；

链④建立客户端两条链，即业务链 `IAddService.Proxy`（`mRemote` 持有传输链）与传输链 `BinderProxy → BinderProxyNativeData → BpBinder(handle) → binder_ref`，所有引用最终均指向同一个 `binder_node`；

链⑤将两条链经内核首次连通并完成调用。`IAddService` 作为业务接口根 `IInterface` 的实现，在服务端由 `Stub` 合一、在客户端由 `Proxy` 分离。
