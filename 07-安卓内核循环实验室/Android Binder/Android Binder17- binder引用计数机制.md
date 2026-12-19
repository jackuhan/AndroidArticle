原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484263&idx=1&sn=8fbf4a4ec2301145b7aa658699fbc6f2&chksm=c3d6b622f4a13f34a9838a7232d50ccd5a93e1153bc78735221818d194e686b7e643f7b30896

# Android Binder17- binder引用计数机制

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-22 12:00

![封面图](Android_Binder17-_binder引用计数机制_img_06.jpg)


## 引言

在面向对象开发中，一个对象在单进程内的"生老病死"由 JVM 垃圾回收（GC）或 C++ 智能指针（`sp`/`wp`）管理。然而，当一个 Binder 实体对象（`BBinder` / `Binder`）跨越进程边界，被远端的 Client 进程以句柄（`handle`）的形式引用时，系统是如何知道什么时候该销毁这个跨进程对象的？答案就是三层联动的 Binder 引用计数与生命周期管理机制。Binder 引用计数的变化并非单一路径，而是由五个不同的流程共同驱动。每个流程对应一种触发场景：

强引用的建立与释放、跨进程传递时的隐式调整、弱引用协议、以及异常退出时的死亡通知。理清这五个流程，就掌握了 Binder 生命周期的全貌。

## BC/BR 协议基础

在深入五个流程之前，需要先理解驱动与进程之间交换的引用计数指令。Client 通过 `ioctl(BINDER_WRITE_READ)` 向驱动提交 BC 命令，驱动处理后可能向 Server 发送 BR 通知：

| Client 提交的指令 (BC) | 驱动对应的动作 | 驱动通知 Server 的指令 (BR) | 作用 |
| --- | --- | --- | --- |
| BC_ACQUIRE | 递增 binder_ref.data.strong | 若节点从无强引用变有 → BR_ACQUIRE | 增加 Binder 强引用 |
| BC_RELEASE | 递减 binder_ref.data.strong | 若节点强引用归零 → BR_RELEASE | 释放 Binder 强引用 |
| BC_INCREFS | 递增 binder_ref.data.weak | 弱引用变更 → BR_INCREFS | 增加 Binder 弱引用 |
| BC_DECREFS | 递减 binder_ref.data.weak | 弱引用归零 → BR_DECREFS | 释放 Binder 弱引用 |

## 跨越三层的引用计数

要理清 Binder 的生命周期，再来回顾下Binder在 Java 层、C++ Native 层 和 Linux Kernel 驱动层*的三层映射关系：

```
[ Java 层 ]     Binder (Server)                   BinderProxy (Client)
                   |                                     |
[ Native 层 ]   BBinder (Server)  <------------>  BpBinder (Client, handle)
                   |  ^                                  |
                   |  | (BR_ACQUIRE / BR_RELEASE)        | (BC_ACQUIRE / BC_RELEASE)
                   v  |                                  v
[ Kernel 层 ]   binder_node (实体) <---------- binder_ref (引用)
```

1. **Kernel 驱动层**：维系生命周期的**绝对核心**。驱动为 Server 进程维护 `binder_node`（节点实体），为 Client 进程维护 `binder_ref`（节点引用）。
2. **C++ Native 层**：依赖 `RefBase` 体系中的 强指针 `sp`**（Strong Pointer）** 与 **弱指针 **`wp`**（Weak Pointer）** 来管理 `BBinder` 与 `BpBinder` 的内存生命周期。
3. **Java Framework 层**：通过 JNI 互相持有。`Binder` 对应 Native 的 `JavaBBinder`，`BinderProxy` 持有 Native `BpBinder` 的句柄。其生命周期最终由 JVM GC 与 Native 智能指针协同控制。

## 流程一：强引用建立——BC_ACQUIRE

![](Android_Binder17-_binder引用计数机制_img_01.png)

整个强引用建立过程分 4 步：

**① Client 首次持有（onFirstRef → BC_ACQUIRE）**：Client 代码中 `sp<BpBinder> proxy = ...` 赋值时，`sp` 模板检测到 `mStrong` 从 0 变成 1，这是首次强引用，调用 `onFirstRef()`（`BpBinder.cpp:838`）。`BpBinder::onFirstRef()` 内部调用 `incStrongHandle()`（`IPCThreadState.cpp:996`），在当前线程的 `mOut` 缓冲区写入两笔数据：`BC_ACQUIRE` 命令字 + 目标 Binder 的 handle 值。数据暂存在用户空间，等下次 `ioctl(BINDER_WRITE_READ)` 一并提交给驱动。

**② 内核三层计数联动**：驱动解析 `BC_ACQUIRE`，通过 handle 找到对应的 `binder_ref`：

1. `binder_ref.data.strong++`：个体计数，表示这个 ref 被一个 Client 持有了
2. 检查 `binder_node.internal_strong_refs`，若当前为 0 说明这是全局首次出现强引用，递增为 1
3. 向 Server 的 todo 队列插入 `BINDER_WORK_NODE`，`local_strong_refs` 置为 1，这是临时记账，等 Server 确认后销掉

这里的核心设计意图是驱动聚合，驱动不把每次 `BC_ACQUIRE` 都通知 Server，只在 `internal_strong_refs` 从 0→1 或 1→0 的边界才通知。假如10 个 Client 同时持有一个 Binder，Server 只收到一次 `BR_ACQUIRE`。

**③ 通知 Server 实际持有（BR_ACQUIRE → incStrong）**：Server 的 `IPCThreadState::waitForResponse()` 从 todo 队列取出 `BR_ACQUIRE`（`IPCThreadState.cpp:1444`），携带 `ptr` 和 `cookie`（即 BBinder 指针）。调用 `BBinder::incStrong()` 真实增加 BBinder 对象的强引用计数，这样 Server 进程自身也不会误析构这个对象。然后写回 `BC_ACQUIRE_DONE` + `ptr/cookie`。

**④ 回执销账（BC_ACQUIRE_DONE）**：驱动收到 `BC_ACQUIRE_DONE`，把 `local_strong_refs` 从 1 减回 0，`pending_strong_ref` 清零。如果 Server 确认之前驱动又收到 `BC_RELEASE`，驱动通过这个临时记账暂缓处理——等 Server 先确认完，再处理释放——确保 Server 不会少一次 `decStrong()`。

最终状态：Client 端 `mStrong=1`，驱动层 `binder_ref.data.strong=1`、`internal_strong_refs=1`，临时账 `local_strong_refs=0`，Server 端 `BBinder::incStrong()` 后 BBinder 自身的 `mStrong` 也从 0变为 1。三层一致，Server 端的 BBinder 对象被真实持有，不会被误析构。

## 流程二：强引用释放——BC_RELEASE

![](Android_Binder17-_binder引用计数机制_img_02.png)

释放过程跟建立过程对称但更复杂，因为多了延迟批处理和 ref/node 清理逻辑。分 4 步：

**① Client 最后释放（onLastStrongRef → BC_RELEASE）**:`sp<BpBinder>` 析构或 `reset()` 时，`mStrong` 从 1 减到 0，这是最后一次强引用，调用 `onLastStrongRef()`（`BpBinder.cpp:857`），`onLastStrongRef()` 调用 `decStrongHandle()`（`IPCThreadState.cpp:1008`），写入 `BC_RELEASE` + handle。

这里跟流程一的关键区别在于强引用归零不意味着 `BpBinder` 对象一定被销毁。`BpBinder` 内部还有一个弱引用计数 `mWeak`。如果其他代码还持有 `wp<BpBinder>`，`BpBinder` 对象继续存活，只是不再持有对 Server 的强引用。

**② 内核递减 + ref 生死判定**：驱动解析 `BC_RELEASE`：

1. `binder_ref.data.strong--`（1→0）：个体计数归零
2. `binder_node.internal_strong_refs--`（1→0）：全局聚合计数归零
3. 因为 `local_strong_refs` 也为 0（没有待确认的临时记账），触发 `binder_node` 的释放判定条件

然后驱动检查 `binder_ref.data.strong` 和 `binder_ref.data.weak` 是否都为零。如果都为零，说明这个 ref 没有存在的必要了，调用 `binder_cleanup_ref_olocked()` 从红黑树中摘除这个 `binder_ref` 并释放其内存。

**③ node 生死判定**：`binder_ref` 清理后，驱动检查 `binder_node`：`internal_strong_refs` 和 `local_strong_refs` 都为 0，意味着没有 Client 持有强引用且 Server 已确认。这时 `binder_node` 也从 `proc->nodes` 红黑树摘除，内核 `kfree` 释放节点内存。

**④ 延迟批处理（BR_RELEASE → mPendingStrongDerefs）**：驱动向 Server 发送 `BR_RELEASE`。Server 在 `IPCThreadState.cpp:1460-1471` 处理，不立即调用 `decStrong()`，而是把对象推入 `mPendingStrongDerefs` 队列。等当前事务处理完成后，在 `processPendingDerefs()` 中统一调用 `decStrong()`。这么设计是为了避免在驱动循环深层递归析构，如果 `decStrong()` 触发 Server 对象的析构，而析构中又可能往下发新的 Binder 事务，容易形成递归死锁。

## 流程三：跨进程传递——flat_binder_object 的隐式引用管理

![](Android_Binder17-_binder引用计数机制_img_03.png)

前两个流程是 Client 显式发 BC 命令管理引用。Binder 对象跨进程传递走的是另一条路——驱动在事务处理中隐式改写 `flat_binder_object`。分 4 步：

**① Server 写入实体（BINDER_TYPE_BINDER）**：Server 在 Parcel 中调用 `writeStrongBinder()`，写入一个 `flat_binder_object`（`binder.h:125-137`），`hdr.type` 填 `BINDER_TYPE_BINDER`，`binder` 字段填 `BBinder` 指针。此时数据还在 Server 用户空间，驱动尚未介入。

**② 驱动扫描与类型改写**：事务数据过驱动时，`binder_transaction()` 遍历 Parcel 中的 `flat_binder_object`。对每个 `BINDER_TYPE_BINDER`，在 Server 的 `proc->nodes` 红黑树中查找或创建 `binder_node`，在接收进程创建 `binder_ref` 并分配 handle（从 1 递增的数字），然后把 `flat_binder_object` 改写为 `BINDER_TYPE_HANDLE`、`binder` 字段替换为 handle。同时调整 `binder_node.internal_strong_refs`，防止传输途中 Server 端的 `binder_node` 被提前销毁。

**③ Client 接收句柄**：Client 在 `unflatten_binder()` 中读到 `BINDER_TYPE_HANDLE`，获取 handle 值。handle 是一个整数，不携带内存地址，跨进程只能用 handle 间接引用，不能用指针。

**④ 构建代理（衔接流程一）**：`unflatten_binder()` 调用 `ProcessState::getStrongProxyForHandle(handle)`（`ProcessState.cpp:339`）。`ProcessState` 内部维护 `mHandleToObject` 向量，如果 handle 对应的 `BpBinder` 还没创建就 new 一个。Parcel 的 `unflatten` 把它包装为 `sp<>`，赋值触发 `onFirstRef()` → `BC_ACQUIRE`（流程一）。

`flat_binder_object` 转换负责把对象送到对岸，驻留持有靠流程一的 `BC_ACQUIRE`。

## 流程四：弱引用协议——BC_INCREFS / BC_DECREFS

![](Android_Binder17-_binder引用计数机制_img_04.png)

弱引用协议跟强引用协议基本对称，两个区别：操作的是 `mWeak` 而不是 `mStrong`，不阻止 Server 销毁对象。

**建立弱引用（BC_INCREFS）**

**① Client 弱引用建立**：`wp<BpBinder>` 赋值或提权时触发 `incWeakHandle()`（`IPCThreadState.cpp:1016`），写入 `BC_INCREFS` + handle。跟 `BC_ACQUIRE` 的区别：`incWeakHandle` 操作 `mWeak`，只表示"我还关注这个对象"，不要求 Server 持有它。

**② 内核处理**：驱动找到 `binder_ref`，递增 `data.weak`。如果 `binder_node.local_weak_refs` 从 0 到 1，说明首次弱引用，向 Server todo 队列插入通知。`local_weak_refs` 是弱引用的临时记账，对应强引用的 `local_strong_refs`。

**③ 通知 Server**：Server 取出 `BR_INCREFS`（`IPCThreadState.cpp:1473`），调 `refs->incWeak()` 记账，写回 `BC_INCREFS_DONE`。注意这里不是 `BBinder::incWeak()`——`refs` 是 `RefBase::weakref_type`，管理 `BpBinder` 的弱引用，跟驱动的 `local_weak_refs` 配合。

**释放弱引用（BC_DECREFS）**

`wp<BpBinder>` 析构触发 `decWeakHandle()`（`IPCThreadState.cpp:1028`），写入 `BC_DECREFS`。驱动递减 `data.weak` 和 `local_weak_refs`，如果 `data.strong` 和 `data.weak` 都归零则清理 `binder_ref`。

Server 收到 `BR_DECREFS`（`IPCThreadState.cpp:1482`）后也不立即处理，推入 `mPendingWeakDerefs`，由 `processPendingDerefs()` 批量执行。强引用和弱引用的延迟释放队列各自独立。

**弱升级强（wp::promote）**

`wp::promote()` 调用 `attemptIncStrong()`，驱动检查 `binder_node` 是否存活。node 已死亡则返回 null。弱引用的核心价值就是安全试探对象存亡，不死锁不崩溃。

## 流程五：死亡通知——BR_DEAD_BINDER 与引用清理

![](Android_Binder17-_binder引用计数机制_img_05.png)

死亡通知分两阶段：注册阶段（预先登记）和通知阶段（收到死亡通知后处理）。注册阶段不是流程五独有的，而是流程五的前置条件。

**注册阶段：linkToDeath**

1. Client 调用 `BpBinder::linkToDeath(recipient, cookie)`（`BpBinder.cpp:449`），创建一个 `Obituary` 对象存入 `mObituaries` 链表。`Obituary` 包含三个字段：`recipient`（DeathRecipient 的 wp）、`cookie`（用户自定义数据）、`flags`。
2. 如果是**首次**注册死亡通知（`mObituaries` 刚创建），调用 `incWeak(this)` 增加 `BpBinder` 的弱引用计数——防止注册后 `BpBinder` 被提前析构。然后调用 `IPCThreadState::requestDeathNotification()`（`IPCThreadState.cpp:1051`），写入 `BC_REQUEST_DEATH_NOTIFICATION` + handle + 指针给驱动。
3. 驱动在 `binder_node` 上记录这个死亡通知请求，映射到 Client 的 `binder_proc`。
4. 如果注册时 Server**已经**死亡（`mObitsSent == 1`），`linkToDeath` 直接返回 `DEAD_OBJECT`。

**通知阶段**

Server 意外退出时（Crash / OOM Killer），走死亡通知路径。分 4 步：

**① Server 进程退出触发 binder_release**: Server 进程无论何种原因退出，内核关闭其打开的 `/dev/binder`，触发 `binder_release()`。驱动遍历该进程的所有 `binder_node`。每个 node 检查自己是否有 Client 持有引用——有则向这些 Client 发送 `BR_DEAD_BINDER`，通知它们 Server 已死。

**② 驱动分发 BR_DEAD_BINDER**:`BR_DEAD_BINDER` 指令 + `BpBinder` 指针被写入 Client 的 todo 队列。和 `BR_ACQUIRE`/`BR_RELEASE` 的区别：这是**异常路径**，不经过 BC 命令发起，由驱动主动推送。

Client 的 `IPCThreadState` 在 `waitForResponse()` 循环中取出 `BR_DEAD_BINDER`（`IPCThreadState.cpp:1653`），直接调用 `proxy->sendObituary()`。

**③ sendObituary 回调所有注册者**:`sendObituary()`（`BpBinder.cpp:552`）三步操作：

1. `mAlive = 0`：标记这个 `BpBinder` 已死亡。此后任何 `transact()` 直接返回 `DEAD_OBJECT` 状态码（`BpBinder.cpp:440`），不会发送给已死亡的 Server
2. 将 `mObituaries` 链表中的回调逐出到临时列表 `obits`，`mObitsSent = 1` 防止重复发送
3. `reportOneDeath()`：遍历 `obits`，对每个 `DeathRecipient` 调用 `binderDied()`——这是用户注册的回调

**④ 客户端应答 BC_DEAD_BINDER_DONE**:Client 写回 `BC_DEAD_BINDER_DONE` + 指针给驱动，告知"我已经处理完死亡通知"。驱动收到后清除死亡通知记录。如果 Client 没有正确处理（比如不写回 DONE），驱动在下次 `ioctl` 时会继续发 `BR_DEAD_BINDER`，防止丢失。

**与引用计数的关系**

死亡通知本身不直接增减引用计数，但它触发了后续的引用清理：

- Client 收到 `BR_DEAD_BINDER` 后，通常会在 `binderDied()` 中释放所有本地持有的代理引用（`sp<BpBinder>` 析构 → 走流程二 `BC_RELEASE`）。不过发过去的 `BC_RELEASE` 已经没有对应的 Server node 了，驱动直接丢弃。
- `BpBinder` 中 `mAlive = 0` 使后续的 `transact()` 返回 `DEAD_OBJECT`，阻止继续使用已失效的引用。
- Server 端的 `binder_node` 已在驱动中销毁，因此 Client 无需再发送 `BC_RELEASE` 来递减 `internal_strong_refs`。

## 五流程总览

| 流程 | 触发时机 | 关键 BC 命令 | 关键 BR 命令 | 核心作用 | 驱动计数变化 | Server 端影响 | ref/node 清理 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 一：强引用建立 | sp<BpBinder> 赋值，onFirstRef() | BC_ACQUIRE | BR_ACQUIRE | Client 显式持有 Binder，Server 对象被真实强引用 | 递增 ref.data.strong，首次时 node.internal_strong_refs 从 0 变为 1 | BBinder::incStrong()，Server 对象 mStrong 从 0 变为 1 | 不涉及 |
| 二：强引用释放 | sp<BpBinder> 析构，onLastStrongRef() | BC_RELEASE | BR_RELEASE | Client 释放强引用，释放后无法再 transact() | 递减 ref.data.strong 和 node.internal_strong_refs；如果 strong 和 weak 都为零，清理 ref | decStrong() 推入 mPendingStrongDerefs 延迟批量执行 | ref 的 strong/weak 都为零则摘除释放；node 所有引用为零则 kfree |
| 三：跨进程隐式传递 | flat_binder_object 过驱动，事务传输 | 无（驱动自动） | 无 | 把 Server 的 BBinder 实体转为 Client 的 handle，建立跨进程引用 | 驱动自动调 internal_strong_refs 防止传输中 node 被销毁，在接收端创建 ref 分配 handle | 无直接通知 | 不涉及（传递完成后由流程一/二接管） |
| 四：弱引用协议 | wp<BpBinder> 赋值/析构 | BC_INCREFS / BC_DECREFS | BR_INCREFS / BR_DECREFS | 不阻止 Server 销毁对象的轻量引用，支持 wp::promote 安全试探存亡 | 增减 ref.data.weak 和 node.local_weak_refs；strong/weak 都为零时清理 ref | refs->incWeak()/decWeak()，推入 mPendingWeakDerefs 延迟执行，不阻止对象销毁 | ref 的 strong/weak 都为零则摘除释放 |
| 五：死亡通知 | Server 进程异常退出，binder_release() | BC_REQUEST_DEATH_NOTIFICATION（注册）、BC_DEAD_BINDER_DONE（应答） | BR_DEAD_BINDER | Server 异常退出时通知 Client 清理持有的引用，防止使用失效的 Binder | 驱动销毁 node，通知持有 ref 的 Client | Server 的 node 在驱动中销毁 | Client 回复 DONE 后清除死亡通知记录，Client 端 ref 随 BC_RELEASE 清理 |

五个流程共同构成 Binder 引用计数的完整拼图：流程一/二管理正常生命周期中的强引用增删，流程三管理跨进程传递时的隐式计数，流程四管理弱引用，流程五处理异常退出时的兜底清理。

## 工程实践中的避坑指南

理解 Binder 引用计数与生命周期，在实际 Framework 开发与应用层调试中有极高的价值：

### 警惕 `BinderProxy` 泄漏引发的 OOM

Java 层的 `BinderProxy` 虽然体量很小，但它通过 JNI 强引用着 Native 层的 `BpBinder`，进而锁定了远端 Server 进程的大量资源。

- **典型场景**：在 Client 频繁向 Server 注册 Callback 接口，但未在生命周期结束时调用 `unregister`。
- **后果**：Client 端的 Callback 无法被释放，导致远端 Server 进程的内存泄漏。系统监控若发现 `BinderProxy` 数量过高（如超出 2500 个），会直接抛出 `TooManyBindersException` 导致进程崩溃。

### 必须正确使用 `linkToDeath`

在使用 `ServiceManager.getService()` 获取系统服务代理时，一定要注意**系统服务可能会崩溃重启**（如 `mediaserver` 或 `surfaceflinger`）。

- **最佳实践**：拿到 Binder 代理后，立刻调用 `linkToDeath` 监听死亡通知。在 `binderDied()` 中清空旧的代理指针，并在需要时重新发起服务获取与状态恢复。

### 避免在构造函数中传递 `this` 注册 Binder 回调

`RefBase` 的子类在执行构造函数时，`mStrong` 还在初始值 `INITIAL_STRONG_VALUE`（0x1000000），对象尚未进入"被引用"状态。构造函数结束并被 `sp` 首次赋值后，`incStrong()` 才会把 `mStrong` 设成 1，然后调用 `onFirstRef()`。

如果在构造函数内就把 `this` 包装成 `sp<>` 并注册出去，问题有两个方向：

① 提前触发 onFirstRef()：构造函数还没跑完，`sp<this>` 的 `incStrong()` 就把 `mStrong` 设成 1 并调了 `onFirstRef()`。此时子类的成员变量还在初始化中，`onFirstRef()` 访问到的对象是半成品。

② 提前析构：更危险的是，如果注册出去的 `sp<this>` 在构造函数返回前被外部释放（比如注册失败立刻 decStrong，或者异步回调触发了解注册），`mStrong` 从 1 跌到 0，触发 `onLastStrongRef()` → `delete this`。构造函数还在栈上没返回，对象就被 `delete` 了，进程直接 crash。

正确的做法是把 Binder 注册和初始化逻辑放在 `onFirstRef()` 里，此时对象已构造完毕，所有成员变量已就绪。

## 总结

Binder 的生命周期管理是面向对象设计与 Linux 驱动深度结合的典范：

- **内核层（Driver）** 用 `binder_node` 与 `binder_ref` 搭建了跨进程的计数桥梁，通过 BC/BR 协议与进程交互，并依赖驱动的"汇总合并"特性只在计数从 0↔1 时才通知 Server。
- **Native 层（C++）** 依靠 `RefBase` 与 `sp`/`wp` 掌控对象在内存中的精准析构，通过 `onFirstRef()` / `onLastStrongRef()` 挂钩子与驱动同步。
- **五个流程**从不同角度覆盖了引用的完整生命周期：正常建立（一）、正常释放（二）、传递中的隐式保障（三）、轻量弱引用（四）、异常兜底（五）。
- 关键设计原则：**显式持有、驱动汇总、延迟释放**。Client 每次显式发 BC 命令持有或释放引用，驱动汇总多个 Client 的计数后只在边界条件通知 Server，而 Server 的释放通过 `mPendingStrongDerefs` / `mPendingWeakDerefs` 延迟批量处理，避免递归析构。

只有理清了这五个流程的完整链路，在面临复杂的 IPC 内存泄漏、进程崩溃恢复以及底层 Framework 开发时，才能做到游刃有余。
