原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483655&idx=1&sn=f14c35c7c224192cf4044c92fc8edc13&chksm=f40bf1fcc37c78ea5e1f5b228d85a29714b005f14ee82c747ae8b27a8cd18a1149d5797ad11c

# Android面试笔记1：Binder面试笔记

公众号：Q先生的奇思妙想 | 作者：Q先生 | 发布时间：2026-10-12 11:11

![封面图](Android面试笔记1：Binder面试笔记_img_01.jpg)


Binder 高频面试题笔记

一、基础概念

1. 什么是 Binder？

Binder 是 Android 基于 OpenBinder 实现的跨进程通信（IPC）机制，采用 C/S 架构，主要实现是运行在内核空间的 Binder 驱动（/dev/binder），是 Android 系统里使用最广泛、最核心的 IPC 手段（四大组件的通信、系统服务调用都靠它）。

2. 为什么不用 Linux 已有的 IPC？

| 方案 | 缺点 |
| --- | --- |
| 管道/消息队列 | 两次拷贝，性能差；不适合高频 |
| 共享内存 | 快，但需要额外同步机制，容易出错 |
| Socket | 通用但传输效率低、开销大，需要端口/IP 不适合进程内组件通信 |
| 信号 | 只能传递少量信息 |

Binder 相比它们：一次拷贝、效率高、安全性好（带 UID/PID 身份校验）、支持对象引用传递，所以 Android 选它。

3. Binder 通信的四大角色

Client（客户端） ──代理──> Binder 驱动（内核） ──> Server（服务端）

│                          │

BinderProxy              Binder 实体

•Client：发起调用的进程，持有 BinderProxy。

•Server：提供服务、实现 Binder 的进程。

•Binder 驱动：内核态核心，负责数据拷贝、进程寻址、身份校验。

•ServiceManager：系统服务的「电话簿」，负责服务注册与查询（getSystemService 背后）。

二、一次内存拷贝（高频）

结论：Binder 唯一一次拷贝发生在 发送进程用户空间 → 内核 mmap 缓冲区（copy_from_user），接收方读取不再拷贝。

原理：接收方初始化时通过 mmap 把内核缓冲区映射到自己用户空间，于是：

发送方用户空间 ──①copy_from_user──> 内核缓冲区（已 mmap 到接收方）──> 接收方直接读，无第二次拷贝

传统管道需要两次拷贝（用户→内核→用户），Binder 靠 mmap 省掉第二次。

三、同步 vs 异步（oneway）

| 维度 | 同步（默认） | 异步（oneway） |
| --- | --- | --- |
| 调用方线程 | 阻塞等待返回 | 立即返回 |
| 返回值 | 有 | 无（必须 void） |
| 异常 | 可回传 | 不回传 |
| 场景 | 要结果/要确认 | 通知/上报 |

oneway 缺点：

1.无返回值，无法确认成功；

2.服务端异常客户端无感知（静默失败）；

3.服务端进程死亡时请求丢失；

4.大量 oneway 可能占满约 1MB 缓冲区，导致后续调用阻塞/失败；

5.与同步调用混用时顺序无保证。

四、Binder 线程池（高频）

•服务端启动后（ProcessState::startThreadPool()）会维护一个线程池，默认最大 16 个线程。

•驱动会把请求按 FIFO 分配给空闲线程处理。

•风险：如果线程池打满且处理慢，会拖垮客户端，甚至引发死锁（详见第六节）。

五、数据大小限制（高频）

•单次事务上限 1MB，实际可用约 1016KB（1MB 减约 8KB 元数据）。

•超限抛 TransactionTooLargeException。

•大文件传输方案：用 SharedMemory/MemoryFile/Ashmem、ContentProvider(带 fd)、Socket 传 fd，Binder 只传句柄。

六、Binder 死锁（高频 + 经典）

场景：进程 A 的同步调用阻塞等 B，而 B 的处理又同步调回 A，此时 A 的 Binder 线程池若已被占满，就会互相等待 → 死锁。

举例：

线程1: A → B（同步，占用 A 线程）

B → A（同步，A 线程池已满，无空闲线程处理）

线程2 也在等，形成环路 → 死锁

规避：

•尽量减少同步回调、避免循环依赖；

•关键操作放独立线程/独立 Binder；

•用 oneway 或异步化回调。

七、常见异常

| 异常 | 含义 |
| --- | --- |
| TransactionTooLargeException | 单次传输数据超过 1MB |
| DeadObjectException | 服务端 Binder 已死（进程被杀） |
| RemoteException | 远端通信失败（父类） |
| SecurityException | 权限/身份校验不通过 |

八、一句话速记

•一次拷贝：靠接收方 mmap 内核缓冲区，把「两次拷贝」变「一次」。

•线程池：默认 16 个，FIFO 分配，满了会阻塞甚至死锁。

•大小限制：1MB（约 1016KB 可用）。

•oneway：不阻塞、无返回、异常/丢失无感知、会占缓冲、顺序弱。

•安全：驱动会校验调用方 UID/PID，天然支持权限控制。