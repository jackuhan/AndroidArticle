原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484243&idx=1&sn=980082f70786644027d907f87e9c0ad3&chksm=c3d6b616f4a13f00e7f8dae17145221433b847f65e35dba9cef9ef113b1376762247ee39808c

# Android Binder16-binder事务机制

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-20 06:00

![封面图](Android_Binder16-binder事务机制_img_07.jpg)


> 本文代码基于AOSP Android 16，以 `AddService.add(1,2)`这个同步事务做例子，从客户端发起 Java 调用，跟到服务端 Java 方法执行，再看回复怎么原路返回。

## 引言

前文从"对象"角度拆解 Binder：主要对象有哪些、5 个流程怎么创建和串联这些对象的、内核 `binder_node`/`binder_ref` 引用计数怎么维护。这些都在说"Binder 由哪些部件构成"。本文换个角度，从事务（transaction）入手，一次事务就是一次完整的跨进程调用。客户端填参数、内核搬运、服务端执行方法、结果再原路返回。本篇以 `AddService.add(1,2)` 这一个同步事务走完全程，跟踪数据在 Java / JNI / Native / Kernel 四层的完整路线该怎么走。

## 1. Binder 事务

一次 Binder 事务就是一组完整的数据交换：客户端把参数和调用目标打包，经内核驱动路由到服务端，服务端执行后把结果沿原路返回。驱动层用 `struct binder_transaction_data` 统一描述一次事务的内容：

- `target.handle` 或 `target.ptr`：目标对象，客户端填 handle，服务端填 ptr
- `code`：方法码（AIDL 生成，如 `add()` 对应 `FIRST_CALL_TRANSACTION + 0`）
- `data`：参数序列化后的字节流（`Parcel` 的 buffer + offsets）
- `flags`：`TF_ONE_WAY`（单向）、`TF_ACCEPT_FDS` 等

用户态和内核态通过两组命令字驱动事务流转：

- **BC（Binder Command，用户态 → 内核态）**：`BC_TRANSACTION` 发起事务、`BC_REPLY` 回复事务。
- **BR（Binder Return，内核态 → 用户态）**：`BR_TRANSACTION` 投递事务到服务端、`BR_REPLY` 送回回复、`BR_TRANSACTION_COMPLETE` 确认入队。

一条同步事务的完整生命周期：客户端发 `BC_TRANSACTION` → 内核路由、搬运、入队 → 服务端收 `BR_TRANSACTION` 执行 → 服务端发 `BC_REPLY` → 内核回查发起线程 → 客户端收 `BR_REPLY`。整个过程在一次 `ioctl(BINDER_WRITE_READ)` 的写入和读取中完成。

---

## 2. 完整事务总览

![](Android_Binder16-binder事务机制_img_01.png)

- **阶段一**：客户端把参数和调用目标打包进 `mOut`，发 `BC_TRANSACTION` 进内核
- **阶段二**：内核按 handle 找到服务端，在服务端共享内存中分配 buffer、拷入数据，入队到服务端 todo
- **阶段三**：服务端线程从 todo 取出事务，收到 `BR_TRANSACTION`，数据已在共享内存中
- **阶段四**：服务端从 Native 一路回调到 Java 执行 `add(1,2)`，结果写回 reply
- **阶段五**：服务端发 `BC_REPLY`，内核沿 `transaction_stack` 找到客户端线程，把 reply 数据拷进客户端共享内存；客户端收到 `BR_REPLY` 后 `ipcSetDataReference()` 直接引用这份数据

> 阶段一、四在各自进程的用户态完成，阶段二、三、五由内核驱动完成。跨进程的数据搬运只发生在内核态，用户态不会直接读写对方内存

---

## 3. 阶段一：客户端用户态打包

参数从 Java 层一路打包到 Native 层 `IPCThreadState` 的发送缓冲区 `mOut`，最后经一次 ioctl 进内核。

![](Android_Binder16-binder事务机制_img_02.png)

### 3.1 Java 调用链：`IAddService.Proxy.add()` → `BinderProxy.transact()`

客户端调 `IAddService.Proxy.add(1,2)`，AIDL 生成的 Proxy 把参数写进 `Parcel data`，然后调 `mRemote.transact(code, data, reply, flags)`。`mRemote` 就是 `BinderProxy`（实践7、8 已述）。

`BinderProxy.transact()`（`frameworks/base/core/java/android/os/BinderProxy.java:541`）：

```
public boolean transact(int code, Parcel data, Parcel reply, int flags) throws RemoteException {
    Binder.checkParcel(this, code, data, "Unreasonably large binder buffer");
    boolean warnOnBlocking = mWarnOnBlocking;
    final boolean result = transactNative(code, data, reply, flags);
    return result;
}
```

它只是 `transactNative()` 的薄包装（BinderProxy.java:629 声明为 Native），实质工作在 JNI 层。

### 3.2 JNI 桥：`android_os_BinderProxy_transact()`

`frameworks/base/core/jni/android_util_Binder.cpp:1542`：

```
static jboolean android_os_BinderProxy_transact(JNIEnv* env, jobject obj,
        jint code, jobject dataObj, jobject replyObj, jint flags)
{
    ...
    Parcel* data = parcelForJavaObject(env, dataObj);
    Parcel* reply = parcelForJavaObject(env, replyObj);
    ...
    status_t err = target->transact(code, *data, reply, flags);   // ← line 1569
    ...
}
```

`target` 是 `BinderProxy` 内部持有的 Native 对象 `sp<BpBinder>(7)`（JNI 层 `BinderProxyNativeData.mObject`，实践8 已述）。

### 3.3 Native 传输起点：`BpBinder::transact()`

`frameworks/native/libs/binder/BpBinder.cpp:394`：

```
status_t BpBinder::transact(uint32_t code, const Parcel& data, Parcel* reply, uint32_t flags)
{
    if (mAlive) {
        ...
        status = IPCThreadState::self()->transact(binderHandle(), code, data, reply, flags);
        //        ↑ 把 handle=7、code、data、reply、flags 全部交给 IPCThreadState
    }
    ...
}
```

`binderHandle()` 返回 7。到了 Native 层，后面全交给 `IPCThreadState`。

### 3.4 打包：`IPCThreadState::transact()` → `writeTransactionData()`

`frameworks/native/libs/binder/IPCThreadState.cpp:919`：

```
status_t IPCThreadState::transact(int32_t handle, uint32_t code, const Parcel& data,
                                  Parcel* reply, uint32_t flags)
{
    flags |= TF_ACCEPT_FDS;
    ...
    err = writeTransactionData(BC_TRANSACTION, flags, handle, code, data, nullptr);  // ← line 939
    if (err != NO_ERROR) { ... }

    if ((flags & TF_ONE_WAY) == 0) {      // ← 双向（同步）事务才等回复
        if (reply) {
            err = waitForResponse(reply); // ← line 965
        } else {
            Parcel fakeReply;
            err = waitForResponse(&fakeReply);
        }
    } else {
        err = waitForResponse(nullptr, nullptr);  // ← oneway 不取回复
    }
    return err;
}
```

同步和 oneway 的区别就在要不要 `waitForResponse`。`AddService.add()` 是双向调用，进 `waitForResponse` 阻塞等回复。

`writeTransactionData()`（IPCThreadState.cpp:1387）把命令和数据打包成 `binder_transaction_data`（`tr`），写进线程的发送缓冲区 `mOut`：

```
status_t IPCThreadState::writeTransactionData(int32_t cmd, uint32_t binderFlags,
    int32_t handle, uint32_t code, const Parcel& data, status_t* statusBuffer)
{
    binder_transaction_data tr;

    tr.target.ptr = 0;          // 对 handle 型目标，ptr 置 0
    tr.target.handle = handle;  // ← 客户端填 handle=7
    tr.code = code;             // ← 方法事务码
    tr.flags = binderFlags;     // ← TF_ACCEPT_FDS 等
    ...
    tr.data_size = data.ipcDataSize();
    tr.data.ptr.buffer = data.ipcData();
    tr.offsets_size = data.ipcObjectsCount()*sizeof(binder_size_t);
    tr.data.ptr.offsets = data.ipcObjects();

    mOut.writeInt32(cmd);              // 先写命令字 BC_TRANSACTION
    mOut.write(&tr, sizeof(tr));       // 再写数据
    return NO_ERROR;
}
```

`binder_transaction_data` 是内核和用户态之间的统一事务格式，包含目标（handle 或 ptr）、code、flags、数据指针（buffer/offsets）和长度。这里的 `tr.data.ptr.buffer` 还是客户端进程地址空间的指针，数据还在客户端内存里，等 ioctl 进内核后由驱动搬运。

### 3.5 触发内核：`talkWithDriver()` 与 `ioctl`

`waitForResponse()` 内部先调用 `talkWithDriver()`（IPCThreadState.cpp:1268）：

```
status_t IPCThreadState::talkWithDriver(bool doReceive)
{
    binder_write_read bwr;
    ...
    bwr.write_size = outAvail;                      // ← mOut 中待发的 BC 命令长度
    bwr.write_buffer = (uintptr_t)mOut.data();      // ← 指向 BC_TRANSACTION + tr
    ...
    ioctl(mProcess->mDriverFD, BINDER_WRITE_READ, &bwr);  // ← line 1326
    ...
}
```

至此一次 `ioctl(BINDER_WRITE_READ)` 进了内核。`binder_write_read` 同时带了"写缓冲区"（BC 命令）和"读缓冲区"（BR 命令），内核处理完写缓冲区数据，再填充读缓冲区。

到这里，数据沿 `BinderProxy → JNI → BpBinder → IPCThreadState` 传下来，始终是同一个 Parcel 里的字节流，最后经 ioctl 交给内核。

---

## 4. 阶段二：内核处理事务

事务进内核后，`binder_transaction()` 负责路由、搬运和入队：按 handle 找到服务端进程和对象，在服务端的共享内存里分配 buffer、拷入数据并翻译对象，再把工作项投到服务端队列。

![](Android_Binder16-binder事务机制_img_03.png)

### 4.1 入口：`binder_ioctl` → `binder_ioctl_write_read`

`binder_ioctl()`（binder.c:4955）按 `cmd` 分发，`BINDER_WRITE_READ` 走 `binder_ioctl_write_read()`（binder.c:4686）：

```
static int binder_ioctl_write_read(struct file *filp, unsigned int cmd, unsigned long arg,
                                   struct binder_thread *thread)
{
    ...
    if (bwr.write_size > 0) {                       // ← line 4710 写缓冲区有数据
        ret = binder_thread_write(proc, thread, bwr.write_buffer, bwr.write_size,
                                  &bwr.write_consumed);
        ...
    }
    if (bwr.read_size > 0) {                        // ← line 4723 读缓冲区可填充
        ret = binder_thread_read(proc, thread, bwr.read_buffer, bwr.read_size,
                                 &bwr.read_consumed, filp->f_flags & O_NONBLOCK);
        ...
    }
    ...
}
```

一次 ioctl 分两个阶段：先处理写缓冲区中的 BC 命令（创建事务、入队），再填充读缓冲区——查本线程或本进程有没有可处理的工作（服务端收事务、客户端收回复），有就取走。

### 4.2 写缓冲区处理：`binder_thread_write()` 解析 BC_TRANSACTION

`binder_thread_write()`（binder.c:3431）逐条解析写缓冲区里的 BC 命令。遇到 `BC_TRANSACTION` / `BC_REPLY`（binder.c:3636）：

```
case BC_TRANSACTION:
case BC_REPLY: {
    struct binder_transaction_data tr;

    if (copy_from_user(&tr, ptr, sizeof(tr)))   // 把快递单从用户态拷进内核
        return -EFAULT;
    ptr += sizeof(tr);
    binder_transaction(proc, thread, &tr, cmd == BC_REPLY, 0);  // ← line 3643
    break;
}
```

`cmd == BC_REPLY` 作为 `reply` 标志传给 `binder_transaction()`。客户端发起的是 `BC_TRANSACTION`，`reply = 0`。

### 4.3 核心：`binder_transaction()`

`binder_transaction()`（binder.c:2643）是处理事务的主函数，找目标，分配并搬运数据，入队唤醒。

#### 4.3.1 找目标：`handle=7` → `binder_ref` → `binder_node`

对非 reply 事务（binder.c:2737）：

```
} else {
    if (tr->target.handle) {                        // ← 客户端 handle=7 非零，走 ref 查找
        struct binder_ref *ref;
        binder_proc_lock(proc);
        ref = binder_get_ref_olocked(proc, tr->target.handle, true);   // ← 按 handle 找本进程的 ref
        if (ref) {
            target_node = binder_get_node_refs_for_txn(ref->node, &target_proc, &return_error);
            //             ↑ ref→node 得到服务端 binder_node，同时拿到目标进程 target_proc
        } else {
            ... // 无效 handle，返回 BR_FAILED_REPLY
        }
        binder_proc_unlock(proc);
    } else {
        // handle=0 特判：指向 context manager（SM）
        target_node = context->binder_context_mgr_node;
        ...
    }
    ...
}
```

这条查找链对应实践9 的结论：客户端进程内的 `binder_ref(desc=7)` 是路由表项，靠它找到服务端对象的 `node`。内核凭 `handle=7` 就能定位到服务端进程 `target_proc` 和对象 `target_node`。

`target_proc` 的类型是 `struct binder_proc`，服务端进程打开 `/dev/binder` 时由驱动创建，代表该进程在内核里的全部状态，后面分配 buffer 和入队都落在它的字段上：

- `alloc`：管理该进程 mmap 得到的共享内存，4.3.2 从这里切 `binder_buffer`。
- `todo`：进程级待处理队列，没有空闲线程时工作项挂在这里。
- `threads`：该进程所有 `binder_thread` 组成的红黑树，4.3.3 的 `binder_proc_transaction()` 先在其中找一个已在等待的线程。

#### 4.3.2 分配并搬运数据：`binder_alloc_new_buf()` + 对象翻译

找到目标后，内核在目标进程的共享内存（mmap 映射）里分配一块 `binder_buffer`（binder.c:2948）：

```
t->buffer = binder_alloc_new_buf(&target_proc->alloc, tr->data_size,
        tr->offsets_size, extra_buffers_size,
        !reply && (t->flags & TF_ONE_WAY), current->tgid);
```

`binder_alloc_new_buf()`（`binder_alloc.c:577`）从目标进程的 `binder_alloc` 空闲列表切一块内存。这块内存属于目标进程地址空间，内核把数据复制进去后，把内核虚拟地址换成目标进程用户态地址交给它用，整个过程只拷贝一次。

数据搬运：

1. 业务数据（binder.c:2986）：`binder_alloc_copy_user_to_buffer()` 把 `tr->data.ptr.buffer`（客户端地址）的数据拷进 `t->buffer`。
2. 对象翻译（binder.c:3037 起的 for 循环）：按 `offsets` 逐个处理 Parcel 里的对象区，依据 `hdr->type` 分派：

- `BINDER_TYPE_BINDER` / `WEAK_BINDER`：`binder_translate_binder()`（binder.c:3076），服务端把自己的对象传给客户端，在客户端建 `binder_ref`。
- `BINDER_TYPE_HANDLE` / `WEAK_HANDLE`：`binder_translate_handle()`（binder.c:3094），客户端把 handle 传给服务端，翻译成对方视角的 ref。
- `BINDER_TYPE_FD`：`binder_translate_fd()`（binder.c:3111），文件描述符跨进程 dup。
- `BINDER_TYPE_PTR`：`binder_alloc_copy_user_to_buffer()` 加地址修正（binder.c:3172），内嵌缓冲区拷到目标地址空间并修正指针。

实践8 中服务端 AddService 对象在流程③经 `flattenBinder()` 写回客户端、流程④ 客户端经 `BINDER_TYPE_HANDLE` 收到 `handle=7`，对应的就是 `binder_translate_binder()` / `binder_translate_handle()` 分支。本篇流程⑤ 的业务参数 `1`、`2` 是简单整数，直接拷进 `t->buffer`，不做对象翻译。

#### 4.3.3 入队并唤醒

数据就绪后，`binder_transaction()` 按"是否回复、是否 oneway"分三种情况入队（binder.c:3240-3293）：

```
if (reply) {
    // 回复：从 target_thread 的 transaction_stack 弹出 in_reply_to，
    // 把 t->work 入队到客户端线程 todo，唤醒客户端等待线程
    binder_enqueue_thread_work(thread, tcomplete);
    binder_pop_transaction_ilocked(target_thread, in_reply_to);
    binder_enqueue_thread_work_ilocked(target_thread, &t->work);
    ...
    wake_up_interruptible_sync(&target_thread->wait);   // 唤醒客户端
} else if (!(t->flags & TF_ONE_WAY)) {
    // 双向非回复（add() 走这里）
    binder_enqueue_deferred_thread_work_ilocked(thread, tcomplete);  // tcomplete 延迟入队
    t->need_reply = 1;
    t->from_parent = thread->transaction_stack;
    thread->transaction_stack = t;       // 客户端线程记下在等这个事务的回复
    return_error = binder_proc_transaction(t, target_proc, target_thread);  // 入队到服务端
    ...
} else {
    // oneway：tcomplete 立即入队，服务端不要求回复
    binder_enqueue_thread_work(thread, tcomplete);
    return_error = binder_proc_transaction(t, target_proc, NULL);
    ...
}
```

`AddService.add()` 走双向非回复分支：

- `thread->transaction_stack = t`：客户端线程把当前在等回复的事务压栈，服务端回复时靠它找到 `in_reply_to`（阶段五）。
- `tcomplete`（`BINDER_WORK_TRANSACTION_COMPLETE`）延迟入队：客户端不会马上收到"事务已入队"的确认，等服务端回复时一并带回，少一次唤醒往返（binder.c:3267 注释："allows the target process to immediately start processing this transaction, reducing latency"）。

`binder_proc_transaction()` 把 `t->work`（`BINDER_WORK_TRANSACTION`）投到服务端：优先选服务端已在等待的线程，否则挂到服务端进程的 `proc->todo` 并唤醒，需要时再创建新线程（`BR_SPAWN_LOOPER`）。

### 4.4 读缓冲区填充：`binder_thread_read()`

`binder_thread_read()`（binder.c:4009）是写缓冲区处理之后（或单独）的读操作，在阻塞或非阻塞模式下等 `thread->todo` 或 `proc->todo` 出现 `BINDER_WORK_TRANSACTION` 等工作项。服务端线程就在这一步取走前面入队的 `t->work`（见阶段三）。

到这里，内核按 handle 把事务路由到目标进程，在目标进程的共享内存里建 `binder_buffer`、搬入数据、翻译对象，再把工作项投到目标线程或进程队列并唤醒，全程只拷贝一次数据。

---

## 5. 阶段三：内核投递 BR_TRANSACTION

事务在阶段二已入队到服务端 todo。服务端线程在 `binder_thread_read()` 里取出工作项，把内核事务填回用户态 `binder_transaction_data`，写出 `BR_TRANSACTION` 命令。

![](Android_Binder16-binder事务机制_img_04.png)

### 5.1 从工作队列弹出事务

服务端线程 `binder_thread_read()` 的循环（binder.c:4081 起）从 todo 队列弹出一个工作项，若是 `BINDER_WORK_TRANSACTION` 则取出 `t`（对应的事务），进入输出环节。

### 5.2 填充 binder_transaction_data 并写出

`binder_thread_read()` 的输出段（binder.c:4268-4377）把内核事务翻译回用户态 `binder_transaction_data`：

```
BUG_ON(t->buffer == NULL);
if (t->buffer->target_node) {
    // ← 目标是一个 binder_node：这是"投递到服务端"，命令是 BR_TRANSACTION
    struct binder_node *target_node = t->buffer->target_node;
    trd->target.ptr = target_node->ptr;    // 服务端对象在用户态的弱引用指针
    trd->cookie =  target_node->cookie;    // 服务端 BBinder*（JavaBBinder*）
    binder_transaction_priority(thread, t, target_node);
    cmd = BR_TRANSACTION;
} else {
    // ← 没有 target_node：这是"回复给客户端"，命令是 BR_REPLY
    trd->target.ptr = 0;
    trd->cookie = 0;
    cmd = BR_REPLY;
}
trd->code = t->code;
trd->flags = t->flags;
trd->sender_euid = from_kuid(current_user_ns(), t->sender_euid);
...
trd->data_size = t->buffer->data_size;
trd->offsets_size = t->buffer->offsets_size;
trd->data.ptr.buffer = (uintptr_t)t->buffer->user_data;  // ← 指向共享内存中的目标地址
trd->data.ptr.offsets = trd->data.ptr.buffer + ALIGN(t->buffer->data_size, sizeof(void *));

if (put_user(cmd, (uint32_t __user *)ptr)) { ... }   // 写命令字
...
if (copy_to_user(ptr, &tr, trsize)) { ... }           // 写 binder_transaction_data
```

- `trd->target.ptr` / `trd->cookie` 直接取自 `binder_node`。内核只存了 `ptr`（`weakref_type*`）和 `cookie`（`BBinder*`），投递时原样回填给服务端。
- `trd->data.ptr.buffer` 是 `t->buffer->user_data`，即目标进程地址空间里的共享内存地址。服务端拿到这个指针时，数据已经在自己的地址空间里，不用再拷贝。

### 5.3 同步事务的 thread 记账

双向事务投递前，服务端内核把当前线程和事务挂链（binder.c:4382 起，`t->to_parent = thread->transaction_stack; thread->transaction_stack = t;`）。这个事务栈和客户端的一起，供阶段五回复时回溯调用链。

内核把 `binder_transaction_data` 连同命令字 `BR_TRANSACTION` 写进服务端线程的用户态缓冲区 `mIn`，服务端接着处理它。

---

## 6. 阶段四：服务端执行

服务端线程拿到 `BR_TRANSACTION` 后，从 Native 层逐级回调到 Java 层：`BBinder` 分流事务码，`JavaBBinder` 经 JNI 调回 Java，最后由 AIDL `Stub.onTransact()` 分发到 `add()`，结果写进 reply。

![](Android_Binder16-binder事务机制_img_05.png)

### 6.1 `executeCommand(BR_TRANSACTION)`

服务端线程循环里读到 `BR_TRANSACTION`（`IPCThreadState.cpp:1510` 的 `case BR_TRANSACTION`）：

```
case BR_TRANSACTION_SEC_CTX:
case BR_TRANSACTION:
{
    binder_transaction_data_secctx tr_secctx;
    binder_transaction_data& tr = tr_secctx.transaction_data;
    ...
    result = mIn.read(&tr, sizeof(tr));

    Parcel buffer;
    buffer.ipcSetDataReference(
        reinterpret_cast<const uint8_t*>(tr.data.ptr.buffer),  // ← 直接引用共享内存
        tr.data_size,
        reinterpret_cast<const binder_size_t*>(tr.data.ptr.offsets),
        tr.offsets_size/sizeof(binder_size_t), freeBuffer);

    // 记录调用方身份
    mCallingPid = tr.sender_pid;
    mCallingSid = reinterpret_cast<const char*>(tr_secctx.secctx);
    mCallingUid = tr.sender_euid;
    ...
    if (tr.target.ptr) {
        // 目标是一个本地 BBinder 对象：尝试把弱引用升级为强引用后调用
        if (reinterpret_cast<RefBase::weakref_type*>(tr.target.ptr)->attemptIncStrong(this)) {
            BBinder* binder = reinterpret_cast<BBinder*>(tr.cookie);   // ← cookie 就是 JavaBBinder*
            error = doTransactBinder(binder, tr.code, buffer, &reply, tr.flags);
            binder->decStrong(this);
        } ...
    } else {
        BBinder* binder = the_context_object.get();
        error = doTransactBinder(binder, tr.code, buffer, &reply, tr.flags);
    }

    if ((tr.flags & TF_ONE_WAY) == 0) {
        // ← 双向事务：执行完后必须回 reply
        ...
        status_t error2 = sendReply(reply, (tr.flags & kForwardReplyFlags));  // ← 阶段五
        ...
    } else {
        LOG_ONEWAY("NOT sending reply to %d!", mCallingPid);
    }
    ...
}
break;
```

- `ipcSetDataReference()` 让 `buffer` 直接引用共享内存（不拷贝），服务端读参数零拷贝。
- `tr.cookie` 是内核存的服务端 `BBinder*`，这里是 `JavaBBinder*`（实践7 已述：`JavaBBinder` 是 Java `Binder` 在 Native 层的桥）。
- `mCallingPid` / `mCallingUid` 设成发送方的 pid/uid，`Binder.getCallingPid()` 等 API 拿到的调用方身份就来自这里（内核在 `binder.c:4292` 填 `trd->sender_pid = task_tgid_nr_ns(sender, ...)`）。
- 双向（非 oneway）事务执行完业务后调用 `sendReply()` 发回执。

### 6.2 `doTransactBinder()` → `BBinder::transact()`

`doTransactBinder()`（IPCThreadState.cpp:1719）：

```
status_t IPCThreadState::doTransactBinder(BBinder* binder, uint32_t code, const Parcel& data,
                                          Parcel* reply, uint32_t flags) {
    ...
    status_t error = binder != nullptr ? binder->transact(code, data, reply, flags)
                                       : UNKNOWN_TRANSACTION;
    ...
}
```

`binder->transact()` 进入 `BBinder::transact()`（`Binder.cpp:411`）：

```
status_t BBinder::transact(uint32_t code, const Parcel& data, Parcel* reply, uint32_t flags)
{
    ...
    switch (code) {
        case PING_TRANSACTION:           err = pingBinder(); break;
        case START_RECORDING_TRANSACTION: ...
        case EXTENSION_TRANSACTION: ...
        case DEBUG_PID_TRANSACTION: ...
        case SET_RPC_CLIENT_TRANSACTION: ...
        default:
            err = onTransact(code, data, reply, flags);   // ← line 452：业务事务码走这里
            break;
    }
    ...
}
```

`BBinder::transact()` 是 `final`（实践7 已述），它把内置事务码（`PING_TRANSACTION`、`DUMP_TRANSACTION` 等系统级调用）和用户事务码分开处理：内置码由 BBinder 自己处理，用户码（AIDL 生成的方法码，如 `add` 的 `FIRST_CALL_TRANSACTION + 0`）交给虚函数 `onTransact()` 由子类实现，`JavaBBinder` 覆写了它。

### 6.3 `JavaBBinder::onTransact()` → JNI 回调 Java

`frameworks/base/core/jni/android_util_Binder.cpp:391`：

```
status_t onTransact(uint32_t code, const Parcel& data, Parcel* reply, uint32_t flags = 0) override
{
    JNIEnv* env = javavm_to_jnienv(mVM);
    ...
    jboolean res = env->CallBooleanMethod(mObject, gBinderOffsets.mExecTransact,
        code, reinterpret_cast<jlong>(&data), reinterpret_cast<jlong>(reply), flags);
    //      ↑ 回调 Java 层 Binder.execTransact()
    ...
}
```

`mObject` 是构造 `JavaBBinder` 时持有的 Java `Binder` 对象（实践7），事务在这里从 Native 世界回到 Java 世界。

### 6.4 Java 层：`Binder.execTransact()` → `execTransactInternal()` → `onTransact()`

`frameworks/base/core/java/android/os/Binder.java:1399`：

```
// Entry point from android_util_Binder.cpp's onTransact.
private boolean execTransact(int code, long dataObj, long replyObj, int flags) {
    Parcel data = Parcel.obtain(dataObj);
    Parcel reply = Parcel.obtain(replyObj);
    ...
    return execTransactInternal(code, data, reply, flags, callingUid);
}

private boolean execTransactInternal(int code, Parcel data, Parcel reply, int flags,
        int callingUid) {
    ...
    res = onTransact(code, data, reply, flags);   // ← line 1473 / 1478
    ...
}
```

`Binder.onTransact()`（Binder.java:930 附近）默认实现返回 `false`。但 `AddService` 继承的 `IAddService.Stub`**覆写了**`onTransact()`——AIDL 生成的桩代码按 `code` 分发到具体业务方法：

```
@Override
public boolean onTransact(int code, android.os.Parcel data, android.os.Parcel reply, int flags)
        throws android.os.RemoteException {
    switch (code) {
        case TRANSACTION_add: {                 // ← add 方法码
            int _arg0 = data.readInt();
            int _arg1 = data.readInt();
            int _result = this.add(_arg0, _arg1);   // ← 执行 AddService.add(1,2)
            reply.writeInt(_result);                // ← 把 3 写进 reply Parcel
            return true;
        }
        ...
    }
}
```

`AddService.add(1,2)` 返回 3 并写入 `reply` Parcel，业务逻辑执行完，开始回程。

---

## 7. 阶段五：回复路径（BC_REPLY → 内核 → BR_REPLY）

服务端把结果写进 reply 后，发 `BC_REPLY`（handle=-1）。内核不再按 handle 路由，而是从服务端线程的 `transaction_stack` 弹出原始事务，找到发起调用的客户端线程，把 reply 投给它；客户端收到 `BR_REPLY` 后零拷贝取出结果。

![](Android_Binder16-binder事务机制_img_06.png)

### 7.1 服务端：`sendReply()` → `BC_REPLY`

回到 `executeCommand` 的双向分支（IPCThreadState.cpp:1607 附近），调用 `sendReply()`（IPCThreadState.cpp:1153）：

```
status_t IPCThreadState::sendReply(const Parcel& reply, uint32_t flags)
{
    status_t err;
    status_t statusBuffer;
    err = writeTransactionData(BC_REPLY, flags, -1, 0, reply, &statusBuffer);  // ← 关键：handle=-1
    if (err < NO_ERROR) return err;
    return waitForResponse(nullptr, nullptr);
}
```

回复事务 `handle=-1`，不带目标 handle，因为内核能从客户端线程的 `transaction_stack` 知道要回给谁，不用再路由。`writeTransactionData` 把 `BC_REPLY` 和 `reply` 数据写进 `mOut`，随后经 `waitForResponse` → `talkWithDriver` 再发一次 `ioctl(BINDER_WRITE_READ)`。

### 7.2 内核：`binder_transaction(reply=1)` 回复分支

内核再次进入 `binder_transaction()`。这次 `cmd == BC_REPLY`，`reply=1`，走回复分支（binder.c:2682）：

```
if (reply) {
    binder_inner_proc_lock(proc);
    in_reply_to = thread->transaction_stack;   // ← 服务端线程的"事务栈顶" = 客户端发来的原始事务
    if (in_reply_to == NULL) {
        ...  // 无栈顶 = 没有要回复的事务，返回 BR_FAILED_REPLY
    }
    if (in_reply_to->to_thread != thread) { ... }  // 校验目标线程
    ...
    target_thread = in_reply_to->from_thread;   // ← 原始事务的发起线程 = 客户端线程
    target_proc = in_reply_to->from_proc;       // ← 原始事务的发起进程 = 客户端进程
    ...
}
```

回复分支和发起事务对称：

1. 找目标：从服务端线程的 `transaction_stack` 弹出 `in_reply_to`（阶段二里客户端线程压栈的原始事务），拿到客户端线程 `target_thread` 和客户端进程 `target_proc`；
2. 分配 buffer：在客户端进程的共享内存再分一块 `binder_buffer`，把 reply 数据拷进去；
3. 翻译对象：reply 里的对象同样按 `BINDER_TYPE_*` 翻译；
4. 入队：`binder_pop_transaction_ilocked(target_thread, in_reply_to)` 把原始事务从客户端线程栈弹出，再把 reply 的 `t->work` 入队到客户端线程 `todo`（binder.c:3240-3259），`wake_up_interruptible_sync(&target_thread->wait)` 唤醒客户端线程。

回复事务的 buffer 不设 `target_node`，所以阶段三读缓冲区填充时 `t->buffer->target_node` 为空 → 命令字为 `BR_REPLY`（binder.c:4279-4282）。

### 7.3 客户端：`waitForResponse()` 读到 `BR_REPLY`

客户端线程被唤醒后，`binder_thread_read()` 把回复事务以 `BR_REPLY` 命令填入它的 `mIn`。客户端 `waitForResponse()`（IPCThreadState.cpp:1163）读到 `case BR_REPLY`（IPCThreadState.cpp:1219）：

```
case BR_REPLY:
{
    binder_transaction_data tr;
    err = mIn.read(&tr, sizeof(tr));
    ...
    if (reply) {
        if ((tr.flags & TF_STATUS_CODE) == 0) {
            reply->ipcSetDataReference(          // ← 直接引用共享内存中的回复数据
                reinterpret_cast<const uint8_t*>(tr.data.ptr.buffer),
                tr.data_size,
                reinterpret_cast<const binder_size_t*>(tr.data.ptr.offsets),
                tr.offsets_size/sizeof(binder_size_t),
                freeBuffer);
        } else {
            err = *reinterpret_cast<const status_t*>(tr.data.ptr.buffer);
            freeBuffer(...);
        }
    } else {
        freeBuffer(...);
        continue;
    }
}
goto finish;
```

`reply->ipcSetDataReference()` 让客户端的 `reply` Parcel 零拷贝地指向共享内存里的返回数据。随后 `waitForResponse` 返回，`IPCThreadState::transact()` 返回，`BpBinder::transact()` 返回，JNI 返回，`BinderProxy.transact()` 返回 `true`。AIDL Proxy 的 `add()` 方法读 `reply`：

```
int _result = reply.readInt();   // 3
```

最终 `add(1, 2)` 返回 **3**，一次完整双向事务结束。

回复路径和发起路径用的是同一套 `binder_transaction()` 机制：服务端发 `BC_REPLY`（handle=-1），内核沿 `transaction_stack` 反查到客户端线程，客户端收到 `BR_REPLY`，区别只在 `reply` 标志。

---

## 8. 整条链路的函数索引

按阶段列出关键函数和行号，方便回查。

- **阶段一 客户端打包**

- Java：`BinderProxy.transact()`，BinderProxy.java:541
- JNI：`android_os_BinderProxy_transact()`，android_util_Binder.cpp:1542
- Native：`BpBinder::transact()`，BpBinder.cpp:394 → `IPCThreadState::transact()`，IPCThreadState.cpp:919
- 打包：`writeTransactionData()`，IPCThreadState.cpp:1387，产出 `BC_TRANSACTION` + `binder_transaction_data`
- 进内核：`talkWithDriver()` → ioctl，IPCThreadState.cpp:1268/1326

- **阶段二 内核处理**

- 入口：`binder_ioctl()` → `binder_ioctl_write_read()`，binder.c:4955/4686
- 写相：`binder_thread_write()`，binder.c:3431
- 主函数：`binder_transaction()`，binder.c:2643，按 handle 找 ref、node
- 分配：`binder_alloc_new_buf()`，binder_alloc.c:577
- 对象翻译：binder.c:3037 的 switch
- 入队：binder.c:3240-3293，写 todo 和 transaction_stack

- **阶段三 内核投递**

- `binder_thread_read()`，binder.c:4009
- 填 trd 并 put_user/copy_to_user，binder.c:4268-4357，发出 `BR_TRANSACTION`

- **阶段四 服务端执行**

- Native：`executeCommand(BR_TRANSACTION)`，IPCThreadState.cpp:1510 → `doTransactBinder()`，IPCThreadState.cpp:1719
- 分流：`BBinder::transact()`，Binder.cpp:411
- JNI：`JavaBBinder::onTransact()`，android_util_Binder.cpp:391
- Java：`Binder.execTransact()` / `execTransactInternal()`，Binder.java:1399/1429 → AIDL `Stub.onTransact()` 分发到 `add()`

- **阶段五 回复**

- 服务端：`sendReply()` 发 `BC_REPLY`（handle=-1），IPCThreadState.cpp:1153
- 内核：`binder_transaction(reply=1)`，binder.c:2682，沿 transaction_stack 反查；回复入队并唤醒，binder.c:3240-3259
- 客户端：`waitForResponse()` 收到 `BR_REPLY`，IPCThreadState.cpp:1219，reply Parcel 零拷贝；Proxy 读 reply 返回 3

---

## 9. 设计思想

1. **单次拷贝**：数据只在内核 `binder_transaction` 里复制一次（源进程 → 目标进程共享内存），用户态两侧都零拷贝引用共享内存。传统 IPC 要拷贝两次，Binder 靠 mmap 省掉一次。
2. **一次 ioctl 读写双处理**：`binder_write_read` 同时带写缓冲区和读缓冲区，少一次系统调用。
3. **事务栈记账**：`thread->transaction_stack` 既用来给回复找发起线程，也用来回溯嵌套调用。回复不靠 handle 路由，沿事务栈就能精确回到发起方。
4. **内置码和用户码分开**：`BBinder::transact()` 固定分流，系统级调用（ping、dump、shell_command）和业务调用互不干扰。
5. **同步和 oneway 走同一套代码**：`binder_transaction()` 只靠 `reply` 和 `TF_ONE_WAY` 两个标志区分入队方式，用户态只相差要不要 `waitForResponse`。
