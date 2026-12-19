原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484152&idx=1&sn=1aace057c11df166fc35aba5697b2fac&chksm=c3d6b7bdf4a13eab4b70dfc6228cc3c331aa181b82912b5d6fe52e8ee68700c1c4e8d0c1f8f6

# SyncBarrier 的来龙去脉1：屏障机制与 Handler 消息顺序

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-10 18:00

![封面图](SyncBarrier_的来龙去脉1：屏障机制与_Handler_消息顺序_img_02.jpg)


> 本文基于 Android 16 源码，从初学者视角出发，介绍 SyncBarrier 如何解决 Handler.post() 消息与 Traversal 之间的顺序问题，以及为什么 doFrame() 不受屏障影响。

前面[Android 主线程 Looper 消息机制：fd 路径与 Message 路径](https://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484099&idx=1&sn=855757e47f5f9ed1b388f40973917814&scene=21#wechat_redirect)介绍了主线程 Looper 同时监听的两条独立触发路径：

| 路径 | 触发方式 | 用途 |
| --- | --- | --- |
| **fd 路径** | epoll 检测到 VSync fd 就绪 → JNI → `doFrame()` | 在 `nativePollOnce()` 返回前执行 |
| **Message 路径** | `Handler.post()` → MessageQueue 入队 → `next()` 出队 | `nativePollOnce()` 返回后执行 |

这两条路径并行存在，互不阻塞，但正因为它们相互独立，就带来一个新问题——**当 **`doFrame()`** 和 **`Handler.post()`** 的消息同时就绪时，谁先执行？**SyncBarrier 回答了这个问题：**保证 Traversal 一定在 Handler 消息之前执行。**

## Q：为什么 Handler.post() 要等 Traversal 完成？

以如下代码为例：

```
textView.setText("Hello");          // 触发 requestLayout()
textView.getHandler().post(() -> {  // 投递一个 Handler 消息
    int w = textView.getWidth();    // 期望拿到新宽度
});
```

`setText()` 注册了 Traversal 回调（等待 VSync），但 `post()` 的 Runnable 已经作为 Message 入队了。Looper 在 `nativePollOnce()` 中同时等待两种事件：

| 事件源 | 机制 | 举例 |
| --- | --- | --- |
| MessageQueue 中的 Message | `Handler.post()` | `post(GET_WIDTH)` |
| native fd 事件 | `DisplayEventReceiver` | VSync 信号 |

**两者谁先到达，取决于时序，不确定。** 如果 `post(GET_WIDTH)` 先被取出执行，就拿到了旧值。

## Q: 如何解决Handler.post() 和Traversal执行顺序？

此时的解法就是SyncBarrier。`scheduleTraversals()` 在注册 Traversal 回调的同时，向 MessageQueue 头部插入一个屏障：

![image](SyncBarrier_的来龙去脉1：屏障机制与_Handler_消息顺序_img_01.png)

以 setText 为例，这张序列图用时间线展示了 SyncBarrier 从插入到移除的完整生命周期，以及 `doFrame()` 如何在这个保护下安全执行。请对照下面的分步解释阅读。

**第一步：setText() 触发调度（前半部分）**。`App代码` 调用 `setText()` → `ViewRootImpl` 内部调用 `requestLayout()` → `scheduleTraversals()` 被调用。`scheduleTraversals()` 同时做两件事：① 调用 `postSyncBarrier()` 向 MessageQueue 头部插入一个 `target=null` 的 Message（屏障），这个屏障会阻塞后续所有同步消息；② 调用 `postCallback(CALLBACK_TRAVERSAL)` 向 Choreographer 注册 Traversal 回调，等待下一个 VSync 信号。与此同时，`post(() -> getWidth())` 的 Runnable 通过 `Handler` 入队到 MessageQueue，此时链表状态是 `[屏障] → [GET_WIDTH] → [...]`。

**第二步：屏障发挥作用（中间部分）**。`Looper` 调用 `next()` 检查链表，发现队头是屏障（`target==null`），于是跳过所有同步消息，没有可用的异步消息 → 进入 `nativePollOnce()` 等待。`GET_WIDTH` 消息被屏障挡住了，不会被取出执行。

**第三步：doFrame() 不受屏障影响（后半部分）**。`VSync` 信号通过 fd 事件唤醒 epoll → `Looper` 的 fd 回调路径触发 `Choreographer.doFrame()`（注意：这里不走 `next()` 返回，所以屏障完全不影响）。`doFrame()` 依次执行 INPUT → ANIMATION → TRAVERSAL 回调。`ViewRootImpl.doTraversal()` → `performTraversals()` 完成 Measure → Layout → Draw 后，调用 `removeSyncBarrier()` 移除屏障。此时链表变成 `[GET_WIDTH] → [...]`。最后执行 COMMIT 回调。

**第四步：消息恢复执行（末尾部分）**。`Looper` 的 `next()` 重新检查链表，此时屏障已移除，`GET_WIDTH` 是队头，正常返回。`dispatchMessage()` 执行 Runnable，`getWidth()` 返回新值。

**初学者最需要理解的点**：为什么 `doFrame()` 不受屏障影响？因为屏障是 MessageQueue 链表上的标记，只有 `next()` 检查链表时才有意义。而 `doFrame()` 是通过 fd 事件路径触发的——`nativePollOnce()` 内部 Native 检测到 fd 就绪后，通过 JNI 回调到 Java 层执行 `doFrame()`，执行后回到 Native 再返回。整个过程不经过 `next()` 的链表检查。这是两条完全独立的触发路径。

**SyncBarrier 的本质**：在两种不同事件源（MessageQueue 消息 vs native fd 事件）之间，建立**确定的先后顺序**——Traversal 必须先于 Handler 消息执行。

## Q: 是否只有getWidth() 存在时序问题？

post()` 里可能做任何事，都隐含一个假设："我执行时，View 树已经是最新状态"。

```
textView.getHandler().post(() -> {
    textView.getWidth();           // 读取宽度
    textView.getLeft();           // 读取位置
    scrollView.smoothScrollTo();  // 滚动（依赖子 View 已有新尺寸）
    findViewById(R.id.x).setText(); // 修改另一个 View
});
```

Google 在 `scheduleTraversals()` 源码注释中写得很清楚（L3088-3105）：

> *"The following behavior is load-bearing for public API correctness."*
> （以下行为是支撑公共 API 正确性的关键机制。）

这不是一个 corner case 的修复，而是 Android 框架的基础性契约。

## Q: 异步消息能穿过屏障，为什么没问题？

屏障的工作原理是：`next()` 遍历链表时遇到屏障（`target==null`），**跳过所有同步消息**，只返回异步消息（`msg.isAsynchronous() == true`）。那异步消息会不会在 Traversal 之前被取出执行，导致跟 `getWidth()` 一样的问题？

答案是不会，原因有两个层面。

原因一：应用代码无法创建异步消息

`Handler.post()` 创建的 Message 默认是**同步的**。要创建异步 Message，必须通过 `Handler.createAsync()` 获取异步 Handler，或者显式调用 `msg.setAsynchronous(true)`——普通应用代码不会这么做。所以 `post(() -> getWidth())` 一定是一个同步消息，一定会被屏障挡住。

原因二：能穿过屏障的异步消息，本身就是 Traversal 的上游

系统内部使用异步消息的场景不多，典型代表是 Input 事件投递。输入事件的处理结果（如点击触发了 `requestLayout()`）恰好是 Traversal 的触发源——它先执行是合理的，不会破坏"Traversal 之后读到的 View 状态是最新的"这个契约。

因此，屏障的精确设计意图是——**保证 **`Handler.post()`** 的同步消息不会在 Traversal 之前被 **`next()`** 取出执行**，而不是"保证没有任何东西在 Traversal 之前执行"。

## Q: 为什么 doFrame() 不受 SyncBarrier 影响？

这正是设计的关键。`doFrame()` 的触发走的是 **`DisplayEventReceiver`** 的 native fd 事件，不是 MessageQueue 的消息路径。

```
主线程 Looper 在 nativePollOnce() 中：

  ┌──────────────────────────────────────────┐
  │  MessageQueue 链表                        │
  │  [屏障] → [post(GET_WIDTH)] → [...]       │
  │  ↑ 被屏障阻塞                              │
  └──────────────────────────────────────────┘

  ┌──────────────────────────────────────────┐
  │  native fd 监听                           │
  │  DisplayEventReceiver 的 fd 有事件         │
  │  ↑ 不受屏障影响，直接回调 doFrame()          │
  └──────────────────────────────────────────┘
```

如果 `doFrame()` 也被屏障阻塞了，那 Traversal 永远无法执行，屏障也永远不会被移除——**死锁**。所以 `doFrame()` 必须走另一条路，这正是设计意图。

> *本文基于 Android 16 AOSP 源码分析，主要源文件：*`frameworks/base/core/java/android/view/ViewRootImpl.java`*、*`Choreographer.java`
