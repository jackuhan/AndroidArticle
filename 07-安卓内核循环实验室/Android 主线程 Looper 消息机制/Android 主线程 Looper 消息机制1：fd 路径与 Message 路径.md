原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484099&idx=1&sn=855757e47f5f9ed1b388f40973917814&chksm=c3d6b786f4a13e9045db9cdb3a3f911e1d2acd35a1a12e27069c649789b6301323c4b7d801a6

# Android 主线程 Looper 消息机制1：fd 路径与 Message 路径

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-08 18:20

![封面图](Android_主线程_Looper_消息机制1：fd_路径与_Message_路径_img_03.jpg)


> 本文基于 Android 16 源码，从初学者视角出发，介绍主线程 Looper 的架构、epoll 机制，以及 fd 事件和 Message 两条不同的触发路径。理解这两条路径是理解后续所有内容（VSync、doFrame、SyncBarrier）的基础。 主要源文件：`frameworks/base/core/java/android/os/Looper.java`、`MessageQueue.java`、`Handler.java`；`system/core/libutils/Looper.cpp`*

## 一、主线程是谁？

在深入之前，先明确一个容易混淆的概念。Android 系统中每个进程都有自己的主线程：

| 进程 | 主线程做什么 | 和本文的关系 |
| --- | --- | --- |
| **App 进程** | 运行 `Activity.onCreate()`、`setText()`、`Handler.post()`、`ViewRootImpl`、`Choreographer` | **本文讨论的全部发生在这里** |
| system_server 进程 | 运行 `WindowManagerService`、`ActivityManagerService` 等系统服务 | 无关 |
| surfaceflinger 进程 | 合成所有窗口的图层，输出到屏幕 | 无关 |

本文中所有"主线程"都指App 进程的那条主线程（也叫 UI 线程）。它只有一个 Looper，所有事情都在 `Looper.loop()` 内部运行，但走的是两条不同的路径。`Looper` 的架构横跨两层：

![](Android_主线程_Looper_消息机制1：fd_路径与_Message_路径_img_01.png)

这张组件图展示了 Looper 在 Java 层和 Native 层的分工。它们不是两个独立的 Looper，而是同一个 Looper 的上下两半——Java 层负责"消息的逻辑管理"（哪些消息、谁先谁后），Native 层负责"等待和唤醒"（什么时候该睡了、什么时候该醒了）。

**Java 层**有三个核心组件。`loop()` 是消息循环的入口，它是一个死循环：取消息 → 分发消息 → 取消息 → 分发消息……直到应用退出。`MessageQueue` 是消息的"仓库"，`next()` 负责取消息（屏障检查就在这里），`enqueueMessage()` 负责消息入队，`postSyncBarrier()` 负责插入屏障。`Handler` 的 `dispatchMessage()` 负责最终执行消息（调用 `Runnable.run()` 或 `Handler.handleMessage()`）。

**Native 层**有两个核心组件。`pollInner()` 是等待的核心，它调用 `epoll_wait()` 进入睡眠，被唤醒后处理 fd 事件回调或 native Message。`epoll_wait` 同时监听两个 fd：`mWakeEventFd`（当 Java 层有新消息入队时，`nativeWake()` 向这个 fd 写 1 字节来唤醒 epoll）和 `DisplayEventReceiver fd`（当 VSync 信号到来时，SurfaceFlinger 通过 socket pair 使这个 fd 可读来唤醒 epoll）。

**箭头含义**：`loop() → next()` 表示死循环每轮都调用 `next()` 取消息。`next() → pollInner()` 表示取消息时调用 `nativePollOnce()` 进入 Native 等待。`pollInner() → epoll_wait` 表示等待的具体实现。`epoll_wait → handleEvent()` 表示 VSync fd 就绪时的回调路径。`enqueueMessage() → pollInner()` 表示有新消息入队时通过 `nativeWake()` 唤醒。`next() → dispatchMessage()` 表示拿到消息后分发。`postSyncBarrier() → next()` 表示屏障影响 `next()` 的取消息逻辑（遇到屏障时跳过同步消息）。

初学者最容易困惑的地方是：为什么取消息（`next()`）会调用 Native 层的 `pollInner()`？因为如果 MessageQueue 没有可用的消息，主线程不能空转（会消耗 CPU），必须进入睡眠等待。而睡眠等待是通过 Linux 的 `epoll_wait()` 系统调用实现的，必须到 Native 层（C++ 代码）才能调用 Linux 系统 API。这就是 Java 层需要 JNI 调用到 Native 层的根本原因。

## 二、两条路径：fd 事件 vs Message

主线程的 `Looper.loop()` 是一个死循环，每轮都调用 `MessageQueue.next()` 取消息。但 `next()` 内部不是简单地检查链表，而是先调用 `nativePollOnce()` 进入等待。在等待期间，有两种事件可能唤醒主线程：

![](Android_主线程_Looper_消息机制1：fd_路径与_Message_路径_img_02.png)

这张序列图用时间线展示了主线程一次 `next()` 调用中可能发生的两种完整路径。

**fd 路径（上半部分）**：这是 VSync 触发 doFrame() 的路径。`Looper` 调用 `next()` 取消息 → `MessageQueue` 调用 `nativePollOnce()` 进入等待 → `epoll_wait()` 开始睡眠 → 当 VSync fd 就绪时，`DisplayEventReceiver` 被唤醒 → 通过 JNI 回调触发 `Choreographer.doFrame()` → `doFrame()` 内部依次执行 INPUT、ANIMATION、TRAVERSAL、COMMIT 四个回调 → 全部执行完毕后，返回到 `epoll_wait()` 的调用点。**注意：`doFrame()` 是在 `nativePollOnce()` 返回之前被触发的，控制权从未回到 `next()` 的调用点。**

**Message 路径（下半部分）**：这是 Handler 消息的路径。`epoll_wait()` 被 `mWakeEventFd` 唤醒（有新消息入队时触发）→ `nativePollOnce()` 返回 → `next()` 检查 MessageQueue 链表（在这里进行屏障检查：如果遇到屏障，跳过所有同步消息；如果没有屏障，取出队头消息）→ 返回 Message → `Looper` 调用 `msg.target.dispatchMessage()` 分发 → `Handler` 执行 Runnable 或回调。

**关键对比**：fd 路径的 `doFrame()` 在 `nativePollOnce()` 返回之前被触发（Native 通过 JNI 回调到 Java 层执行）；Message 路径的 Handler 消息在 `nativePollOnce()` 返回后执行。屏障（SyncBarrier）只影响 Message 路径（`next()` 检查链表时跳过），不影响 fd 路径（VSync fd 回调根本不经过 `next()` 的链表检查）。这就是"doFrame() 不受 SyncBarrier 影响"的根本原因。

**关键结论**：`doFrame()` 发生在 `nativePollOnce()`**内部**（通过 native fd 回调），而 `Handler.post()` 的 Runnable 发生在 `nativePollOnce()`**返回之后**。两者都在 `Looper.loop()` 这个大循环里，但走的是两条不同的路径。

## 三、epoll 与 fd 通俗解释

如果你还不熟悉 Linux 的 epoll 机制，这里用最通俗的方式解释一下。

**fd（文件描述符）**：一个整数，代表一个"可读可写的东西"。在 Linux 里一切皆文件——网络连接、管道、硬件设备，都用一个 fd 编号来代表。

**epoll**：一个能同时监听多个 fd 的"哨兵"。你不能同时盯着多个 fd——你不知道哪个先有数据，epoll 就是解决这个问题的。

**epoll 三步走**：

```
① epoll_create()  → 创建哨兵
② epoll_ctl()     → 告诉哨兵"帮我盯着 fd=5 和 fd=7"
③ epoll_wait()    → 哨兵睡觉，直到有 fd 就绪，醒来告诉你谁就绪了
```

在主线程中，epoll 同时监听两类 fd：

```
epoll_wait 监听
  ├── fd=7  (mWakeEventFd)                 ← MessageQueue 有新消息入队时被唤醒
  └── fd=5  (DisplayEventReceiver 的 fd)    ← VSync 信号到来时被唤醒
```

| 场景 | 触发方式 | 发生了什么 |
| --- | --- | --- |
| Handler.post() 投递了消息 | `nativeWake()` 向 fd=7 写入 1 字节 | epoll 检测到 fd=7 可读 → 哨兵醒来 → 读取 1 字节清空管道 → `pollInner()` 返回 → `next()` 检查链表 → 返回 Message |
| VSync 信号到来 | 硬件 VSync 中断 → 内核驱动 → fd=5 变为可读 | epoll 检测到 fd=5 可读 → 哨兵醒来 → 遍历 mResponses → 调用 `LooperCallback::handleEvent()` |
