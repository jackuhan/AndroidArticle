原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483767&idx=1&sn=cd1059b813447f3d394c59cad434774f&chksm=f40bf18cc37c789aa9f3bb210173365de5846c0967e53c5c13dca3fa6a4e873b9facf9fdbe50

# Android面试笔记9：Android Handler 与 Linux pipe-epoll 机制详解

公众号：Q先生的奇思妙想 | 作者：Q先生 | 发布时间：2026-11-06 11:47

![封面图](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_21.jpg)


Android Handler 与 Linux pipe/epoll 机制

—— 从 Java 层消息机制到 Native 层事件驱动底层原理 ——

2026 年 11 月

第一章　Android Handler 详解

## 1.1 整体架构

Handler 消息机制由四个核心类组成：

| 组件 | 职责 |
| --- | --- |
| Handler | 发送和处理消息的入口 |
| Message | 消息载体，携带 what/obj/arg1/arg2 等数据 |
| MessageQueue | 消息队列（按 when 排序的单链表，非传统队列） |
| Looper | 循环不停地从 MessageQueue 取消息，分发给对应 Handler |

典型流程：

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_01.png)

## 1.2 核心源码解析

### 1.2.1 Handler 与 Looper 的绑定

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_02.png)

•关键点：Handler 必须在持有 Looper 的线程中创建。主线程不需要手动 Looper.prepare()，因为 ActivityThread.main() 已调用：

### 1.2.2 ThreadLocal 机制

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_03.png)

•每个线程最多一个 Looper（通过 ThreadLocal 隔离）

•一个 Looper 对应一个 MessageQueue

•一个线程可以有多个 Handler，共享同一个 MessageQueue

### 1.2.3 发送消息

sendMessage、post(Runnable)、sendEmptyMessageDelayed 最终都汇聚到：![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_04.png)

### 1.2.4 MessageQueue 入队

消息队列是按执行时间排序的单向链表：

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_05.png)

延迟消息不是"定时器"，而是靠时间比较实现：SystemClock.uptimeMillis() + delayMillis。

### 1.2.5 Looper.loop() 的取消息循环

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_06.png)

### 1.2.6 消息分发优先级

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_07.png)

### 1.2.7 消息阻塞原理：epoll

MessageQueue.next() 中当没有消息或最近的延迟消息未到时间时，会调用 nativePollOnce(ptr, timeoutMillis) 阻塞：

•Java 层 MessageQueue ↔ Native 层 Looper 通过 mPtr 关联

•Native 层使用 Linux epoll（监听管道/eventfd）

•入队新消息时 nativeWake() 写入管道字节，唤醒线程

•主线程无消息时休眠，不占 CPU，这就是为什么主线程死循环却不会 ANR（详见第五章）

## 1.3 重要特性

### 1.3.1 Message 的复用（享元模式）

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_08.png)

内部维护一个 50 容量的链表对象池（sPool），recycleUnchecked() 归还。

### 1.3.2 同步屏障（Sync Barrier）

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_09.png)

•屏障是一个 target == null 的消息

•遇到屏障时，next() 跳过所有同步消息，只处理异步消息

•用途：保证 ViewRootImpl 的绘制（scheduleTraversals）、输入事件等优先执行，保证 16ms 内完成一帧

### 1.3.3 IdleHandler

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_10.png)

## 1.4 典型使用

### 1.4.1 主线程更新 UI

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_11.png)

### 1.4.2 子线程 Handler

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_12.png)

也可直接用系统封装的 HandlerThread（内部已 prepare() + loop()）：

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_13.png)

## 1.5 常见问题与陷阱

### 1.5.1 内存泄漏（最经典）

非静态内部类 Handler 隐式持有外部 Activity 引用。若消息未处理完（如 postDelayed 10 秒），Activity 退出后无法被回收。

### 1.5.2 在子线程创建 Handler 报错

Can't create handler inside thread that has not called Looper.prepare() —— 未调用 Looper.prepare() 就 new Handler。

### 1.5.3 postDelayed 精度问题

uptimeMillis 基于系统启动时间（不含深度睡眠）。设备休眠时延迟时间会被"冻结"，实际触发会晚于预期。

### 1.5.4 loop() 阻塞与 ANR 的关系

ANR 是因为某条消息（点击、生命周期）处理超过 5 秒，而不是 loop() 本身阻塞。loop() 休眠期间恰恰是在等待消息，是正常状态。

### 1.5.5 消息未处理完就 quit

调用 Looper.quit() 会清空所有消息；quitSafely() 只清空延迟消息，已到时间的同步消息会执行完。

## 1.6 与新方案的对比

| 方案 | 特点 | 适用场景 |
| --- | --- | --- |
| Handler | 灵活、线程绑定 Looper | 跨线程通信、延迟任务 |
| View.post() | 底层就是 Handler，能获取 View 完成测量的时机 | 更新 UI |
| Executor / 线程池 | 无消息队列概念 | 并发任务 |
| Coroutines | Dispatchers.Main 是主线程 Looper 的协程封装 | Kotlin 项目异步 |
| LiveData / Flow | 结合生命周期的数据流 | MVVM 数据分发 |

Handler 机制是这些方案的地基——Dispatchers.Main 底层就是 Handler(Looper.getMainLooper())。

一句话总结：Handler 机制 = ThreadLocal 隔离的 Looper + epoll 驱动的 MessageQueue + 时间排序的单链表 + 消息复用池，通过"发送-排队-循环-分发"四个阶段实现线程间通信。

# 第二章　Linux pipe（管道）机制

## 2.1 基本概念

管道是 Linux 最古老的 IPC 方式，本质是内核中维护的一块环形缓冲区（默认 64KB），具有两个文件描述符：

•fd[0] — 读端

•fd[1] — 写端

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_14.png)

## 2.2 关键特性（阻塞行为）

| 操作 | 缓冲区状态 | 行为 |
| --- | --- | --- |
| read | 有数据 | 立即返回 |
| read | 空 | 阻塞（或非阻塞时返回 EAGAIN） |
| write | 未满 | 立即返回 |
| write | 满 | 阻塞（或非阻塞时返回 EAGAIN） |
| 写端全部关闭 | — | read 返回 0（EOF） |
| 读端全部关闭 | — | write 触发 SIGPIPE |

## 2.3 一个重要推论

read 端阻塞时不消耗 CPU——进程被内核挂起，进入等待队列，直到有数据写入才被唤醒。这就是"休眠-唤醒"模型，也是 epoll 事件驱动的基础。

Android Native 层用的是 eventfd 或管道（旧版本是管道，新版本已换成 eventfd），原理相同：一个可以被事件监控、能写入 1 字节就唤醒读方的 fd。

# 第三章　select / poll 的局限（epoll 出现的原因）

## 3.1 select

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_15.png)

•每次 select 都要把整个 fd 集合从用户态拷贝到内核态

•内核要线性遍历所有 fd 检查就绪状态，O(n)

•返回后用户态还要再遍历一遍才能知道哪些 fd 就绪

•FD_SETSIZE 默认 1024，有数量上限

## 3.2 poll

用 pollfd 数组去掉了 1024 上限，但仍然是每次全量拷贝 + 线性扫描，O(n) 复杂度没有改善。

## 3.3 结论：C10K 问题

当监控 10 万个连接、但任一时刻只有几百个活跃时，select/poll 的开销与连接数成正比，这就是著名的 C10K 问题。epoll 由此诞生。

# 第四章　epoll 机制详解

## 4.1 核心 API（三个）

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_16.png)

## 4.2 关键设计：红黑树 + 就绪链表

epoll 实例在内核中由两部分组成：

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_17.png)

•事件注册一次，反复生效——fd 和事件信息只拷贝进内核一次（红黑树），之后 epoll_wait 无需重复传递。

## 4.3 事件就绪的回调机制（核心）

epoll 挂钩了每个 fd 的驱动回调：

1.epoll_ctl 注册 fd 时，在 fd 对应的设备等待队列上注册一个回调函数 ep_poll_callback

2.当 fd 上有事件发生（如网卡收到数据、管道被写入数据），驱动调用这个回调

3.回调把该 fd 对应的 epitem 插入就绪链表，并唤醒阻塞在 epoll_wait 上的进程

4.epoll_wait 被唤醒后只需把就绪链表的内容拷贝给用户态，O(活跃数)，与总连接数无关

网卡收数据 → 中断 → 协议栈处理 → socket 就绪

→ 触发 ep_poll_callback → epitem 挂入就绪链表 → 唤醒 epoll_wait

这就是 O(1) 事件通知 的本质：不扫描全部 fd，而是事件"反向推送"。

## 4.4 LT 与 ET 模式

|  | 水平触发 LT（默认） | 边缘触发 ET |
| --- | --- | --- |
| 就绪事件未处理完 | 下次 epoll_wait 仍会通知 | 只通知一次 |
| 性能 | 可能重复通知，略低 | 减少唤醒次数，更高 |
| 编程要求 | 简单 | 必须配合非阻塞 fd，一次把数据读写到 EAGAIN |
| 典型用户 | 一般服务 | Nginx、Redis |

ET 模式下如果没读完数据且不再读，事件就"丢"了，所以必须循环读到 EAGAIN：

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_18.png)

## 4.5 为什么 epoll 快（总结）

1.红黑树管理 fd：注册一次，无需每次全量拷贝

2.回调驱动：就绪事件主动挂链表，无 O(n) 扫描

3.就绪链表返回：epoll_wait 只返回活跃 fd，O(活跃数)

4.mmap 无关：网上流传"epoll 用 mmap 减少拷贝"是讹传，epoll 并没有使用共享内存

# 第五章　pipe + epoll 组合：Handler 的底层实现

回到 Handler 的话题，Native 层 Looper 正是这两个机制的结合。

## 5.1 架构图

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_19.png)

## 5.2 简化源码（AOSP native looper）

![](Android面试笔记9：Android_Handler_与_Linux_pipe-epoll_机制详解_img_20.png)

## 5.3 完整流程

1.sendMessageDelayed：Java 层把消息按 when 插入链表，若队列原本为空 → nativeWake()

2.nativePollOnce：计算队头消息的延迟时间作为 timeoutMillis，调用 epoll_wait 进入休眠

•休眠期间：进程挂起在内核等待队列，不消耗 CPU

3.唤醒条件（任一满足）：

◦nativeWake() 向 wake fd 写入数据 → 管道/eventfd 可读 → epoll 返回

◦epoll_wait 的 timeout 到期（延迟消息时间到了）

◦其他被注册的 fd（如 InputChannel 的输入事件）就绪

4.被唤醒后：取出到期的消息，交给 Handler.dispatchMessage()

## 5.4 为什么这样设计

•精准的定时：延迟消息不是靠定时器轮询，而是用 epoll_wait 的 timeout 一次搞定，既精确又省电

•统一的事件源：主线程的 epoll 同时监听消息队列唤醒 fd、触摸/按键 InputChannel、异步信号等，一套循环处理所有事件

•省电：主线程大部分时间休眠，这正是 Android 系统中"Looper.loop() 死循环却不卡死不耗电"的答案

# 第六章　总结对比

|  | pipe | epoll |
| --- | --- | --- |
| 本质 | 内核环形缓冲区的 IPC | 事件通知机制（多路复用器） |
| 阻塞方式 | 读空/写满时挂起 | epoll_wait 等待就绪事件 |
| 唤醒方式 | 写入数据唤醒读方 | 回调把 epitem 挂就绪链表后唤醒 |
| 复杂度 | 单管道，一对一 | O(活跃 fd 数)，支持海量 fd |
| 在 Handler 中 | eventfd/管道作为"唤醒信使" | 统一监听唤醒事件和超时 |

一句话总结：pipe 提供了"写入即唤醒"的最小信号通道，epoll 提供了"不轮询、事件驱动、O(1) 就绪通知"的等待机制；Android 把两者结合，用 epoll_wait(timeout) 同时实现了消息阻塞、延迟定时和多事件源监听——这就是 Handler 消息队列在 Native 层的全部秘密。