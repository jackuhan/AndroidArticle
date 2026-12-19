原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484227&idx=1&sn=ab28bd1217ce53685da2cf2008402bb2&chksm=c3d6b606f4a13f102b7825279b1dd795bc991e9f7f45344d66e7472d8fedba4e8c52ccc711cb

# Android Binder15- binder时序图

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-19 18:00

![封面图](Android_Binder15-_binder时序图_img_10.jpg)


前面已经介绍 binder 的总体数据流，本文以 AddService 为例，详细介绍 binder 各个流程的时序，了解对象在什么时候创建、怎么跨进程传递、在对端进程如何被使用。同前文，五个流程从 SM 成为 context manager 开始，到 AddService 第一次被调用结束：

1. 流程① SM 启动注册 —— 服务端链路建立（ServiceManager 自注册）
2. 流程② 获取 SM 服务 —— 业务客户端获得 SM 代理（前置）
3. 流程③ AddService 注册服务及返回 —— 业务服务端链路建立
4. 流程④ 客户端获取 AddService —— 业务客户端链路建立
5. 流程⑤ 客户端调用服务及返回 —— 链路首次实际使用

## 流程①：SM 启动注册

![](Android_Binder15-_binder时序图_img_01.png)

| 步骤 | 说明 |
| --- | --- |
| ① | 打开 /dev/binder 设备文件，建立与内核 binder 驱动的连接通道 |
| ② | new ServiceManager() 创建 SM 服务对象，并调用 addService("manager", manager) 将自身注册到名字表 |
| ③ | setTheContextObject(manager) 将 SM 对象设为当前进程的上下文对象，后续收到的未命名事务会交给它处理 |
| ④ | becomeContextManager() 发起 ioctl(BINDER_SET_CONTEXT_MGR) 系统调用，向内核申请成为 context manager |
| ⑤ | 内核校验是否已有 context manager，确保系统中只有一个 SM |
| ⑥ | 通过校验后，内核为该进程创建 binder_node，保留 handle=0 作为 SM 的固定身份编号 |
| ⑦ | 内核返回成功（0）给用户态 |
| ⑧ | SM 进入主循环（joinThreadPool()），等待处理其他进程发来的跨进程事务 |

servicemanager 是系统最早启动的 binder 进程之一，靠这次自注册成为 context manager。它的服务端链在这一步建好，后面几个流程都要用 handle=0。主入口代码在 `frameworks/native/cmds/servicemanager/main.cpp:146`：

```
// main.cpp:146 — servicemanager 主入口
int main(int argc, char** argv) {
    ...
    sp<ProcessState> ps = ProcessState::initWithDriver(driver);   // 打开 /dev/binder
    ...
    sp<ServiceManager> manager = sp<ServiceManager>::make(...);   // 创建 SM 服务对象
    manager->addService("manager", manager, ...);                 // 自注册到名字表
    IPCThreadState::self()->setTheContextObject(manager);         // 设为上下文对象
    if (!ps->becomeContextManager()) {                            // 申请成为 context manager
        LOG(FATAL) << "Could not become context manager";
    }
    ...
}
```

关键在 `becomeContextManager()`（`ProcessState.cpp:234`）发起的 `ioctl(BINDER_SET_CONTEXT_MGR)`：

```
// ProcessState.cpp:234
status_t ProcessState::becomeContextManager() {
    std::unique_lock<std::mutex> _l(mLock);
    flat_binder_object obj {
        .flags = FLAT_BINDER_FLAG_TXN_SECURITY_CTX,
    };
    int result = ioctl(mDriverFD, BINDER_SET_CONTEXT_MGR_EXT, &obj);
    if (result != 0) {
        result = ioctl(mDriverFD, BINDER_SET_CONTEXT_MGR, &unused);
    }
    ...
}
```

这是唯一一条不走"先注册、再分配 handle"的通道。SM 不经过 `binder_node`/`binder_ref` 的常规流程，内核直接把它指定为 context manager，handle=0 作为它的固定编号保留下来。SM 本身是 Native 服务，所以这个流程只涉及 Native 和 Kernel 两层。

流程①只在 Kernel 层产生一个 `binder_node`（编号 0），没有 Java 对象。SM 是 C++ 服务，直接继承 `BBinder`，不经过 Java 的 `Binder` 和 `JavaBBinderHolder`。这个 `binder_node(0)` 也是唯一跳过"先登记、再编号"的节点；Java 层的 `BinderProxy` 要到流程④才出现。

▍ `frameworks/native/cmds/servicemanager/main.cpp:146` — SM 主入口，`becomeContextManager()` 在第 174 行
▍ `frameworks/native/libs/binder/ProcessState.cpp:234` — `becomeContextManager()`，第 242/249 行 `ioctl(BINDER_SET_CONTEXT_MGR_EXT/BINDER_SET_CONTEXT_MGR)`

---

## 流程②：获取 SM 服务

![](Android_Binder15-_binder时序图_img_02.png)

| 步骤 | 说明 |
| --- | --- |
| ① | Java 层的 ServiceManager.getIServiceManager() 调用 BinderInternal.getContextObject()，获取 SM 代理的入口 |
| ② | BinderInternal.getContextObject() 是 native 方法，调用 JNI 函数 android_os_BinderInternal_getContextObject() |
| ③ | JNI 调用 ProcessState::getContextObject()，获取指向 handle=0 的代理 |
| ④ | getStrongProxyForHandle(0) 首次执行时，先调用 IPCThreadState::transact(0, PING_TRANSACTION)，经 ioctl 同步往返确认 SM 已注册；handle=0 编号本身硬编码，无需协商。ping 返回 DEAD_OBJECT 则整体返回 nullptr |
| ⑤ | ping 成功后创建 BpBinder(0)，写入 handle 缓存表 |
| ⑥ | 返回 sp<BpBinder(0)> 给 ProcessState |
| ⑦ | 返回 sp<BpBinder(0)> 给 JNI 层 |
| ⑧ | javaObjectForIBinder() 创建 BinderProxyNativeData，将 BpBinder(0) 存入其 mObject 字段 |
| ⑨ | 封装 BinderProxy，BinderProxy.mNativeData 指向新创建的 BinderProxyNativeData |
| ⑩ | 返回 BinderProxy(handle=0) 给 JNI 函数 |
| ⑪ | JNI 函数返回 Java 层 BinderProxy 对象 |
| ⑫ | BinderInternal.getContextObject() 返回 BinderProxy 给 ServiceManager.getIServiceManager() |
| ⑬ | asInterface() 将 BinderProxy 封装为 ServiceManagerProxy，返回给业务代码使用 |

业务客户端要先拿到 SM 的代理。每个需要访问 SM 的业务进程都得走这一步，流程③和流程④都以它为前提。代理对象本身在业务进程内部创建，不产生新的内核 node/ref；但本进程第一次创建 `BpBinder(0)` 时，libbinder 会先向 SM 发一次 PING_TRANSACTION 同步事务确认它在线，这是一次真实的跨进程往返，之后再走同一条路径才会命中缓存、不再跨进程。代理是本地对象，代表远端的 SM：业务代码调代理，代理在内部把请求转给 SM。

SM 的编号固定是 0，编号本身不用跟内核协商，`getStrongProxyForHandle(0)` 直接在进程里造出 C++ 代理 `BpBinder(0)`；但创建前那次 ping 要走常规 ioctl 进内核。这与后面的流程④不同：普通服务的编号要等内核告知。

▍ `frameworks/base/core/java/android/os/ServiceManager.java:169` — `getService()` 先查缓存，未命中走 `rawGetService()`
▍ `frameworks/base/core/jni/android_util_Binder.cpp:1376` — `android_os_BinderInternal_getContextObject()`
▍ `frameworks/native/libs/binder/ProcessState.cpp:183` — `getContextObject()`，第 185 行 `getStrongProxyForHandle(0)`
▍ `frameworks/base/core/jni/android_util_Binder.cpp:962` — `javaObjectForIBinder()` 封装为 BinderProxy

`BpBinder(0)` 有了之后，`javaObjectForIBinder()` 把它往上包成 Java 代理。这个函数不是简单 `new BinderProxy`，它先判断传入的对象是不是本进程自己的对象：

```
// javaObjectForIBinder() — android_util_Binder.cpp:962
jobject javaObjectForIBinder(JNIEnv* env, const sp<IBinder>& val) {
    // 如果 val 是本进程的 JavaBBinder（本地对象），直接返回其 Java 对象，不创建代理
    if (val->checkSubclass(&gBinderOffsets)) {
        return static_cast<JavaBBinder*>(val.get())->object();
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

中间为什么要套一层 `BinderProxyNativeData`？`BinderProxy` 在 Java 层，没法直接持有 C++ 的 `sp<BpBinder>`，只能放一个 `long mNativeData` 指针（`BinderProxy.java:808`）。`BinderProxyNativeData` 把 `sp<IBinder> mObject`、`sp<DeathRecipientList> mOrgue` 这些 native 数据收在一处（`android_util_Binder.cpp:938`），再注册进 `NativeAllocationRegistry`（`BinderProxy.java:471`）。Java GC 回收 `BinderProxy` 时，这批 native 内存跟着一次释放。《四层类图与对象职责》里 `BProxy *-- BPND`、`BPND` 持有 `mObject`，对应的就是这层关系。

`javaObjectForIBinder()` 开头先跑一次 `val->checkSubclass(&gBinderOffsets)`：如果传进来的是本进程的 `JavaBBinder`，直接把它对应的 Java 对象还回去，不造代理。同进程调用不走 Binder 传输，原因就在这一步。

SM 代理链到这里是 `ServiceManagerProxy → BinderProxy → BinderProxyNativeData → BpBinder(0)`。《四层类图与对象职责》里的 `SMProxy o-- BProxy`、`BProxy *-- BPND`、`BPND *-- Bp0`，画的就是这条链。

---

## 流程③：AddService 注册服务及返回

![](Android_Binder15-_binder时序图_img_03.png)

| 步骤 | 说明 |
| --- | --- |
| ① | getIServiceManager() 拿到 SM 的 ServiceManagerProxy（来自流程②已建好的代理链） |
| ② | 调用 addService(name, service) 开始打包注册请求，将服务名和 service 对象写入 Parcel |
| ③ | Parcel.writeStrongBinder(service) 把 Java 的 service 对象写入 Parcel，准备跨进程传递 |
| ④ | writeStrongBinder() 调用 native 方法 nativeWriteStrongBinder() 进入 JNI 层 |
| ⑤ | ibinderForJavaObject() 将 Java Binder 对象转为 native 的 IBinder。首次跨进程时调用 JavaBBinderHolder.get()，触发 JavaBBinder 的创建 |
| ⑥ | JavaBBinderHolder.get() 返回新创建的 sp<JavaBBinder> |
| ⑦ | flattenBinder() 将 JavaBBinder 的信息写入 flat_binder_object，类型设为 BINDER_TYPE_BINDER，ptr 填 weakref_type*、cookie 填 BBinder* |

| 步骤 | 说明 |
| --- | --- |
| ⑧ | ServiceManagerProxy 调用 BinderProxy.transact(ADD_SERVICE)，进入 native 方法 |
| ⑨ | JNI 函数 android_os_BinderProxy_transact() 将调用转发到 native 的 BpBinder |
| ⑩ | BpBinder(0).transact() 用 handle=0 标识目标为 SM |
| ⑪ | IPCThreadState::transact(handle=0) 准备 BC_TRANSACTION，调用 talkWithDriver() |
| ⑫ | ioctl(BINDER_WRITE_READ) 陷入内核，事务交给 binder 驱动 |
| ⑬ | 内核按 handle=0 定位 SM 进程，解析 Parcel 中的 flat_binder_object，识别出 BINDER_TYPE_BINDER |
| ⑭ | 内核为 AddService 创建 binder_node，挂入服务端进程的 proc->nodes，登记 ptr 和 cookie |
| ⑮ | 内核为 SM 进程创建 binder_ref(desc=1)，挂入 SM 的 proc->refs |
| ⑯ | 事务挂入 SM 进程的 todo 队列并唤醒等待线程，送达在这一刻完成 |
| ⑰ | SM 线程读到 BR_TRANSACTION，把名字 "add" 和 handle 1 登记进 mNameToService |
| ⑱ | SM 发出 BC_REPLY 空回复 |
| ⑲ | 业务线程收到 BR_REPLY，ioctl 返回 |
| ⑳~㉓ | 返回值沿调用链逐层返回：IPCThreadState → BpBinder(0) → JNI → BinderProxy → ServiceManagerProxy |

流程③参与的对象比较多，拆成两张图：③-a 是打包注册请求（①⑦），③-b 是发送并完成注册（⑧㉓）。`flattenBinder()` 在 Native 层执行，对应 ③-a 的步骤⑦。

注册要把 `service` 的信息送过去，但 `service` 是 Java 对象，没法直接跨进程。真正在 C++ 侧接手跨进程事务的是 `JavaBBinder`。它此前并不存在——`new AddService()` 时只准备了一个 holder——到这一步第一次要用，才创建出来。

`flattenBinder()` 把 `JavaBBinder` 的信息写进 `flat_binder_object`，类型设为 BINDER_TYPE_BINDER。这份结构送到 SM 时，内核会在服务端进程建一个 `binder_node`，同时在 SM 进程建一个 `binder_ref(desc=1)`，desc=1 是 SM 侧分配的编号。

`flat_binder_object` 具体写了什么：

```
obj.hdr.type = BINDER_TYPE_BINDER;                              // 类型：本地对象
obj.binder = reinterpret_cast<uintptr_t>(local->getWeakRefs()); // ptr = weakref_type*
obj.cookie = reinterpret_cast<uintptr_t>(local);                // cookie = BBinder*
```

`flat_binder_object` 里的 ptr 和 cookie，存的是 `JavaBBinder` 在服务端进程中的内存地址。这两个地址对 SM 进程没有意义，不同进程之间内存并不互通，只有内核能处理。内核看到 BINDER_TYPE_BINDER，就建一个 `binder_node`，把两个地址存进节点。以后客户端的调用进来，内核再凭 cookie 里的地址找到 `JavaBBinder`。

▍ `frameworks/base/core/java/android/os/Binder.java:740-742` — 构造函数 `mObject = getNativeBBinderHolder()`
▍ `frameworks/native/libs/binder/Parcel.cpp:328` — `flattenBinder()` 写 `BINDER_TYPE_BINDER`

`new AddService()` 时 Java 对象就已经在内存里了，流程③补出来的是 C++ 侧的东西，分两个阶段。

第一个阶段在 `new AddService()` 时，只建了 holder。AddService 继承 `IAddService.Stub`，`Stub` 又继承 `Binder`。`Binder` 的构造函数（`Binder.java:740-742`）执行 `mObject = getNativeBBinderHolder()`，JNI 层在 `android_util_Binder.cpp:1249` 附近 `new JavaBBinderHolder()`，把指针存进 `Binder` 的 `long mObject` 字段。这时候还没有 `JavaBBinder`，只有 holder。

第二个阶段在第一次跨进程传递时，`get()` 才把 `JavaBBinder` 建出来（时序图步骤⑤⑥）。写 `flat_binder_object` 之前，先通过 `ibinderForJavaObject()` 拿到 `JavaBBinder`：它调用 `JavaBBinderHolder.get()`（`android_util_Binder.cpp:467-480`），先用 `mBinder.promote()` 看已有的 `JavaBBinder` 是否还活着，活着就复用，否则用 `sp<JavaBBinder>::make()` 新建：

```
// JavaBBinderHolder::get() — android_util_Binder.cpp:467
sp<JavaBBinder> get(JNIEnv* env, jobject obj) {
    b = mBinder.promote();     // 检查已有的 JavaBBinder 是否存活
    if (b) return b;           // 存活则直接复用
    b = sp<JavaBBinder>::make(env, obj);  // 否则创建新实例
    ...
}
```

`JavaBBinder` 为什么拖到这时候才建？有些 Binder 对象只在本进程内使用，从不跨进程，提前建 C++ 对象就是白占资源。把创建放到第一次跨进程时，本进程内的调用永远不会触发它。所以时序图里 `AddService` 从第一步就在，`JavaBBinder` 要到步骤⑥才出现。

服务端链建好后是 `AddService → JavaBBinderHolder → JavaBBinder(BBinder) → binder_node`。《四层类图与对象职责》里的 `Binder *-- Holder`、`Holder ..> JBB`、`BB --> Node : cookie`，画的就是这条链。

---

## 流程④：客户端获取 AddService

![](Android_Binder15-_binder时序图_img_05.png)

| 步骤 | 说明 |
| --- | --- |
| ① | ServiceManager.getService("add") 调用 ServiceManagerProxy.getService()，打包 GET_SERVICE 查询请求 |
| ② | ServiceManagerProxy 调用 BinderProxy.transact(GET_SERVICE)，通过 Java 层 BinderProxy 将请求转发到 native 方法 |
| ③ | JNI 函数 android_os_BinderProxy_transact() 收到调用，准备开始跨进程事务 |
| ④ | BpBinder(0).transact() 使用 handle=0 标识目标为 SM，将 GET_SERVICE 请求送入 binder 通道 |
| ⑤ | IPCThreadState::transact(handle=0) 将事务写入内核 binder 驱动 |
| ⑥ | 事务数据经 ioctl() 发送到内核，内核按 handle=0 定位 SM 进程 |
| ⑦ | 内核通过 binder_ref(desc=0) 找到 SM 的 binder_node，准备投递事务 |
| ⑧ | GET_SERVICE 请求被投递到 SM 进程，SM 开始处理 |
| ⑨ | SM 在自己维护的名字表中查找 "add" 服务，找到后准备返回对应的 binder_node |

| 步骤 | 说明 |
| --- | --- |
| ⑩ | SM 找到 "add" 服务对应的 binder_node，准备将节点信息返回客户端 |
| ⑪ | 内核为客户端进程创建 binder_ref(desc=7)，挂入客户端 proc->refs 链表，编号从本进程空闲编号中分配 |
| ⑫ | 内核构造返回的 flat_binder_object，类型设为 BINDER_TYPE_HANDLE，handle=7 指向新创建的 binder_ref |
| ⑬ | 返回事务从内核送到客户端的 IPCThreadState，携带上述 flat_binder_object |
| ⑭ | IPCThreadState 返回给 BpBinder(0)，表示上层调用 transact() 已完成 |
| ⑮ | BpBinder(0) 返回给 JNI 函数，JNI 开始解析返回数据中的 flat_binder_object |
| ⑯ | unflattenBinder() 解析返回的 flat_binder_object，识别到 BINDER_TYPE_HANDLE 和 handle=7，创建 BpBinder(7) |
| ⑰ | 返回 sp<BpBinder(7)> 给 JNI 层 |
| ⑱ | javaObjectForIBinder() 创建 BinderProxyNativeData，将 BpBinder(7) 存入其 mObject 字段 |
| ⑲ | 封装 BinderProxy，BinderProxy.mNativeData 指向新创建的 BinderProxyNativeData，mNativeData 同时持有 BpBinder(7) |
| ⑳ | 返回 BinderProxy 给 JNI 函数 |
| ㉑ | JNI 函数返回 BinderProxy 给 Java 层 BinderProxy |
| ㉒ | BinderProxy 返回给 ServiceManagerProxy |
| ㉓ | IAddService.Stub.asInterface(BinderProxy) 判断是跨进程对象，创建 IAddService.Proxy，将 BinderProxy 存入 mRemote，返回给业务代码 |

流程④参与的对象比较多，同样拆成两张图：④-a 是发送查询请求（①⑨），④-b 是返回结果并在客户端建链（⑩㉓）。

客户端调用 `ServiceManager.getService("add")`，最终在自己进程里拿到一个 AddService 的代理。

SM 不会把服务端的对象送过来，对象也没法跨进程搬运。它要做的只是告诉内核"就是这个对象"。内核随后在客户端进程建一条指向该对象的引用 `binder_ref(desc=7)`。desc=7 是客户端这边给对象的编号，跟 SM 那边的 desc=1 各自独立，但两条引用指向的是同一个对象。

这一步走完，客户端手里有一条完整的传输链：`IAddService.Proxy → BinderProxy → BinderProxyNativeData → BpBinder(7) → binder_ref(desc=7)`。

编号 7 由内核分配，客户端自己不能挑选。内核为客户端建 `binder_ref` 时，从本进程的空闲编号中取一个（`binder_get_ref_for_node_olocked()`）。编号在每个进程内各自计数，0 固定留给 SM，普通服务从 1 开始排。所以换一个客户端，拿到的可能是 3，但指向的仍然是 AddService。

▍ `frameworks/base/core/java/android/os/ServiceManager.java:169` — `getService()` 先查缓存，未命中走 `rawGetService()`
▍ `frameworks/native/libs/binder/Parcel.cpp:461` — `case BINDER_TYPE_HANDLE` 创建 BpBinder
▍ `frameworks/base/core/jni/android_util_Binder.cpp:962` — `javaObjectForIBinder()` 封装为 BinderProxy

流程④一共新建 5 个对象，按从内核到 Java 的顺序：

- 步骤⑪ `binder_ref(desc=7)`（Kernel）：内核给客户端分配编号。
- 步骤⑯ `BpBinder(7)`（Native）：`unflattenBinder()` 看到 BINDER_TYPE_HANDLE 后创建。
- 步骤⑱ `BinderProxyNativeData`（JNI）：`javaObjectForIBinder()` 里 `new` 出来，`mObject` 拿着 `BpBinder(7)`。
- 步骤⑲ `BinderProxy`（Java）：`BinderProxy.getInstance()` 调 `new BinderProxy(nativeData)`。
- 步骤㉓ `IAddService.Proxy`（Java）：`IAddService.Stub.asInterface()` 包出的业务代理。

流程④的建链方式跟流程②造 SM 代理一样，区别只在编号从哪来。SM 的编号固定是 0，直接在进程里 `new BpBinder(0)`，不用问内核；普通服务的编号要等内核把它随 `flat_binder_object` 送回来才知道，客户端事先无法确定。

`asInterface()` 在造业务代理之前先判断一次：如果 binder 属于本进程，直接返回本地的 Stub，不造 Proxy；只有跨进程时才 `new Proxy(mRemote)`。同进程调用不走 Binder，就是这里挡掉的。

《四层类图与对象职责》里的 `Proxy o-- BProxy`、`BProxy *-- BPND`、`BPND *-- Bp7`、`Bp7 ..> RefC`，画的就是这条链。

---

## 流程⑤：客户端调用服务及返回

![](Android_Binder15-_binder时序图_img_07.png)

| 步骤 | 说明 |
| --- | --- |
| ① | 打开 /dev/binder 设备文件，建立与内核 binder 驱动的连接通道 |
| ② | new ServiceManager() 创建 SM 服务对象，并调用 addService("manager", manager) 将自身注册到名字表 |
| ③ | setTheContextObject(manager) 将 SM 对象设为当前进程的上下文对象，后续收到的未命名事务会交给它处理 |
| ④ | becomeContextManager() 发起 ioctl(BINDER_SET_CONTEXT_MGR) 系统调用，向内核申请成为 context manager |
| ⑤ | 内核校验是否已有 context manager，确保系统中只有一个 SM |
| ⑥ | 通过校验后，内核为该进程创建 binder_node，保留 handle=0 作为 SM 的固定身份编号 |
| ⑦ | 内核返回成功（0）给用户态 |
| ⑧ | SM 进入主循环（joinThreadPool()），等待处理其他进程发来的跨进程事务 |

| 步骤 | 说明 |
| --- | --- |
| ① | ServiceManager.getService("add") 调用 ServiceManagerProxy.getService()，打包 GET_SERVICE 查询请求 |
| ② | ServiceManagerProxy 调用 BinderProxy.transact(GET_SERVICE)，通过 Java 层 BinderProxy 将请求转发到 native 方法 |
| ③ | JNI 函数 android_os_BinderProxy_transact() 收到调用，准备开始跨进程事务 |
| ④ | BpBinder(0).transact() 使用 handle=0 标识目标为 SM，将 GET_SERVICE 请求送入 binder 通道 |
| ⑤ | IPCThreadState::transact(handle=0) 将事务写入内核 binder 驱动 |
| ⑥ | 事务数据经 ioctl() 发送到内核，内核按 handle=0 定位 SM 进程 |
| ⑦ | 内核通过 binder_ref(desc=0) 找到 SM 的 binder_node，准备投递事务 |
| ⑧ | GET_SERVICE 请求被投递到 SM 进程，SM 开始处理 |
| ⑨ | SM 在自己维护的名字表中查找 "add" 服务，找到后准备返回对应的 binder_node |

| 步骤 | 说明 |
| --- | --- |
| ⑱ | BBinder::transact() 返回，JavaBBinder::onTransact() 执行完毕 |
| ⑲ | reply Parcel 从 JavaBBinder 经内核 binder_node 返回，结果数据送入内核 |
| ⑳ | 内核将 reply 通过 binder_ref(desc=7) 所在通道返回客户端进程 |
| ㉑ | reply 送到客户端 IPCThreadState，跨进程返回完成 |
| ㉒ | IPCThreadState 返回给 BpBinder(7)，事务结果已就绪 |
| ㉓ | BpBinder(7) 返回给 JNI 函数，JNI 开始解析 reply 中的结果数据 |
| ㉔ | JNI 将结果返回给 Java 层 BinderProxy |
| ㉕ | IAddService.Proxy.add() 从 reply 中取出结果 3，返回给业务调用方 |

流程⑤参与的对象最多，拆成三张图：⑤-a 客户端发送请求（①⑦），⑤-b 服务端执行（⑧⑰），⑤-c 返回结果（⑱~㉕）。

前面四个流程把两边的对象都备齐了，但双方还没有真正通过话。流程⑤是第一次调用：客户端发 `add(1,2)`，服务端算出 3 返回。整个过程不产生新对象。

图上"⑤ 发往内核"这一步容易看漏，这里把客户端一侧的数据流理一理。客户端全程不搬运业务数据，它做的事是逐级把"数据在哪里、要发给谁"写成一张单子，最后用 ioctl 把单子交给内核，唯一一次数据拷贝由内核完成。

1. `1、2` 始终留在客户端的 Parcel 里，没有移动。
2. IPCThreadState 填一个 `binder_transaction_data`：写上目标 `handle=7`、方法码，以及数据的地址（不是数据本身），前面加上 `BC_TRANSACTION` 命令码，放进自己的发送缓冲区 `mOut`。
3. `talkWithDriver()` 把 `mOut` 的地址填进 `binder_write_read`，调用 `ioctl(BINDER_WRITE_READ)` 陷入内核。图上的⑤就是这一步。

内核拿到单子，才按单子上的地址回到客户端，把 `1、2` 拷进服务端 mmap 的 buffer；再凭 handle=7 查到 `binder_ref → binder_node`，把事务投递给服务端（图上⑥~⑧）。所以图里 IPCThreadState 直接指向内核 `binder_ref` 的箭头是简化画法：走到这一层，上面的 Proxy、BpBinder 都已经变成字节和地址，跨进程只剩 ioctl 一种手段，实际顺序是先进驱动，驱动再去查 ref。

`JavaBBinder` 调回 Java 层的代码（`android_util_Binder.cpp:391`）：

```
// JavaBBinder::onTransact() — android_util_Binder.cpp:391
status_t onTransact(uint32_t code, const Parcel& data, Parcel* reply, uint32_t flags = 0) override {
    ...
    jboolean res = env->CallBooleanMethod(mObject, gBinderOffsets.mExecTransact,
        code, reinterpret_cast<jlong>(&data), reinterpret_cast<jlong>(reply), flags);
    //         ↑ mObject 即当初持有的 Java 层 Binder（AddService）
    ...
}
```

▍ `frameworks/native/libs/binder/BpBinder.cpp:394` — `BpBinder::transact()`，第 430 行交给 `IPCThreadState::transact(binderHandle(),...)`
▍ `frameworks/native/libs/binder/Binder.cpp:411` — `BBinder::transact()`
▍ `frameworks/base/core/jni/android_util_Binder.cpp:391` — `JavaBBinder::onTransact()`，第 407 行 `CallBooleanMethod(mObject, mExecTransact, ...)`

这一步用到的对象都是之前建好的：服务端的 `JavaBBinder` 来自流程③，客户端的 `BpBinder(7)`、`BinderProxy`、`IAddService.Proxy` 来自流程④。

---

## 五流程对照总结

|  | 流程① SM 启动注册 | 流程② 获取 SM 服务 | 流程③ AddService 注册服务及返回 | 流程④ 客户端获取 AddService | 流程⑤ 客户端调用服务及返回 |
| --- | --- | --- | --- | --- | --- |
| 动作 | SM 服务端链建立 | SM 代理链建立 | 业务服务端链建立 | 业务客户端链建立 | 链路使用 |
| 首次创建对象 | binder_node(handle=0) | BpBinder(0)、BinderProxyNativeData、BinderProxy、ServiceManagerProxy | JavaBBinder（延迟触发）、binder_node、SM 进程 binder_ref(desc=1) | 客户端 binder_ref(desc=7)、BpBinder(7)、BinderProxyNativeData、BinderProxy、IAddService.Proxy | 无新对象 |
| 传输载体 | ioctl(BINDER_SET_CONTEXT_MGR) | handle=0 硬编码 | flat_binder_object：BINDER_TYPE_BINDER + ptr/cookie | flat_binder_object：BINDER_TYPE_HANDLE + handle=7 | 事务（target=handle=7） |
| 方向 | 本进程→内核（自注册） | 代理在本进程内建立；首次创建 BpBinder(0) 时向 SM 发一次 PING_TRANSACTION（跨进程往返） | 客户端→SM（注册 AddService 到 SM） | 客户端→SM（查询）→客户端（返回 node） | 客户端→服务端（双向 reply） |
| 新增 handle | handle=0（内核保留） | 复用 handle=0 | SM 获得 desc=1 | 客户端获得 desc=7 | 复用 desc=7 |

这五个流程串起来看就是：①SM 先启动，占住 handle=0；②别的进程要用它，就在自己本地造一个代理；③AddService 自己也一样，先在服务端把对象准备好去注册；④客户端查到后再造一份代理；⑤两边都备齐，客户端才能真正调过去，拿到返回结果。以后这个服务被反复调用，走的都是最后这一步，对象不用再重新建。
