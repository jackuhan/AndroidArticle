原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484400&idx=1&sn=3b82a257553339e6498b4beb88bee729&chksm=c3d6b6b5f4a13fa351bc90a2f27bddd347114e8b9559e5cb90f7491ee1142136f933b09d9287

# Android显示系统7 - BLASTBufferQueue缓冲提交机制

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-25 06:00

![封面图](Android显示系统7_-_BLASTBufferQueue缓冲提交机制_img_07.jpg)


> 本文回答两个问题。第一，BLASTBufferQueue 是什么。第二，Android 11 为什么引入它，解决了什么问题。

## 1. 总体概览

BLASTBufferQueue（简称 BBQ）是 Android 11 引入的缓冲队列适配器，位于应用进程，负责将应用渲染的图形缓冲提交给 SurfaceFlinger。它的核心职责是 bridging the gap between the traditional BufferQueue mechanism and SurfaceFlinger's atomic Transaction system.

在 Android 10 及之前的架构中，应用通过 BufferQueue 提交缓冲，SurfaceFlinger 直接作为消费者从队列中获取缓冲。每次缓冲的获取和释放都需要经过跨进程的 Binder 调用：应用调用 `queueBuffer()` 将缓冲放入队列，SurfaceFlinger 处理后通过 Binder 回调通知应用释放缓冲。这种设计导致两个问题：一是 Binder 调用开销大，每次帧提交需要两次跨进程通信；二是缓冲提交和窗口状态变更（如位置、大小）分开处理，可能出现中间状态不一致。

BLASTBufferQueue 通过三个关键设计解决这些问题。第一，把消费者移到应用进程内部，缓冲的获取在本地完成，只有提交跨进程。第二，把缓冲提交封装进 Transaction，与窗口状态变更原子合并。第三，用共享内存通道替代 Binder 回调传递缓冲释放通知。

BLAST 的全称是 "BufferQueue Less Atomic Surface Transaction"（待验证），核心思想是把缓冲提交从事务中独立出来，改为事务的一部分。

本章引用的源码：

1. `frameworks/native/libs/gui/include/gui/BLASTBufferQueue.h:89-363`（BLASTBufferQueue 类定义）
2. `frameworks/native/libs/gui/BLASTBufferQueue.cpp`（实现）

## 2. 总体架构

下图展示 BLASTBufferQueue 在应用进程与 SurfaceFlinger 之间的位置。应用进程内，BLASTBufferQueue 夹在应用生产者与 SurfaceFlinger 之间，内部维护一套 BufferQueue（生产者 + 消费者），消费者是 BLASTBufferItemConsumer，运行在应用进程。缓冲可用时，BLASTBufferQueue 在本地获取缓冲，构造 Transaction，通过单向 Binder 调用发给 SurfaceFlinger。

![blast_buffer_queue_arch](Android显示系统7_-_BLASTBufferQueue缓冲提交机制_img_01.png)

blast_buffer_queue_arch

总体框图按三个层次从上到下排列，依次是应用层、Native 层与内核层，进程画成闭合分组嵌在所属层的横条内。应用层的应用渲染线程属于应用进程，进程归属写在组件名称下方的标注里。Native 层横条内嵌应用进程与 SurfaceFlinger 进程两个闭合分组：应用进程分组内是 BBQBufferQueueProducer（内部生产者）、BLASTBufferQueue（协调者）、BLASTBufferItemConsumer（内部消费者）与 SurfaceComposerClient，SurfaceFlinger 进程分组内是 BufferReleaseChannel 的服务端与 Layer。内核层的 Unix 域套接字不属于任何进程，单独成块，它是 BufferReleaseChannel 的底层通道。连线用颜色区分调用边界，灰色是进程内调用，蓝色是跨进程的 Binder 调用，虚线表示 Unix 域套接字通道。路径 6 与路径 8 以节点自环表示进程内动作，路径 5 与路径 7 交叉处的半圆跳桥表示两条连线不交互。

各组件职责如下。应用渲染线程调用 `queueBuffer()` 把缓冲放进 BLASTBufferQueue 的内部生产者（BBQBufferQueueProducer）。内部生产者通知 BLASTBufferItemConsumer（仍在应用进程），后者获取缓冲并构造 Transaction。Transaction 包含 `setBuffer()`、`setDataspace()`、`setSurfaceDamageRegion()` 等调用，通过单向 Binder 发给 SurfaceFlinger。SurfaceFlinger 的 Layer 接收缓冲，渲染完成后通过 BufferReleaseChannel 通知应用进程释放缓冲，不再使用 Binder 回调。

各层职责从上到下依次展开。应用层是发起渲染的应用渲染线程，帧数据由它产生。Native 层承载链路主体，应用进程分组完成缓冲的本地获取与事务构造，并经 SurfaceComposerClient 提交事务；SurfaceFlinger 进程分组内的 Layer 接收并应用缓冲，BufferReleaseChannel 的服务端发送释放通知。内核层的 Unix 域套接字在两个进程间传递释放通知。

图中的编号路径解释如下。

1. **路径 1，入队**。应用渲染线程调用 `IGraphicBufferProducer::queueBuffer()`，缓冲进入 BLASTBufferQueue 的内部生产者。边界：进程内调用。
2. **路径 2，通知可用**。内部生产者调用 `FrameAvailableListener::onFrameAvailable()`，通知 BLASTBufferQueue 有新缓冲。边界：进程内调用。
3. **路径 3，本地获取**。BLASTBufferQueue 调用 `BLASTBufferItemConsumer::acquireBuffer()` 获取缓冲。消费者在应用进程，获取是进程内调用，不经过 Binder。
4. **路径 4，构造事务**。BLASTBufferQueue 构造 `SurfaceComposerClient::Transaction`，调用 `setBuffer()` 写入缓冲、acquire fence、帧号等，调用 `setDataspace()`、`setSurfaceDamageRegion()` 等写入其他属性。边界：进程内调用。
5. **路径 5，提交事务**。BLASTBufferQueue 调用 `Transaction::apply()`，通过单向 Binder 调用 `ISurfaceComposer::setTransactionState()` 发给 SurfaceFlinger。边界：跨进程 Binder（单向，不阻塞）。
6. **路径 6，应用缓冲**。SurfaceFlinger 接收 Transaction，调用 `Layer::setBuffer()` 把缓冲应用到图层。边界：进程内调用（SurfaceFlinger 进程内）。
7. **路径 7，释放通知**。SurfaceFlinger 通过 BufferReleaseChannel 的写入端把释放通知写入 Unix 域套接字，经内核送达应用进程。边界：跨进程，经内核的套接字缓冲区，非 Binder。
8. **路径 8，接收通知**。应用进程的 BufferReleaseReader 被 epoll 唤醒，从套接字读取通知并调用 `releaseBufferCallback()`。边界：进程内调用。
9. **路径 9，归还缓冲**。BLASTBufferQueue 调用内部 BufferQueue 的 `releaseBuffer()` 把缓冲归还给生产者，生产者可以再次出队。边界：进程内调用。

本章术语说明：

> BLASTBufferQueue：Android 11 引入的缓冲队列适配器，位于应用进程，内部维护一套 BufferQueue，把缓冲提交封装进 SurfaceComposerClient::Transaction，以原子方式发给 SurfaceFlinger。
> Transaction：应用提交给 SurfaceFlinger 的一组图层状态变更，包含缓冲、位置、大小、裁剪等属性，一次 Binder 调用原子生效。

> BufferReleaseChannel：应用进程与 SurfaceFlinger 之间的释放通知通道，用 Unix 域套接字（SOCK_SEQPACKET）实现，通过 SCM_RIGHTS 传递文件描述符（Fence），替代 Binder 回调通知缓冲释放。
> 单向 Binder 调用：调用方不等待返回的 Binder 调用，调用后立即返回，不阻塞调用线程。
> epoll：Linux 内核提供的 I/O 多路复用机制，可以高效监听多个文件描述符的事件。
> eventfd：内核提供的计数器型文件描述符，读写的是一个 64 位整数，常用于事件通知。

本章引用的源码：

1. `frameworks/native/libs/gui/include/gui/BLASTBufferQueue.h:89-363`（BLASTBufferQueue 类定义）
2. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:760-851`（onFrameAvailable）
3. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:556-737`（acquireNextBufferLocked）
4. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140-1219`（Transaction::apply）
5. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359-5438`（setTransactionState）
6. `frameworks/native/libs/gui/include/gui/BufferReleaseChannel.h:34-126`（BufferReleaseChannel 定义）
7. `frameworks/native/libs/gui/BufferReleaseChannel.cpp:267-345`（open 实现）
8. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:1152-1508`（BufferReleaseReader）

## 3. 设计思想

BLASTBufferQueue 的关键设计决策有四项，每一项都针对旧架构的具体问题。

1. **消费者移到应用进程**。旧方案 SurfaceFlinger 是消费者，每次获取和释放缓冲都要跨进程。BLAST 把消费者放在应用进程，获取缓冲是进程内调用，只有提交和释放通知跨进程。这样做的收益是减少 Binder 调用次数：旧方案需要 `queueBuffer` 和 `onBufferReleased` 两次 Binder 调用，BLAST 只需一次 `setTransactionState`。源码依据：`BLASTBufferQueue.cpp` 的 `onFrameAvailable()` 在应用进程调用 `mConsumer->acquireBuffer()`，然后构造 Transaction。
2. **单向 Binder 调用**。Transaction 通过单向 Binder 发送，调用方不阻塞。旧方案同步 Binder 调用可能死锁，因为生产者监听器回调进队列。单向调用的另一个收益是提高吞吐量：渲染线程提交事务后立即返回，可以继续准备下一帧，不需要等待 SurfaceFlinger 处理完成。源码依据：`BLASTBufferQueue.cpp:715` 的 `apply(false /* synchronous */, true /* oneWay */)`，以及 `:330-331` 的注释说明"All of our transactions remain in order, since they are one-way binder calls from a single process, to a single interface"。
3. **BufferReleaseChannel 替代 Binder 回调**。缓冲释放通知通过 Unix 域套接字传递，不用 Binder。套接字通信比 Binder 调用更轻量，SurfaceFlinger 写入后立即返回，不阻塞合成流程。应用进程用 epoll 高效等待释放通知，通过 eventfd 实现中断机制，避免死锁。文件描述符（Fence）通过 SCM_RIGHTS 传递，避免序列化开销。源码依据：`BufferReleaseChannel.cpp:267-345` 的 `open()` 使用 `socketpair(AF_UNIX, SOCK_SEQPACKET, 0, sockets)`，消费者端设置为非阻塞（`O_NONBLOCK`），缓冲区大小 32KB。
4. **原子事务**。缓冲提交与属性变更（位置、大小、裁剪等）合并在一个 Transaction，原子生效。旧方案缓冲和属性分开提交，可能出现中间状态，比如缓冲已提交但窗口大小未更新。原子事务保证状态一致性：SurfaceFlinger 要么应用全部变更，要么全部不应用。源码依据：`Transaction::setBuffer()` 与其他 `set*()` 方法在同一个 Transaction 里，通过 `apply()` 原子提交。

本章引用的源码：

1. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:760-851`（onFrameAvailable，消费者本地化）
2. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:715`（单向 Binder 调用）
3. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:330-331`（单向调用顺序保证注释）
4. `frameworks/native/libs/gui/BufferReleaseChannel.cpp:267-345`（BufferReleaseChannel 实现）
5. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1685-1733`（Transaction::setBuffer）

## 4. 关键对象

理解 BLASTBufferQueue 的主链路需要以下关键对象。

![](Android显示系统7_-_BLASTBufferQueue缓冲提交机制_img_02.png)

1. **BLASTBufferQueue**：应用进程内的缓冲队列适配器，负责连接 BufferQueue 和 SurfaceFlinger 的 Transaction 系统。关键字段 `mProducer` 和 `mConsumer` 持有内部 BufferQueue 的生产者和消费者接口，`mBufferItemConsumer` 持有本地消费者，`mSubmitted` 记录已提交给 SurfaceFlinger 的缓冲映射，`mPendingRelease` 是待释放缓冲队列，`mSyncTransaction` 指向同步事务，`mBufferReleaseProducer` 和 `mBufferReleaseReader` 分别持有释放通道的生产者和读取器。关键方法 `onFrameAvailable()` 处理帧可用回调，`acquireNextBufferLocked()` 获取缓冲并构造事务，`syncNextTransaction()` 设置同步事务，`releaseBufferCallback()` 处理缓冲释放。源码位置 `frameworks/native/libs/gui/include/gui/BLASTBufferQueue.h:89-363` 和 `frameworks/native/libs/gui/BLASTBufferQueue.cpp`。
2. **BBQBufferQueueProducer**：BLASTBufferQueue 的内部生产者，继承自 BufferQueueProducer。使用 AsyncProducerListener 包装监听器，实现异步回调，避免死锁。重写 `waitForBufferRelease()` 通过 BufferReleaseReader 阻塞等待缓冲释放。重写 `query()` 返回 `NATIVE_WINDOW_QUEUES_TO_WINDOW_COMPOSER = 1`，表示缓冲直接提交给合成器。源码位置 `frameworks/native/libs/gui/BLASTBufferQueue.cpp:1194-1289`。
3. **BLASTBufferItemConsumer**：BLASTBufferQueue 的内部消费者，继承自 BufferItemConsumer，运行在应用进程。关键方法 `addAndGetFrameTimestamps()` 管理帧时间戳历史，`updateFrameTimestamps()` 更新帧的 latch、present 等时间戳。源码位置 `frameworks/native/libs/gui/include/gui/BLASTBufferQueue.h:48-87`。
4. **BufferReleaseChannel**：应用进程与 SurfaceFlinger 之间的释放通知通道，使用 Unix 域套接字（SOCK_SEQPACKET）实现。包含两个端点：ConsumerEndpoint（应用进程端，非阻塞读取）和 ProducerEndpoint（SurfaceFlinger 端，写入释放栅栏）。消息格式包含 ReleaseCallbackId（bufferId + framenumber）、Fence（通过文件描述符传递）、maxAcquiredBufferCount。通过 SCM_RIGHTS 传递文件描述符，避免序列化开销。源码位置 `frameworks/native/libs/gui/include/gui/BufferReleaseChannel.h:34-126` 和 `frameworks/native/libs/gui/BufferReleaseChannel.cpp`。
5. **BufferReleaseReader**：应用进程内的释放通知读取器，使用 epoll 监听多个文件描述符。关键字段 `mEpollFd` 持有 epoll 实例，`mEventFd` 持有中断事件。构造时注册监听消费者端套接字和 eventfd。`readBlocking()` 方法通过 `epoll_pwait2()` 阻塞等待，收到通知后调用 `ConsumerEndpoint::readReleaseFence()` 读取释放信息。支持通过 eventfd 中断等待，避免死锁。源码位置 `frameworks/native/libs/gui/BLASTBufferQueue.cpp:1152-1508`。
6. **SurfaceComposerClient**：应用进程与 SurfaceFlinger 通信的客户端代理。内部类 Transaction 封装一组图层状态变更。关键方法 `Transaction::apply()` 通过 Binder 调用 `ISurfaceComposer::setTransactionState()` 提交事务。源码位置 `frameworks/native/libs/gui/SurfaceComposerClient.cpp`。
7. **Transaction**：SurfaceComposerClient 的内部类，表示一组原子应用的图层状态变更。关键方法 `setBuffer()` 写入缓冲、acquire fence、帧号等属性，`setDataspace()` 设置色彩空间和损坏区域等其他属性。还支持 `setBufferHasBarrier()` 设置帧排序屏障，`addTransactionCompletedCallback()` 注册完成回调。源码位置 `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140-1219` 和 `:1673-1733`。
8. **Layer**：SurfaceFlinger 进程内的图层对象，代表一个可合成的图形层。关键方法 `setBufferReleaseChannel()` 设置释放通道，`callReleaseBufferCallback()` 在合成完成后通知释放。源码位置 `frameworks/native/services/surfaceflinger/Layer.cpp:716-754`。

本章引用的源码：

1. `frameworks/native/libs/gui/include/gui/BLASTBufferQueue.h:89-363`（BLASTBufferQueue）
2. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:1194-1289`（BBQBufferQueueProducer）
3. `frameworks/native/libs/gui/include/gui/BLASTBufferQueue.h:48-87`（BLASTBufferItemConsumer）
4. `frameworks/native/libs/gui/include/gui/BufferReleaseChannel.h:34-126`（BufferReleaseChannel）
5. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:1152-1508`（BufferReleaseReader）
6. `frameworks/native/libs/gui/SurfaceComposerClient.cpp`（SurfaceComposerClient 和 Transaction）
7. `frameworks/native/services/surfaceflinger/Layer.cpp:716-754`（Layer）

## 5. 关键机制说明：BufferReleaseChannel

BufferReleaseChannel 是 BLASTBufferQueue 的核心机制之一，用于替代传统的 Binder 回调传递缓冲释放通知。它使用 Unix 域套接字在 SurfaceFlinger 和应用进程之间建立双向通信通道，通过共享内存传递消息，通过文件描述符传递 Fence。

### 5.1 通道建立

通道在 BLASTBufferQueue 初始化时建立。`BufferReleaseChannel::open()` 方法创建一对 Unix 域套接字，一端给应用进程（ConsumerEndpoint），一端给 SurfaceFlinger（ProducerEndpoint）。

```
// BufferReleaseChannel.cpp:267-345
int sockets[2];
socketpair(AF_UNIX, SOCK_SEQPACKET, 0, sockets);

// 配置缓冲区大小（32KB）
size_t bufferSize = 32 * 1024;
setsockopt(consumerFd, SOL_SOCKET, SO_SNDBUF, &bufferSize, sizeof(bufferSize));
setsockopt(consumerFd, SOL_SOCKET, SO_RCVBUF, &bufferSize, sizeof(bufferSize));

// 消费者端设置为非阻塞
int flags = fcntl(consumerFd, F_GETFL, 0);
fcntl(consumerFd, F_SETFL, flags | O_NONBLOCK);

// 消费者端只读
shutdown(consumerFd, SHUT_WR);
```

使用 `SOCK_SEQPACKET` 类型保证消息边界，每次读取都能完整接收一条消息。消费者端设置为非阻塞，支持轮询模式。生产者端设置 1 秒超时，避免永久阻塞。

### 5.2 消息格式

通道传递的消息是 `Message` 结构，包含三个字段：

- **ReleaseCallbackId**：64 位 bufferId 和 64 位 framenumber，唯一标识一个缓冲。
- **Fence**：通过文件描述符传递，表示缓冲的释放时机。使用 `SCM_RIGHTS` 辅助消息跨进程传递文件描述符。
- **maxAcquiredBufferCount**：32 位整数，表示消费者最多可以持有多少个缓冲。

### 5.3 释放通知流程

SurfaceFlinger 完成缓冲的合成后，调用 `Layer::callReleaseBufferCallback()` 通知应用进程释放缓冲。

```
// Layer.cpp:743
void Layer::callReleaseBufferCallback(...) {
    if (mBufferReleaseChannel) {
        mBufferReleaseChannel->writeReleaseFence(callbackId, fence, maxAcquiredBufferCount);
    }
}
```

`ProducerEndpoint::writeReleaseFence()` 通过 `sendmsg()` 将消息写入套接字。消息包含 ReleaseCallbackId、Fence 文件描述符和 maxAcquiredBufferCount。

应用进程的 `BufferReleaseReader` 通过 epoll 监听套接字事件。

```
// BLASTBufferQueue.cpp:1460-1490
status_t BufferReleaseReader::readBlocking(...) {
    epoll_pwait2(mEpollFd, &event, 1, timespec, nullptr);
    
    if (event.data.fd == mEventFd) {
        return WOULD_BLOCK;  // 被中断
    }
    
    return mConsumerEndpoint->readReleaseFence(...);
}
```

`epoll_pwait2()` 阻塞等待，直到套接字有数据可读或 eventfd 被触发。收到通知后，调用 `ConsumerEndpoint::readReleaseFence()` 通过 `recvmsg()` 读取消息，包括通过 `SCM_RIGHTS` 传递的 Fence 文件描述符。

### 5.4 中断机制

BufferReleaseReader 使用 eventfd 实现中断机制。当需要取消等待时（比如 BLASTBufferQueue 销毁），调用 `interrupt()` 方法向 eventfd 写入一个值，触发 epoll 事件，使 `readBlocking()` 立即返回。

```
// BLASTBufferQueue.cpp:1425-1458
mEventFd = eventfd(0, EFD_CLOEXEC | EFD_NONBLOCK);
epoll_ctl(mEpollFd, EPOLL_CTL_ADD, mEventFd, ...);
```

这种设计避免了死锁：如果应用进程在等待释放通知时崩溃或断开连接，SurfaceFlinger 不会因为写入阻塞而卡住。

### 5.5 与 Binder 回调的对比

旧方案使用 Binder 回调通知缓冲释放。SurfaceFlinger 调用应用进程提供的 `onBufferReleased()` 回调，通过 Binder IPC 传递。这种方式有两个问题：一是 Binder 调用开销大，每次释放都需要跨进程通信；二是回调是同步的，可能阻塞 SurfaceFlinger 的合成流程。

BufferReleaseChannel 的优势在于：一是套接字通信比 Binder 调用更轻量，SurfaceFlinger 写入后立即返回；二是异步通信，不阻塞合成流程；三是支持阻塞等待和中断，灵活性更高；四是文件描述符通过 SCM_RIGHTS 传递，避免序列化开销。

本章引用的源码：

1. `frameworks/native/libs/gui/BufferReleaseChannel.cpp:267-345`（open 实现）
2. `frameworks/native/libs/gui/include/gui/BufferReleaseChannel.h:100-123`（Message 结构）
3. `frameworks/native/libs/gui/BufferReleaseChannel.cpp:202`（writeReleaseFence）
4. `frameworks/native/libs/gui/BufferReleaseChannel.cpp:136`（readReleaseFence）
5. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:1152-1508`（BufferReleaseReader）
6. `frameworks/native/services/surfaceflinger/Layer.cpp:716-754`（callReleaseBufferCallback）

## 6. 调用流

### 6.1 帧提交主链路

触发条件：应用渲染线程完成一帧的渲染，调用 `queueBuffer()` 提交缓冲。![](Android显示系统7_-_BLASTBufferQueue缓冲提交机制_img_03.png)

1. **路径 1，入队**。应用渲染线程调用 `IGraphicBufferProducer::queueBuffer()`，缓冲进入 BBQBufferQueueProducer 的内部队列。边界：进程内调用。源码位置：`BLASTBufferQueue.cpp:1194-1289`。
2. **路径 2，通知可用**。BBQBufferQueueProducer 调用 `FrameAvailableListener::onFrameAvailable()`，通知 BLASTBufferQueue 有新缓冲可用。边界：进程内调用。源码位置：`BLASTBufferQueue.cpp:760-851`。
3. **路径 3，本地获取**。BLASTBufferQueue 调用 `BLASTBufferItemConsumer::acquireBuffer()` 获取缓冲。消费者在应用进程，获取是进程内调用，不经过 Binder。返回的 BufferItem 包含缓冲指针、帧号、时间戳、损坏区域等元数据。源码位置：`BLASTBufferQueue.cpp:588`。
4. **路径 4，构造事务**。BLASTBufferQueue 构造 `SurfaceComposerClient::Transaction`，调用 `setBuffer()` 写入缓冲、acquire fence、帧号、生产者 ID、释放回调等属性，调用 `setDataspace()` 设置色彩空间和损坏区域等其他属性。边界：进程内调用。源码位置：`BLASTBufferQueue.cpp:656-691`。
5. **路径 5，提交事务**。BLASTBufferQueue 调用 `Transaction::apply(false /* synchronous */, true /* oneWay */)`，通过单向 Binder 调用 `ISurfaceComposer::setTransactionState()` 发给 SurfaceFlinger。单向调用立即返回，不等待 SurfaceFlinger 处理完成。源码位置：`SurfaceComposerClient.cpp:1140-1219` 和 `BLASTBufferQueue.cpp:715`。
6. **路径 6，应用缓冲**。SurfaceFlinger 接收 Transaction，解析 TransactionState 中的 ComposerState，通过 `LayerHandle::getLayer()` 获取 Layer 对象。调用 `Layer::setBufferReleaseChannel()` 设置释放通道，调用 `checkBufferBarrier()` 检查帧排序屏障，将缓冲 latch 到 Layer 并准备合成。边界：进程内调用（SurfaceFlinger 进程内）。源码位置：`SurfaceFlinger.cpp:5359-5438` 和 `:5151-5206`。

### 6.2 缓冲释放链路

触发条件：SurfaceFlinger 完成缓冲的合成，不再需要持有该缓冲。

![](Android显示系统7_-_BLASTBufferQueue缓冲提交机制_img_04.png)

1. **路径 7，释放通知**。SurfaceFlinger 完成缓冲的合成后，调用 `Layer::callReleaseBufferCallback()`。该方法检查 Layer 是否设置了 BufferReleaseChannel，如果有则调用 `TransactionCallbackInvoker::sendCallbacks()` 遍历所有待释放的缓冲，对每个缓冲调用 `BufferReleaseChannel::ProducerEndpoint::writeReleaseFence()`。`writeReleaseFence()` 通过 `sendmsg()` 将消息写入 Unix 域套接字，消息包含 ReleaseCallbackId、Fence 文件描述符（通过 SCM_RIGHTS 传递）和 maxAcquiredBufferCount。边界：跨进程共享内存（Unix 域套接字，非 Binder）。源码位置：`Layer.cpp:716-754` 和 `TransactionCallbackInvoker.cpp:169-179`。
2. **路径 8，接收通知**。应用进程的 BufferReleaseReader 通过 `epoll_pwait2()` 阻塞等待套接字事件。当套接字有数据可读时，epoll 唤醒 Reader，调用 `ConsumerEndpoint::readReleaseFence()`。`readReleaseFence()` 通过 `recvmsg()` 读取消息，包括通过 SCM_RIGHTS 接收的 Fence 文件描述符。读取完成后，调用 `BLASTBufferQueue::releaseBufferCallback()`，将释放信息添加到 `mPendingRelease` 队列。边界：进程内调用（epoll 唤醒）。源码位置：`BLASTBufferQueue.cpp:1460-1490` 和 `:470-543`。
3. **路径 9，归还缓冲**。BLASTBufferQueue 检查 `mPendingRelease` 队列的大小，如果529-543。

### 6.3 同步事务链路

触发条件：WindowManager 或其他调用方需要把缓冲提交与窗口状态变更（如位置、大小）原子地合并。

![](Android显示系统7_-_BLASTBufferQueue缓冲提交机制_img_05.png)

1. **路径 10，同步下一事务**。调用方调用 `BLASTBufferQueue::syncNextTransaction()`，传入回调函数和 `acquireSingleBuffer` 标志。BLASTBufferQueue 设置 `mTransactionReadyCallback`，创建新的 `mSyncTransaction`，进入同步模式。如果 `acquireSingleBuffer = true`，只 acquire 一个缓冲后清除同步模式；如果 `acquireSingleBuffer = false`，持续同步直到调用 `stopContinuousSyncTransaction()`。源码位置：`BLASTBufferQueue.cpp:868-886`。
2. **路径 11，合并事务**。在同步模式下，`onFrameAvailable()` 检测到 `mTransactionReadyCallback` 不为空，调用 `acquireNextBufferLocked(mSyncTransaction)` 获取缓冲并合并到 `mSyncTransaction`。合并完成后，调用 `mTransactionReadyCallback(mSyncTransaction)`，调用方可以在回调中设置窗口状态变更（如位置、大小、裁剪等）。调用方构造自己的 Transaction，调用 `BLASTBufferQueue::mergeWithNextTransaction()` 把状态变更合并到下一个缓冲提交的事务里。源码位置：`BLASTBufferQueue.cpp:760-851` 和 `:1019-1030`。
3. **路径 12，提交合并事务**。BLASTBufferQueue 构造包含缓冲与额外状态的 Transaction，通过单向 Binder 发给 SurfaceFlinger。SurfaceFlinger 原子应用所有变更，保证状态一致性。源码位置：同路径 5。

### 6.4 帧排序屏障链路

触发条件：单向 Binder 调用可能乱序到达 SurfaceFlinger，需要保证帧顺序。

![](Android显示系统7_-_BLASTBufferQueue缓冲提交机制_img_06.png)

1. **路径 13，设置屏障**。BLASTBufferQueue 在 `acquireNextBufferLocked()` 中检查 `mSetBufferBarrier` 标志，如果为 true，调用 `Transaction::setBufferHasBarrier(mSurfaceControl, mLastAppliedFrameNumber)`，在事务里标记缓冲的帧号与屏障标志。`mLastAppliedFrameNumber` 记录最后应用的帧号，SurfaceFlinger 收到后，确保低帧号的缓冲先应用，高帧号的缓冲等待。源码位置：`SurfaceComposerClient.cpp:1673-1683` 和 `BLASTBufferQueue.cpp:723-726`。
2. **路径 14，检查屏障**。SurfaceFlinger 在 `setTransactionState()` 处理事务时，调用 `checkBufferBarrier()` 检查屏障。如果检测到 `bufferData->hasBarrier` 为 true，比较 `layer->barrierFrameNumber` 和 `bufferData->barrierFrameNumber`。如果屏障帧号小于当前帧号，检查屏障帧是否已应用（通过 `flushState.bufferLayersReadyToPresent` 查询）。如果屏障帧未应用，事务标记为 `NotReadyBarrier`，等待屏障帧。如果等待超过 4 秒，超时忽略屏障，直接应用事务。源码位置：`SurfaceFlinger.cpp:5151-5206`。
3. **路径 15，更新屏障状态**。屏障帧应用后，SurfaceFlinger 更新 `layer->barrierProducerId` 和 `layer->barrierFrameNumber`，记录最新的生产者 ID 和帧号。如果检测到乱序缓冲（新缓冲的帧号小于屏障帧号），记录错误日志并触发事务跟踪写入器。源码位置：`RequestedLayerState.cpp:218-229`。

本章引用的源码：

1. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:760-851`（onFrameAvailable）
2. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:556-737`（acquireNextBufferLocked）
3. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140-1219`（Transaction::apply）
4. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359-5438`（setTransactionState）
5. `frameworks/native/services/surfaceflinger/Layer.cpp:716-754`（callReleaseBufferCallback）
6. `frameworks/native/services/surfaceflinger/TransactionCallbackInvoker.cpp:169-179`（sendCallbacks）
7. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:868-886`（syncNextTransaction）
8. `frameworks/native/libs/gui/BLASTBufferQueue.cpp:1019-1030`（mergeWithNextTransaction）
9. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1673-1683`（setBufferHasBarrier）
10. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5151-5206`（checkBufferBarrier）
11. `frameworks/native/services/surfaceflinger/RequestedLayerState.cpp:218-229`（屏障状态更新）

## 7. 总结

BLASTBufferQueue 是 Android 11 引入的缓冲队列适配器，把缓冲消费者从 SurfaceFlinger 移到应用进程，缓冲提交改为 Transaction 的一部分。主链路是应用渲染线程入队 → BLAST 本地获取 → 构造 Transaction → 单向 Binder 发给 SurfaceFlinger → Layer 应用缓冲。外围路径包括 BufferReleaseChannel 的释放通知、同步事务的合并机制、帧排序屏障。

BLAST 解决的问题有四项。第一，减少 Binder 往返：消费者本地化使获取缓冲成为进程内调用，释放通知用共享内存通道，只有提交跨进程。第二，避免死锁：单向 Binder 调用不阻塞渲染线程，异步监听器避免回调进队列。第三，原子更新：缓冲与属性合并在一个 Transaction，SurfaceFlinger 原子应用，保证状态一致性。第四，支持同步：`syncNextTransaction()` 机制允许调用方合并窗口状态变更，适用于窗口动画、大小调整等场景。

关键设计取舍如下。消费者移到应用进程减少了 Binder 调用次数，但增加了应用进程的内存管理复杂度。单向 Binder 调用提高了吞吐量，但需要帧排序屏障保证顺序。BufferReleaseChannel 替代 Binder 回调降低了通信开销，但需要管理套接字和文件描述符的生命周期。原子事务保证了状态一致性，但要求所有属性变更必须在同一个 Transaction 中提交。

仍待验证的问题有两项。第一，BLAST 的全称是否确实是 "BufferQueue Less Atomic Surface Transaction"，源码注释未明确给出。第二，BufferReleaseChannel 的具体实现细节（共享内存布局、eventfd 使用方式）需要读 `BufferReleaseChannel.cpp` 确认，本文只说明接口与用途。

本章引用的源码：

1. `frameworks/native/libs/gui/BLASTBufferQueue.cpp`（全文）
2. `frameworks/native/libs/gui/include/gui/BLASTBufferQueue.h`（全文）
3. `frameworks/native/libs/gui/BufferReleaseChannel.cpp`（全文）
4. `frameworks/native/libs/gui/include/gui/BufferReleaseChannel.h`（全文）
5. `frameworks/native/libs/gui/SurfaceComposerClient.cpp`（Transaction 相关方法）
6. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp`（setTransactionState 和 checkBufferBarrier）
7. `frameworks/native/services/surfaceflinger/Layer.cpp`（callReleaseBufferCallback）
8. `frameworks/native/services/surfaceflinger/TransactionCallbackInvoker.cpp`（sendCallbacks）
9. `frameworks/native/services/surfaceflinger/RequestedLayerState.cpp`（屏障状态更新）
