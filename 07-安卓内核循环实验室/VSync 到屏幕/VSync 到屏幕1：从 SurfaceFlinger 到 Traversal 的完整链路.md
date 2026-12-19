原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484134&idx=1&sn=83a0055e7f15c595b5c5f086a0e164b7&chksm=c3d6b7a3f4a13eb59592f26e8e782375a381f7a7b9a2f75bd9b8d6963f8a9eaf921598acccf9

# VSync 到屏幕1：从 SurfaceFlinger 到 Traversal 的完整链路

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-09 18:30

![封面图](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_09.jpg)


> 本文基于 Android 16 源码，从初学者视角出发，介绍 VSync 信号从 SurfaceFlinger 跨进程传递到 App 进程，触发 `Choreographer.doFrame()` 执行四个回调，最终完成 Traversal（Measure → Layout → Draw）的完整过程。

## 引言：一帧画面是如何诞生的？

想象你在手机上滑动屏幕，列表随之平滑滚动。这个看似简单的过程，背后涉及 Android 系统中两个关键进程的协作：

**SurfaceFlinger（系统服务进程）**：负责合成所有应用的画面，并输出到屏幕。它接收硬件（GPU/显示控制器）的 VSync 信号，并把这个信号通知给所有需要渲染的应用。

**App 进程（如 Launcher、浏览器）**：负责执行应用层的绘制逻辑，即 Measure → Layout → Draw。它需要知道 VSync 什么时候来，以便在正确的时间点准备下一帧的数据。

两个进程之间需要解决两个核心问题：

1. **如何建立通信通道？**——通过 `DisplayEventReceiver` 及其组件，建立从 SurfaceFlinger 到 App 的通知管道。
2. **如何按 VSync 节奏执行绘制？**——通过 `Choreographer` 调度器，在收到 VSync 信号后按固定顺序依次执行输入处理、动画、遍历等任务。

本文从这两个问题出发，按以下顺序展开：

| 章节 | 回答的问题 |
| --- | --- |
| **一、建立通道** | 通信通道的组件结构、跨进程通信和 fd 注册 |
| **二、app 绘帧请求** | App 何时、为何主动请求 VSync |
| **三、vsync 触发执行绘制** | VSync 到来后如何一步步调用到 doFrame() |
| **四、doFrame 介绍** | doFrame() 内部的四个回调顺序和 Traversal 流程 |

---

## 一、建立通道

### 1.1 通道的组件结构：DisplayEventReceiver 类层次

`DisplayEventReceiver` 是一个抽象类，负责接收来自 SurfaceFlinger 的 VSync 信号。它横跨三层，位于 **App 进程内部**：

![image](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_01.png)

**上图解读**：这张组件图展示了 DisplayEventReceiver 的类继承层次，以及各层间的调用关系。初学者可能不理解"为什么一个类要横跨三层"，答案很简单：每一层解决不同的问题。

**SurfaceFlinger（系统服务）**：它不是 App 进程的一部分，而是运行在独立的 `` 进程中。`DisplayEventDispatcher` 通过 `..>` 虚线箭头（依赖关系）向 SurfaceFlinger 发起 Binder 调用订阅 VSync 信号——具体是调用 `requestNextVsync()` 方法。订阅成功后，SurfaceFlinger 在硬件 VSync 到来时通过 socket pair 将事件通知给 App 进程。

### 1.2 建立通道总览：两步完成 VSync 通知通道

在深入细节之前，先看整个"建立通道"的全貌。这一步发生在 `Choreographer` 构造时，分为两步：

![image](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_02.png)

**上图解读**：这是建立通道的完整总览图，用分隔线分为两步。第一步（1.3 详述）通过 Binder + Socket Pair 拿到 `fd_recv`；第二步（1.4 详述）通过 `initialize()` → `addFd()` 将 `fd_recv` 注册到 epoll。两步完成后，VSync 通知通道就绪。

**为什么需要两步？** 因为涉及两个不同的系统机制：

- 第一步解决"跨进程"：SurfaceFlinger 和 App 在不同进程，需要内核提供的 socket pair 作为桥梁。
- 第二步解决"通知机制"：拿到 fd 后，还需要告诉 epoll"这个 fd 有数据就唤醒我"，这样才能让 App 主线程被动等待而非轮询。

下面两节分别展开这两步的细节。

### 1.3 第一步：Socket Pair 建立——跨进程通信的基础

在继续之前，需要澄清一个关键点：**SurfaceFlinger 和 App 是两个不同的进程**，SurfaceFlinger 不能直接写 App 进程的 fd。跨进程通信通过 **BitTube（Unix Socket Pair）** 实现。

![image](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_03.png)

**上图解读**：这张序列图聚焦于"建立通道"的第一步——socket pair 的创建过程。
① **App 发起调用**：App 通过 Binder 调用 SurfaceFlinger 的 `createDisplayEventConnection()`。
② **SF 创建 socket**：SurfaceFlinger 在内核中创建一对 socket（`fd_send` 写端和 `fd_recv` 读端），通过 Binder 将 `mEventConnection`（内含 `fd_recv`）返回给 App 进程。
③ **App 拿到 fd_recv**：App 通过 `stealReceiveChannel()` 从 `mEventConnection` 中取出 `fd_recv`。到此，socket pair 连接建立完成，读端 fd 已到 App 手中。

**初学者常见疑问**："为什么不用 Binder 直接通知？"Binder 虽然也能跨进程通信，但 Binder 调用是同步的——一次调用必须等对方返回才能继续。而 VSync 信号需要低延迟、高频率（每 16ms 一次）的通知，用 socket pair 的方式更高效：SurfaceFlinger 写入后可以立即返回（不需要等 App 处理完），App 通过 epoll 被动等待（不消耗 CPU）。

**为什么叫"偷"（steal）**：源码中方法名叫 `stealReceiveChannel()`，因为这个 socket 对原本是 SurfaceFlinger 创建的，App 通过这个方法把读端"偷"了过来。这个命名很形象地表达了 fd 所有权的转移。

源码验证：

```
// DisplayEventReceiver.cpp:37-56
DisplayEventReceiver::DisplayEventReceiver(...) {
    sp<ISurfaceComposer> sf(ComposerServiceAIDL::getComposerService());
    if (sf != nullptr) {
        // ① 通过 Binder 向 SurfaceFlinger 创建事件连接
        sf->createDisplayEventConnection(vsyncSource, ..., &mEventConnection);

        if (mEventConnection != nullptr) {
            // ② 从连接中"偷"一个接收通道（BitTube，底层是 socket pair）
            mDataChannel = std::make_unique<gui::BitTube>();
            mEventConnection->stealReceiveChannel(mDataChannel.get());
        }
    }
}
```

**socket pair 的特点**：内核保证——写端写入数据，读端立即变为可读。两个 fd 分别属于不同进程，但通过内核中的 socket 缓冲区连接，就像一根"看不见的管道"。

至此，第一步完成，App 手里有了 `fd_recv`。但此时它还是一根"闲置的管道"——需要第二步把它注册到 epoll 才能生效。

### 1.4 第二步：注册 fd 到 epoll——激活通知通道

第一步建立了 socket pair，App 拿到了 `fd_recv`。但要让内核在 VSync 到来时能唤醒 App 主线程，还需要把这个 fd 注册到 Looper 的 epoll 上。这个注册过程发生在 `Choreographer` 构造时，紧接在第一步之后。

```
// Choreographer.java:361-366
private Choreographer(Looper looper, int vsyncSource, long layerHandle) {
    mLooper = looper;
    mHandler = new FrameHandler(looper);
    mDisplayEventReceiver = USE_VSYNC
            ? new FrameDisplayEventReceiver(looper, vsyncSource, layerHandle)
            : null;
    ...
}
```

`Choreographer` 构造时创建 `FrameDisplayEventReceiver` 实例，触发 `nativeInit()` 完成 socket pair 建立（1.3 已详述），然后调用 `initialize()` 注册 fd 到 epoll。本节聚焦 `initialize()` 这一步：

![image](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_04.png)

**上图解读**：这张序列图聚焦于 `initialize()` 的核心——调用 `mLooper->addFd()` 将 `fd_recv` 注册到 epoll。`addFd()` 的参数中，`mReceiver.getFd()` 就是 1.3 节中 `stealReceiveChannel()` 拿到的 `fd_recv`，`EVENT_INPUT` 表示监听可读事件，最后一个参数传入 `DisplayEventDispatcher` 自身作为 `LooperCallback`。

**关键点**：`addFd()` 是**永久注册**——一旦注册，只要 epoll 不销毁，这个 fd 就一直被监听，不需要每帧重复注册。以后 VSync 到来时，epoll 直接回调 `handleEvent()` 方法。

对应的 Native 代码：

```
// DisplayEventDispatcher.cpp:61-63
int rc = mLooper->addFd(mReceiver.getFd(), 0, Looper::EVENT_INPUT,
                        sp<DisplayEventDispatcher>::fromExisting(this), NULL);
```

本章建立了完整的通信通道，Choreographer 构造时创建 `FrameDisplayEventReceiver`，其 Native 层在 `initialize()` 中把 VSync fd 永久注册到 epoll。一旦通道建立完成，App 就可以在需要时向 SurfaceFlinger 主动请求 VSync——这正是下一章要讲的内容。

---

## 二、app 绘帧请求：何时调用 scheduleVsync()

### 2.1 通道和请求是两回事

初学者最容易混淆的地方，在于**建立通信通道**和**主动请求 VSync**是两条不同的链路：

| 链路 | 发生时机 | 执行次数 | 作用 |
| --- | --- | --- | --- |
| **fd 注册链路**（第一章） | `Choreographer` 构造时 | **一次**，永久有效 | 把 VSync socket 的 fd 注册到 epoll，告诉内核"这个 fd 有数据就叫我" |
| **VSync 请求链路**（`scheduleVsync`） | 每帧需要渲染时 | **每帧一次** | 主动向 SurfaceFlinger 申请"下一个 VSync 请发给我" |

**类比理解**：fd 注册链路相当于"装了电话机并把电话线插好"——这是一次性工作。`scheduleVsync()` 相当于"拨号说：请给我发下一个 VSync"——每次通话都要拨一次号，但电话线是一直接好的。

### 2.2 scheduleVsync() 实际做了什么

`scheduleVsync()` 的调用链从 Java 层一路延伸到 SurfaceFlinger：

```
DisplayEventReceiver.scheduleVsync()          // Java
  → nativeScheduleVsync(mReceiverPtr)          // JNI
    → DisplayEventDispatcher::scheduleVsync()  // Native
      → mReceiver.requestNextVsync()           // Binder → SurfaceFlinger
      → mWaitingForVsync = true                // 标记"已请求，等待中"
```

**Java 层**：`DisplayEventReceiver.scheduleVsync()` 调用 `nativeScheduleVsync()`，传入 Native 层对象的指针。

```
// DisplayEventReceiver.java:362-370
public void scheduleVsync() {
    if (mReceiverPtr == 0) {
        Log.w(TAG, "Attempted to schedule a vertical sync pulse but the display event "
                + "receiver has already been disposed.");
    } else {
        nativeScheduleVsync(mReceiverPtr);
    }
}
```

**JNI 层**：`nativeScheduleVsync()` 将指针还原为 `NativeDisplayEventReceiver` 对象，调用其 `scheduleVsync()` 方法。

```
// android_view_DisplayEventReceiver.cpp:375-384
static void nativeScheduleVsync(JNIEnv* env, jclass clazz, jlong receiverPtr) {
    sp<NativeDisplayEventReceiver> receiver =
            reinterpret_cast<NativeDisplayEventReceiver*>(receiverPtr);
    status_t status = receiver->scheduleVsync();
    ...
}
```

**Native 层**：`DisplayEventDispatcher::scheduleVsync()` 是真正干活的地方：

```
// DisplayEventDispatcher.cpp:80-104
status_t DisplayEventDispatcher::scheduleVsync() {
    if (!mWaitingForVsync) {                    // ① 去重保护
        // Drain all pending events.
        processPendingEvents(...);              // ② 清空上次残留事件

        status_t status = mReceiver.requestNextVsync();  // ③ Binder 调用
        ...
        mWaitingForVsync = true;                // ④ 标记"已请求"
        mLastScheduleVsyncTime = ...;
    }
    return OK;
}
```

**关键点**：

- `mWaitingForVsync` 标志（第①处）：防止重复请求。如果上一次请求的 VSync 还没到，再次调用 `scheduleVsync()` 会直接忽略。这个标志在 `dispatchVsync()` 处理时被重置为 `false`。
- `processPendingEvents()`（第②处）：在发送新请求前，先清空 socket 中可能残留的旧事件，避免新旧事件混淆。
- `requestNextVsync()`（第③处）：这是真正的 Binder 调用，通知 SurfaceFlinger"下一个 VSync 请通知我"。SurfaceFlinger 收到后，会在下一个硬件 VSync 到来时向 socket pair 写端写入事件。
- `mWaitingForVsync = true`（第④处）：标记本次请求已发出，等待 VSync 到达。

![image](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_05.png)

**上图解读**：`scheduleVsync()` 的完整调用链。核心是第③步 `requestNextVsync()`——它通过 Binder 告诉 SurfaceFlinger"下一个 VSync 发给我"。SurfaceFlinger 收到后登记该请求，等到下一个硬件 VSync 到来时，就会向 socket pair 写端写入事件。

### 2.3 scheduleVsync() 的三个入口点

`scheduleVsync()` 的调用入口有三个，但本质都是同一个路径：`scheduleFrameLocked()` → `scheduleVsyncLocked()` → `mDisplayEventReceiver.scheduleVsync()`。

```
// Choreographer.java
private void scheduleFrameLocked(long now) {
    if (!mFrameScheduled) {
        mFrameScheduled = true;    // 标记"已安排帧"，防止重复请求
        scheduleVsyncLocked();
    }
}

private void scheduleVsyncLocked() {
    mDisplayEventReceiver.scheduleVsync();  // → nativeScheduleVsync() → Binder 调用
}
```

`mFrameScheduled` 标志位确保同一时间只有一个 VSync 请求在途。

**入口一：postCallback 时（最常用）**

当调用 `postCallback(CALLBACK_TRAVERSAL, ...)` 时，`postCallbackDelayedInternal()` 在添加回调后调用 `scheduleFrameLocked(now)`：

```
// Choreographer.java:620-626
private void postCallbackDelayedInternal(int callbackType, ...) {
    synchronized (mLock) {
        mCallbackQueues[callbackType].addCallbackLocked(dueTime, action, token);
        if (dueTime <= now) {
            scheduleFrameLocked(now);  // ← 立即请求 VSync
        } else {
            // 延迟回调，稍后处理
        }
    }
}
```

最常见的触发场景是 `ViewRootImpl.scheduleTraversals()`：

```
// ViewRootImpl.java:3085-3112
void scheduleTraversals() {
    if (!mTraversalScheduled) {
        mTraversalScheduled = true;
        postCallback(CALLBACK_TRAVERSAL, mTraversalRunnable, ...);
    }
}
```

**入口二：doFrame() 内部重调度**

当 `doFrame()` 检测到帧时间倒退（即收到的 VSync 事件已过期），它会重新调用 `scheduleVsyncLocked()` 请求下一个 VSync：

```
// Choreographer.java ~1121
void doFrame(long frameTimeNanos, ...) {
    if (frameTimeNanos < mLastFrameTimeNanos) {
        // 帧时间倒退，重新调度
        scheduleVsyncLocked();
        return;
    }
    ...
}
```

**入口三：延迟回调过期**

当 `postCallback` 设置的延迟时间到达时，`FrameHandler` 处理 `MSG_DO_SCHEDULE_CALLBACK` 消息，也会调用 `scheduleFrameLocked()` 请求 VSync。

### 2.4 postCallback 不是每帧都会调用

初学者容易误以为"每一帧 VSync 到来时，`postCallback` 都会自动被调用"。实际上，`postCallback` 只有在 UI 状态发生变化时才会被调用，例如：

- 用户点击屏幕 → `scheduleTraversals()` → `postCallback(CALLBACK_TRAVERSAL)`
- 动画启动 → `AnimationHandler` → `postFrameCallback()` → `postCallback(CALLBACK_ANIMATION)`
- 输入事件到来 → `scheduleConsumeBatchedInput()` → `postCallback(CALLBACK_INPUT)`

如果一帧内没有任何 UI 变化，`scheduleVsync()` 根本不会被调用，epoll 也收不到 VSync 通知——**App 完全不会因为 VSync 而被唤醒**。这就是 Android 的"按需绘帧"机制：没有变化，就不浪费 CPU。

---

## 三、vsync 触发执行绘制

通道已建立，请求已发出。当 SurfaceFlinger 收到硬件 VSync 时，会向 socket pair 的写端写入事件数据。内核将数据传递到读端，App 主线程的 epoll 检测到 fd 可读，开始执行回调链。

### 3.1 epoll_wait 同时监听两类 fd

当主线程进入 `nativePollOnce()` → `Looper::pollInner()` → `epoll_wait()` 时，epoll 同时监听两类 fd：

```
epoll_wait 监听
  ├── fd=7  (mWakeEventFd)             ← MessageQueue 有新消息入队时被唤醒
  └── fd=5  (DisplayEventReceiver 的 fd) ← VSync 信号到来时被唤醒
```

### 3.2 回调链

当 VSync 信号通过 socket pair 到达时，epoll 检测到 fd 可读，回调链如下：

```
epoll 检测到 fd 就绪
  → DisplayEventDispatcher.handleEvent()        // LooperCallback 回调
    → DisplayEventDispatcher.dispatchVsync()    // 虚函数，由子类重写
      → NativeDisplayEventReceiver.dispatchVsync()  // override
        → JNI CallVoidMethod()                  // 回调到 Java 层
          → DisplayEventReceiver.dispatchVsync()    // Java 私有方法
            → onVsync()                         // 抽象方法，由子类实现
              → FrameDisplayEventReceiver.onVsync() // override
                → mHandler.post(async message)  // 投递异步消息
                  → FrameDisplayEventReceiver.run()  // Runnable
                    → Choreographer.doFrame()   // ← 一帧的开始
```

### 3.3 从 dispatchVsync() 看三层串联

`dispatchVsync` 这个名字在 Java、JNI、Native 三层中都有出现，是串联整个回调链的关键线索。每一层的职责不同：

**Native 层（libgui 库）——事件源头的回调入口**

`DisplayEventDispatcher` 继承自 `LooperCallback`，这意味着它可以把 VSync socket fd 注册到 epoll——当 fd 就绪时 epoll 直接回调它的 `handleEvent()` 方法。在 `handleEvent()` 内部，读取 socket 数据后调用了 `dispatchVsync()`：

```
// DisplayEventDispatcher.cpp:114-141
int DisplayEventDispatcher::handleEvent(int, int events, void*) {
    // ... 从 socket fd 读取 VSync 事件 ...
    if (processPendingEvents(&vsyncTimestamp, ...)) {
        dispatchVsync(vsyncTimestamp, ...);  // ← 纯虚函数，由子类实现
    }
}
```

注意这里的 `dispatchVsync()` 是**纯虚函数**（`# dispatchVsync() = 0`），它只定义了"要分发 VSync 事件"这个意图，具体怎么分发由子类决定。

**JNI 桥接层——跨层调用的桥梁**

`NativeDisplayEventReceiver` 继承自 `DisplayEventDispatcher`，重写了 `dispatchVsync()`：

```
// android_view_DisplayEventReceiver.cpp:204-257
class NativeDisplayEventReceiver : public DisplayEventDispatcher {
    void dispatchVsync(nsecs_t timestamp, ...) override;
};

void NativeDisplayEventReceiver::dispatchVsync(nsecs_t timestamp, ...) {
    // ... 填充 VsyncEventData 字段 ...
    env->CallVoidMethod(receiverObj.get(),   // ← 通过 JNI 调用 Java 方法
                        gDisplayEventReceiverClassInfo.dispatchVsync,
                        timestamp, displayId, count);
}
```

JNI 层的工作就是"翻译"：把 C++ 的虚函数调用，翻译成 Java 的方法调用。

**Java 层（Framework API）——最终回调到应用层**

JNI 层调用的是 Java 层 `DisplayEventReceiver` 的 `dispatchVsync()` 私有方法：

```
// DisplayEventReceiver.java:381-383
private void dispatchVsync(long timestampNanos, long physicalDisplayId, int frame) {
    onVsync(timestampNanos, physicalDisplayId, frame, mVsyncEventData);
}
```

`onVsync()` 是抽象方法，由 `FrameDisplayEventReceiver` 实现，最终在里面调用 `doFrame()`：

```
// Choreographer.java:1567-1608
private final class FrameDisplayEventReceiver extends DisplayEventReceiver
        implements Runnable {
    @Override
    public void onVsync(long timestampNanos, ...) {
        // ... 通过 Handler 投递异步消息 ...
        Message msg = Message.obtain(mHandler, this);
        msg.setAsynchronous(true);
        mHandler.sendMessageAtTime(msg, ...);
    }
    @Override
    public void run() {
        doFrame(mTimestampNanos, mFrame, mLastVsyncEventData);  // ← 一帧的开始
    }
}
```

**调用链小结**：`dispatchVsync()` 这个名字贯穿三层，但意义不同——

```
Native 层: DisplayEventDispatcher::dispatchVsync()  ← 纯虚函数，声明意图
    ↓ (override)
JNI 层:  NativeDisplayEventReceiver::dispatchVsync()  ← 实现跨层调用
    ↓ (CallVoidMethod)
Java 层: DisplayEventReceiver.dispatchVsync()         ← 私有方法，调用 onVsync()
    ↓ (onVsync)
         FrameDisplayEventReceiver.onVsync() → doFrame()
```

**初学者常见疑问**："为什么不全用 Java 写？"因为 fd 注册、epoll 等待、Binder 通信都是 Linux 系统调用，Java 层无法直接操作，必须通过 JNI 调用 C++ 代码。三层结构是 Android 框架中跨层通信的典型模式。

### 3.4 完整链路图

![image](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_06.png)

**上图解读**：这张序列图展示了 VSync 信号从 SurfaceFlinger 一路传到 `Choreographer.doFrame()` 的完整调用链，共跨越 8 个参与者。

**逐步骤解释**：

1. `SurfaceFlinger → Socket Pair`：SurfaceFlinger 向 socket pair 的写端写入 VSync 事件数据。这是跨进程通信的起点。
2. `Socket Pair → epoll_wait`：内核的 socket pair 机制使读端 fd 变为可读，epoll_wait 检测到这一变化，唤醒主线程。虚线箭头表示这是异步通知（epoll 被动检测 fd 就绪），不是主动调用。
3. `epoll_wait → DisplayEventDispatcher`：epoll 根据注册时绑定的回调，调用 `DisplayEventDispatcher` 的 `handleEvent()` 方法。这是 `LooperCallback` 接口的回调。
4. `DisplayEventDispatcher → NativeDisplayEventReceiver`：通过 C++ 虚函数机制，调用 `NativeDisplayEventReceiver` 重写的 `dispatchVsync()` 方法。
5. `NativeDisplayEventReceiver → DisplayEventReceiver`：通过 JNI 的 `CallVoidMethod`，从 Native 层回调到 Java 层的 `DisplayEventReceiver.dispatchVsync()` 方法。
6. `DisplayEventReceiver → FrameDisplayEventReceiver`：`dispatchVsync()` 内部调用 `onVsync()`，由子类 `FrameDisplayEventReceiver` 实现。
7. `FrameDisplayEventReceiver → Choreographer`：`onVsync()` 内部通过 Handler 投递异步消息，最终调用 `Choreographer.doFrame()`，传入帧时间戳和帧数据。

注意 `onVsync()` 内部不是直接调用 `doFrame()`，而是通过 `Handler` 投递了一个异步消息。为什么不用直接调用而要通过 Handler 中转？源码注释说得很清楚（L1576-1578）：

> *"The idea is to prevent incoming vsync events from completely starving the message queue. If there are no messages in the queue with timestamps earlier than the frame time, then the vsync event will be processed immediately."*

即：如果 MessageQueue 中已经有其他消息排在前面的时间戳，先处理那些消息，再处理 VSync。这保证了 VSync 回调不会完全饿死消息队列——**公平性保证**。

`setAsynchronous(true)` 确保这个 Message 即使遇到 SyncBarrier 也能被取出（详见第 3 篇 SyncBarrier 文章）。

### 3.5 与 Message 路径的区别

| 路径 | 触发方式 | 与 nativePollOnce() 的关系 |
| --- | --- | --- |
| **fd 路径**（VSync） | epoll 检测到 fd 就绪 → `LooperCallback::handleEvent()` → JNI → Java | **返回前执行**（JNI 回调到 Java 层执行 doFrame()，再回到 Native 返回） |
| **Message 路径**（Handler） | epoll 被 wakeEventFd 唤醒 → `pollInner()` 返回 → `MessageQueue.next()` 检查链表 → 返回 Message | **返回后执行** |

这就是为什么 `doFrame()` 不受 SyncBarrier 影响——它走的不是 MessageQueue 的消息路径，而是 native fd 事件路径，在 `nativePollOnce()` 返回之前就已经通过 JNI 回调执行完了。

---

## 四、doFrame 介绍

`Choreographer.doFrame()` 是 Android 中**一帧的总指挥**。每次 VSync 信号到来时它被调用，负责按严格顺序调度四类回调，驱动一整帧的 UI 更新：

```
显示器每 16ms（60Hz）发出一个 VSync 信号
  ↓
DisplayEventReceiver 通过 native fd 事件回调
  ↓
Choreographer.doFrame(frameTimeNanos, frame, vsyncEventData)
  ↓
按顺序执行：INPUT → ANIMATION → TRAVERSAL → COMMIT
```

理解 `doFrame()`，就理解了 Android UI 系统的核心调度逻辑。

### 4.1 四个回调

```
// Choreographer.java:1157-1166
void doFrame(...) {
    doCallbacks(CALLBACK_INPUT);              // ①
    doCallbacks(CALLBACK_ANIMATION);          // ②
    doCallbacks(CALLBACK_INSETS_ANIMATION);   // ②.5（系统栏动画）
    doCallbacks(CALLBACK_TRAVERSAL);          // ③
    doCallbacks(CALLBACK_COMMIT);             // ④
}
```

| 回调 | 职责 | 注册者 |
| --- | --- | --- |
| **INPUT** | 在 VSync 边界批量消费输入事件 | `ViewRootImpl.scheduleConsumeBatchedInput()` |
| **ANIMATION** | 推进动画到下一帧 | `AnimationHandler`（`ValueAnimator`、`ObjectAnimator` 等通过它间接注册） |
| **TRAVERSAL** | 执行 View 树的 Measure → Layout → Draw | `ViewRootImpl` 的 `TraversalRunnable` |
| **COMMIT** | 动画帧提交后的收尾工作 | `AnimationHandler` |

### 4.2 为什么顺序不能乱？

假设用户点击按钮，按钮有缩放动画：

```
① INPUT   → 处理点击事件，按钮状态变为 "pressed"
② ANIMATION → 按钮缩放动画推进一帧，缩小到 90%
③ TRAVERSAL → 重新测量、布局、绘制按钮（以 90% 的大小）
④ COMMIT → 标记动画帧完成
```

如果先遍历再处理输入，按钮点击的瞬间画的还是旧状态——用户会感觉"卡顿"。所以顺序是刻意设计的：**先让输入和动画改变状态，再根据最新状态进行绘制**。

### 4.3 纠正常见误解：谁注册了这些回调？

**误解 1：InputEventReceiver 注册了 CALLBACK_INPUT**

**不是。**`InputEventReceiver` 完全不涉及 Choreographer，它通过 native MessageQueue 接收事件。

真正注册 `CALLBACK_INPUT` 的是 `ViewRootImpl.scheduleConsumeBatchedInput()`（`ViewRootImpl.java:10769`），由 `WindowInputEventReceiver.onBatchedInputEventPending()` 触发。

**误解 2：ValueAnimator 注册了 CALLBACK_ANIMATION**

**不是。**`ValueAnimator` 甚至不直接和 Choreographer 打交道。调用链是：

![image](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_07.png)

**上图解读**：这张序列图展示了 `ValueAnimator.start()` 如何一步步将动画回调注册到 Choreographer。初学者常犯的错误是认为 `ValueAnimator` 直接往 Choreographer 注册了 `CALLBACK_ANIMATION`，实际上中间有一层中转。

**逐步骤解释**：

1. `ValueAnimator → AnimationHandler`：`ValueAnimator.start()` 内部调用 `AnimationHandler.addAnimationFrameCallback()`，把自己（一个 `AnimationFrameCallback`）传给 `AnimationHandler`。`AnimationHandler` 是一个单例，管理所有正在运行的动画。
2. `AnimationHandler → Choreographer`：`AnimationHandler` 调用 `Choreographer.postFrameCallback(callback)`，这是 Choreographer 提供的高层 API，调用方不需要知道回调类型。
3. `Choreographer → Choreographer`：`postFrameCallback()` 内部调用 `postFrameCallbackDelayed()`，再调用 `postCallbackDelayedInternal(CALLBACK_ANIMATION, ...)`。注意 `CALLBACK_ANIMATION` 是这里硬编码的——`ValueAnimator` 和 `AnimationHandler` 都看不到这个常量。

**为什么需要 AnimationHandler 中转**：因为可能有多个动画同时运行，`AnimationHandler` 负责合并它们——只有当有动画在运行时，才向 Choreographer 注册回调；当所有动画都结束时，取消注册。如果每个 `ValueAnimator` 都直接向 Choreographer 注册，会增加不必要的开销。

`Choreographer.postFrameCallback()` 内部硬编码了 `CALLBACK_ANIMATION`，调用方不需要感知这个常量。其注册链路与 Traversal 的注册链路完全一致，只是 `callbackType` 不同（`CALLBACK_ANIMATION` 而非 `CALLBACK_TRAVERSAL`）。

### 4.4 Traversal 回调

Traversal 是 **Measure → Layout → Draw** 三步的统称，由 `ViewRootImpl.performTraversals()` 驱动，递归遍历整棵 View 树。

![image](VSync_到屏幕1：从_SurfaceFlinger_到_Traversal_的完整链路_img_08.png)

**上图解读**：这张序列图展示了 Traversal 的三个阶段，递归遍历整棵 View 树。`Choreographer` 调用 `ViewRootImpl`，`ViewRootImpl` 作为整棵 View 树的根，递归地对每个子 View 执行 Measure → Layout → Draw。

**① Measure（测量）**：`ViewRootImpl` 调用根 View 的 `measure(MeasureSpec, MeasureSpec)` 方法。MeasureSpec 是一个 32 位整数，高 2 位表示测量模式（EXACTLY 精确值 / AT_MOST 不超过 / UNSPECIFIED 不限），低 30 位表示具体数值。父容器根据自身尺寸和子 View 的 LayoutParams 计算出 MeasureSpec，传给子 View。子 View 测量完成后，结果存入 `mMeasuredWidth` 和 `mMeasuredHeight`。这个过程是**自顶向下**的：父容器先测量，再递归测量子 View。测量完成后，每个 View 的"应该有的大小"就确定了，但"实际放在哪里"还不知道。

**② Layout（布局）**：`ViewRootImpl` 调用根 View 的 `layout(left, top, right, bottom)` 方法。父容器根据子 View 的测量尺寸和自己的布局逻辑，决定每个子 View 的位置。结果存入 `mLeft`、`mTop`、`mRight`、`mBottom` 四个坐标。这个过程也是**自顶向下**的：父容器先布局自己，再递归布局子 View。

**③ Draw（绘制）**：`ViewRootImpl` 调用根 View 的 `draw(canvas)` 方法。这里用 `alt` 分支表示两种绘制路径。**硬件加速路径**（默认，Android 3.0+）：View 不直接画到屏幕，而是将绘制命令记录到 DisplayList（一种显示列表），然后交给 RenderThread（一个独立的渲染线程）去 GPU 渲染。**软件绘制路径**（无硬件加速或特殊场景）：View 通过 `lockCanvas()` 获取 Surface 的 Canvas，直接在上面画像素。

**初学者常见疑问**："为什么 Measure 和 Layout 要分开？"因为一个 View 的尺寸和位置是不同的概念。比如一个 `TextView` 的 Measure 决定了它需要多大空间来显示文字，但 Layout 决定它放在屏幕的哪个位置——同样的尺寸可以放在不同位置。分开两步可以让布局更灵活，比如 `LinearLayout` 和 `RelativeLayout` 的测量逻辑不同，但布局逻辑也不同。

#### setText() 一定会触发完整 Traversal 吗？

**不一定。**`TextView.setText()` 内部调用 `checkForRelayout()`（`TextView.java:11729`），分两种情况：

- **尺寸没变**（固定宽度，高度不变）→ 只调 `invalidate()` → 仅执行 Draw，不测量、不布局
- **尺寸变了**（`wrap_content` 的宽度变了，或高度因换行增加）→ 调 `requestLayout()` → 完整执行 Measure → Layout → Draw

只有尺寸变化时才需要完整遍历。这是 Android 的优化：**能不测就不测，能省就省**。

> 本文基于 Android 16 AOSP 源码分析，主要源文件：_`frameworks/base/core/java/android/view/DisplayEventReceiver.java`*、*`Choreographer.java`*、*`ViewRootImpl.java`*、*`View.java`*；*`frameworks/base/core/jni/android_view_DisplayEventReceiver.cpp`*；*`frameworks/native/libs/gui/include/gui/DisplayEventDispatcher.h`
