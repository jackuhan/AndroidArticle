原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483706&idx=1&sn=bb182faf385178616847275b78d665d3&chksm=c3d6b47ff4a13d690ef1fc67619f489835a21747e866c246b76e5c7a684a9e5475ed25651f78

# Android Binder3-注册服务过程(Java)

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-24 22:09

![封面图](Android_Binder3-注册服务过程Java_img_02.jpg)


本文基于Android16，接前一节，以AddServcie为例，说明java层AddService服务注册的大致流程，有很多点可能看着比较模糊，但是可以本着不求甚解，螺旋迭代的原则，逐步澄清。阅读时建议对照原图（见链接），必要时结合源码确认。

![](Android_Binder3-注册服务过程Java_img_01.png)

AddService 注册 — Binder 分层框图[1]

## ㊀ ㊁ ㊂ Java 层 - ServiceManager.addService() 到 Proxy 调用链

㊀ ServiceManager.addService(name, service, ...)（ServiceManager.java:253）是 Java 层注册服务的入口。调用链为：

- getIServiceManager() → 调用 ServiceManagerNative.asInterface(BinderInternal.getContextObject())。其中 BinderInternal.getContextObject() 通过 JNI 获取 ㊂ 所示的 BinderProxy(handle=0)，它是 Java 层对 SM 的引用，handle=0 在所有进程中预留给 servicemanager。
- ServiceManagerNative.asInterface() 将 BinderProxy 包装为 ServiceManagerProxy（AIDL 生成的 IServiceManager.Stub.Proxy），赋值给 mRemote 字段。
- ㊁ IAddService.Stub 是 AIDL 生成的抽象类，继承 android.os.Binder。其 mObject 字段（long 类型）通过 JNI 存储 native JavaBBinder* 指针。

> 每个 Java Binder 对象在构造时，JNI 层自动创建对应的 native JavaBBinder 对象，将 Java Binder对象的 this 指针存入 mObject。这是 Java↔Native 双向绑定的关键。

> 源码：frameworks/base/core/java/android/os/ServiceManager.java, Binder.java, ServiceManagerNative.java

## ㊃ Parcel 序列化 – Java writeStrongBinder → JNI flattenBinder

㊂ ServiceManagerProxy.addService() 将参数写入 Java Parcel（图中 → JNI → 标记）：

- data.writeInterfaceToken("android.os.IServiceManager") — 写入接口标识符（DESCRIPTOR 常量），供接收方校验。
- data.writeString(name) — 写入服务名（如 "add_service"）。
- data.writeStrongBinder(service) — 关键调用。Java Parcel 通过 JNI 调用 android_os_Parcel_writeStrongBinder()：从 Binder.mObject 取出 native IBinder* 指针（即 JavaBBinder*），调用 parcel->writeStrongBinder(ibinder)。

C++ ㊃ Parcel::writeStrongBinder() → flattenBinder() → 调用 binder->localBinder()：

- 返回非空 (BBinder*) → 设置 flat_binder_object.type = BINDER_TYPE_BINDER（注册服务场景）。
- 返回 nullptr (BpBinder) → 设置 flat_binder_object.type = BINDER_TYPE_HANDLE（跨进程调用场景）。

> 图中粉色虚线框展示 flat_binder_object 三个关键字段：binder（mRefs 地址，用于内核节点去重和生命周期检测）、cookie（BBinder* 指针，用于回调 onTransact）、hdr.type（决定内核走 translate_binder 还是 translate_handle）。

> 源码：Parcel.java → android_os_Parcel.cpp:340 → Parcel.cpp:1677,252,284

## ㊄ ㊅Native 传输 - IPCThreadState 与内核 handle=0 特殊路径

㊄ BpServiceManager::transact() → IPCThreadState::transact()：

- writeTransactionData() — 构造 binder_transaction_data{target.handle=0, code=5, data.ptr.buffer, data.ptr.offsets}，其中 offsets 指向 flat_binder_object 在 buffer 中的偏移位置。
- 构造 BC_TRANSACTION cmd + 封装 binder_write_read → ioctl(fd, BINDER_WRITE_READ, &bwr)。
- waitForResponse() — 调用线程阻塞，直到收到 BR_REPLY。

㊅ 内核 binder_transaction()（binder.c:3387-3429）对目标进程的解析有两条路径：

- handle != 0 → if (tr->target.handle) 分支：binder_get_ref_olocked(proc, handle) 在 refs_by_desc rbtree 中查找 → ref→node。O(log n)。
- handle == 0 → else 分支：直接取全局 context→binder_context_mgr_node，不走 ref 查找。该指针在 SM 启动时通过 BINDER_SET_CONTEXT_MGR ioctl 设置。O(1) 常数时间。

> 源码：IPCThreadState.cpp, binder.c:3387-3429,5819

## ㊆ translate_binder - 从 BINDER 到 HANDLE 的类型转换（注册的核心）

㊆ translate_binder()（binder.c:2402）处理 type=BINDER_TYPE_BINDER 的 flat_binder_object：

```
① 检查/创建 node — binder_get_node(proc=925, fp->binder) 在发送方 proc→nodes rbtree 中按 ptr（=BBinder::mRefs 地址）查找。首次传出则找不到 → binder_new_node(925, fp) 创建新 node（debug_id=8680），记录 ptr←fp_binder、cookie←fp_cookie（JavaBBinder*）。
② cookie 校验 — 若 node 已存在，验证 fp->cookie == node->cookie，防止伪造。
③ 在目标进程创建 ref — binder_inc_ref_for_node(target_proc=251, node, ...) 在 SM 进程的 251→refs_by_desc 红黑树中分配新的 binder_ref（desc=1），同时插入 node→refs 双向索引。
④ 重写 flat_binder_object — type 从 BINDER_TYPE_BINDER 改为 BINDER_TYPE_HANDLE，清空 fp→binder/fp→cookie，填入 fp→handle = desc(=1)。SM 收到的 Parcel 中 flat_binder 已变成可用的 handle。
```

> 图中 translate_binder 向下的两条虚线分别指向 binder_node 和 binder_ref 详情框。右侧"handle 命名空间"框展示各进程独立的 desc↔node 映射。

> 源码：binder.c:2402-2452

## ㊇ servicemanager 接收与存储 - onTransact → addService → BC_REPLY

内核完成 translate_binder 后，将重写后的 transaction 投递给 servicemanager：

- ① BR_TRANSACTION 到达 — SM 的 IPCThreadState 被唤醒 → executeCommand(BR_TRANSACTION) → 调用 BBinder→transact(code=5, data, reply, 0) → IServiceManager.Stub.onTransact() 中 switch(code) 匹配 case 5 → 调用 addService()。
- ② 从 Parcel 读取 — 此时 flat_binder_object 已被 translate_binder 重写为 HANDLE 类型（handle=1）。SM 获得指向 binder_node[8680] 的有效 handle。
- ③ 存入注册表 — ㊇ ServiceManager::addService() → 校验权限（SELinux canAdd）、名称 → mNameToService["add_service"] = Service{.binder=handle, .ctx, ...}。
- ④ BC_REPLY — sendReply(reply) → BC_REPLY cmd → ioctl → 内核沿 transaction→from 链投递到 system_server 的待处理队列 → 唤醒 waitForResponse() → 返回 code=0 (NO_ERROR)。

> 内核 trace：txn[8682] BC_REPLY 251:251 → 925:925 handle=4294967295 code=0

> 源码：frameworks/native/cmds/servicemanager/ServiceManager.cpp:512-606

## JavaBBinder - Java Binder 与 Native BBinder 的 JNI 桥梁

Java android.os.Binder 在构造时通过 JNI 创建 JavaBBinder（native 对象），它是连接 Java 层和 Native 层的核心桥梁：

- JavaBBinder 继承 BBinder，持有 Java Binder 对象的 jweak（全局弱引用）。
- 当远端调用到达时，内核通过 cookie 找到 JavaBBinder* → JavaBBinder::onTransact() → 通过 JNI 回调 Java Binder.execTransact() → 最终调用 ㊁ IAddService.Stub.onTransact()。
- Binder.mObject（long 字段）存储 JavaBBinder* 的 native 地址。Java Parcel.writeStrongBinder 通过 JNI 取出此指针传给 native Parcel::writeStrongBinder。
- BinderProxy.mNativeData 存储 BpBinder* 指针。当 Java 层获得远程服务的 BinderProxy 时，内部持有对应的 BpBinder(handle)。

> 这里说的是客户端调用服务端的情况，非服务注册的情况，远端调用: BR_TRANSACTION → 内核 cookie → JavaBBinder* → JavaBBinder::onTransact() → JNI→Java Binder.execTransact() → IAddService.Stub.onTransact()

> 源码：frameworks/base/core/jni/android_os_Binder.cpp, android_util_Binder.cpp

## BINDER vs HANDLE 类型分派的根本区别

addService 注册与普通方法调用（如 add 3,5）的根本区别在于 flat_binder_object 的 type 字段：

- 注册流程 (addService) — type=BINDER_TYPE_BINDER。内核走 translate_binder()：创建新 binder_node + binder_ref，重写 type 为 HANDLE。这是为"新生的 BBinder"在全局命名空间中创建代表。
- 调用流程 (add 3,5) — type=BINDER_TYPE_HANDLE。内核走 translate_handle()：通过 handle 查找已有 ref→node，不创建新 node，只传递跨进程引用。

> 新注册: new Binder() → JavaBBinder → Binder.mObject = native ptr → localBinder() != null → type = BINDER → translate_binder: new node[8680] + ref → fp→type 重写为 HANDLE → SM 收到 handle=1 → node[8680]

> 跨进程调用: getService → BinderProxy → BinderProxy.mNativeData = BpBinder → localBinder() == null → type = HANDLE → translate_handle: 查找已有 ref→node → 不创建新 node，只传递引用

参考资料[1]

AddService 注册 — Binder 分层框图: *https://dongxiaobai.surge.sh/addservice-registration-binder-naked.html*
