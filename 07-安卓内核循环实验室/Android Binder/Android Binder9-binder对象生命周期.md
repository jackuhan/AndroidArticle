原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483745&idx=1&sn=96c615b31cd92398e03e9bc9f5724746&chksm=c3d6b424f4a13d32548ce53e65e9b6ee2f0455b1bc43a055280d4db99f998b86cc9181d15c1e

# Android Binder9-binder对象生命周期

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-30 22:00

![封面图](Android_Binder9-binder对象生命周期_img_01.jpg)


## 引言

Native 层通过 `sp`（强指针）和 `wp`（弱指针）管理 Binder 对象生命周期，并**同步驱动中的引用计数**，确保“对象不被提前释放”和“资源能被及时回收”。这套机制完美解决了**跨进程、跨线程的对象所有权**问题。

为了展开说明，我们从**本地端（Server）**、**远程端（Client）**和**驱动同步**三个维度来看。

## 1. 本地端（Server）：`wp` 持有，`sp` 使用（延迟销毁）

在服务端，核心对象是继承自 `BBinder` 的 `JavaBBinder`（Native 层）。它并不直接被强指针持有，而是被 `JavaBBinderHolder` 用一个 `wp<JavaBBinder>` 持有。

- 为什么用 `wp`**？** 因为 `JavaBBinder` 的生命周期应该由 Java 层的 `Binder` 对象决定。如果 Native 层用 `sp` 强持它，即使 Java 层对象被 GC（垃圾回收），Native 对象也死不掉，导致内存泄漏。
- **运行时保护**：当 Binder 驱动需要调用`onTransact()` 时，驱动会回调到`BBinder`。此时，框架层会尝试将`wp`临时提升（promote）为`sp`。

- **提升成功**：说明 Java 对象还活着，调用正常执行，`sp` 保证在执行期间对象不会被销毁。
- **提升失败**：说明 Java 对象已被 GC，此时 `onTransact()` 直接返回 `DEAD_OBJECT`，避免访问野指针。

这种设计既保证了**业务逻辑执行时的强锁定**，又保证了**Java GC 触发时的自动释放**。

## 2. 远程端（Client）：`sp` 强持缓存，显式释放

在客户端，核心对象是 `BpBinder`。它持有驱动分配的句柄（Handle）。

一个 `BpBinder` 对象在客户端进程中，会被三个地方用 `sp`（强指针）持有：

（1）Java 层的 `BinderProxy`（通过 NativeData）：`BinderProxy` 对象内部的 `mNativeData` 指向 `BinderProxyNativeData`，这个结构体里有一个 `sp<BpBinder> mObject`。只要 Java 层的 `BinderProxy` 对象还未被 GC，这个强持就一直存在

（2）`ProcessState` 的全局缓存 (`mHandleToObject`)：`ProcessState` 维护了一个以 `Handle`（如 7）为键的查找表。当第一次创建 `BpBinder(7)` 时，它会被存入这个缓存，并由一个 `sp<IBinder>` 强持。只要这个缓存条目还在，这个强持也一直在。

（3）正在执行中的业务逻辑：如果在某个线程的栈上，有局部变量 `sp<BpBinder> binder = ...;`，在函数返回前，也会强持。

只有当 “Java 层 GC” 和 “缓存移除” 这两个条件都发生，`BpBinder` 的强引用计数才会归零，当 `BpBinder` 的析构函数被执行时，它才会做最后一件事：

（1）调用 `IPCThreadState::self()->flushCommands()`。

（2）向 Binder 驱动发送 `BC_RELEASE` 命令，传入对应的 `Handle`（如 7）。

（3）驱动收到后，将当前客户端进程中该 `Handle` 对应的 `binder_ref` 引用计数减 1。如果减到 0，驱动会清理这个 `binder_ref`，并减少全局 `binder_node` 的 `internal_strong_refs` 计数。

## 3. 与 Binder 驱动的引用计数同步

Native 层的 `sp`/`wp` 不仅仅管理用户空间内存，它们通过 `BC_ACQUIRE` / **`BC_RELEASE`协议，直接操控驱动中 `binder_node` 的**强引用计数**。

- `sp`构造时（ACQUIRE）：当 `BpBinder` 被创建，或 `BBinder` 被跨进程传递时，Native 层会通过 `IPCThreadState` 向驱动发送 `BC_ACQUIRE`。驱动收到后，将对应的 `binder_node->internal_strong_refs`**加 1**。
- `sp`析构时（RELEASE）：当 `BpBinder` 或 `BBinder` 的强引用计数归零时，析构函数发送 `BC_RELEASE`，驱动将 `internal_strong_refs`**减 1**。
- **驱动判定**：只有当 `internal_strong_refs == 0`，且没有其他进程引用该节点时，驱动才会将 `binder_node` 从内核红黑树中移除。此时，即使服务端 Java 对象还活着，外部客户端也无法再找到它（会收到 `DeadObjectException`）。

## 4. 解决循环引用与死亡通知

`wp` 的另一个关键用途是打破循环引用，尤其是在 `linkToDeath`（死亡通知）机制中。

- **问题场景**：客户端（Client）持有一个 `BpBinder`（服务代理）。为了监控服务死亡，客户端注册了一个 `DeathRecipient` 回调。
- **循环陷阱**：如果 `DeathRecipient` 内部持有一个指向 `BpBinder` 的 `sp`，那么 `DeathRecipient` 持有 `BpBinder`，`BpBinder` 持有 `DeathRecipient` 列表，形成循环，两者永远无法释放。
- **解决方案**：在 `DeathRecipient` 内部，或 `linkToDeath` 的上下文中，统一使用 `wp<BpBinder>` 来持有代理对象。当回调触发时，先将 `wp` 提升为 `sp`，如果提升失败（服务已死），则优雅地跳过清理，不会造成内存泄漏。

## 总结

| 生命周期阶段 | BpBinder (客户端远程代理) | BBinder (服务端本地实体) |
| --- | --- | --- |
| **创建时机** | javaObjectForIBinder()  或 ProcessState::getStrongProxyForHandle() 被调用时创建 | Java 层 Binder 子类构造时，JNI 层创建 JavaBBinder（继承自 BBinder） |
| **默认持有方式** | sp<BpBinder> 强引用 | wp<JavaBBinder> 弱引用（由 JavaBBinderHolder 持有） |
| **缓存/持有者** | ProcessState 全局缓存 mHandleToObject（sp） + Java BinderProxy 的 NativeData（sp） | JavaBBinderHolder （wp），不阻碍 Java GC |
| **构造时的驱动交互** | BC_ACQUIRE：创建 BpBinder 时自动向驱动发送，增加当前进程 binder_ref 计数 | 无主动发送。驱动在服务注册（addService）时创建 binder_node，记录其指针 |
| **运行时的驱动交互** | 调用 transact() 时，通过 Handle 发起 ioctl，驱动根据 binder_ref 找到 binder_node | 收到 BR_TRANSACTION  时，驱动通过 binder_node->cookie 回调到 BBinder::onTransact() |
| **调用期间的持有** | 直接使用已持有的 sp，无需额外操作 | 临时提升为 sp：执行 onTransact() 前将 wp 提升为 sp ，防止执行中被析构；提升失败则返回 DEAD_OBJECT |
| **释放触发条件** | 1. Java BinderProxy 被 GC 2. ProcessState 缓存被移除 | Java Binder 对象被 GC：wp  自动失效，JavaBBinder 对象析构 |
| **析构时的驱动交互** | BC_RELEASE：发送给驱动，将 binder_ref 引用计数减 1 | 无主动发送。BBinder 销毁后，binder_node->cookie  变成悬空指针，但仍存在于内核中 |
| **内核节点 (binder_node) 生命周期** | 内核节点由服务端维护，客户端不感知其独立生命周期 | 内核节点独立于 BBinder  对象存活：即使 BBinder  已析构，只要还有远程 binder_ref 引用，binder_node  就存在；当最后一个 binder_ref 被 BC_RELEASE 释放时，binder_node 才被销毁 |
| **服务死亡/对象失效时的行为** | 收到 BC_DEAD_BINDER  -> 清理缓存，触发 linkToDeath 回调；再次调用抛出 DeadObjectException | 提升 wp 失败 -> 返回 DEAD_OBJECT；已销毁的对象无法再响应调用 |
| **死亡通知中的引用方式** | 使用 wp<BpBinder>  弱引用持有，打破 DeathRecipient 与 BpBinder 之间的循环引用 | 不适用（服务端不向自己注册死亡通知） |

`BpBinder` 的生命周期由“用户层缓存（ProcessState）”主导，延迟释放以优化性能；`BBinder` 的生命周期由“Java GC（弱引用）”主导，而驱动 `binder_node` 独立存活，确保了跨进程引用断开前内核状态的完整性。两者互为镜像，共同构成了 Binder 跨进程通信坚固且高效的内存管理基石。
