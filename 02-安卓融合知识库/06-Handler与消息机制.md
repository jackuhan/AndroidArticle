# Handler / Looper / MessageQueue 消息机制深度解析


## 相关文档

- [[04-Android系统启动与进程]]
- [[05-Binder与IPC机制]]
- [[07-四大组件与Context]]
- [[19-Framework源码散点与冷门机制]]
- [[02-Java并发与线程]]
- [[08-UI体系-绘制事件与刷新]]

---

> 面向资深 Android 工程师。以 AOSP 源码为主线（Java 层 + JNI + native Looper），覆盖消息机制全链路、同步屏障与异步消息、IdleHandler、epoll/eventfd 唤醒、ThreadLocal 绑定、HandlerThread/IntentService/AsyncTask、Framework 应用、ANR 与卡顿监控。
> 说明：源码片段来自 AOSP 相应版本，不同 API Level 有细微差异，文中已标注关键差异点；源笔记之外的补充知识以 `[补充]` 标记。

---

## 一、消息机制全景：四驾马车与分层架构

### 1.1 四个核心角色

Handler 机制由 4 个类协作完成，一个经典的比喻是"送信"：

| 组件 | 比喻 | 职责 | 关键点 |
| --- | --- | --- | --- |
| Handler | 收件人 | 发送消息 + 处理消息 | 持有一个 Looper 及其 MessageQueue；`msg.target` 指向它 |
| Message | 信件 | 承载数据（what/arg1/arg2/obj/callback） | 单链表节点（`next` 字段），带对象池 |
| MessageQueue | 信箱 | 按 `when` 升序插入 / 出队 | 不是队列，是**单链表**；持有 native 指针 `mPtr` |
| Looper | 邮差 | 无限循环取消息并分发 | 通过 ThreadLocal 与线程一一绑定 |
| ThreadLocal | 信箱钥匙 | 让每个线程拿到自己的 Looper | `Looper.sThreadLocal`，全进程唯一静态实例 |

**本质**：Handler 不是"用来更新 UI"的工具，而是**把一个任务切换到指定线程执行**的线程间通信机制。更新 UI 只是它在主线程的一个应用场景。

### 1.2 分层架构全景图（ASCII）

```
┌───────────────────────────── Java 层 (frameworks/base/core/java/android/os) ─────────────────────────────┐
│                                                                                                          │
│   ┌───────────────┐    enqueueMessage     ┌─────────────────────────────────────────┐                    │
│   │   Handler     │ ────────────────────▶ │            MessageQueue                 │                    │
│   │ post()        │   msg.target = this   │  mMessages ──▶ msg(when=100) ──▶ ...    │                    │
│   │ sendMessage() │   setAsynchronous()   │  (单链表, 按 when 升序)                 │                    │
│   │ dispatchMessage()                     │  mIdleHandlers: ArrayList<IdleHandler>  │                    │
│   └───────▲───────┘                       │  mBlocked / mQuitting / mNextBarrierToken                   │
│           │ msg.target.dispatchMessage    │  postSyncBarrier() / removeSyncBarrier() │                   │
│           │                               └──────────────┬──────────────────────────┘                   │
│   ┌───────┴───────┐                                      │  nativePollOnce(mPtr, timeout)                │
│   │    Looper     │ ──── queue.next() ────────────────────  nativeWake(mPtr)                             │
│   │  loop() 死循环│                                      │                                               │
│   │  sThreadLocal │                                      │                                               │
│   └───────────────┘                                      │                                               │
└──────────────────────────────────────────────────────────┼───────────────────────────────────────────────┘
                                                           │ JNI (mPtr: long, 指向 NativeMessageQueue)
┌──────────────────────────────────────────────────────────▼───────────────────────────────────────────────┐
│  android_os_MessageQueue.cpp                                                                              │
│     NativeMessageQueue::pollOnce(env, obj, timeoutMillis)   ──▶  mLooper->pollOnce(timeout)               │
│     NativeMessageQueue::wake()                             ──▶  mLooper->wake()                          │
│     nativeInit() ──▶ new NativeMessageQueue ──▶ new Looper(false) ──▶ Looper::setForThread()             │
├──────────────────────────────────────────────────────────────────────────────────────────────────────────┤
│  system/core/libutils/Looper.cpp  (native Looper, 每个带 MessageQueue 的线程一个)                         │
│     ┌──────────────────────────────────────────────────────────────────────────┐                          │
│     │  Looper::pollInner(timeoutMillis)                                        │                          │
│     │    int eventCount = epoll_wait(mEpollFd, eventItems, EPOLL_MAX_EVENTS,   │                          │
│     │                                timeoutMillis);                           │                          │
│     │    返回条件:  1) timeout 超时   2) 有 fd 就绪   3) 出错/信号中断           │                          │
│     └──────────────────────────────────────────────────────────────────────────┘                          │
│     被 epoll 监听的 fd：                                                                                   │
│       fd[0] = mWakeEventFd (eventfd)      ← nativeWake() 写 1 唤醒                                        │
│       fd[1] = DisplayEventReceiver 的 BitTube socket  ← SurfaceFlinger 写 VSync                            │
│       fd[n] = Looper::addFd() 注册的自定义 fd (input / sensor / 各种 native 回调)                          │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────┘
                                    ▲
                                    │ 内核：epoll 红黑树 + 就绪链表；线程阻塞于 epoll_wait
                              Linux 内核调度器（CFS）：阻塞 → 让出 CPU → 线程进入休眠态
```

### 1.3 为什么只能在主线程更新 UI

1. **直接原因**：`ViewRootImpl.checkThread()` 校验 `mThread != Thread.currentThread()` 时抛出 `CalledFromWrongThreadException: Only the original thread that created a view hierarchy can touch its views.`。`requestLayout()` / `requestFitSystemWindows()` / `invalidate()` 链路都会走到它。
2. **设计原因**：UI 控件不是线程安全的。若允许多线程并发访问，加锁会导致（a）UI 访问逻辑复杂化、（b）锁竞争降低 UI 访问效率。因此采用**单线程模型**处理 UI。
3. **注意**：`checkThread` 只在 View 树已经 attach 到 `ViewRootImpl` 之后才生效，所以"子线程更新 UI 不崩溃"的偶发现象（例如在 `onCreate` 里子线程 `setText`）本质是还没走到 `checkThread`，这是一种危险的巧合，绝不是可行方案 `[补充]`。

---

## 二、ThreadLocal：Looper 与线程绑定的基石

### 2.1 Looper 为什么用 ThreadLocal

`Looper` 的作用域是**线程**：一个线程一个 Looper，不同线程不同副本。这正是 ThreadLocal 的典型场景——**数据以线程为作用域，且不同线程有不同数据副本**。另外 ThreadLocal 也用于"复杂调用链下的对象传递"（如监听器透传）。Android 中 `Looper`、`Choreographer`、`ActivityThread`（AMS 侧）都用了 ThreadLocal。

```java
// frameworks/base/core/java/android/os/Looper.java
static final ThreadLocal<Looper> sThreadLocal = new ThreadLocal<Looper>();

public static void prepare() {
    prepare(true);          // 子线程：允许 quit
}

private static void prepare(boolean quitAllowed) {
    if (sThreadLocal.get() != null) {
        throw new RuntimeException("Only one Looper may be created per thread");
    }
    sThreadLocal.set(new Looper(quitAllowed));
}

public static @Nullable Looper myLooper() {
    return sThreadLocal.get();
}
```

### 2.2 ThreadLocal 的 set / get（JDK 实现）

```java
// java.lang.ThreadLocal
public void set(T value) {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);        // map = t.threadLocals
    if (map != null) map.set(this, value);
    else createMap(t, value);
}

public T get() {
    Thread t = Thread.currentThread();
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        ThreadLocalMap.Entry e = map.getEntry(this);
        if (e != null) return (T) e.value;
    }
    return setInitialValue();              // 走 initialValue()，可覆写避免 NPE
}
```

**核心结论**：ThreadLocal 本身**不是容器**，value 存在 `Thread.threadLocals`（`ThreadLocalMap`）里，ThreadLocal 实例只作为 **key**。因此不存在"线程间共享"，也就没有并发问题；同时 ThreadLocal **不能切换线程**，它只是让每个线程方便地取出自己的 Looper。

### 2.3 ThreadLocalMap 关键机制

| 机制 | 实现 | 要点 |
| --- | --- | --- |
| 数据结构 | `Entry[] table`，初始容量 16 | 长度恒为 2^n，`&(len-1)` 取模 |
| key 引用 | `Entry extends WeakReference<ThreadLocal<?>>` | key 弱引用 → 有内存泄漏风险 |
| hash | `threadLocalHashCode & (len-1)` | `nextHashCode.getAndAdd(0x61c88647)` |
| 冲突解决 | 开放寻址，线性向下找空位 | `nextIndex(i,len) = (i+1<len)? i+1 : 0` |
| 负载因子 | 2/3（`threshold = len*2/3`） | 初始 16 → 可用约 10 |
| 扩容 | `rehash()` 中 `size >= threshold - threshold/4` 即 `resize()`（比 HashMap 更早触发，避免迟滞） | 长度翻倍 |
| 脏数据清理 | `expungeStaleEntry` / `cleanSomeSlots` / `replaceStaleEntry` | 清理 key==null 的 Entry |

**魔数 0x61c88647**：`0x61c88647 ≈ 2^32 × (√5-1)/2`（斐波那契散列 / 黄金分割），保证 hash 在 2^n 长度的数组中分布极均匀。实测 length=16 时为 `7 14 5 12 3 10 1 8 15 6 13 4 11 2 9 0`，无重复。

### 2.4 ThreadLocal 内存泄漏

```
Thread(强) ──▶ threadLocals(ThreadLocalMap) ──▶ Entry[] ──▶ Entry
                                                              ├── key   : WeakReference<ThreadLocal> → 可被 GC
                                                              └── value : Object → 强引用，泄漏源
```

外部强引用置空后，key 被 GC 回收变 null，但 value 仍被 `Thread → ThreadLocalMap → Entry → value` 强引用链持有，而 key 为 null 的 value 永远访问不到 → 泄漏。线程池中的线程长期存活 → 泄漏持续。

**防护**：用完主动 `threadLocal.remove()`；ThreadLocalMap 自身在 `set/get/remove/resize` 时会顺带清理脏 Entry（但只是"尽力"，不是保证）。

### 2.5 一个 App 到底有几个实例（高频彩蛋）

| 对象 | 数量 | 说明 |
| --- | --- | --- |
| Looper | 每个有 Looper 的线程 1 个 | 主线程 1 个 + 每个 `prepare()` 过的子线程 1 个 |
| MessageQueue | 与 Looper 1:1 | Looper 构造中创建 |
| ThreadLocal（Looper.sThreadLocal） | 全进程 1 个 | 静态字段，被各线程的 ThreadLocalMap 弱引用为 key |
| Message | N 个 | 对象池上限 50，超出后新建 |
| Handler | 任意多个 | 只是发送/执行的出入口，与 Looper 多对一 |

---

## 三、Looper：prepare / loop / quit 全链路

### 3.1 Looper 的创建链

```java
private Looper(boolean quitAllowed) {
    mQueue = new MessageQueue(quitAllowed);
    mThread = Thread.currentThread();
}

// MessageQueue 构造
MessageQueue(boolean quitAllowed) {
    mQuitAllowed = quitAllowed;
    mPtr = nativeInit();        // ← 这里创建 native MessageQueue + native Looper + epoll
}
```

`prepareMainLooper()` 由 `ActivityThread.main()` 调用，且 `quitAllowed = false`：

```java
public static void prepareMainLooper() {
    prepare(false);                        // 主线程队列不可退出
    synchronized (Looper.class) {
        if (sMainLooper != null) {
            throw new IllegalStateException("The main Looper has already been prepared.");
        }
        sMainLooper = myLooper();
    }
}
```

### 3.2 Looper.loop() 源码

```java
public static void loop() {
    final Looper me = myLooper();
    if (me == null) {
        throw new RuntimeException("No Looper; Looper.prepare() wasn't called on this thread.");
    }
    final MessageQueue queue = me.mQueue;

    Binder.clearCallingIdentity();
    final long ident = Binder.clearCallingIdentity();

    for (;;) {
        Message msg = queue.next();        // might block：无消息/未到时 → nativePollOnce 阻塞
        if (msg == null) {
            // 只有 MessageQueue.quit() 后 next() 才返回 null，此时循环结束
            return;
        }

        // 卡顿监控的埋点就在这里（BlockCanary 原理）
        Printer logging = me.mLogging;
        if (logging != null) {
            logging.println(">>>>> Dispatching to " + msg.target + " " + msg.callback + ": " + msg.what);
        }

        try {
            msg.target.dispatchMessage(msg);       // ← 分发给 Handler
        } finally { /* 新版用 try/finally 保证 observer 收尾 */ }

        if (logging != null) {
            logging.println("<<<<< Finished to " + msg.target + " " + msg.callback);
        }

        // 校验 Binder calling identity 是否被污染
        final long newIdent = Binder.clearCallingIdentity();
        if (ident != newIdent) {
            Log.wtf(TAG, "Thread identity changed from 0x" + Long.toHexString(ident)
                    + " to 0x" + Long.toHexString(newIdent) + " while dispatching to "
                    + msg.target.getClass().getName() + " " + msg.callback + " what=" + msg.what);
        }

        msg.recycleUnchecked();            // ← 归还消息对象池
    }
}
```

**三个必须记住的细节**：
1. `queue.next()` 返回 null 是**唯一**的正常退出路径（quit 后），否则永不返回。
2. `msg.recycleUnchecked()` 把消息放回对象池，所以 `Message.obtain()` 才有复用意义；也意味着**消息被分发后就不能再使用**。
3. `Binder.clearCallingIdentity()` 用于跨 Binder 调用后恢复身份，防止 Binder 线程身份"污染"主线程。

### 3.3 quit vs quitSafely

```java
// Looper
public void quit()        { mQueue.quit(false); }   // 立即清空所有消息
public void quitSafely()  { mQueue.quit(true);  }   // 只清空未来(delay)消息，已到期的继续处理完

// MessageQueue
void quit(boolean safe) {
    if (!mQuitAllowed) {
        throw new IllegalStateException("Main thread not allowed to quit.");
    }
    synchronized (this) {
        if (mQuitting) return;
        mQuitting = true;
        if (safe) removeAllFutureMessagesLocked();
        else      removeAllMessagesLocked();
        nativeWake(mPtr);                 // 必须唤醒，否则阻塞中的 next() 无法感知退出
    }
}
```

| 对比项 | 主线程 Looper | 子线程 Looper |
| --- | --- | --- |
| 创建 | `prepareMainLooper()`，`quitAllowed=false` | `Looper.prepare()`，`quitAllowed=true` |
| 是否可退出 | 不可，`quit()` 抛 `IllegalStateException` | 可以，且**必须**退出否则线程永不结束 |
| 静态缓存 | 缓存到 `Looper.sMainLooper`，`getMainLooper()` 可全局取 | 无 |
| 典型来源 | `ActivityThread.main()` | `HandlerThread` / `IntentService` / 手写 Looper 线程 |

**坑**：`HandlerThread`/手写 Looper 线程不用时务必 `quitSafely()`，否则线程一直 `epoll_wait` 阻塞，Thread 对象与它引用的所有对象都无法回收 → 线程泄漏。

---

## 四、MessageQueue：enqueueMessage 与 next

### 4.1 enqueueMessage（入队）

```java
boolean enqueueMessage(Message msg, long when) {
    if (msg.target == null) {
        throw new IllegalArgumentException("Message must have a target.");
    }
    if (msg.isInUse()) {
        throw new IllegalStateException(msg + " This message is already in use.");
    }
    synchronized (this) {
        if (mQuitting) {
            IllegalStateException e = new IllegalStateException(
                    msg.target + " sending message to a Handler on a dead thread");
            Log.w(TAG, e.getMessage(), e);
            msg.recycle();               // 注意：入队失败时回收消息
            return false;
        }
        msg.markInUse();
        msg.when = when;
        Message p = mMessages;           // 链表头
        boolean needWake;
        if (p == null || when == 0 || when < p.when) {
            // 情况 A：插到队头
            msg.next = p;
            mMessages = msg;
            needWake = mBlocked;         // 若当前阻塞则必须唤醒（可能有更早的到期时间）
        } else {
            // 情况 B：插到中间 —— 只有"队头是同步屏障 + 我是异步消息 + 且我是最早那条异步"才需要唤醒
            needWake = mBlocked && p.target == null && msg.isAsynchronous();
            Message prev;
            for (;;) {
                prev = p;
                p = p.next;
                if (p == null || when < p.when) break;
                if (needWake && p.isAsynchronous()) {
                    needWake = false;    // 前面还有更早的异步消息，唤醒由它负责
                }
            }
            msg.next = p;
            prev.next = msg;
        }
        if (needWake) {
            nativeWake(mPtr);            // ← 写 eventfd 唤醒 epoll_wait
        }
    }
    return true;
}
```

**入队要点**：
- 入队时间复杂度 O(n)（按 `when` 线性查找插入点），所以高频 post 大量延迟消息会有性能成本。
- `needWake` 的判断极其精细：**只有改变了"下一次唤醒时刻"才需要 wake**，否则白白 syscall。
- 老版本（API ≤ 20 附近）的 `enqueueMessage` 里 `needWake` 逻辑更简单（只有"插队头"才唤醒），异步消息+屏障的唤醒判断是后来加的。

### 4.2 next()（出队 + 阻塞 + IdleHandler）

```java
Message next() {
    final long ptr = mPtr;
    if (ptr == 0) return null;           // native 已 dispose

    int pendingIdleHandlerCount = -1;    // -1 仅表示"本次 next() 的第一次迭代"
    int nextPollTimeoutMillis = 0;
    for (;;) {
        if (nextPollTimeoutMillis != 0) {
            Binder.flushPendingCommands();   // 阻塞前把挂起的 Binder 命令刷出去
        }

        nativePollOnce(ptr, nextPollTimeoutMillis);   // ← 真正休眠的地方

        synchronized (this) {
            final long now = SystemClock.uptimeMillis();
            Message prevMsg = null;
            Message msg = mMessages;

            if (msg != null && msg.target == null) {
                // 【同步屏障】队头是屏障 → 向后找第一条异步消息
                do {
                    prevMsg = msg;
                    msg = msg.next;
                } while (msg != null && !msg.isAsynchronous());
            }

            if (msg != null) {
                if (now < msg.when) {
                    // 还没到期 → 设置有限等待时长
                    nextPollTimeoutMillis = (int) Math.min(msg.when - now, Integer.MAX_VALUE);
                } else {
                    // 到期 → 出队
                    mBlocked = false;
                    if (prevMsg != null) prevMsg.next = msg.next;
                    else                 mMessages = msg.next;
                    msg.next = null;
                    msg.markInUse();
                    return msg;
                }
            } else {
                nextPollTimeoutMillis = -1;      // -1 = 无限等待，只能被 nativeWake 唤醒
            }

            if (mQuitting) { dispose(); return null; }

            // IdleHandler 只在"第一次迭代"且"当前空闲"时才收集
            if (pendingIdleHandlerCount < 0 && (mMessages == null || now < mMessages.when)) {
                pendingIdleHandlerCount = mIdleHandlers.size();
            }
            if (pendingIdleHandlerCount <= 0) {
                mBlocked = true;
                continue;                        // 无 IdleHandler → 回到顶部继续 poll
            }
            if (mPendingIdleHandlers == null) {
                mPendingIdleHandlers = new IdleHandler[Math.max(pendingIdleHandlerCount, 4)];
            }
            mPendingIdleHandlers = mIdleHandlers.toArray(mPendingIdleHandlers);
        }

        // 执行 IdleHandler（不持锁）
        for (int i = 0; i < pendingIdleHandlerCount; i++) {
            final IdleHandler idler = mPendingIdleHandlers[i];
            mPendingIdleHandlers[i] = null;      // 释放引用
            boolean keep = false;
            try {
                keep = idler.queueIdle();
            } catch (Throwable t) {
                Log.wtf(TAG, "IdleHandler threw exception", t);
            }
            if (!keep) {
                synchronized (this) { mIdleHandlers.remove(idler); }
            }
        }
        pendingIdleHandlerCount = 0;             // ← 关键：置 0 后本次 next() 不再执行 IdleHandler
        nextPollTimeoutMillis = 0;               // IdleHandler 执行期间可能有新消息 → 立刻再查一次
    }
}
```

### 4.3 Message 对象池：obtain vs new

```java
public static Message obtain() {
    synchronized (sPoolSync) {
        if (sPool != null) {
            Message m = sPool;
            sPool = m.next;
            m.next = null;
            m.flags = 0;                 // 清除 FLAG_IN_USE
            sPoolSize--;
            return m;
        }
    }
    return new Message();
}

// Looper.loop() 末尾
void recycleUnchecked() {
    flags = FLAG_IN_USE;
    what = 0; arg1 = 0; arg2 = 0; obj = null; replyTo = null; sendingUid = -1;
    when = 0; target = null; callback = null; data = null;
    synchronized (sPoolSync) {
        if (sPoolSize < MAX_POOL_SIZE) {   // MAX_POOL_SIZE = 50
            next = sPool;
            sPool = this;
            sPoolSize++;
        }
    }
}
```

| 对比项 | `Message.obtain()` | `new Message()` |
| --- | --- | --- |
| 分配 | 优先从静态链表池取（上限 50） | 每次堆分配 |
| GC 压力 | 极小，几乎不产生垃圾 | 短生命周期对象，触发 Young GC |
| 线程安全 | `synchronized(sPoolSync)` 保护 | 无竞争（但有分配锁/内存分配成本） |
| 适用场景 | 所有场景，尤其 `onTouch`/高频消息 | 仅在你确实需要独立对象时 |
| 注意 | 池是**进程全局共享**，跨线程复用安全（有锁） | — |

**经验**：在 `onTouchEvent`、`RecyclerView` 滚动等高频路径上直接 `new Message()`，会因 GC 频繁造成掉帧抖动，这是很常见的隐性性能问题 `[补充]`。

---

## 五、Native 层：epoll + eventfd 的阻塞与唤醒

### 5.1 nativeInit：建立 epoll

```cpp
// frameworks/base/core/jni/android_os_MessageQueue.cpp
static jlong android_os_MessageQueue_nativeInit(JNIEnv* env, jclass clazz) {
    NativeMessageQueue* nativeMessageQueue = new NativeMessageQueue();
    ...
    return reinterpret_cast<jlong>(nativeMessageQueue);
}

NativeMessageQueue::NativeMessageQueue()
        : mPollEnv(NULL), mPollObj(NULL), mExceptionObj(NULL) {
    mLooper = Looper::getForThread();
    if (mLooper == NULL) {
        mLooper = new Looper(false);          // false = 不允许不带 callback 的 fd
        Looper::setForThread(mLooper);
    }
}

// system/core/libutils/Looper.cpp
Looper::Looper(bool allowNonCallbacks) {
    mWakeEventFd.reset(eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC));   // 新版：eventfd
    rebuildEpollLocked();     // epoll_create1(EPOLL_CLOEXEC) + epoll_ctl ADD mWakeEventFd
}
```

> 早期 Android 版本用的是 **pipe**（一个读端一个写端），后来改为 **eventfd**（更轻量，只占一个 fd，内核计数器语义）。很多网上文章还写着 pipe，面试时能指出这个演进是加分项 `[补充]`。

### 5.2 nativeWake：写 eventfd

```cpp
static void android_os_MessageQueue_nativeWake(JNIEnv* env, jclass clazz, jlong ptr) {
    NativeMessageQueue* nativeMessageQueue = reinterpret_cast<NativeMessageQueue*>(ptr);
    nativeMessageQueue->wake();
}
void NativeMessageQueue::wake() { mLooper->wake(); }

void Looper::wake() {
    uint64_t inc = 1;
    // 往 eventfd 写一个 8 字节的 1，内核计数器 +1，epoll 感知 EPOLLIN
    ssize_t nWrite = TEMP_FAILURE_RETRY(write(mWakeEventFd.get(), &inc, sizeof(uint64_t)));
    if (nWrite != sizeof(uint64_t)) {
        if (errno != EAGAIN) { ALOGE("Could not write wake signal: %s", strerror(errno)); }
    }
}
```

### 5.3 nativePollOnce：epoll_wait 阻塞

```cpp
static void android_os_MessageQueue_nativePollOnce(JNIEnv* env, jobject obj,
        jlong ptr, jint timeoutMillis) {
    NativeMessageQueue* nativeMessageQueue = reinterpret_cast<NativeMessageQueue*>(ptr);
    nativeMessageQueue->pollOnce(env, obj, timeoutMillis);
}

void NativeMessageQueue::pollOnce(JNIEnv* env, jobject pollObj, int timeoutMillis) {
    mPollEnv = env; mPollObj = pollObj;
    mLooper->pollOnce(timeoutMillis);    // 内部循环调用 pollInner
    mPollObj = NULL; mPollEnv = NULL;
    if (mExceptionObj) { env->Throw(mExceptionObj); ... }
}

int Looper::pollOnce(int timeoutMillis, int* outFd, int* outEvents, void** outData) {
    int result = 0;
    for (;;) {
        // 先处理"没有 fd 的纯回调"（mResponses），再 pollInner
        while (mResponseIndex < mResponses.size()) { ... }
        if (result != 0) return result;
        result = pollInner(timeoutMillis);
    }
}

int Looper::pollInner(int timeoutMillis) {
    // 【核心】epoll_wait：只有三种情况返回
    //   1) 超时返回 0       2) 有 fd 就绪返回 >0      3) 出错返回 -1（errno）
    int eventCount = epoll_wait(mEpollFd.get(), eventItems, EPOLL_MAX_EVENTS, timeoutMillis);
    ...
    for (int i = 0; i < eventCount; i++) {
        int fd = eventItems[i].data.fd;
        uint32_t epollEvents = eventItems[i].events;
        if (fd == mWakeEventFd.get()) {
            if (epollEvents & EPOLLIN) {
                awoken();          // 把 eventfd 的计数读走，避免一直 EPOLLIN
            }
        } else {
            // 其他 fd（DisplayEventReceiver 的 VSync socket、input fd 等）
            pushResponse(events, mRequests.valueAt(i));
        }
    }
    // 【关键】被唤醒后，先跑 native 层注册的 fd 回调，再返回 Java 取 Message
    for (size_t i = 0; i < mResponses.size(); i++) {
        Response& response = mResponses.editItemAt(i);
        if (response.request.ident == POLL_CALLBACK) {
            response.request.callback->handleEvent(fd, events, data);  // ← input/VSync 在这回调
        }
    }
    ...
    return result;
}
```

**"MessageQueue 心系两界"**：一个 `MessageQueue` 同时是 **Java 消息队列**和 **native epoll 循环**的载体。`epoll_wait` 被唤醒后，`pollInner` 有两类事件要处理：

1. **`mWakeEventFd`** 就绪 → 是 Java 层 `enqueueMessage` 触发的 `nativeWake`，说明有新 `Message`，返回 Java 层 `next()` 取消息；
2. **外部 fd 就绪**（`ident == POLL_CALLBACK`）→ 是通过 `Looper::addFd` 注册进来的 native 回调，最典型的就是 **`InputEventReceiver`（触摸/按键）**和 **`DisplayEventReceiver`（VSync）**——它们**不走 `Message` 队列**，而是直接在 epoll 回调里处理。

这就解释了一个经典疑问：**为什么触摸事件和 `Handler` 消息能在同一个主线程里有序调度？** 因为它们底层跑的是**同一个 epoll 循环**：Handler 消息靠 eventfd 唤醒、input/VSync 靠各自的 fd 唤醒，全部在主线程这一个线程上"谁就绪谁先跑"。

> 历史细节：Android 4.0 时代唤醒用的是 **pipe**（`mWakeReadPipeFd`/`mWakeWritePipeFd`，write 端写一个字节打断 `epoll_wait`），后来换成更轻量的 **eventfd**（一次写 8 字节），二者语义相同。

### 5.4 timeoutMillis 三态语义

| `nextPollTimeoutMillis` | 含义 | 何时设置 |
| --- | --- | --- |
| `-1` | **无限等待**，只能被 `nativeWake` 唤醒 | 队列为空，或屏障后无异步消息 |
| `0` | 立即返回，不阻塞 | 刚进入循环 / 刚执行完 IdleHandler |
| `> 0`（上限 `Integer.MAX_VALUE`） | **有限等待**到下一个消息到期 | 队头消息未到期 |

### 5.5 完整时序图：从 sendMessage 到 dispatchMessage

```
线程 A（任意线程）                      线程 B（Looper 所在线程，如主线程）
    │                                              │
    │ handler.sendMessageDelayed(msg, 1000)        │  Looper.loop()
    │   └─▶ sendMessageAtTime(msg, uptime+1000)    │    └─▶ queue.next()
    │         └─▶ Handler.enqueueMessage()         │          │
    │               msg.target = this              │          ├─ nativePollOnce(ptr, -1)
    │               if (mAsynchronous)             │          │     └─▶ Looper::pollInner(-1)
    │                   msg.setAsynchronous(true)  │          │           └─▶ epoll_wait(fd, -1)
    │         └─▶ MessageQueue.enqueueMessage()    │          │                  ⏸ 线程休眠, 让出 CPU
    │               synchronized(this) {           │          │                  (TASK_INTERRUPTIBLE)
    │                 按 when 插入单链表           │          │
    │                 needWake = mBlocked && ...   │          │
    │               }                              │          │
    │         └─▶ if (needWake) nativeWake(mPtr) ──┼──────────┼──▶ Looper::wake()
    │                                              │          │      write(mWakeEventFd, &1, 8)
    │                                              │          │      ↓ 内核：fd 就绪
    │                                              │          │    epoll_wait 返回
    │                                              │          │    awoken() 读走 eventfd
    │                                              │          ├─ synchronized: 取 mMessages
    │                                              │          │   若 now >= msg.when → 出队
    │                                              │    ◀─────┴─ return msg
    │                                              │
    │                                              ├─ logging.println(">>>>> Dispatching to ...")
    │                                              ├─ msg.target.dispatchMessage(msg)
    │                                              │     ├─ msg.callback != null → callback.run()
    │                                              │     ├─ mCallback != null    → Callback.handleMessage()
    │                                              │     └─ else                 → handleMessage(msg)
    │                                              ├─ logging.println("<<<<< Finished to ...")
    │                                              └─ msg.recycleUnchecked()  → 归还对象池
```

### 5.6 为什么 Looper.loop() 死循环不会卡死主线程（必考）

这是**面试中出现频率最高**的问题，需要从 4 个层次回答：

1. **阻塞点在内核，不在 Java**：无消息时主线程阻塞在 `nativePollOnce → epoll_wait`，这是**系统调用**，线程状态变为 `TASK_INTERRUPTIBLE`，**被移出 CPU 运行队列，完全不占用 CPU**。它不是 `while(true){}` 的忙等。
2. **Linux 进程调度**：主线程休眠期间，CPU 被调度给其他线程/进程（Binder 线程、渲染线程、其他 App）。只有当 eventfd / VSync socket / input fd 有事件时，内核才唤醒主线程。
3. **Binder 线程是"另一条腿"**：`ActivityThread.main()` 在 `Looper.loop()` **之前**通过 `thread.attach(false)` 建好 Binder 通道并创建了 Binder 线程池。AMS 的回调运行在 Binder 线程，Binder 线程通过 `H`（Handler）把消息塞进主线程队列并 `nativeWake`，主线程因此被唤醒执行 `Activity.onCreate()` 等。**死循环之外还能做事，是因为有 Binder 线程在往队列里投消息**。
4. **ANR 与死循环无关**：ANR 判定的是"某条消息/某个输入事件**处理超时**"，而不是"线程在循环"。相反，**如果 `loop()` 退出，App 就结束了**（`main()` 末尾紧跟 `throw new RuntimeException("Main thread loop unexpectedly exited")`）。

一句话总结：**Android 是事件驱动系统，整个 App 的生命周期都运行在这个消息循环里；循环本身不耗 CPU，耗 CPU 的是你在 `handleMessage` 里写的耗时代码。**

---

## 六、Handler：发送与分发

### 6.1 发送链路：所有方法最终收敛到 sendMessageAtTime

```java
public final boolean post(Runnable r)            { return sendMessageDelayed(getPostMessage(r), 0); }
public final boolean postDelayed(Runnable r, long delayMillis) { return sendMessageDelayed(getPostMessage(r), delayMillis); }
public final boolean sendMessage(Message msg)    { return sendMessageDelayed(msg, 0); }
public final boolean sendEmptyMessage(int what)  { return sendEmptyMessageDelayed(what, 0); }

public final boolean sendMessageDelayed(Message msg, long delayMillis) {
    if (delayMillis < 0) delayMillis = 0;
    return sendMessageAtTime(msg, SystemClock.uptimeMillis() + delayMillis);
}

public boolean sendMessageAtTime(Message msg, long uptimeMillis) {
    MessageQueue queue = mQueue;
    if (queue == null) { /* 打日志 */ return false; }
    return enqueueMessage(queue, msg, uptimeMillis);
}

private boolean enqueueMessage(MessageQueue queue, Message msg, long uptimeMillis) {
    msg.target = this;                       // ← 关键：绑定处理者
    if (mAsynchronous) {
        msg.setAsynchronous(true);           // ← 异步 Handler 发出的都是异步消息
    }
    return queue.enqueueMessage(msg, uptimeMillis);
}

private static Message getPostMessage(Runnable r) {
    Message m = Message.obtain();
    m.callback = r;                          // post 的 Runnable 存在 callback 里
    return m;
}
```

### 6.2 三级分发：dispatchMessage

```java
public void dispatchMessage(@NonNull Message msg) {
    if (msg.callback != null) {
        handleCallback(msg);                 // ① post(Runnable) → 直接 run()
    } else {
        if (mCallback != null) {
            if (mCallback.handleMessage(msg)) return;   // ② Handler.Callback，返回 true 则拦截
        }
        handleMessage(msg);                  // ③ 子类覆写的 handleMessage
    }
}
private static void handleCallback(Message message) { message.callback.run(); }
```

**优先级**：`msg.callback`（Runnable） > `mCallback`（`Handler.Callback`，返回 true 拦截） > `handleMessage()`。

> 工程技巧：给主线程的 Handler 设置一个返回 `false` 的 `Handler.Callback`，可以在不影响正常业务的前提下"偷看/改写"所有经过主线程的消息，很多埋点/监控框架这么干 `[补充]`。

### 6.3 发送方式对比

| 方法 | 时间基准 | 是否插队 | 典型场景 | 备注 |
| --- | --- | --- | --- | --- |
| `sendMessage(msg)` | `uptimeMillis + 0` | 否（按 when=now 入队尾部） | 传数据结构化消息 | 需要 `Message.obtain()` |
| `post(Runnable)` | 同上 | 否 | 切回主线程执行一段代码 | 内部包装 `Message.callback` |
| `postDelayed(r, d)` | `uptime + d` | 否 | 延时任务 | **不精确**，见第九节 |
| `sendMessageAtFrontOfQueue` | `0` | **是**（强制队头） | 极高优先级任务 | 滥用会造成"消息饥饿"，慎用 |
| `postAtTime(r, uptimeMillis)` | 绝对 uptime | 按绝对时间排序 | 多任务按绝对时序排列 | 需自行计算 uptime |
| `runOnUiThread(r)` | — | 否 | Activity 中切主线程 | 已在主线程则直接 `run()`，不经过队列 |
| `View.post(r)` | — | 否 | 依赖 View 已布局完成后执行 | **未 attach 时走 RunQueue 缓存**，在 `performTraversals` 中执行 `[补充]` |

### 6.4 Handler 内存泄漏与正确写法

**泄漏链**：`Activity` ← 非静态匿名内部类 `Handler`（隐式持有 `this$0`） ← `Message.target` ← `MessageQueue.mMessages`。延时消息在队列中存活期间，整条链都无法回收。

**标准写法**：

```java
// 写法一：静态内部类 + WeakReference
private static class SafeHandler extends Handler {
    private final WeakReference<Activity> mRef;
    SafeHandler(Looper looper, Activity activity) {
        super(looper);
        mRef = new WeakReference<>(activity);
    }
    @Override public void handleMessage(Message msg) {
        Activity a = mRef.get();
        if (a == null || a.isFinishing()) return;
        // ...
    }
}

// 写法二：静态 Handler + 在 onDestroy 清空消息（最推荐，彻底）
@Override protected void onDestroy() {
    super.onDestroy();
    mHandler.removeCallbacksAndMessages(null);   // token=null → 移除该 Handler 的所有消息
}
```

> `Handler` 构造中 `FIND_POTENTIAL_LEAKS` 为 true 时，若检测到匿名/成员/局部内部类且非 static，会 `Log.w` 提示 "The following Handler class should be static or leaks might occur"。

**LeakCanary 检测原理简述**：`Activity.onDestroy()` 后把 Activity 包成 `KeyedWeakReference`（带 key + 引用队列），**等主线程空闲**（`Looper.myQueue().addIdleHandler`）再延迟一段时间去 `ReferenceQueue` 里查；若未出现 → 触发一次 GC 再查；若仍未出现 → 认为泄漏，dump hprof 并用 HAHA 解析出最短引用链（`ShortestPath`），最终展示泄漏路径。用 IdleHandler 是为了保证 dump 发生在主线程空闲时，且避免 GC 恰好在 Activity 还被使用的瞬间发生 `[补充]`。

---

## 七、同步屏障与异步消息：UI 刷新优先级的保障

### 7.1 什么是同步屏障

**同步屏障（Sync Barrier）就是一个 `target == null` 的 Message**。它没有处理者，本身永远不会被执行，唯一的语义是："**挡在它后面的同步消息，全部暂停，只放行异步消息**"。

```java
// MessageQueue.java（hidden API，@UnsupportedAppUsage）
public int postSyncBarrier(long when) {
    synchronized (this) {
        final int token = mNextBarrierToken++;
        final Message msg = Message.obtain();
        msg.markInUse();
        msg.when = when;
        msg.arg1 = token;            // ← token 存在 arg1，用于后续移除
        // ⚠️ 注意：这里【不设置 msg.target】，target 保持 null

        Message prev = null;
        Message p = mMessages;
        if (when != 0) {
            while (p != null && p.when <= when) { prev = p; p = p.next; }
        }
        if (prev != null) { msg.next = p; prev.next = msg; }
        else              { msg.next = p; mMessages = msg; }
        return token;                // 返回 token 供 removeSyncBarrier 使用
    }
    // ⚠️ 注意：postSyncBarrier 内部【不会】调用 nativeWake，因为屏障的目的就是"挡住"队列
}

public void removeSyncBarrier(int token) {
    synchronized (this) {
        Message prev = null;
        Message p = mMessages;
        while (p != null && (p.target != null || p.arg1 != token)) { prev = p; p = p.next; }
        final boolean needWake;
        if (prev != null) {
            prev.next = p.next;
            needWake = false;                            // 屏障没在队头，说明还没轮到它
        } else {
            mMessages = p.next;
            needWake = mMessages == null || mMessages.target != null;   // 队头是普通消息才需唤醒
        }
        if (needWake && !mQuitting) nativeWake(mPtr);
    }
}
```

### 7.2 屏障工作原理示意（ASCII）

```
插入屏障前（Looper 正常取队头）：
  mMessages ─▶ [msgA when=100, sync] ─▶ [msgB when=110, sync] ─▶ [msgC when=120, async]
                   ▲
                   └─ next() 返回 msgA，正常执行

插入 postSyncBarrier(now) 后：
  mMessages ─▶ [BARRIER target=null] ─▶ [msgA when=100, sync] ─▶ [msgB when=110, sync] ─▶ [msgC when=120, async]
                   │
                   └─ next() 发现 target==null → do{...}while(!isAsynchronous())
                       跳过 msgA、msgB（同步），只找 msgC（异步）
                       → 返回 msgC
                       若整条链没有异步消息 → nextPollTimeoutMillis = -1 → epoll 无限睡眠

removeSyncBarrier(token) 后：
  mMessages ─▶ [msgA when=100, sync] ─▶ [msgB when=110, sync] ─▶ [msgC when=120, async]
                   ▲ 恢复常规调度，并 nativeWake 唤醒
```

### 7.3 Choreographer + 同步屏障：为什么 UI 刷新能插队

```java
// ViewRootImpl.java
void scheduleTraversals() {
    if (!mTraversalScheduled) {
        mTraversalScheduled = true;
        // ① 插入同步屏障：此后所有【同步消息】被挡住
        mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();
        // ② 请求 VSync，VSync 到来后执行 mTraversalRunnable（measure/layout/draw）
        mChoreographer.postCallback(Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null);
    }
}

// Choreographer.java
private void postCallbackDelayedInternal(int callbackType, Object action, Object token, long delayMillis) {
    synchronized (mLock) {
        final long now = SystemClock.uptimeMillis();
        final long dueTime = now + delayMillis;
        mCallbackQueues[callbackType].addCallbackLocked(dueTime, action, token);
        if (dueTime <= now) {
            scheduleFrameLocked(now);            // 走 VSync 请求
        } else {
            Message msg = mHandler.obtainMessage(MSG_DO_SCHEDULE_CALLBACK, action);
            msg.arg1 = callbackType;
            msg.setAsynchronous(true);           // ★ 设为异步消息，才能穿过屏障
            mHandler.sendMessageAtTime(msg, dueTime);
        }
    }
}

// ViewRootImpl.java
final class TraversalRunnable implements Runnable {
    @Override public void run() { doTraversal(); }
}
void doTraversal() {
    if (mTraversalScheduled) {
        mTraversalScheduled = false;
        // ③ 移除屏障，恢复同步消息执行
        mHandler.getLooper().getQueue().removeSyncBarrier(mTraversalBarrier);
        performTraversals();                     // 真正的 measure/layout/draw
    }
}
```

**VSync 链路（简版）**：`Choreographer` 通过 `DisplayEventReceiver` 与 SurfaceFlinger 建立一对 **socket（BitTube）**；`nativeInit` 把读端 `mReceiveFd` 通过 `Looper::addFd()` 注册进**主线程的 native Looper（同一个 epoll 实例）**。VSync 到来时 SurfaceFlinger 写 `mSendFd` → 主线程 `epoll_wait` 返回 → `handleEvent` → `dispatchVsync` → Java 层 `onVsync()` → 执行 traversal。**注意：VSync 唤醒主线程的 fd 与 `mWakeEventFd` 是同一个 epoll 监听集合里的两个不同 fd**，这就是"一个线程一个 epoll，多个事件源统一管理"的设计价值。

### 7.4 同步屏障 / 异步消息 关键对比

| 维度 | 同步消息（默认） | 异步消息 `setAsynchronous(true)` |
| --- | --- | --- |
| 标识 | `flags & FLAG_ASYNCHRONOUS == 0` | `FLAG_ASYNCHRONOUS` 置位 |
| 屏障存在时 | 被跳过，不执行 | 优先被取出执行 |
| 常见来源 | 绝大多数 App/Framework 消息 | Choreographer 的 VSync/动画回调、`Handler.createAsync()` |
| 创建方式 | 常规 `sendMessage/post` | `msg.setAsynchronous(true)` 或 `Handler.createAsync(looper)`(API 28+) `[补充]` |
| 风险 | 屏障泄漏时被永久饿死 | 过多异步消息会挤占 UI 刷新之外的调度 |

### 7.5 屏障泄漏：危害与排查

**危害**：`postSyncBarrier()` 后如果因为异常/分支没有配对的 `removeSyncBarrier()`，屏障会永久停留在队列中，其后的**所有同步消息永远不会被分发** → 主线程"看起来活着"（`epoll_wait` 阻塞或只处理异步消息）但 App 完全卡死、无响应、也不会立刻 ANR（因为 ANR 判定依赖消息处理），表现为"黑屏/白屏不崩溃"。这是最阴险的一类问题。

**排查手段**：
1. `Looper.setMessageLogging` 看 `>>>>> Dispatching` 是否停止。
2. dump 消息队列内容：`MessageQueue#dump(Printer, prefix)`（不同 ROM 下可通过 `dumpsys` 相关命令触发），看队头是否有 `target=null` 的 Message `[补充]`。
3. Systrace / Perfetto 看主线程 `Looper.dispatch` 段是否长时间空缺。
4. 自查所有 `postSyncBarrier` 调用点是否都在 `finally` 或对等分支中移除。

---

## 八、IdleHandler：消息队列的空闲回调

### 8.1 定义与接口

```java
public static interface IdleHandler {
    /**
     * 返回 true  → 保留在 mIdleHandlers 中，下次空闲继续回调（需自己手动 remove 移除）
     * 返回 false → 执行完后自动从 mIdleHandlers 移除（一次性）
     */
    boolean queueIdle();
}

public void addIdleHandler(@NonNull IdleHandler handler) {
    if (handler == null) throw new NullPointerException("Can't add a null IdleHandler");
    synchronized (this) { mIdleHandlers.add(handler); }
}
public void removeIdleHandler(@NonNull IdleHandler handler) {
    synchronized (this) { mIdleHandlers.remove(handler); }
}
```

注册入口：`Looper.myQueue().addIdleHandler(...)`（主线程即 `Looper.getMainLooper().getQueue()`）。

### 8.2 执行时机（极易被问倒）

触发条件（在 `next()` 内同时满足）：
1. `pendingIdleHandlerCount < 0`，即**本次 `next()` 调用的第一次迭代**（`next()` 返回一条消息后，Looper 会再次调用 `next()`，计数器重置为 -1）；
2. 当前"空闲"，即 `mMessages == null`（队列空）**或** `now < mMessages.when`（队头消息尚未到期）。

执行后 `pendingIdleHandlerCount = 0`，**因此本次 `next()` 内不会重复执行**——这就是为什么"返回 true 的 IdleHandler 不会造成死循环"，但**它会在下一次 `next()` 的空闲期再次执行**。

**执行流程图**：

```
next() 被调用 (pendingIdleHandlerCount = -1)
   │
   ├─ nativePollOnce(ptr, 0)
   ├─ synchronized {
   │     取 msg = mMessages
   │     ├─ 到期 → markInUse, return msg  ─────────▶ 本次 next() 结束，不跑 IdleHandler
   │     ├─ 未到期 → nextPollTimeoutMillis = when-now
   │     └─ 队列空 → nextPollTimeoutMillis = -1
   │
   │     空闲判定: mMessages==null || now<mMessages.when  ✔
   │     pendingIdleHandlerCount = mIdleHandlers.size()
   │     if (<=0) { mBlocked = true; continue; }   ──▶ 回到顶部休眠
   │     拷贝 mPendingIdleHandlers 数组（最小容量 4）
   │  }
   │
   ├─ for 循环执行 queueIdle()（不持锁！）
   │     ├─ 返回 false → mIdleHandlers.remove(idler)
   │     └─ 返回 true  → 保留
   ├─ pendingIdleHandlerCount = 0
   └─ nextPollTimeoutMillis = 0  ──▶ 立刻再查一次（IdleHandler 期间可能来了新消息）
```

### 8.3 返回值对比

| `queueIdle()` 返回 | 行为 | 适用 | 风险 |
| --- | --- | --- | --- |
| `false` | 执行后自动移除，**一次性** | 绝大多数场景：延迟初始化、预加载、GC 触发 | 无 |
| `true` | 常驻，每次空闲都执行 | 需要"只要空闲就做一点"的任务（如分批处理大任务、空闲期刷缓存） | 若任务耗时 → **主线程持续无法休眠，耗电、影响流畅度**；不用时必须 `removeIdleHandler` |

### 8.4 Framework 中的真实使用

```java
// ① ActivityThread：空闲时触发一次 GC + 清理资源
final GcIdler mGcIdler = new GcIdler();
void scheduleGcIdler() {
    if (!mGcIdlerScheduled) {
        mGcIdlerScheduled = true;
        Looper.myQueue().addIdleHandler(mGcIdler);
    }
    mH.removeMessages(H.GC_WHEN_IDLE);
}
final class GcIdler implements MessageQueue.IdleHandler {
    @Override public final boolean queueIdle() {
        doGcIfNeeded();
        purgePendingResources();
        return false;            // 一次性
    }
}

// ② Instrumentation.waitForIdle(Runnable)：测试用的"等主线程空闲"
public void waitForIdle(Runnable recipient) {
    mMessageQueue.addIdleHandler(new Idler(recipient));
    // 关键：若主线程已空闲，新加的 IdleHandler 不会被触发，
    // 所以必须再 post 一个空消息，制造一次 next() 迭代来驱动 idle 回调
    mThread.getHandler().post(new EmptyRunnable());
}

// ③ LeakCanary：等主线程空闲再做 heap dump 分析，避免干扰前台体验 [补充]
Looper.myQueue().addIdleHandler(new MessageQueue.IdleHandler() {
    @Override public boolean queueIdle() {
        postToBackgroundWithDelay(retryable, failedAttempts);
        return false;
    }
});
```

### 8.5 典型场景与坑

**适用场景**：
- 启动优化：`Application/Activity` 中非首屏必需的初始化（如三方 SDK 预加载、日志上报器）挪到 IdleHandler。
- 批量任务/延迟预取：空闲时预加载下一页数据、预热 WebView。
- `Bitmap`/资源缓存清理：空闲时 trim。
- 依赖 View 已完成布局的操作（比 `View.post` 更"晚"，一定在队列空闲时）。

**坑**：
1. **不保证执行**：如果主线程一直忙，IdleHandler 可能长时间得不到执行；**不能放关键逻辑**。
2. **返回 true 的耗时任务会拖死主线程**：`queueIdle()` 在主线程执行，一次跑 100ms 就会吃掉 6 帧。
3. **执行顺序不保证**：`mIdleHandlers` 是 `ArrayList`，遍历顺序即注册顺序。
4. **单次 `next()` 只跑一批**：如果 IdleHandler 里又 post 了消息，会在下一次迭代才处理。
5. **子线程 Looper 也有 IdleHandler**：`Looper.myQueue()` 拿到的是当前线程的队列。

---

## 九、延迟消息的精度与时间基准

### 9.1 为什么 postDelayed 不精确

1. **前面有消息在排队**：单链表按 `when` 排序，但你前面的消息可能耗时很久，你的消息只能等。
2. **主线程被其他任务占用**：即使轮到你，若此刻正在执行一个耗时消息，仍要等它结束。
3. **`next()` 的调度粒度**：`nextPollTimeoutMillis` 只保证"至少等这么久"，醒来后还要重新加锁、遍历链表、`SystemClock.uptimeMillis()` 再判断。
4. **屏障**：同步屏障期间同步消息根本不会被取。
5. **系统负载 / GC / 锁竞争 / 深度睡眠**：都会让实际执行时间晚于预期。

### 9.2 时间基准对比（重要）

| API | 基准 | 是否含深度睡眠 | 用途 |
| --- | --- | --- | --- |
| `SystemClock.uptimeMillis()` | 开机至今 | **不含**深度睡眠时间 | **Handler 的时间基准**（`sendMessageAtTime`） |
| `SystemClock.elapsedRealtime()` | 开机至今 | 含深度睡眠 | 计算真实流逝时间 |
| `System.currentTimeMillis()` | 墙上时钟 | 含 | 可被用户/NTP 修改，**不可用于计时** |

**推论**：因为 Handler 用 `uptimeMillis`，而 `uptimeMillis` 在设备深度睡眠（screen off 且 CPU suspend）时**不增长**，所以 `postDelayed(10 分钟)` 发出的消息，如果中途手机睡了 30 分钟，实际会在 30+10 分钟后才执行。这既是坑（定时任务不准）也是优点（省电，睡眠时不会因为定时器唤醒 CPU）。

### 9.3 需要准点时怎么办

| 需求 | 方案 |
| --- | --- |
| 短延时、前台、精度要求一般 | `Handler.postDelayed` |
| 需要真实时间、允许唤醒 CPU | `AlarmManager.setWindow` / `setExact` |
| Doze 模式下仍需触发 | `AlarmManager.setExactAndAllowWhileIdle`（有最短间隔限制，约 9 分钟/15 分钟档） |
| 需要保证执行完 | `WorkManager`（带约束的持久化任务）+ 前台服务 |
| UI 相关的定时（动画/帧同步） | `Choreographer.postFrameCallback`，不要自己算 16ms |

**经验**：用 Handler 做"秒级轮询/心跳"不可靠；用 `postDelayed` 递归调用实现轮询还要注意每次执行耗时会累积漂移，正确做法是每次重新计算 `nextTime - SystemClock.uptimeMillis()` `[补充]`。

---

## 十、HandlerThread / IntentService / AsyncTask

### 10.1 HandlerThread：自带 Looper 的线程

```java
public class HandlerThread extends Thread {
    int mPriority; int mTid = -1; Looper mLooper;

    @Override public void run() {
        mTid = Process.myTid();
        Looper.prepare();                        // ① 创建 Looper + MessageQueue
        synchronized (this) {
            mLooper = Looper.myLooper();
            notifyAll();                         // ② 唤醒阻塞在 getLooper() 的调用方
        }
        Process.setThreadPriority(mPriority);
        onLooperPrepared();                      // ③ 子线程回调，不可做 UI 操作
        Looper.loop();                           // ④ 开启循环
        mTid = -1;
    }

    public Looper getLooper() {
        if (!isAlive()) return null;
        synchronized (this) {
            while (isAlive() && mLooper == null) {
                try { wait(); } catch (InterruptedException e) { }   // ★ 阻塞等待 Looper 就绪
            }
        }
        return mLooper;
    }
    public boolean quit()       { Looper l = getLooper(); if (l != null) { l.quit(); return true; } return false; }
    public boolean quitSafely() { Looper l = getLooper(); if (l != null) { l.quitSafely(); return true; } return false; }
}
```

**它解决了两个真实问题**：
1. 子线程里手写 `Looper.prepare()` 的样板代码；
2. **线程安全**：`getLooper()` 内部 `wait()`，保证在 `run()` 里 Looper 创建完成前，调用方拿不到 `null`，从而 `new Handler(handlerThread.getLooper())` 一定安全。

**使用注意**：
- 必须 `start()` 后才能 `getLooper()`（否则 `isAlive()` 为 false 直接返 null）。
- 不用时 `quitSafely()`，否则线程泄漏。
- 串行执行，单个耗时任务会阻塞后续消息；适合"串行后台任务队列"（如数据库写入、日志落盘）。

### 10.2 IntentService：Service 壳 + HandlerThread

```java
public abstract class IntentService extends Service {
    private volatile Looper mServiceLooper;
    private volatile ServiceHandler mServiceHandler;

    public void onCreate() {
        super.onCreate();
        HandlerThread thread = new HandlerThread("IntentService[" + mName + "]");
        thread.start();
        mServiceLooper = thread.getLooper();
        mServiceHandler = new ServiceHandler(mServiceLooper);   // 绑定到子线程 Looper
    }

    @Override public void onStart(Intent intent, int startId) {
        Message msg = mServiceHandler.obtainMessage();
        msg.arg1 = startId;
        msg.obj = intent;
        mServiceHandler.sendMessage(msg);                        // 串行入队
    }

    private final class ServiceHandler extends Handler {
        @Override public void handleMessage(Message msg) {
            onHandleIntent((Intent) msg.obj);                    // ★ 运行在子线程
            stopSelf(msg.arg1);                                  // ★ 带 startId，等消息全部处理完才真正 stop
        }
    }
}
```

**要点**：
- `onHandleIntent` 运行在 HandlerThread 子线程，可放耗时操作；**任务串行**。
- `stopSelf(int startId)` 与 `stopSelf()` 不同：带 startId 会先校验"最近一次启动的 startId 是否等于它"，不等则不停止，保证队列中后续任务还能执行。
- 全部任务执行完自动停止 Service，无需手动 `stopSelf`。
- 进程优先级高于普通线程（是 Service），后台更不容易被杀。
- Android 8.0+ 后台 Service 受限，**官方已弃用，推荐 `JobIntentService` / `WorkManager`** `[补充]`。

### 10.3 AsyncTask：线程池 + Handler 的封装

```java
// 两个线程池 + 一个主线程 Handler
private static volatile Executor sDefaultExecutor = SERIAL_EXECUTOR;

private static class SerialExecutor implements Executor {
    final ArrayDeque<Runnable> mTasks = new ArrayDeque<Runnable>();
    Runnable mActive;
    public synchronized void execute(final Runnable r) {
        mTasks.offer(new Runnable() {
            public void run() {
                try { r.run(); } finally { scheduleNext(); }   // 串行：一个跑完才取下一个
            }
        });
        if (mActive == null) scheduleNext();
    }
    protected synchronized void scheduleNext() {
        if ((mActive = mTasks.poll()) != null) THREAD_POOL_EXECUTOR.execute(mActive);
    }
}

public static final Executor THREAD_POOL_EXECUTOR = new ThreadPoolExecutor(
        CORE_POOL_SIZE /* CPU_COUNT + 1 */, MAXIMUM_POOL_SIZE /* CPU*2+1 */,
        1, TimeUnit.SECONDS, new LinkedBlockingQueue<Runnable>(128), sThreadFactory);

// 结果回传主线程
private Result postResult(Result result) {
    Message message = getHandler().obtainMessage(MESSAGE_POST_RESULT,
            new AsyncTaskResult<Result>(this, result));
    message.sendToTarget();
    return result;
}
private static class InternalHandler extends Handler {
    public InternalHandler() { super(Looper.getMainLooper()); }   // ★ 绑定主线程 Looper
    ...
}
```

**关键结论**：
- `AsyncTask = 1 个串行调度器（SerialExecutor）+ 1 个真正执行线程池（THREAD_POOL_EXECUTOR）+ 1 个主线程 Handler`。
- 默认**串行**执行（Android 3.0 起）；要并行用 `executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR, params)`。
- 必须在主线程加载类（因为静态 `InternalHandler` 需要主线程 Looper；Android 4.1+ `ActivityThread.main()` 已自动 `AsyncTask.init()`）、主线程创建、主线程 `execute()`。
- 一个实例只能 `execute()` 一次，否则 `IllegalStateException`。
- `cancel(true)` 只是设置 `mCancelled` + 调用 `FutureTask.cancel`（本质 `interrupt`），**不能真正打断已在跑的任务**。
- 内部类持有外部 Activity → 长任务导致内存泄漏；**已被官方 deprecated（API 30）**，推荐 Kotlin 协程 / `Executor` + `LiveData` `[补充]`。

### 10.4 四者对比总表

| 维度 | HandlerThread | IntentService | AsyncTask | 普通线程池 `ThreadPoolExecutor` |
| --- | --- | --- | --- | --- |
| 本质 | Thread + Looper + MessageQueue | Service + HandlerThread | 2 个线程池 + Handler | 纯 Java 线程池 |
| 执行线程 | 自带子线程，串行 | 自带子线程，串行 | 默认串行，可指定并行 | 可并行，完全可控 |
| 能否更新 UI | 不能（需再 post 回主线程） | 不能 | **能**（`onPostExecute`/`onProgressUpdate` 在主线程） | 不能 |
| 进程优先级 | 普通线程 | **Service，优先级高** | 普通线程 | 普通线程 |
| 生命周期 | 需手动 `quit/quitSafely` | 任务完自动停止 | 需 cancel，否则泄漏 | 需 shutdown |
| 任务队列容量 | 无界 | 无界 | `LinkedBlockingQueue(128)` + 最大线程数，超限抛 `RejectedExecutionException` | 自定义 |
| 状态 | Alive | 已弃用（8.0 后台限制） | 已弃用（API 30） | 推荐 |
| 适用场景 | 串行后台任务（DB、日志） | 后台一次性 Intent 任务（历史方案） | 短耗时 + 需回主线程（历史方案） | 通用并发任务 |

### 10.5 主线程线程模型（理解一切的钥匙）

```
AMS (system_server)
   │  Binder IPC
   ▼
ApplicationThread（运行在 App 的 Binder 线程池）
   │  sendMessage / post
   ▼
主线程 MessageQueue
   │  Looper.loop() 取出
   ▼
ActivityThread.H.handleMessage()
   ├─ LAUNCH_ACTIVITY(100)   → handleLaunchActivity → Activity.onCreate/onStart/onResume
   ├─ PAUSE_ACTIVITY(101)    → Activity.onPause
   ├─ RESUME_ACTIVITY(107)   → Activity.onResume
   ├─ BIND_APPLICATION(110)  → Application.onCreate
   ├─ CREATE_SERVICE(114)    → Service.onCreate
   └─ RECEIVER(113)          → BroadcastReceiver.onReceive
```

**由此解释经典困惑**：为什么 `onCreate/onStart/onResume` 里 `getWidth()` 是 0？
因为 View 树的遍历（`performTraversals`）是**另一条消息**，此时还没执行；而 `view.post(runnable)` 把任务排到队列尾，等遍历那条消息执行完才轮到它，所以能拿到正确宽高。

---

## 十一、消息机制在 Framework 中的应用

| 应用点 | 机制 | 说明 |
| --- | --- | --- |
| `ActivityThread.H` | Handler + Binder 线程 | 把 AMS 的 Binder 回调从 Binder 线程切到主线程执行四大组件生命周期 |
| `ViewRootImpl.scheduleTraversals` | 同步屏障 + 异步消息 + VSync | 保证 UI 刷新优先于普通消息 |
| `Choreographer` | ThreadLocal + 异步消息 + native fd | 每个有 Looper 的线程一个实例；VSync 由 BitTube socket 唤醒同一 epoll |
| `InputDispatcher` / `InputEventReceiver` | `Looper::addFd` | 输入事件也是通过 fd 唤醒主线程 Looper `[补充]` |
| `Toast` | 需要 Looper | `TN` 内部 `new Handler(looper)`；子线程 Toast 必须先 `Looper.prepare()`，否则 `RuntimeException("Can't toast on a thread that has not called Looper.prepare()")` |
| `Dialog` | 需要 Looper | `ListenersHandler` 需要 Looper |
| `runOnUiThread` | Handler.post | 已在主线程则直接 `run()`，省一次入队 |
| `View.post` | Handler.post / RunQueue | 未 attach 时缓存到 `HandlerActionQueue`，在 `performTraversals` 时统一执行 `[补充]` |
| `ActivityThread.GcIdler` | IdleHandler | 空闲时 GC |
| `Instrumentation.waitForIdle` | IdleHandler | 测试框架等待主线程空闲 |
| `Looper.setMessageLogging` | Printer | 卡顿监控 / 调试日志 |
| `Handler.Callback` | 分发拦截 | 无侵入 hook 主线程消息 `[补充]` |

**子线程 Toast 的正确姿势（及为什么）**：

```java
new Thread(() -> {
    Looper.prepare();                         // 必须有 Looper
    Toast.makeText(ctx, "run on thread", Toast.LENGTH_SHORT).show();
    Looper.loop();                            // 必须有循环，否则 Toast 的 show/hide 无法被调度
}).start();
// 忘了 loop() → Toast 显示后无法隐藏（TN 的 HIDE 消息没人消费），且线程泄漏
```

---

## 十二、ANR 与消息机制

### 12.1 超时阈值（必背）

| 类型 | 超时 | 说明 |
| --- | --- | --- |
| `KeyDispatchTimeout`（输入事件/触摸/按键） | **5s** | 最常见；主线程 5s 内没能处理输入事件 |
| `BroadcastQueue` 前台广播 | **10s** | `onReceive()` 超时 |
| `BroadcastQueue` 后台广播 | **60s** | |
| `ActiveServices` 前台 Service | **20s** | `onCreate`/`onStartCommand` 等生命周期 |
| `ActiveServices` 后台 Service | **200s** | |
| `ContentProvider` publish | **10s** | `installContentProviders` 超时 `[补充]` |

### 12.2 ANR 与 Looper 的关系

```
1. 系统服务（InputDispatcher / AMS / BroadcastQueue）发起一个"超时计时"
       └─ AMS 通过 Binder 向 App 投递消息（输入事件 / 广播 / Service 生命周期）
2. 消息进入主线程 MessageQueue
3. 若此时主线程正在执行某个耗时消息（或直接被锁/IO/Binder 阻塞）
       → 该消息 5s/10s/20s 内得不到执行
4. 系统侧计时到期 → AMS.appNotResponding()
5. ① 写 /data/anr/traces.txt（所有线程堆栈）
   ② 输出 CPU 使用率、IO 等待
   ③ 弹出 ANR 对话框（部分 ROM 不弹）
```

**核心认知**：ANR 不是"Looper 死循环导致的"，而是"**某条消息处理太久，导致后续需要在阈值内完成的消息没被执行**"。所以：
- 主线程 `Thread.sleep(60000)` 会 ANR；
- 主线程**等一把被 Binder 线程持有的锁**也会 ANR（典型的"锁竞争型 ANR"，traces 里主线程状态是 `BLOCKED`）；
- 主线程大量 `Binder` 调用 / 磁盘 IO / 大对象 GC 都会导致 ANR。

### 12.3 用 setMessageLogging 检测卡顿（BlockCanary 原理）

`Looper.loop()` 在每条消息分发前后都会回调 `Printer.println()`，前缀固定为 `>>>>> Dispatching to` 与 `<<<<< Finished to`。据此可以无侵入地监控单条消息耗时：

```java
Looper.getMainLooper().setMessageLogging(new Printer() {
    private static final String START = ">>>>> Dispatching to";
    private static final String END   = "<<<<< Finished to";
    private long mStart;

    @Override public void println(String x) {
        if (x.startsWith(START)) {
            mStart = System.currentTimeMillis();
            // 启动一个延时任务（如 HandlerThread + postDelayed(threshold)）在阈值后抓主线程堆栈
            mStackSampler.startDump();
        } else if (x.startsWith(END)) {
            long cost = System.currentTimeMillis() - mStart;
            mStackSampler.cancelDump();                 // 未超时则取消
            if (cost > THRESHOLD /* 如 1000ms */) {
                reportBlock(cost, mStackSampler.getStacks());
            }
        }
    }
});
```

**原理要点**：一个线程只有一个 Looper；`mLogging` 在**每条** message 处理前后被调用；主线程卡顿一定发生在 `dispatchMessage` 里。

**该方案的已知缺陷与优化**：
- 缺陷 1：抓到的只是"最后那一刻"的堆栈，可能是表象（类似于 OOM 的堆栈不代表真凶）。→ **优化：采样周期内抓多个堆栈，按 hash 聚合，找出现次数最多的**。
- 缺陷 2：`println` 本身有字符串拼接开销，线上全量开启有性能成本。→ 只在灰度/采样开启。
- 缺陷 3：`Printer.println` 被系统占用（`ActivityThread` 里默认 `if(false)` 未启用），第三方设置会**覆盖**已有的 Printer。→ 应保存旧 Printer 并链式调用 `[补充]`。
- 缺陷 4：**只能监控 `dispatchMessage` 的耗时，监控不到 `IdleHandler` 的耗时**（IdleHandler 在 `next()` 里执行，前后没有 Printer 回调）`[补充]`。

### 12.4 监控方案对比

| 方案 | 原理 | 能抓到 | 局限 |
| --- | --- | --- | --- |
| `setMessageLogging`(BlockCanary/AndroidPerformanceMonitor) | Printer 前后打点 + 堆栈采样 | 单条消息耗时、堆栈 | 堆栈可能不准；有性能开销；覆盖旧 Printer |
| `Choreographer.postFrameCallback` | 统计两帧间隔 > 16.6ms 的倍数 | 掉帧/流畅度 | 抓不到具体堆栈，需配合其他方案 |
| ANR-WatchDog | 子线程 post 一个改值消息，`sleep` 后检查值是否被改 | ANR 结果（≥5s 级） | 只能判断"发生了"，无堆栈细节；有轮询开销 |
| `Looper.Observer`（API 29+，Android 10） | 官方回调 `messageDispatchStarting()/messageDispatched()/dispatchingThrewException()` | 每条消息耗时与队列信息 | 仅 API 29+；部分方法为 `@hide` `[补充]` |
| Looper 慢日志（`setSlowLogThresholdMs` 一类） | 框架内部对慢投递/慢分发打 Logcat | `Slow delivery` / `Slow dispatch` 警告 | 版本差异大，多为 hidden API `[补充]` |
| Matrix / 字节码插桩 | ASM 插桩方法出入口 | 精确到方法耗时 | 包体与编译成本 |
| `/data/anr/traces.txt` + FileObserver | 监听 ANR 文件生成 | 最权威的 ANR 现场 | 高版本权限受限 |
| Perfetto / Systrace | 内核+框架 trace | 最全面的时序 | 线下工具，无法线上 |

---

## 十三、主线程卡顿监控与量化指标

### 13.1 常用量化指标

| 指标 | 定义 | 参考阈值 |
| --- | --- | --- |
| 单条消息耗时 | `>>>>> Dispatching` → `<<<<< Finished` | 告警 ≥ 500ms；严重 ≥ 1000ms |
| 帧耗时 / 掉帧 | 两帧 `doFrame` 间隔 | > 16.6ms 即掉帧；> 700ms 为冻帧（Frozen Frame） |
| 慢帧率 | 帧耗时 > 16.6ms 的比例 | 与基线对比，关注 P95/P99 |
| ANR 率 | ANR 次数 / 日活 | 万分之一以下为优 |
| 主线程 CPU 占用 | 主线程 running 时间占比 | 持续 > 50% 需排查 |
| 主线程阻塞在 `epoll_wait` 的占比 | 越高说明越"闲"（好事） | — |
| 队列积压深度 | 队列中待处理消息数 | 突增说明生产 > 消费 |

### 13.2 排查手段清单

1. **线下**：CPU Profiler / Systrace / Perfetto（看主线程 `Looper.dispatch` 段宽度、锁等待、Binder 调用）。
2. **线下强制暴露**：`StrictMode`（线程策略检测磁盘读写/网络/慢调用；VM 策略检测 Activity 泄漏、SQLite 泄漏、实例数上限）。
3. **线上**：`setMessageLogging` 采样 + 堆栈聚合上报；`Choreographer` 帧回调统计掉帧。
4. **ANR 现场**：`adb pull /data/anr/traces.txt`（Android 10 以前可靠；之后建议 `adb bugreport`），重点看主线程状态：`RUNNABLE`（真忙）、`BLOCKED`（锁竞争）、`NATIVE`（Binder/IO）、`SUSPENDED`（GC）。
5. **无法拿 traces.txt 时**：用 ANR-WatchDog 或自研 watchdog 线程补位。

### 13.3 卡顿根因分类（排查时的思维导图）

```
主线程卡顿
├─ CPU 型
│   ├─ 自身耗时：复杂计算、JSON 解析、大循环、正则
│   ├─ GC：频繁分配（典型：循环里 new Message / new 对象）→ GC for Alloc / GC 线程抢占
│   └─ 渲染：布局层级深、onDraw 里创建对象、过度绘制
├─ 阻塞型
│   ├─ Binder 同步调用（AMS/PackageManager/getSystemService）耗时
│   ├─ 磁盘 IO / SQLite（尤其主线程 query、SharedPreferences.apply 未完成的 commit 等待）
│   ├─ 锁竞争：与子线程争同一把锁（主线程 BLOCKED）
│   └─ 等待：Thread.sleep / wait / CountDownLatch
└─ 调度型
    ├─ 同步屏障泄漏（同步消息永久饿死）
    ├─ sendMessageAtFrontOfQueue 滥用 → 消息饥饿
    ├─ 大量异步消息挤占主线程
    └─ 线程池占满 CPU（后台线程过多，CGroup 限流失效场景）
```

---

## 十四、常见坑与排查清单

| # | 坑 | 现象 | 正确做法 |
| --- | --- | --- | --- |
| 1 | 子线程直接 `new Handler()` | `RuntimeException: Can't create handler inside thread that has not called Looper.prepare()` | 先 `Looper.prepare()` + `Looper.loop()`，或用 `new Handler(Looper.getMainLooper())` |
| 2 | 子线程 Toast 只 `prepare()` 不 `loop()` | Toast 显示后不消失，线程泄漏 | `prepare()` + `loop()`；建议直接切主线程 |
| 3 | 匿名内部类 Handler + 延时消息 | Activity 泄漏 | static + WeakReference，且 `onDestroy` 里 `removeCallbacksAndMessages(null)` |
| 4 | Looper 线程不 quit | 线程与消息队列永久驻留 | `quitSafely()` |
| 5 | `quit()` 主线程 Looper | `IllegalStateException: Main thread not allowed to quit.` | 主线程不可退出，这是设计 |
| 6 | 复用已分发的 Message | `IllegalStateException: This message is already in use.` | 分发后消息已被回收，重新 `obtain()` |
| 7 | `postDelayed` 当定时器用 | 精度差、睡眠后更差 | 明确需求，用 `AlarmManager`/`WorkManager` |
| 8 | 用 `System.currentTimeMillis()` 计算间隔 | 用户改时间/NTP 校时导致错乱 | 用 `SystemClock.uptimeMillis()` / `elapsedRealtime()` |
| 9 | `sendMessageAtFrontOfQueue` 高频使用 | 其他消息饥饿、UI 刷新被挤后 | 极少数场景使用 |
| 10 | IdleHandler 里做耗时操作 | 主线程持续无法休眠，耗电 + 掉帧 | 控制在毫秒级，或分批处理；不用时 `removeIdleHandler` |
| 11 | 自定义 `postSyncBarrier` 未配对移除 | 同步消息永久不执行，App"假死" | `finally` 中 `removeSyncBarrier`，保存 token |
| 12 | 覆盖别人的 `Looper.Printer` | 其他监控失效 | 保存旧 Printer 并链式调用 `[补充]` |
| 13 | 在 `handleMessage` 里做同步 Binder 调用 | ANR 高风险（尤其 `PackageManager`、`ActivityManager` 的重型调用） | 移到子线程，结果再 post 回主线程 |
| 14 | 多个 Handler 同时向主线程狂发消息 | 队列积压、UI 响应变慢 | 合并/去抖（`removeMessages` 后再发）、使用 `Handler` 做节流 |
| 15 | 认为"Handler 就是更新 UI" | 误用 | Handler 本质是"切换线程执行任务"，也可主线程→子线程 |

---

## 面试宝典

> 以下 18 题覆盖 90% 的 Handler 相关高频深度问题。

### Q1：Handler 机制的总体原理？请从 prepare 到 dispatch 完整讲一遍

1. `Looper.prepare()`：为当前线程创建唯一 `Looper`，Looper 构造函数里创建 `MessageQueue`，`MessageQueue` 构造函数里 `nativeInit()` 创建 native `MessageQueue` + native `Looper`（`epoll_create` + `eventfd`），Looper 实例存入 `ThreadLocal`。
2. `Looper.loop()`：无限循环调用 `queue.next()`；无消息或消息未到期时，通过 `nativePollOnce → epoll_wait` 阻塞（timeout = -1 无限 / >0 有限）；到期消息出队后 `msg.target.dispatchMessage(msg)`；最后 `msg.recycleUnchecked()` 归还对象池。
3. 发送：任意线程 `handler.send/post` → 收敛到 `sendMessageAtTime` → `Handler.enqueueMessage` 里 `msg.target = this`，按需 `setAsynchronous` → `MessageQueue.enqueueMessage` 按 `when` 插入单链表 → 若需要则 `nativeWake` 写 eventfd 唤醒。
4. 分发优先级：`msg.callback`（Runnable） > `Handler.Callback`（返回 true 拦截） > `handleMessage()`。
5. 退出：`quit/quitSafely` 置 `mQuitting` 并 `nativeWake`，`next()` 返回 null，`loop()` 结束。

### Q2：`Looper.loop()` 死循环为什么不卡死主线程？

- 阻塞点是 `nativePollOnce → epoll_wait` 系统调用，线程进入 `TASK_INTERRUPTIBLE` 并**移出运行队列，不占 CPU**，不是忙等。
- 有事件时（eventfd 被写 / VSync socket / input fd）内核唤醒线程。
- `Looper.loop()` **之前** `ActivityThread.attach(false)` 已经建立 Binder 通道与 Binder 线程池；AMS 的回调运行在 Binder 线程，通过 `H` 发消息 + `nativeWake` 唤醒主线程，所以"死循环之外还能做事"。
- ANR 判定的是"某条消息处理超时"，与循环本身无关；相反 `loop()` 一旦退出 App 就结束（`main()` 后面紧跟 `throw new RuntimeException("Main thread loop unexpectedly exited")`）。

### Q3：Looper 存在哪里？如何保证线程独有？

存在 `Looper.sThreadLocal`（进程唯一的静态 `ThreadLocal<Looper>`）。`ThreadLocal` 本身不是容器，value 存在 `Thread.threadLocals`（`ThreadLocalMap`）里，`ThreadLocal` 实例只当 key。每个 Thread 有自己的 `ThreadLocalMap`，因此 `myLooper()` 取到的必然是本线程的 Looper。注意 ThreadLocal **不能切换线程**。

彩蛋：一个 App 有 1 个主线程 Looper + N 个子线程 Looper；`ThreadLocal` 静态实例全进程 1 个；MessageQueue 与 Looper 1:1；Message 最多复用 50 个；Handler 任意多个。

### Q4：主线程 Looper 与普通 Looper 的异同？

同：都由 `Looper.prepare()` 间接走私有构造创建，都被 `sThreadLocal` 管理。
异：主线程调用 `prepareMainLooper() → prepare(false)`，`mQuitAllowed=false`，`quit()` 抛 `IllegalStateException`；且被缓存到 `Looper.sMainLooper`，`getMainLooper()` 全局可取。子线程 `prepare(true)` 可退出且**必须**退出。
主线程不用我们初始化，是因为 `ActivityThread.main()` 已经调用 `prepareMainLooper()` 和 `loop()`。

### Q5：`MessageQueue.next()` 里 `nextPollTimeoutMillis` 三种值分别代表什么？

`-1` 无限等待，只能被 `nativeWake` 唤醒（队列空 / 屏障后无异步消息）；`0` 立即返回（刚进入循环、或 IdleHandler 执行完后立即复查）；`>0` 有限等待到下一条消息到期（上限 `Integer.MAX_VALUE`）。

### Q6：`enqueueMessage` 里 `needWake` 的判断逻辑是什么？为什么要这么精细？

两种需要唤醒的情况：
1. 消息插到**队头**（`p == null || when == 0 || when < p.when`）且 `mBlocked`：因为新的队头可能比原来的唤醒时刻更早，必须重新计算等待；
2. 消息插到中间，但 `mBlocked && p.target == null`（队头是同步屏障）`&& msg.isAsynchronous()`（我是异步消息），且遍历时发现我前面**没有更早的异步消息**（否则 `needWake=false`，唤醒由前面那条负责）。
目的：尽量少做 `write(eventfd)` 系统调用，避免无谓唤醒导致 CPU 空转。

### Q7：同步屏障是什么？为什么 UI 刷新要用它？

同步屏障是 `target == null` 的 Message，由 `postSyncBarrier()` 插入，`removeSyncBarrier(token)` 移除（token 存在 `msg.arg1`）。`next()` 遇到队头 `target==null` 时，会用 `do{...}while(!msg.isAsynchronous())` 向后**只找异步消息**执行，找不到就 `nextPollTimeoutMillis=-1` 无限睡眠。

`ViewRootImpl.scheduleTraversals()` 先 `postSyncBarrier()` 挡住所有同步消息，再 `Choreographer.postCallback(CALLBACK_TRAVERSAL, ...)`（内部发的是 `setAsynchronous(true)` 的异步消息并请求 VSync）；VSync 通过 `DisplayEventReceiver` 的 BitTube socket（已注册到主线程同一个 native Looper 的 epoll 里）唤醒主线程，`doTraversal()` 里先 `removeSyncBarrier()` 再 `performTraversals()`。这样保证了 16.6ms 一帧的绘制任务能"插队"到所有普通同步消息之前，避免掉帧。

### Q8：同步屏障泄漏会怎样？怎么排查？

后果：屏障永久停留 → 其后所有同步消息永不分发 → App 完全无响应、UI 冻结，但不崩溃、也不一定立刻 ANR（因为 ANR 判定依赖消息处理）。
排查：`Looper.setMessageLogging` 看 `>>>>> Dispatching` 是否停止；dump `MessageQueue`（`MessageQueue#dump(Printer, prefix)`，视 ROM 可用性）看队头是否有 `target=null` 的 Message；Systrace/Perfetto 看主线程 dispatch 段长期空缺；代码层面检查每个 `postSyncBarrier` 是否都有配对的 `removeSyncBarrier`（建议放 `finally`）。

### Q9：IdleHandler 什么时候执行？返回 true / false 有什么区别？

执行条件（在 `next()` 内同时满足）：① `pendingIdleHandlerCount < 0`（本次 `next()` 的第一次迭代）；② 当前空闲（`mMessages == null` 或 `now < mMessages.when`）。执行完 `pendingIdleHandlerCount = 0`，所以本次 `next()` 不会再跑；`nextPollTimeoutMillis = 0` 立即复查一次。

返回 `false`：执行后自动从 `mIdleHandlers` 移除（一次性），绝大多数场景。返回 `true`：常驻，每次空闲都会执行，必须自己 `removeIdleHandler`。因为 `queueIdle()` 在主线程执行，返回 true 且耗时会导致主线程无法休眠（耗电、掉帧）。

Framework 用法：`ActivityThread.GcIdler`（空闲 GC，一次性）、`Instrumentation.waitForIdle`（注意它额外 post 了一个空消息来"驱动"idle 回调）、LeakCanary（空闲时再做 dump 分析）。

### Q10：`Message.obtain()` 和 `new Message()` 的区别？为什么推荐 obtain？

`obtain()` 从静态单链表池（上限 50，由 `sPoolSync` 加锁保护）取复用对象，`recycleUnchecked()` 归还；避免频繁堆分配与 Young GC。`new Message()` 每次分配。高频路径（触摸、滚动、动画）用 `new` 会因 GC 抖动造成掉帧。注意：消息被 `dispatchMessage` 后 `loop()` 会调用 `recycleUnchecked()`，不能再使用（否则 `IllegalStateException: already in use`）。

### Q11：`post` 和 `sendMessage` 的区别？

`post(Runnable)` 内部 `getPostMessage(r)` 把 Runnable 塞进 `Message.callback`，再走 `sendMessageDelayed(msg, 0)`，最终都收敛到 `sendMessageAtTime` → `enqueueMessage`。区别只在分发阶段：`msg.callback != null` 时 `dispatchMessage` 直接 `callback.run()`，不会走到 `handleMessage()`。所以 `post` 的 Runnable **不会开启新线程**，只是在 Handler 所在线程执行一段代码。

### Q12：`postDelayed` 精确吗？为什么？

不精确。原因：① 前面排队的消息可能耗时很久；② `next()` 醒来后还要加锁、遍历、重新取 `uptimeMillis` 判断；③ 同步屏障期间同步消息不执行；④ GC、锁竞争、系统负载；⑤ 最根本的是 Handler 用 `SystemClock.uptimeMillis()` 为基准，它**不含设备深度睡眠时间**，所以睡眠期间定时器不推进。需要准点/需要唤醒 CPU 的定时，用 `AlarmManager.setExact` / `setExactAndAllowWhileIdle`（Doze 下）或 `WorkManager`。

### Q13：Handler 内存泄漏怎么产生？怎么解决？

匿名/非静态内部类 Handler 隐式持有外部 Activity；`Message.target` 引用 Handler；延时 Message 在 `MessageQueue` 单链表里存活 → 引用链 `MessageQueue → Message → Handler → Activity`，Activity 无法回收。
解决：① 静态内部类 + `WeakReference`；② `onDestroy()` 中 `handler.removeCallbacksAndMessages(null)`（最彻底）；③ 用 `view.removeCallbacks` 清理 View 上 post 的任务。`Handler` 构造在 `FIND_POTENTIAL_LEAKS` 下会 Log.w 警告非 static 的内部类 Handler。

### Q14：ANR 的阈值分别是多少？ANR 与消息机制什么关系？

输入事件 5s；前台广播 10s / 后台广播 60s；前台 Service 20s / 后台 Service 200s；ContentProvider publish 10s。
关系：系统侧对"某条需要在阈值内完成的消息"计时；若主线程正在处理耗时消息（或被锁、IO、Binder 阻塞），这条消息超时未执行 → `AMS.appNotResponding()` → 写 `/data/anr/traces.txt` + CPU/IO 信息 + 弹框。所以 ANR 的本质是"消息处理超时"，不是"Looper 死循环"。

### Q15：怎么用代码检测主线程卡顿？BlockCanary 的原理是什么？

`Looper` 有 `setMessageLogging(Printer)`，`loop()` 在每条消息分发前后固定打印 `>>>>> Dispatching to ...` 和 `<<<<< Finished to ...`。据此：
- 匹配 `START` 时记录时间戳，并启动一个延时任务（通常在独立 `HandlerThread` 上 `postDelayed`）；
- 匹配 `END` 时取消该任务并计算耗时；
- 若超过阈值（如 1000ms）仍未到 `END`，则抓取主线程堆栈并上报。
优化方向：抓**多个**堆栈并 hash 聚合（避免"最后堆栈是表象"）；注意保存并链式调用旧 Printer；注意该方案**监控不到 IdleHandler 的耗时**。

### Q16：Android 10+ 有哪些新的官方监控能力？

API 29 新增 `Looper.Observer`（`setObserver`），提供 `messageDispatchStarting()` / `messageDispatched()` / `dispatchingThrewException()` 三个回调，能拿到消息级别的分发耗时与队列信息，比 Printer 字符串匹配更规范；另外框架内部有慢投递/慢分发的 Logcat 告警（如 `Slow delivery` / `Slow dispatch`，相关阈值设置多为 hidden API，版本差异较大）`[补充]`。

### Q17：HandlerThread 相比手写 Thread + Looper 好在哪？有哪些坑？

好处：① 封装了 `prepare/loop` 样板代码；② `getLooper()` 内部 `wait()` 阻塞直到 Looper 创建完成，**保证线程安全**（手写时 `getLooper()` 可能拿到 null 或 Handler 绑定失败）；③ 支持设置线程优先级，`onLooperPrepared()` 提供子线程初始化钩子。
坑：必须先 `start()` 再 `getLooper()`；串行执行，单条耗时任务会阻塞后续；不用时必须 `quitSafely()` 否则线程泄漏；`onLooperPrepared()` 在子线程，不能做 UI 操作。

### Q18：AsyncTask 为什么被弃用？它的内部结构和坑是什么？

结构：`SerialExecutor`（ArrayDeque 串行调度，不真正执行）+ `THREAD_POOL_EXECUTOR`（真正执行，核心 `CPU+1`，最大 `2*CPU+1`，队列 128）+ `InternalHandler`（绑定 `Looper.getMainLooper()`，回传 `onPostExecute`/`onProgressUpdate`）。
坑：① 默认串行，多任务互相阻塞；② 必须在主线程加载/创建/execute（`InternalHandler` 需要主线程 Looper）；③ 一个实例只能 `execute` 一次；④ `cancel()` 只是 `interrupt`，无法真正停止正在跑的任务；⑤ 非静态内部类持有 Activity，长任务导致内存泄漏；⑥ 任务超载（>128+maxPool）抛 `RejectedExecutionException`。
官方 API 30 起 deprecated，推荐 Kotlin 协程 / `Executor` + `LiveData` / `WorkManager`。

### 加分追问（简答）

- **为什么 `View.post` 能拿到 View 宽高？** View 树的 `performTraversals`（measure/layout/draw）是主线程队列中的另一条消息；`View.post` 的任务排在它之后，等遍历完成后才执行，此时宽高已确定。若 View 尚未 attach，`post` 会先缓存到 `RunQueue`（`HandlerActionQueue`），在 `performTraversals` 中统一执行 `[补充]`。
- **一个线程能有多个 Handler 吗？** 可以。Handler 只是"入口/出口"，多个 Handler 共享同一个 Looper 和 MessageQueue，靠 `msg.target` 区分归属。
- **子线程能否更新 UI？** 不能（已 attach 的 View 会触发 `checkThread()` 抛 `CalledFromWrongThreadException`）；根本原因是 UI 非线程安全，加锁会让逻辑复杂且降低效率。
- **`nativeWake` 到底做了什么？** `Looper::wake()` 向 `mWakeEventFd`（eventfd，老版本是 pipe）`write` 一个 `uint64_t` 的 1 → 内核计数器变化 → `epoll_wait` 返回 → `awoken()` 把计数读走。
- **VSync 是怎么唤醒主线程的？** `Choreographer` 的 `DisplayEventReceiver` 通过 `nativeInit` 把 BitTube socket 读端 `mReceiveFd` 用 `Looper::addFd()` 加到**主线程 native Looper 的同一个 epoll**；SurfaceFlinger 写 `mSendFd` → `epoll_wait` 返回 → `handleEvent` → `dispatchVsync` → Java `onVsync()`。
- **`quit` 与 `quitSafely` 的区别？** `quit()` 清空全部消息立即退出；`quitSafely()` 只清除"未到期"的消息，已到期的继续处理完再退出。两者都会 `nativeWake` 以唤醒阻塞中的 `next()`。

---

## 面试追问补充：06-Handler与消息机制

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：06-Handler与消息机制 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：原理、边界条件、工程实践与可验证性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

