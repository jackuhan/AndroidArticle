原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660822&idx=1&sn=9bb26be26066439db23b26960b922053&chksm=87cc99b5b0bb10a3484e02309e5e7dbe42ed9c3c58492bae47f52869eb3e1c1eae243d5c9dda

# 大模型加速优化35：从 FSDP/ZeRO 到 3D 并行怎么组合

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-18 08:30

![封面图](大模型加速优化35：从_FSDP_ZeRO_到_3D_并行怎么组合_img_01.jpg)


## 读完能拿走什么判断力

- 能把「大模型训练为何很难缩在单卡或单机里」这件事讲出条理，而不是一句「显存不够」就带过。
- 分得清数据并行、张量并行、流水线并行各自下刀的位置，也估得出每一种要额外付多少通信。
- 看到 FSDP、ZeRO、Megatron-LM、DeepSpeed 这些名字，能立刻归到地图上的对应层，不至于混成一团。
- 借几段可跑的代码把三桩事钉死：数据并行的梯度平均在什么条件下才和单卡整批等价、张量并行为何非得先按列再按行、流水线里的气泡究竟吃掉多少时间。
- 接手一个没做过的训练任务，能先判该往显存、带宽还是调度策略上使力，而不是条件反射地加卡。

整份梳理不打算逐个去抠某个框架的命令行开关，真正想留下的是一张能拿去对号入座的「并行策略地图」——遇到瓶颈先定位维度，再谈工具。

配套实验统一在一台 Apple M2 Max 上拿 CPU 跑出来（PyTorch 2.10.0，多进程走 gloo 后端）。换成真实集群，通信的速度与量级会是另一回事，可这里要验的**是数学上的等价关系、以及通信量的计算公式**，这两样不随硬件变。凡是涉及带宽、算力的数字，都由公式推算而来、只作示意，出现时都会单独点明。

## 单卡为什么撑不住大模型训练

给大模型训练算资源账，眼睛不能只盯着权重那一份。真正把内存和算力吃掉的，通常至少是下面这四块：

- 模型参数
- 梯度
- 优化器状态
- 激活值

拿 Adam 来说，一份参数后面往往跟着好几份额外的状态；序列一拉长，激活与注意力那部分的开销也跟着猛涨。顺着这两条往下走，很快就会撞上两类麻烦：

- 模型压根塞不进去。
- 就算硬塞进去了，步子也慢得没法用。

所谓分布式训练，要同时拆掉的就是「塞不下」和「跑不动」这两道锁。

## 先立一把尺子：被切开的究竟是哪一维

把各种并行策略理清楚，最省事的入口是先向自己抛一个问题：

> 落到我手上这刀，切的是数据，是模型本身，还是执行的时间轴？

三种答法，正好对上三类切法：

- 数据并行：模型在每张卡上都存着完整一份，各卡领到的却是不同的数据分片。
- 张量并行：不动层的边界，只把某一层内部的权重矩阵摊到多张卡上。
- 流水线并行：层或成组的层被分派到不同设备，前后像装配线一样接成一条链。

这三条路并不互斥，落到真实的大模型训练里，几乎总是搭着一起用。

把三种切法摆进同一张示意里，「这一刀到底切在哪」会直观得多：

## 数据并行：最早上手、也最好讲清楚的一维

数据并行的想法朴素到几乎不用解释：

- 每张 GPU 上各摆一份一模一样的模型副本
- 一整个大 batch 被拆成若干小 batch
- 各卡闷头做自己的前向与反向
- 收尾时把梯度对齐，再步调一致地更新参数

好处在于写起来直观、几乎不动模型结构，所以工程上常把它当成分布式训练的第一站。

### DDP 补的是哪一环

说到 `DistributedDataParallel`（DDP），它最本分的一件事就是在反向传播里把梯度对齐。拆开看无非三步：

- 各卡先把自己的梯度算出来，彼此不打扰
- 借一次 `all-reduce` 把这些梯度汇到一起
- 让所有副本在更新后仍旧严丝合缝地一致

DDP 的短板同样直白：数据这一刀切下去了，模型副本却还是一张卡一份完整地摊着，显存压力并没被连根拔掉。

### 动手核一遍：梯度"平均"到底等不等价

DDP 在 `all-reduce` 把梯度求和之后，还要再除以卡数——换句话讲，它对各卡梯度做的是**平均**（PyTorch 文档对此的原话是 "the gradients between different nodes are averaged"）。只要每张卡的损失都是拿**等量**样本平均出来的，这么算和单卡吞下整批数据得到的梯度就分毫不差。毛病专挑样本量不齐的时候冒出来：语言模型的损失按有效 token 取平均，可各卡分到的序列有长有短，有效 token 数根本对不齐。

下面这段脚本拉起 4 个进程（gloo 后端），训一个极小的语言模型（词表 50，一层嵌入加一层线性），拿三种算梯度的路子，去和「单进程、整批数据、按全局有效 token 数平均」这份基准答案逐一对照。这里说的「有效长度」，就是序列里不算 padding 的位置数；8 条序列平分给 4 个进程，每进程领 2 条。存成 `ddp_check.py` 后直接 `python ddp_check.py` 就能跑，用不着 `torchrun`：

import os

import torch

import torch.distributed as dist

import torch.multiprocessing as mp

import torch.nn as nn

import torch.nn.functional as F

VOCAB, SEQ_LEN, N_RANKS = 50, 16, 4  # 词表规模、序列长度、参与进程数

def make_model():

torch.manual_seed(0)

return nn.Sequential(nn.Embedding(VOCAB, 8), nn.Linear(8, VOCAB))

def masked_loss(net, tokens, keep):

"""按有效位置累加交叉熵，顺带返回有效 token 的总数。"""

logits = net(tokens[:, :-1])

per_token = F.cross_entropy(

logits.flatten(0, 1), tokens[:, 1:].flatten(), reduction="none"

)

weights = keep[:, 1:].flatten()

return (per_token * weights).sum(), weights.sum()

def grad_vector(net):

return torch.cat([p.grad.flatten() for p in net.parameters()])

def spawn_worker(rank, tokens, keep, outbox):

os.environ.update(MASTER_ADDR="127.0.0.1", MASTER_PORT="29511")

dist.init_process_group("gloo", rank=rank, world_size=N_RANKS)

net = make_model()

own = slice(rank * 2, rank * 2 + 2)  # 每进程只负责分到的两条序列

loss_sum, n_tok = masked_loss(net, tokens[own], keep[own])

# 方案甲：卡内先平均，再对卡间梯度求平均，对应 DDP 的默认做法

(loss_sum / n_tok).backward()

for p in net.parameters():

dist.all_reduce(p.grad)

p.grad /= N_RANKS

grad_mean = grad_vector(net).clone()

# 方案乙：梯度只做求和，除数改用全局有效 token 数

net.zero_grad()

loss_sum, n_tok = masked_loss(net, tokens[own], keep[own])

dist.all_reduce(n_tok)

(loss_sum / n_tok).backward()

for p in net.parameters():

dist.all_reduce(p.grad)

grad_global = grad_vector(net).clone()

if rank == 0:

outbox.put((grad_mean, grad_global))

dist.destroy_process_group()

def compare(lengths):

torch.manual_seed(1)

tokens = torch.randint(0, VOCAB, (8, SEQ_LEN))

keep = (torch.arange(SEQ_LEN)[None] < torch.tensor(lengths)[:, None]).float()

net = make_model()  # 基准：单进程、整批、按全局 token 数归一

loss_sum, n_tok = masked_loss(net, tokens, keep)

(loss_sum / n_tok).backward()

baseline = grad_vector(net)

net = make_model()  # 梯度累积：四个微批依次来，各自平均后再整体除以 4

for k in range(N_RANKS):

part = slice(k * 2, k * 2 + 2)

loss_sum, n_tok = masked_loss(net, tokens[part], keep[part])

(loss_sum / n_tok / N_RANKS).backward()

accumulated = grad_vector(net)

outbox = mp.get_context("spawn").SimpleQueue()

mp.spawn(spawn_worker, args=(tokens, keep, outbox), nprocs=N_RANKS)

grad_mean, grad_global = outbox.get()

rel = lambda g: ((g - baseline).norm() / baseline.norm()).item()

print(f"有效长度 {lengths}")

print(f"  方案甲 卡内平均后卡间再平均   相对误差 {rel(grad_mean):.2e}")

print(f"  方案乙 一律除以全局有效 token   相对误差 {rel(grad_global):.2e}")

print(f"  逐微批累积（各批先平均）       相对误差 {rel(accumulated):.2e}")

if __name__ == "__main__":

compare([16] * 8)  # 八条一样长：甲、乙此时等价

compare([16, 14, 12, 12, 10, 8, 8, 4])  # 长短不齐：短批次被甲放大了权重

跑出来的结果如下（这里的「相对误差」，是某份梯度与基准答案之差的范数，再除以基准自身的范数）：

有效长度 [16, 16, 16, 16, 16, 16, 16, 16]

方案甲 卡内平均后卡间再平均   相对误差 2.45e-07

方案乙 一律除以全局有效 token   相对误差 2.45e-07

逐微批累积（各批先平均）       相对误差 2.42e-07

有效长度 [16, 14, 12, 12, 10, 8, 8, 4]

方案甲 卡内平均后卡间再平均   相对误差 3.65e-01

方案乙 一律除以全局有效 token   相对误差 1.60e-07

逐微批累积（各批先平均）       相对误差 3.65e-01

- **八条序列一样长时，三种算法都贴着基准走。** 那点差距只是 float32 的舍入，落在 10⁻⁷ 这个量级。
- **长短一旦不齐，方案甲就偏出去 36.5%。** 四张卡分到的有效预测 token 分别是 28、22、16、10，方案甲却硬给每张卡派了 1/4 的权重：第 4 张卡那 10 个 token 本该只占 13.2%，结果被算成 25%，差不多是应有权重的 1.9 倍。
- **方案乙把偏差压回舍入量级。** 梯度只管求和，除数换成**全局**有效 token 数，每个 token 说话的分量就齐了。
- **梯度累积踩的是同一个坑。** 微批在时间上排队处理，和它们在空间上分给各卡同时处理，对损失取平均的方式并无二致。因此「全局 batch = 单卡批 × 卡数 × 累积步数」这套乘法，前提仍是每一份的样本量相等。

框架那边怎么兜住这件事？Hugging Face 的 `Trainer`（实验环境为 transformers 5.3.0）会在每个梯度累积窗口开头，先把各微批里 `labels != -100` 的有效 token 数点清，开了 `average_tokens_across_devices` 还会跨卡再求和，最后以 `num_items_in_batch` 的名义交给损失函数——这正是方案乙的路数。自己撸训练循环时，这一步也得明明白白写进去。

### 环形 all-reduce：卡数涨了，通信量为何不跟着涨

`all-reduce` 的活儿，是让每张卡都握有全部卡梯度之和。最笨的法子是大家一股脑把梯度堆到某张卡上，由它加完再广播回去——那张卡的带宽立刻成了瓶颈。**环形 all-reduce**（ring all-reduce）改用另一套路数：把 n 张卡首尾接成一圈，梯度切成 n 块，分两个阶段推进，每阶段各走 n−1 步：

- **reduce-scatter：** 每一步里，每张卡把手上一块递给右邻居，邻居收到后累加进自己对应的那块。等 n−1 步走完，每张卡手里正好攒着某一块的「全体之和」。
- **all-gather：** 接着再走 n−1 步，让这些加好的块沿着环转一整圈，于是每张卡都补齐了完整结果。

每一步里，每张卡只往外发 1/n 的数据，因此累计发送量是 2(n−1)/n 倍的梯度大小。下面这段模拟是真在 n 个「rank」之间倒数据的，还会逐个记下每张卡到底发出去多少元素：

import numpy as np

def ring_reduce(buffers):

"""在环形拓扑上完成 all-reduce，返回各 rank 结果与各自发出的元素数。"""

n = len(buffers)

pieces = [np.array_split(b.copy(), n) for b in buffers]

send_count = [0] * n

# 阶段一：边沿环传递边累加，等价于 reduce-scatter

for step in range(n - 1):

for r in range(n):

idx = (r - step) % n  # 本轮递给右邻居的块编号

pieces[(r + 1) % n][idx] += pieces[r][idx]

send_count[r] += len(pieces[r][idx])

# 到这一步，rank r 手上第 (r+1) % n 块已是全局之和

# 阶段二：把加好的块再沿环铺开，等价于 all-gather

for step in range(n - 1):

for r in range(n):

idx = (r + 1 - step) % n

pieces[(r + 1) % n][idx] = pieces[r][idx].copy()

send_count[r] += len(pieces[r][idx])

return [np.concatenate(p) for p in pieces], send_count

rng = np.random.default_rng(0)

size = 1_000_000  # 每个 rank 的梯度含一百万个元素

for n in (2, 4, 8, 16):

buffers = [rng.standard_normal(size) for _ in range(n)]

out, send_count = ring_reduce(buffers)

ok = all(np.allclose(o, sum(buffers)) for o in out)

print(f"n={n:2d} 结果无误 {ok}  单卡发出 {send_count[0] / size:.4f} ×梯度体积"

f"  理论 2(n-1)/n = {2 * (n - 1) / n:.4f}")

n= 2 结果无误 True  单卡发出 1.0000 ×梯度体积  理论 2(n-1)/n = 1.0000

n= 4 结果无误 True  单卡发出 1.5000 ×梯度体积  理论 2(n-1)/n = 1.5000

n= 8 结果无误 True  单卡发出 1.7500 ×梯度体积  理论 2(n-1)/n = 1.7500

n=16 结果无误 True  单卡发出 1.8750 ×梯度体积  理论 2(n-1)/n = 1.8750

模拟值和理论式对得上，顺着能读出三条结论：

- **带宽这一项几乎不跟着卡数涨。** 单卡发送量随 n 增大逼近 2S（S 记梯度的字节数），并非线性上扬；正因为如此，数据并行才撑得起扩到几千张卡。
- **延迟这一项倒是随卡数线性变长。** 全程要走 2(n−1) 步，而每一步都背着一笔固定的启动开销。
- **一次 all-reduce 正好等于 reduce-scatter 加 all-gather。** ZeRO-1、ZeRO-2 的通信量为何和普通数据并行一样，答案就在这：它们不过把这两步拆开用，中间塞进一句「只更新自己负责的那份参数」。

把两项并到一处看：记每步的启动延迟为 α、单条链路的带宽为 β，那么一次 all-reduce 的耗时，大致由随卡数线性累积的 2(n−1) 步延迟，加上约 2(n−1)/n 倍梯度在链路上的传输时间共同决定。

梯度一大，传输那项就压过一切；消息一小，启动延迟那项反而说了算——所以像 NCCL 这类通信库，会照着消息尺寸和网络拓扑，在环形、树形等算法之间挑一个。各种 all-reduce 实现的横向比较、多机拓扑，以及 MoE 里的 all-to-all，都归在集合通信这个题目下。

### ZeRO 与 FSDP 的分量在哪

模型个头一涨，还让每张卡都揣着完整权重就太败家了。ZeRO 与 FSDP 想的是同一件事：连「参数、梯度、优化器状态」也一并摊到多卡上，别再一卡一份完整副本。

粗略分层的话，是这样：

- ZeRO-1：先拿优化器状态开刀
- ZeRO-2：接着把梯度也分片
- ZeRO-3：连参数本身都不留整份
- FSDP：参数按 shard 管着，用得到才聚合、用完就释放

拨开来看，这几招仍站在「数据并行家族」里，区别只在于内存这块管得更狠、抠得更细。

省下的显存，是不是得拿通信去换？ZeRO 论文（Rajbhandari 等，2020）把这笔账算得很清楚：设参数量为 Ψ，普通数据并行里每个训练步、每张卡要挪动 2Ψ 个元素——一次 reduce-scatter 搭一次 all-gather，各占 Ψ。ZeRO-1 与 ZeRO-2 换成先把梯度 reduce-scatter、各卡只更新自己那份参数、再把更新后的参数 all-gather 回来，兜兜转转总量还是 2Ψ，**和普通数据并行持平**。到了 ZeRO-3，参数自己也分了片：前向逐层把参数收齐一次，反向再收一次，外加梯度的 reduce-scatter，合计 3Ψ，**也就是普通数据并行的 1.5 倍**。

### 动手核一遍：显存被谁吃掉了

混合精度 AdamW 训练时（这般配置背后的缘由，归在优化器与训练稳定性那个题目里），每个参数都得备齐 BF16 权重（2 字节）、BF16 梯度（2 字节），外加 FP32 主权重与两个动量（合起来 12 字节），林林总总 16 字节，跟激活不相干。7B 模型单这一项就是 112 GB 量级，一张 80 GB 的卡根本接不住。ZeRO（Rajbhandari 等，2020）的做法，是把这三类状态一级一级摊到 N 张卡上：

| 切法 | 单卡得驻留的状态量 |
| --- | --- |
| 普通数据并行 | 16Ψ |
| ZeRO-1（切优化器状态） | 4Ψ + 12Ψ/N |
| ZeRO-2（再切梯度） | 2Ψ + 14Ψ/N |
| ZeRO-3（再切参数，FSDP 全分片类似） | 16Ψ/N |

把卡数和模型规模来回拨一拨，就能看出每一级各抠下多少显存。

有两条结论值得拿数字核一下：

- **先看 7.5B 配 64 张卡。** 走普通数据并行，每卡摊到 111.8 GiB（对上 ZeRO 论文那句 120 GB，论文以 10⁹ 字节计）；换到三级 ZeRO，依次降到 29.2、15.5、1.75 GiB（论文表 1 列的是 31.4、16.6、1.88 GB）。
- **换 70B、单卡 80 GiB 来试。** 卡再加也救不了 ZeRO-1 与 ZeRO-2：始终不分片的权重（2Ψ）加上梯度（2Ψ），光这两项就压过了单卡上限。能走通的只有 ZeRO-3，而且至少得凑够 14 张卡才装得下模型状态——激活还没算进去呢。所谓「装不下就先翻 FSDP / ZeRO-3」，依据正是这组数字。模型状态之外的那笔激活账怎么算，归在训练的算力与显存账里。

## 张量并行：单层放不下，就往层里动刀

单层矩阵大到一张卡塞不下，或者单卡算力顶不住吞吐指标时，光在数据那一维使劲已经不够看，得把张量并行请进来。

张量并行干的活儿，是 `把同一层的线性计算摊到多张卡上合着算`。

动刀的路数，最常见的是两种：

- 顺着列把权重矩阵切开
- 顺着行把权重矩阵切开

拿一个超大的线性层 `Y = XW` 来说，`W` 一旦撑不住，就让各张 GPU 各攥 `W` 的一角，算完再把结果拼回去或加总起来。

### 张量并行换来了什么

- 单层的容量不再被一张卡的显存卡死。
- 大矩阵乘可以摊给更多设备同时算。
- 到了超大模型这一档尤其躲不开，百亿、千亿级的模型基本都靠它托底。

### 张量并行要还什么债

- 一层里就要来回通信，极度吃高速互联。
- 写起来复杂，往往得和模型结构绑得很紧。
- 卡间带宽一旦不够，通信能把纸面上的加速比吞光。

所以这招谈不上「越早用越好」，非得等模型尺寸真逼到硬件墙根了，才划算。

### 动手核一遍：Megatron 为何先按列、后按行

Transformer 的 MLP 写作 Y = GeLU(XA)·B：A 把隐藏维 h 抬到 4h，B 再把它压回 h。Megatron-LM（Shoeybi 等，2019）下刀的次序是：把 A **按列**拆成 A1,…,At，把 B **按行**拆成 B1,…,Bt，第 i 张卡领走 Ai 与 Bi，独自把整套 MLP 跑完，收尾再把各卡输出相加：

这样全程只消末尾一次 `all-reduce`。倘若倒过来把 A 按行切，每张卡手里就只是 XA 的**部分和**；偏偏 GeLU 是非线性的，GeLU(a+b) ≠ GeLU(a)+GeLU(b)，非得先 all-reduce 凑出完整的 XA 才敢做激活，中间凭空多出一个同步点。下面这段代码把两种切法各跑一遍，对照着看：

import torch

import torch.nn.functional as F

torch.manual_seed(0)

inp = torch.randn(4, 16, 64, dtype=torch.float64)  # （批, 序列, 隐藏维）

up_proj = torch.randn(64, 256, dtype=torch.float64) / 8

down_proj = torch.randn(256, 64, dtype=torch.float64) / 16

baseline = F.gelu(inp @ up_proj) @ down_proj  # 单卡 MLP：升维、激活、再降维

def column_then_row(degree):

"""A 按列分片、B 按行分片，各卡算完整 MLP 后相加。"""

shards = [

F.gelu(inp @ a) @ b

for a, b in zip(up_proj.chunk(degree, dim=1), down_proj.chunk(degree, dim=0))

]

return sum(shards)  # 唯一一次通信：对部分输出做 all-reduce(sum)

for degree in (2, 4, 8):  # 张量并行度

merged = column_then_row(degree)

print(f"t={degree}: 最大偏差 {(merged - baseline).abs().max():.1e}")

# 反例：A 改按行切（沿输入维），各卡只得到部分和，激活却拆不开

degree = 4

xs, ws = inp.chunk(degree, dim=-1), up_proj.chunk(degree, dim=0)

activated_first = sum(F.gelu(xi @ wi) for xi, wi in zip(xs, ws)) @ down_proj

summed_first = F.gelu(sum(xi @ wi for xi, wi in zip(xs, ws))) @ down_proj  # 先求和再激活

print(f"先各自激活再相加 最大偏差 {(activated_first - baseline).abs().max():.1e}")

print(f"先求和再激活     最大偏差 {(summed_first - baseline).abs().max():.1e}")

t=2: 最大偏差 2.2e-15

t=4: 最大偏差 2.7e-15

t=8: 最大偏差 3.1e-15

先各自激活再相加 最大偏差 1.2e+00

先求和再激活     最大偏差 1.8e-15

- **先列后行，和单卡结果分毫不差。** 切成 2、4、8 份，偏差都停在 float64 的舍入量级（10⁻¹⁵），一整个 MLP 的前向只用一次 all-reduce。
- **「先激活再求和」这条路是坏的。** 偏差能到 1.2，跟输出本身一个量级；真要按行切，就必须在激活前先求和，通信次数也就多上一次。
- **注意力那块照搬同一套思路。** 按注意力头切：Q、K、V 的投影走列切，每张卡只算自己分到的几个头，输出投影走行切，收尾同样一次 all-reduce。
- **把通信账也记上。** Megatron-LM 论文里写得明白：一个 Transformer 层，前向要 2 次 all-reduce（注意力、MLP 各一次），反向也 2 次，每次搬的是一个微批的激活（形状 b×s×h）。这些收发都卡在关键路径上，很难和计算叠起来，所以张量并行一般被圈在一台机器的高速互联内；往后讲通信那节会把它换算成具体数字。

## 流水线并行：把层堆拆成一段段流水

流水线并行的念头起得很自然：模型本来就一层层堆着，何不把靠前的层搁在设备 A、中段放设备 B、收尾的层交给设备 C。

这么一摆，不同 micro-batch 便能像流水线上的工件，依次穿过每一段。

- 第 1 至 12 层划归 GPU0
- 第 13 至 24 层划归 GPU1
- 第 25 至 36 层划归 GPU2

等头一个 micro-batch 迈进 GPU1，GPU0 那边就能腾出手接第二个 micro-batch 了。

### 流水线并行替我们扛下什么

- 一台设备用不着吞下整张网络
- 显存这块能顺着层的边界摊开
- 网络堆得越深，越吃这一套

### 它最难缠的地方在哪

最扎手的毛病叫 pipeline bubble，说白了就是某些阶段一时没活干、空转等着。micro-batch 切得太少，或者各段分得长短不齐，设备利用率就往下掉。

可见流水线并行不只是「把层分开」，更是「分得匀不匀」的功夫。

### 动手核一遍：微批数量怎么牵动气泡

设流水线划成 p 段、一批数据切成 m 个微批。GPipe 的排法是先把所有前向跑完，再统一掉头跑反向：开头那 p−1 个前向、结尾那 p−1 个反向里，总有段落在干等；这段气泡相对有效计算时间占多大比重，Megatron-LM 论文里也给过结论。

换成「空闲时间占总时间」的口径，便是 (p−1)/(m+p−1)。下面按依赖关系把 GPipe 与 1F1B 两种调度各推演一遍，还顺手数出第一段得同时替多少微批留着激活。

- **只要 m 甩开 p 一大截，气泡就缩下去了。** 取 p=4：m=4 时空闲占 3/7 ≈ 42.9%，m=32 时只剩 3/35 ≈ 8.6%。
- **GPipe 和 1F1B 的气泡一般大，分野在激活显存。** p=4、m=8 时两者空闲都占 3/11 ≈ 27.3%，可第一段要攥着激活的微批数，GPipe 是 8，1F1B 只到 4（不会超过 p）。
- **交错式调度还能再压一压气泡。** 让每张卡管 v 段互不相连的层，气泡缩到 1/v，代价是通信量跟着翻到 v 倍。

这条式子自己写段代码也能核。下面的脚本循着依赖关系排出 GPipe 的时刻表（每段前向记 1 个时间单位、反向记 2 个，一段同一时刻只做一桩活），再数出各段空闲的比例，拿去和 (p−1)/(m+p−1) 对一对：

def schedule_gpipe(p, m, t_fwd=1.0, t_bwd=2.0):

"""推演 GPipe 时刻表：p 段、m 个微批，前向全做完才轮到反向。"""

avail = [0.0] * p  # 每段最早能接下一件活的时刻

fwd_done = [[0.0] * m for _ in range(p)]  # 前向结束时刻

bwd_done = [[0.0] * m for _ in range(p)]  # 反向结束时刻

for i in range(m):

for s in range(p):

ready = fwd_done[s - 1][i] if s else 0.0

fwd_done[s][i] = avail[s] = max(avail[s], ready) + t_fwd

for i in range(m):

for s in reversed(range(p)):

ready = bwd_done[s + 1][i] if s < p - 1 else fwd_done[s][i]

bwd_done[s][i] = avail[s] = max(avail[s], ready) + t_bwd

makespan = max(avail)

useful = m * (t_fwd + t_bwd)  # 每段真正在算的时间

return makespan, 1 - useful / makespan

for p, m in [(4, 4), (4, 8), (4, 16), (4, 32), (8, 32)]:

makespan, idle = schedule_gpipe(p, m)

print(f"p={p} m={m:2d}  总耗时 {makespan:5.0f}  空闲比例 {idle:6.1%}"

f"  理论 (p-1)/(m+p-1) = {(p - 1) / (m + p - 1):6.1%}")

p=4 m= 4  总耗时    21  空闲比例  42.9%  理论 (p-1)/(m+p-1) =  42.9%

p=4 m= 8  总耗时    33  空闲比例  27.3%  理论 (p-1)/(m+p-1) =  27.3%

p=4 m=16  总耗时    57  空闲比例  15.8%  理论 (p-1)/(m+p-1) =  15.8%

p=4 m=32  总耗时   105  空闲比例   8.6%  理论 (p-1)/(m+p-1) =   8.6%

p=8 m=32  总耗时   117  空闲比例  17.9%  理论 (p-1)/(m+p-1) =  17.9%

总耗时恰好是 (m+p−1)×(t_fwd + t_bwd)：前向、反向各多出 p−1 个「灌满与排空」的时间单位，而每段真正只有 m 个微批的活，于是空闲占比就落在 (p−1)/(m+p−1)。末尾两行还点出另一桩事：同样 m=32，段数由 4 加到 8，空闲占比从 8.6% 抬到 17.9%，**段切得越碎，要喂进去的微批就越多**。

## 三种并行维度怎么拼起来

真到了工业级训练，很少是三选一，多半三个维度一起上。不妨这样分工：

- 数据并行管横向铺开，把样本吞吐顶上去
- 张量并行管把过大的单层拆开
- 流水线并行管把整摞层切成段

不少框架嘴里的「3D parallelism」，讲的就是这套叠法。

给个粗粒度的摆法：

- 先拿 8 张卡开出 2 路张量并行
- 2 张卡编成一组，充当一个流水线 stage
- 数据并行另取 2 路，架在各 stage 之间

听着层层套，拆穿了无非是在几个维度上同时下刀。

## 什么信号下优先动哪一维

排障选型时，下面这把尺子很好使：

### 情形一：装得下，就是跑得慢

先往数据并行上想：它抬吞吐最直接，工程上要动的刀也最少。

### 情形二：装不下，可单层还没夸张到那份上

先把 FSDP 或 ZeRO-3 摆上台面。这类法子通常不必大改模型结构，就能把显存利用率一点点抠回来。

### 情形三：单层矩阵自己就超了界

这时得上张量并行：症结已经不是「副本存得浪费」，而是「这一层自己就太大」。

### 情形四：层数堆得深，按层切更顺手

流水线并行可以进来，不过 stage 怎么切、micro-batch 怎么排，都得细抠。

把上面四种情形压成一张「先动哪一步」的判断图，离真实工程里的拍板就更近了：

## 落地第一脚：先上 FSDP 或 DeepSpeed

头一回真把分布式训练落到机器上，通常不会一上来就铺满 3D 并行，而是先在下面两条里挑一条走：

- `PyTorch FSDP + torchrun`
- `DeepSpeed ZeRO + accelerate / deepspeed launcher`

前一条贴着 PyTorch 原生生态走，后一条在大模型训练里攒下了很厚的工程经验。一份最小的 `torchrun` 起手命令大致长这样：

torchrun --nproc_per_node=4 train.py \

--model_name Qwen/Qwen2.5-7B \

--fsdp "full_shard auto_wrap" \

--bf16 true \

--gradient_checkpointing true

这条命令里藏着几个值得单独拎出来的信号：

- `nproc_per_node=4`：本机起 4 个进程，一进程正好对一张卡
- `full_shard` 意味着参数与梯度都按分片来管
- `gradient_checkpointing` 这一项，等于多耗计算时间、少占显存

这套配置谈不上终局最优，可把人从单卡平稳带进多卡，已经够用。

## 通信为什么能左右整盘训练

刚碰分布式训练的人，眼睛常只盯着 GPU 张数，把卡间通信漏在一边。可实情是：

- 数据并行得靠梯度同步才收得住
- 张量并行得靠层内中间结果来回交换
- 流水线并行得靠段与段之间递激活

设备之间要是只剩普通 PCIe 这种弱互联，够不着 NVLink、InfiniBand 那类高速通道，那「理论上分得开」就不等于「跑起来真更快」。

凭经验可以先这么排：

- 数据并行也怕通信，可通常最好将就
- 张量并行对高带宽、低延迟互联最挑剔
- 流水线并行更看 stage 分得匀不匀、调度排得好不好

### 动手核一遍：把通信账算成数字

把前面那些式子代进同一个模型，上面几句经验就能落成数字。下面拿 Llama 2 7B 的形状（6.738B 参数、32 层、隐藏维 4096、序列长度 4096）配 BF16 当样本，算三桩事：每种并行一个 step 要搬多少数据、张量并行的通信搁到计算旁边是什么分量、全局批大小钉死之后继续加卡通信还压不压得住。

带宽借用 DeepSeek-V3 论文里的数（节点内 NVLink 约 160 GB/s，节点间 InfiniBand 约 50 GB/s），算力取 H100 SXM 的稠密 BF16 峰值 989 TFLOPs，MFU 按 40% 算。**这几组数并非出自同一台机器，只拿来体感量级，不是实测值。**

PSI = 6.738e9  # Llama 2 7B 参数量

H, LAYERS, SEQ = 4096, 32, 4096  # 隐藏维、层数、序列长度

BF16, GB = 2, 1e9  # 每个数占 2 字节

# 示意取值：H100 稠密 BF16 峰值、MFU 40%；带宽来自 DeepSeek-V3 论文

PEAK, MFU, NVLINK, IB = 989e12, 0.40, 160 * GB, 50 * GB

def ring_bytes(n, nbytes):

"""环形 all-reduce 下，单卡需要发出的字节数。"""

return 2 * (n - 1) / n * nbytes

n = 64

grads = PSI * BF16  # BF16 梯度的总字节数

print(f"数据并行 n={n}")

print(f"  DDP / ZeRO-1 / ZeRO-2 每步每卡 {ring_bytes(n, grads) / GB:5.1f} GB")

# ZeRO-3：前向、反向各 all-gather 一次参数，梯度再做一次 reduce-scatter

zero3 = 3 * (n - 1) / n * grads

print(f"  ZeRO-3 / FSDP         每步每卡 {zero3 / GB:5.1f} GB")

act = 1 * SEQ * H * BF16  # 一个微批（单条序列）在某层的激活字节数

for t in (2, 4, 8):

tp = LAYERS * 4 * ring_bytes(t, act)  # 每层前向 2 次、反向 2 次 all-reduce

compute = 6 * PSI * SEQ / t / (PEAK * MFU)  # 同一微批摊到单卡上的计算

print(f"张量并行 t={t}  每个微批每卡 {tp / GB:4.1f} GB："

f"NVLink {tp / NVLINK * 1e3:3.0f} ms，IB {tp / IB * 1e3:3.0f} ms，"

f"计算 {compute * 1e3:3.0f} ms")

print(f"流水线并行  每个微批每个段边界 {2 * act / 1e6:5.1f} MB")

# 全局批大小固定，继续加卡会怎样？（示意模型，非实测）

comm = ring_bytes(n, grads) / IB  # 梯度同步耗时：几乎与卡数无关

glob = 4 * 2**20  # 全局批 4M token

print(f"\n梯度同步 {comm:.2f} s；全局批 {glob / 2**20:.0f}M token")

for gpus in (64, 128, 256, 512, 1024):

compute = 6 * PSI * (glob / gpus) / (PEAK * MFU)  # 单卡单步的计算时间

exposed = max(0.0, comm - compute * 2 / 3)  # 只有反向（约 2/3）盖得住通信

print(f"{gpus:5d} 卡 每卡 {glob // gpus:6d} token  计算 {compute:5.2f} s"

f"  暴露通信 {exposed:4.2f} s  扩展效率 "

f"{compute / (compute + exposed):5.1%}")

need = comm / (4 * PSI / (PEAK * MFU))  # 反向刚好盖住通信所需的单卡 token 数

print(f"每卡每步至少约 {need:,.0f} 个 token，反向才盖得住梯度同步")

数据并行 n=64

DDP / ZeRO-1 / ZeRO-2 每步每卡  26.5 GB

ZeRO-3 / FSDP         每步每卡  39.8 GB

张量并行 t=2  每个微批每卡  4.3 GB：NVLink  27 ms，IB  86 ms，计算 209 ms

张量并行 t=4  每个微批每卡  6.4 GB：NVLink  40 ms，IB 129 ms，计算 105 ms

张量并行 t=8  每个微批每卡  7.5 GB：NVLink  47 ms，IB 150 ms，计算  52 ms

流水线并行  每个微批每个段边界  67.1 MB

梯度同步 0.53 s；全局批 4M token

64 卡 每卡  65536 token  计算  6.70 s  暴露通信 0.00 s  扩展效率 100.0%

128 卡 每卡  32768 token  计算  3.35 s  暴露通信 0.00 s  扩展效率 100.0%

256 卡 每卡  16384 token  计算  1.67 s  暴露通信 0.00 s  扩展效率 100.0%

512 卡 每卡   8192 token  计算  0.84 s  暴露通信 0.00 s  扩展效率 100.0%

1024 卡 每卡   4096 token  计算  0.42 s  暴露通信 0.25 s  扩展效率 62.5%

每卡每步至少约 7,788 个 token，反向才盖得住梯度同步

- **数据并行：一个 step 只搬一趟梯度，量几乎不随卡数变。** 64 张卡时单卡每步发出 26.5 GB；ZeRO-3 因为多收两回参数，涨到 39.8 GB，恰好 1.5 倍，和 ZeRO 论文对得上。
- **张量并行：通信压在关键路径上，只养得起高速互联。** t=8 时单卡每个微批要发 7.5 GB，走 NVLink 得 47 ms，已经追平 52 ms 的计算；换到 InfiniBand 要 150 ms，接近计算的 3 倍。切得越碎，单卡算得越少，通信量反倒往上走（2(t−1)/t 趋近 2），因此张量并行度一般压在一台机器的卡数以内。
- **模型个头越大，张量并行越值。** 摊到每个 token、每层，通信约 16·(t−1)/t·h 字节，计算约 72h² FLOPs（前向加反向，不计注意力分数），两者之比与隐藏维 h 成反比：h 翻一倍，通信占比就砍一半。
- **流水线并行：只在相邻两段的接缝上递一次激活。** 每个微批 67 MB（前向激活加反向梯度），比张量并行那 7.5 GB 小了整整两个数量级，跨节点的 InfiniBand 也就扛得住。
- **全局批钉死时，加卡会把通信「露」出来。** 卡数翻一番，单卡计算时间减半，梯度同步却还是那 0.53 s。就这组假设而言，单卡每步至少要约 7,800 个 token，反向才盖得住这点同步；等铺到 1024 张卡，每卡只剩 4096 个 token，扩展效率便落到 62.5%。这套模型默认通信与反向完美重叠、不计延迟项，真实机器的下滑来得更早、也更平缓，所以它给的是**上界**。Llama 3 论文报的是同一回事：全局批按 1600 万个 token 固定，卡数从 8K 张加到 16K 张，MFU 从 43% 滑到 41%（这一笔归在训练的算力与显存账里）。

## 激活检查点为何总和多卡训练绑在一起

翻一翻多卡训练的启动命令，`gradient checkpointing` 或 activation recomputation 往往被顺手一起打开。缘由并不绕：

- 上了多卡，激活这笔开销并不会凭空消失
- 序列一长，压在显存上的大头往往还是激活

激活检查点的算盘是：前向别把所有中间结果都留着，等反向用到时再局部重算一遍，拿这点重算换显存。它和并行策略不打架，反倒常常结伴出现。代价是每步多跑一次前向，计算量约多出三分之一；到底省多少、划不划算，归在训练的算力与显存账里（Llama 2 7B、4096 个 token 那组数，激活从 18.75 GiB 收到 1.59 GiB）。

## 跑起来之后该盯哪几块表

多卡一跑起来，想知道系统健不健康，光盯 loss 远远不够。下面几项最好一道看着：

- 各卡显存占用齐不齐
- GPU 利用率是不是长时间趴着
- 等通信的时间有没有拉得过长
- step time 抖得明不明显
- 梯度同步有没有顶成瓶颈
- OOM 或 NCCL 超时是不是隔三差五就来

不少训练跑着跑着就卡住，毛病不在模型，而在某一维并行配歪了。

把症状、瓶颈、以及该先查哪一步摆在一张表里对齐，就不容易一见多卡不顺，便条件反射地继续「加卡」或「叠更重的并行」：

| 表面看到的症状 | 更该怀疑的瓶颈 | 先动手查什么 |
| --- | --- | --- |
| 卡数翻了番，吞吐却几乎原地踏步 | 别急着怪卡少，先怀疑梯度同步、数据加载或 global batch 的设计顶了上来 | 逐项核 GPU 利用率、通信等待、DataLoader、global batch、grad accumulation 配没配平 |
| 都上多卡了，还动不动 OOM | 激活或优化器状态依旧太沉，或者压根没换到更合适的分片策略 | 先试 FSDP / ZeRO、gradient checkpointing、把序列长度降下来，别急着叠更重的张量并行 |
| NCCL 报超时，或 step time 忽快忽慢 | 多半是互联拓扑偏弱、节点间带宽吃紧，或某个 rank 拖了整体同步的后腿 | 翻互联、per-rank 时间线、NCCL 日志与 batch 抖动，别只盯着平均 step time |
| 流水线空转、各卡忙闲差得远 | 大概率是 stage 分得不匀、micro-batch 太少，或者真正该上的是张量并行而非继续切 stage | 先把 stage 均衡和 micro-batch 调顺，再决定要不要改并行维度 |

做分布式训练最常犯的错，是把「再多加几张 GPU」当成包治百病的答案，却不肯先弄清瓶颈究竟压在哪一维并行上。

## 几处最容易踩的坑

### 1. 把加卡当成必然的线性加速

只要通信、I/O 或调度里有一处顶成了瓶颈，卡再加下去，换来的往往是更棘手的麻烦，而不是等比例的速度。

### 2. 一装不下就直奔张量并行

不少场合里，FSDP 或 ZeRO 就已经把显存这关过了，犯不着太早去动模型结构那种大手术。

### 3. 把 batch 设计当成小事

分布式训练里那句 `global batch size = per_device_batch * world_size * grad_accumulation` 人人都写，可几个量之间没盘清楚，训练稳定性和吞吐都会跟着晃。底下还压着个更藏得住的前提：这套乘法只有每份样本量齐平时才作数；序列一旦长短不齐，就得按全局有效 token 数归一，不然短批次的分量会被顶上去（前面那组实验里，偏差正是 36.5%）。

### 4. 只盯平均吞吐，漏了长尾

有些配置平均速度挺体面，可偶尔一抖就抖得厉害，recover 起来代价不小。真要上线，得盯住稳定性，别光比那个最高速度。

## 收拢一下，再留几道题

**把要点收一收：**

- 三种并行动刀的地方各不一样：数据并行切 batch，张量并行切层内矩阵，流水线并行切整摞层。ZeRO 与 FSDP 同属数据并行家族，顺着优化器状态、梯度、参数一路分片，把每卡模型状态从 16Ψ 压到 16Ψ/N。
- 数据并行里那句梯度「平均」，只有每份样本量齐平，才和单卡大批量等价。有效 token 数一参差，就得把梯度求和后除以全局有效 token 数；梯度累积踩的是同一道坎。
- 环形 all-reduce 里单卡只发 2(n−1)/n 倍梯度大小，几乎不随卡数动；它本就是 reduce-scatter 加 all-gather，因此 ZeRO-1、ZeRO-2 和普通数据并行通信量一致，ZeRO-3 则是 1.5 倍。
- 张量并行得先按列、后按行，才把 MLP 与注意力的通信收进每层前向 2 次、反向 2 次 all-reduce；这些收发卡在关键路径，只宜放在节点内的高速互联。流水线并行通信不大，却得靠足够多的微批，把 (p−1)/(m+p−1) 那个气泡摁下去。
- 全局批钉死再加卡，单卡计算时间变短、通信冒出头、扩展效率往下走。动手前先分清瓶颈是显存、带宽还是气泡，再挑该用哪一维并行。

### 几道快速自检

**1. 四张卡跑数据并行，各自按本卡有效 token 数对损失取平均，序列偏偏长短不一。跟单卡吞整批相比，DDP 默认那套梯度平均会落得什么结果？**

- 分毫不差，毕竟 all-reduce 求和是精确的
- 每张卡硬占 1/4 权重，token 少的那卡被放大，梯度就偏了
- 梯度一概偏大
- 非得用了 FSDP 才会偏

> all-reduce 求和本身精确得很，偏差出在「卡内先平均、卡间再平均」这两步叠起来。前面实验里，有效 token 数为 28、22、16、10 的四张卡，梯度相对基准的偏差到 36.5%；换成梯度只求和、再除以全局有效 token 数，偏差便退回 10⁻⁷。

**2. 环形 all-reduce 里摆 n 张卡、每卡梯度 S 字节，单卡从头到尾一共得发出多少？**

- (n−1)S
- S/n
- 2(n−1)S/n，n 越大越贴近 2S
- nS

> reduce-scatter 和 all-gather 各走 n−1 步，每步只递 S/n。梯度同步的带宽开销之所以几乎不随卡数涨，根子就在这；真跟着卡数涨的是步数，也就是延迟。

**3. Megatron-LM 那个 MLP：第一个线性层为何走列切、第二个却走行切？**

- 按列切时，每卡拿到的是一整组隐藏单元，GeLU 就地就能做，整个 MLP 只在末尾收一次 all-reduce
- 按行切最省显存
- 图的是让各卡输出彼此错开
- 纯属约定，改成先行后列也毫无差别

> 头一个线性层若按行切，每卡手里只剩部分和，GeLU 又是非线性的，容不得先激活再相加。上面那段代码里，先激活再求和的偏差是 1.2，先求和再激活就只剩舍入量级，代价是多一次通信。

**4. 流水线划 4 段、一个 batch 切 16 个微批，按 GPipe 排下来，空闲时间占总时间的几成？**

- 42.9%
- 15.8%
- 8.6%
- 25%

> 空闲占比按 (p−1)/(m+p−1) = 3/19 ≈ 15.8% 算。42.9% 对应 m=4，8.6% 对应 m=32。

**5. 跟普通数据并行比，ZeRO-3（FSDP 全分片）一个 step 的通信量是什么水平？**

- 半斤八两
- 少一半，毕竟每卡只管 1/N 的状态
- 1.5 倍：参数在前向与反向各多收拢一回
- 2 倍

> ZeRO 论文给的账是：普通数据并行 2Ψ，ZeRO-1 与 ZeRO-2 同样 2Ψ，ZeRO-3 为 3Ψ。前面那组算例里，7B 模型在 64 卡上是每步每卡 26.5 GB 对 39.8 GB。

**6. 单机 8 卡、每卡 80 GiB，用混合精度 AdamW 训 70B；这时只靠 ZeRO-3 / FSDP 够不够？**

- 够，把模型状态往 8 张卡上一摊就装得下
- 不够：单是模型状态每卡就约 130 GiB，先把 80 GiB 顶穿，激活还另算
- 够，把梯度检查点打开就行
- 够，换 BF16 就成

> 每个参数 16 字节，模型状态合计 16×70×10⁹ 字节，除以 8 得 1.4×10¹¹ 字节，约 130 GiB。梯度检查点省下的只是激活，BF16 早就计在那 16 字节里了。模型状态要装下至少得 14 张卡，真跑起来还得叠张量并行、流水线并行，或者把状态卸载到 CPU。

**留几道练手：**

- 7B 模型（6.738B 参数）配 BF16 梯度走环形 all-reduce：8 张卡、1024 张卡两种摆法，单卡每步各要发出多少 GB？
- GPipe 的空闲占比要压到 10% 以下，流水线既有 8 段，微批最少得备多少个？
- 8 卡数据并行的损失曲线，早期比单卡复现时抖得厉害，序列长度又在 128 到 2048 之间来回变。你头一步会去查什么？
- 有个模型把隐藏维从 4096 翻到 8192，张量并行度照旧。通信量与计算量之比会怎么走？落到「该不该上张量并行」上，这又说明什么？

参考思路

- 梯度总量是 6.738×10⁹×2 = 13.476 GB。8 卡时 2×7/8×13.476 ≈ 23.6 GB；1024 卡时 2×1023/1024×13.476 ≈ 26.9 GB。卡数翻到 128 倍，单卡发送量不过多出约 14%。
- 要满足 (p−1)/(m+p−1) ≤ 0.1，代进去就是 7/(m+7) ≤ 0.1，解得 m ≥ 63。可见段数一多，微批数也得跟着抬，这反过来又逼着全局 batch 得足够大。
- 头一件事查损失怎么归一：是不是每卡各除以本卡有效 token 数再取平均（也就是方案甲）。长短一拉开，token 少那卡的权重被顶上去，梯度的噪声和偏差一起变大。换成除以全局有效 token 数，再去核 padding 占比，以及并行度变了之后全局 batch 与学习率还配不配。
- 摊到每个 token、每层，通信约 16·(t−1)/t·h 字节，计算约 72h² FLOPs，二者之比与 h 成反比，隐藏维翻倍，通信占比就减半。所以模型越大越吃得住张量并行；小模型硬上，通信很容易反压过计算。

## 想再往下挖，可以看这些

- 想把整条训练链路的轮廓先立起来，接着读大模型训练流水线总览最顺。
- 要弄明白训练预算凭什么非得和规模化绑在一起盘，Scaling Laws for Neural Language Models 那篇绕不开。
- 想见识一套把流水线并行、跨节点专家并行、通信重叠都压到极致的真实系统，去翻 DeepSeek-V3 论文解读（里头讲 DualPipe、跨节点通信与 FP8）。
- 参数高效微调那一路若想从小处起手，LoRA 微调实战是现成的入口。
- 训练的显存与算力账想算到明细，接着看训练的算力与显存账；想知道专家并行怎么嵌进这张地图，混合专家（MoE）那篇正好接上。
- 几篇一手文献：Rajbhandari 等的 ZeRO: Memory Optimizations Toward Training Trillion Parameter Models，原文见 arXiv（另有论文解读可对照）；Shoeybi 等的 Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism，原文见 arXiv；Narayanan 等的 Efficient Large-Scale Language Model Training on GPU Clusters Using Megatron-LM，原文见 arXiv（气泡公式与交错式调度出自这里）；Huang 等的 GPipe，原文见 arXiv。
- 16,384 张 H100 上那套 4D 并行（TP、CP、PP 与 FSDP 怎么排）、MFU，以及 54 天的故障统计，都收在 Llama 3 论文解读里。
