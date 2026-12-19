PCIe、NVLink、RDMA：多卡计算的数据究竟怎么走？

https://mp.weixin.qq.com/s/oXH7nebLl081t44VpccAPA

把一块 GPU 显存里的张量搬到另一块 GPU 显存里，听起来像是在几种“高速通道”里选一条：PCIe、NVLink、RDMA，或者 NCCL。这个说法从一开始就把层次混在了一起。

更准确的看法是：一次传输要先画出完整路径。GPU 里的字节从显存出发，由 GPU 侧的拷贝/DMA 机制或网卡 DMA 搬运，经过节点内的 PCIe 或 NVLink/NVSwitch，再可能进入节点间的 InfiniBand/RoCE 网络；上层通信库把许多这样的搬运切块、排序并同步成 AllReduce、Broadcast、AllGather 之类的集合通信。

所以本文不做“PCIe vs NVLink vs RDMA 谁更快”的排行榜，而是固定一个问题：\*\*GPU A 显存中的一段 buffer，怎样出现在 GPU B 的显存中？\*\*先看同机，再看跨机，最后看通信库怎样把这些路径编成集合操作。硬件实例采用公开资料较完整的 NVIDIA DGX H100，以及与 HGX H100 8-GPU 对齐的 GPU 域；它只是例子，不代表所有八卡机器。

## 先把比较单位改对

同一个“GPU 到 GPU”任务里，几个名字分别处在不同层：

名称

它解决的层次

在一次 GPU→GPU 传输里的角色

PCIe

主机 I/O 互联与拓扑

GPU、网卡、PCIe 交换机、CPU 根复合体之间的设备可达路径；GPU–NIC 往往仍在这里

NVLink / NVSwitch

GPU 侧高速互联与交换

同一 NVLink 域内 GPU 显存之间的直接数据面，不把 GPU 变成“脱离 PCIe 的设备”

RDMA

远程内存访问模型与网卡职责

CPU 预先注册内存、提交工作请求，网卡按地址 DMA 读写远端已注册内存；它跑在 InfiniBand 或 RoCE 等网络上，不是线缆名称

NCCL 等通信库

软件库、算法与同步

在 PCIe、NVLink、共享主机内存、IB/RoCE、socket 等传输上选择路径，组织集合通信

这张表的意思不是“越往下越快”，而是它们回答的问题不同。PCIe/NVLink 回答“设备之间怎么连、数据平面能不能直达”；RDMA 回答“跨机器时，能不能让网卡直接按注册地址搬数据，而不是让 CPU 和内核网络栈逐段拷贝”；NCCL 回答“很多 GPU 参与同一个集合操作时，哪些 rank 之间先搬、搬多大、在哪里同步”。

 ![分层路径图：顶端是 NCCL 等通信库；其下是 CPU/运行时控制面（虚线）；数据面从 GPU 显存出发，同机可走 NVLink/NVSwitch 或 PCIe，跨机经 PCIe 到 NIC/HCA（RDMA 标在网卡职责上）再经 IB/RoCE 到对端 GPU。](https://mmbiz.qpic.cn/sz_mmbiz_png/k5gArz4tKM8gWQd7xrjOsRJI1W3JhetyDibpjxt0ALhQHk0sAAOrue5hUIb8LU37J1pbNBARMLQtaIZaITEibgnNsYE4lNs07BJQpOU5Mo9B4/640?from=appmsg\&watermark=1#imgIndex=0)

还要把控制路径和数据路径分开。CPU 上的运行时、驱动或通信库经常要提交命令、建立映射并轮询完成；这不等于实际字节经过主机内存。反过来，数据没有经过主机内存，也不等于没有经过 PCIe：例如跨机 GPUDirect RDMA 中，网卡访问 GPU 显存仍要通过节点内的 PCIe I/O 路径。

## 一次搬运至少要标出五件事

画路径之前，先给每次搬运套一组状态变量：

1. \*\*源和目的 buffer 在哪里。\*\*可能是 GPU 显存，也可能是主机内存；主机内存还要区分页锁定、注册、普通 pageable 内存。

2. \*\*谁提交命令。\*\*常见是 CPU 上的 CUDA runtime、驱动、MPI/NCCL/UCX 一类通信库。即使数据平面直达，控制平面通常仍由 CPU 组织。

3. \*\*谁真正搬字节。\*\*可能是 GPU 侧 DMA/拷贝引擎类硬件，可能是网卡 HCA 的 DMA，也可能退化成 CPU `memcpy` 与内核网络栈。

4. \*\*地址在谁看来合法。\*\*GPU peer access、PCIe BAR、IOMMU/IOVA、RDMA memory region、remote key，都在解决“设备拿到这个地址后能不能安全地 DMA”。

5. \*\*完成通知回到哪里。\*\*CUDA event 表示某个 stream 上先前命令完成；RDMA completion queue entry（CQE）表示本地网卡完成了一个工作请求。二者不是同一种完成语义。

后面所有路径都按这五件事检查。这样可以避免一个常见误读：看到 CPU 调用了 `cudaMemcpyPeerAsync` 或 `ibv_post_send`，就以为数据被 CPU 拷了一遍；或者看到“GPUDirect”，就以为所有同步和内存可见性问题都自动消失。

## 同机 GPU 到 GPU：NVSwitch 直达和主机回弹是两条不同路径

以 DGX H100 这一类八卡系统为例。DGX H100 用户指南列出 8×H100、2×Intel Xeon 8480C、PCIe Gen5，以及集群侧 8×ConnectX-7 单口 InfiniBand，默认最高 400Gbps；HGX H100 8-GPU 官方博客则给出了 GPU 域拓扑：8 枚 H100 连接到 4 枚第三代 NVSwitch，每枚 H100 连接到所有 NVSwitch，任意 H100 对可并发通信，官方写法为每 GPU 900GB/s 的 NVLink 双向速度。这里的“8 卡互通”不是八张 GPU 两两直连成网格，而是经 NVSwitch 织物交换。DGX H100/H200 用户指南；HGX H100 官方博客

 ![同机双路径图：上方八枚 H100 经四枚第三代 NVSwitch 织物交换，GPU0 到 GPU7 的数据不经主机内存；下方是 P2P 不成立时的主机回弹，显存经 PCIe/根复合体到主机缓冲区再回到 GPU7。CPU 控制动作为虚线。](https://mmbiz.qpic.cn/sz_mmbiz_png/k5gArz4tKM8DOEqURBa3XhrGc6wnv1BcX7WchN7F7Y9PM86ezMkLKAEeB4hfdkO7D1YSwCv4icAXdAv8N3j6DnnsjPqd6HiaFy26YdDTNnJyw/640?from=appmsg\&watermark=1#imgIndex=1)

现在让 GPU0 的一段显存 buffer 复制到 GPU7。

**控制动作**通常从 CPU 开始：程序查询两张 GPU 是否可以 peer access；CUDA 文档要求两设备之间 `cudaDeviceCanAccessPeer()` 返回可访问，并调用 `cudaDeviceEnablePeerAccess()`，才能让一张 GPU 访问另一张 GPU 的内存。CUDA 12.8 文档还明确说，P2P 能否成立取决于 PCIe 和/或 NVLINK 拓扑；在启用 peer access 后，两设备之间的 peer-to-peer memory copy “no longer needs to be staged through the host”。CUDA C++ Programming Guide 12.8.0；CUDA Runtime Peer Device Memory Access

**数据路径**分叉在这里：

• 如果 GPU0 与 GPU7 在 DGX/HGX H100 的 NVSwitch 域内，且软件启用了对应访问，数据可以从 GPU0 显存经 GPU 的 NVLink 端口进入 NVSwitch 织物，再到 GPU7 显存。CPU 提交命令、管理 stream 和 event，但字节不需要先进主机内存。

• 如果 peer access 不成立，或在另一台机器上 PCIe 拓扑、IOMMU、驱动设置使 P2P 不可用，拷贝仍可能走可移植的主机中转路径：GPU0 显存 → PCIe/根复合体 → 主机缓冲区 → PCIe/根复合体 → GPU7 显存。CUDA 指南没有给出“主机中转固定几跳”的通用数字，所以图上只能画结构，不能写成实测 hop 数。

PCIe P2P 也不是“只要机器里插了两张卡就能直达”。在一棵 PCIe 树里，GPU 可能挂在同一 PCIe switch 下，也可能跨 CPU socket、跨根复合体，或受 IOMMU 策略影响。CUDA 12.8 对 Linux 裸机有一条具体限制：不支持 IOMMU-enabled bare-metal PCIe peer-to-peer memory copy；虚拟机直通则是另一种配置。也就是说，“看得见同一台机器里的两张 GPU”和“它们能不经主机中转地 P2P”是两个判断。

NVLink/NVSwitch 改变的是 GPU–GPU 数据面，不取消 GPU 作为 PCIe 端点的身份。主机仍要配置设备、提交命令；GPU 与网卡之间也通常还是主机 I/O 域的问题。因此，同一台 DGX H100 里既有 NVSwitch 连接八张 GPU，也有 PCIe Gen5 主机接口和 ConnectX-7 网卡。把 NVLink 当成“更快的 PCIe”会漏掉这一点：它们并存，负责不同边。

## 跨机 GPU 到 GPU：RDMA 改的是网卡职责，不是换一根线

跨机器时，目标仍然是“本机 GPU0 的显存 buffer，出现在另一台机器的 GPU7 显存 buffer 中”。此时多了网卡和网络织物。

没有 RDMA，或没有 GPU 直达支持时，常见可移植路径会很长：本机 GPU 显存先拷到本机主机缓冲区，数据进入内核网络栈和 socket，经过 NIC 与网络，到对端主机缓冲区，再由对端主机拷到对端 GPU 显存。CPU 不只是提交命令，还参与中间缓冲和协议处理。这个路径的好处是通用，代价是多次拷贝、内核参与和主机内存带宽占用。

RDMA 把中间职责换给网卡。应用或通信库先把一段内存注册成 memory region，让网卡知道这段地址可 DMA，并得到本地/远端访问所需的 key；CPU 把 work request 提交到 queue pair；HCA 按请求从本地已注册内存 DMA 读出，经过 InfiniBand 或 RoCE 网络，把数据写进远端已注册内存，完成后在本地 completion queue 里产生 CQE。这里的“远程内存访问”是一组地址、权限、队列和完成语义，不是某一种电缆。

 ![两台节点之间的三条跨机数据面：普通 socket 经主机缓冲和内核网络栈；RDMA 经已注册主机内存由 HCA DMA；GPUDirect RDMA 经 GPU 的 PCIe BAR 到本机 HCA，再过 IB/RoCE 到对端 GPU，节点内仍走 PCIe。控制面显示注册与提交 work request；本地 CQE 与远端 CUDA 同步分开标注。](https://mmbiz.qpic.cn/sz_mmbiz_png/k5gArz4tKM9m5kywXI1TOfoMooOiawiaso7jY7L7D4d5BJQCmm1VF4mE8cXARD0oiaib875rib8EnibiczVevybniaWB1tY1CfEUUFDQPWLU507Gk0s/640?from=appmsg\&watermark=1#imgIndex=2)

如果注册的是主机内存，RDMA 仍然会在 GPU 与主机之间多一段拷贝。GPUDirect RDMA 的意义是让第三方 PCIe 设备——典型是网卡 HCA——可以直接访问 GPU 显存对应的 PCIe BAR / peer memory 映射，从而把跨机数据面变成：

本机 GPU 显存 → 本机 PCIe I/O 路径 → 本机 HCA → IB/RoCE 网络 → 对端 HCA → 对端 PCIe I/O 路径 → 对端 GPU 显存。

NVIDIA GPUDirect RDMA 文档把它定义为 GPU 与第三方 peer device 之间使用 PCIe 标准能力的直接数据交换，并列举网络接口、采集卡、存储适配器等第三方设备；它还强调一个关键限制：两个设备必须共享同一个 upstream PCI Express root complex，且 IOMMU 若做非 1:1 翻译会不兼容，需要关闭或配置为 pass-through。较新的栈还可能通过 Linux DMA-BUF 或 `nvidia-peermem` 支持 GPU 内存注册；这些都是平台能力和驱动条件，不是 RDMA 这个词本身的定义。GPUDirect RDMA 13.4；NVIDIA GPU Operator RDMA 文档

这也解释了为什么“RDMA 比 NVLink 快吗”这个问题不成立。NVLink 是同节点 GPU 织物；RDMA 是跨节点时让网卡按注册地址搬数据的机制。一次跨机 GPUDirect RDMA 传输在节点内仍要从 GPU 到 NIC，通常要经过 PCIe；出了机器以后才进入 IB/RoCE 网络。在 DGX H100 资料里，8 个 ConnectX-7 集群口与 GPU 编号有对应关系，但公开表格不能直接推断“某 GPU 与某 NIC 同一 PCIe switch、固定几跳直连”。这类 GPU–NIC 物理邻接必须看具体系统拓扑，不能由产品名补出来。

完成语义也要分层。RDMA WRITE 的本地 CQE 通常表示本地 HCA 已完成对应 work request；它不自动等价于“远端 GPU 上的 CUDA kernel 已经安全读取这段数据”。GPUDirect RDMA 文档专门提醒，CUDA 同步与提交 API 才提供与 CUDA 一致的 memory ordering；并发 kernel 与 RDMA 写同一 buffer 可能是 data race。因此跨机路径除了“字节到没到”，还要安排远端通知、CUDA stream/event 或通信库自己的同步。

## 集合通信：NCCL 不是第四种链路，而是把已有路径编成算法

训练或推理系统里更常见的不是一次裸 `memcpy`，而是 AllReduce、Broadcast、ReduceScatter、AllGather。以 AllReduce 为例，每个 rank 的 GPU 上都有一段梯度或张量，最后每个 rank 都要得到规约后的结果。通信库要决定：哪些 GPU 先在节点内规约，哪些数据跨节点，什么时候切块流水，什么时候等待最慢的参与者。

NCCL 官方文档说它支持 PCIe、NVLINK、InfiniBand Verbs 和 IP sockets 等互联技术，并在单个 kernel 中处理集合通信里的通信与局部计算。NCCL Overview 2.32.3 这句话的重点不是“NCCL 自己发明了一条链路”，而是它会在已有传输上组织操作。

在节点内，NCCL 的 P2P transport 可以使用 NVLink 或 PCI；它还把距离分成 NVL、PIX、PXB、PHB、SYS 等档位：同 NVLink、同 PCIe switch、跨 PCIe switch、同 NUMA 经 CPU、跨 NUMA 等。P2P 不能发生时，SHM transport 会使用主机共享内存；IB/RoCE 被禁用或不可用时，还可以回退到 IP sockets。算法层又是另一回事：Ring、Tree、CollNet、NVLS 等算法决定集合操作怎样切块与同步；protocol 层如 LL/LL128/Simple 决定小消息和协议开销的取舍。NCCL Environment Variables 2.32.3

于是一次跨 16 张 GPU、两台 DGX H100 的 AllReduce，完全可能同时出现几种路径：同一节点内，GPU 之间优先走 NVSwitch 域；跨节点时，数据从某些 GPU 经节点内路径汇到合适的 NIC，再走 IB/RoCE；若启用 GPUDirect RDMA 且 GPU–NIC 拓扑、驱动、IOMMU 等条件满足，网卡可直接 DMA GPU 显存；否则节点间仍可能经主机缓冲。库还可能为了负载均衡，让一个 GPU 借助 NVLink 访问“非本地”NIC，或把部分集合计算下推到交换部件。

Hopper + 第三代 NVSwitch 上有一个值得点到的边界：NVIDIA HGX H100 博客写到第三代 NVSwitch 支持 multicast 和 NVIDIA SHARP in-network reductions；NCCL 2.32.3 也写明 NVLink SHARP 在第三代 NVSwitch（NVLink4）与 Hopper 及更新架构上可用，可将 `ncclAllReduce` 等 offload 到 NVSwitch domain。这说明集合通信有时能把操作下推到交换部件；但它仍不是“所有 AllReduce 都在交换机里算完”，更不是 RDMA 或 NVLink 的同层替代品。

## 同一个操作换范围，瓶颈会换层

现在把同一段 buffer 搬运或同一个 AllReduce 放到不同范围里看。

在 DGX/HGX H100 的 NVSwitch 域内，大消息的下界主要受 GPU–GPU 织物带宽、切块方式和目标 GPU 写入能力约束；官方 900GB/s 是每 GPU 双向聚合口径，不是单条 NVLink，也不是任意一对 GPU 独占的实测应用带宽。小消息则可能主要花在命令提交、stream 同步、kernel 启动和调度上，链路峰值反而不是第一瓶颈。

在同机但只有 PCIe P2P 或必须主机回弹的系统里，拓扑开始主导结论。两张卡同一 PCIe switch 下、跨 CPU socket、Linux 裸机 IOMMU 开启，都是不同路径。即使通信库仍叫 P2P transport，NCCL 的 PHB 档也明确说流量会经 CPU；这和“先拷到主机共享内存再拷出”的 SHM 回退还不是同一种情况。要判断性能，必须先画清路径，而不是看函数名。

跨机时，400Gbps InfiniBand 口、NIC 数量、GPU–NIC 亲和、RDMA 注册成本、CQE 与远端通知、以及是否 GPUDirect，都会进入同一个成本式。可以粗略写成：

T ≈ Tsubmit + Taddress/registration + Tdata\ path + Tremote\ notification + Tcollective\ sync

大消息更受最窄链路、跳数和并行分片影响；小消息更受提交、门铃、完成队列、远端通知和集合同步影响。集合操作还要等最慢 rank，拓扑不对称时，“平均带宽”不能代表某个 rank 对的实际路径。

这就是为什么这些名字不能直接横向比较。PCIe、NVLink、RDMA、NCCL 不是四根摆在同一层的管子；它们分别限制或组织同一条数据路径的不同段。真正有用的问题不是“用哪个更快”，而是：这次传输的源/目的 buffer 在哪，谁提交，谁 DMA，地址如何注册，经过哪几个交换部件，完成通知在哪一侧成立，以及不满足 P2P/GPUDirect 条件时会回退到哪条路径。

## 本文没有假定的几件事

上面的路径只对所引用的资料边界内成立。DGX H100 的公开资料能支撑 8×H100、4×第三代 NVSwitch、每 GPU 900GB/s 双向 NVLink、PCIe Gen5 主机接口、ConnectX-7 集群口等事实；但公开表格不能支撑每个 GPU–NIC 的 PCIe 直连跳数。CUDA 12.8 能支撑 peer access 条件和 Linux 裸机 IOMMU 限制；不能推出所有系统都默认 P2P。GPUDirect RDMA 文档能支撑“GPU 与第三方 PCIe 设备直达需要平台和驱动条件”；不能把它推广成任意消费级 GPU、任意主板、任意 IOMMU 设置都可用。

因此，如果要把本文的图搬到另一台机器上，最先改的不是带宽数字，而是拓扑：GPU 是否在同一个 NVLink/NVSwitch 域，PCIe root complex 怎么分，NIC 与 GPU 的距离是多少，P2P/GPUDirect 是否真的启用，通信库实际选择了哪种 transport。路径一改，“同一个技术名”的含义就可能变了。
