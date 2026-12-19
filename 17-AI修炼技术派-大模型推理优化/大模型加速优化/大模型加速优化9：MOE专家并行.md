原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660350&idx=1&sn=0f3ea12a4ab06f3fa504905333a5ab6c&chksm=87cc9b9db0bb128b47508e387d23816d2c41b3c1bee3a322129d0352ace1ef5599b687279f99

# 大模型加速优化9：MOE专家并行

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-10-22 11:50

![封面图](大模型加速优化9：MOE专家并行_img_11.jpg)


在之前的文章里，我们已经介绍过大模型的若干并行手段。然而随着模型体量不断膨胀、训练语料持续增多，每条样本都要走完模型的全部计算，训练开销便会呈指数级攀升。若想在计算效率几乎不受损失的前提下，把模型规模放大到上百倍乃至上千倍，往往就要借助 MOE（Mixture-of-Experts，混合专家）并行来完成。本文就围绕 MOE 并行展开讨论。

## 一、MOE

一般而言，模型越大，训练代价上升得越明显，算力资源的天花板也就成了稠密（dense）大模型继续扩张的主要阻碍。为绕开这一限制，研究者提出了以稀疏 MoE 层为核心的深度学习架构：把原本的大模型切分为若干小模型（即专家，expert），每轮迭代时依据输入样本只挑出其中一部分专家参与运算，从而省下大量算力；同时配合一个可训练、且能维持稀疏性的门（gate）机制，让算力分配保持在较优状态。

和稠密模型的做法不同，MoE 会把网络中的某一层复制扩展成若干结构一致的专家网络（expert），再由门（gate）网络判断应当让哪些 expert 参与本次计算，由此支撑起超大规模稀疏模型的训练。

不妨以图示为例：该模型共有 3 层，从图(a)演变到图(b)的过程，就是把位于中间的那一层替换为由 n 个 expert 组成的 MoE 结构，并同时引入 Gating network 与 Top_k 机制；更具体的 MoE 内部细节可见图(c)。

![](大模型加速优化9：MOE专家并行_img_01.jpg)

其计算流程可由下面的公式描述。

![](大模型加速优化9：MOE专家并行_img_02.png)

上面列出的第 1 个公式，描述的是含有 n 个专家的 MoE 层如何完成计算。展开来说：先对输入样本 x 做一次门控运算，其中 W 代表权重矩阵；随后经 Softmax 归一化，得到样本 x 分派到每个 expert 上的权重；接着仅保留权重最大的前 k 个（k 一般取 1 或 2）；最后把选中的这 k 个专家网络输出按权重相加，即得到整个 MoE Layer 的结果。

## 二、MOE 分布式并行策略

上一节梳理了 MOE 的整体结构，接下来看看带有 MOE 架构的模型该如何做分布式并行。

![](大模型加速优化9：MOE专家并行_img_03.jpg)

### MOE + 数据并行

这一策略把 MOE 架构放进数据并行的框架里：门网络（gate）与全部专家网络都以复制的方式部署在每一个运算单元上。图中给出的是一个含三个专家、采用两路数据并行的 MoE 模型做前向计算的情形。

![](大模型加速优化9：MOE专家并行_img_04.jpg)

这种做法对既有代码的改动通常比较有限。不过它也有一个绕不开的短板：专家总数会被单个计算单元（例如一张 GPU）的显存容量卡住。

### MOE + 模型并行

在这一策略下，门网络依旧在每个计算单元上各存一份副本，而各个专家网络则被拆开、分别安置到不同的计算单元中。代价是要额外引入通信操作；好处是能够同时训练的专家数量变多了，且这一上限与计算单元的数目（例如 GPU 张数）成正比。

图中所示为一个包含六个专家网络的模型，正以两路专家并行的方式进行训练。可以看到：专家 1-3 落在第一个计算单元上，专家 4-6 则落在第二个计算单元上。

![](大模型加速优化9：MOE专家并行_img_05.jpg)

由于该模式要针对具体的模型形态与设备拓扑单独设计并行方案，又会带来额外的通信开销，所以相较“数据并行 + MOE”的做法，它对代码的侵入性更强。

当然，可选的组合并不止以上两种：MOE 既能与数据并行、模型并行叠加使用，也可以搭配经 ZeRO 增强的数据并行等方案。

## 三、业界大模型的 MOE 并行方案

### GShard

在把 MoE 思路迁移到 Transformer 上这件事上，GShard 是开先河的工作。它的具体手法是：对 Transformer 的 encoder 与 decoder，每隔一个（every other）FFN 层就替换为 position-wise 的 MoE 层，并且统一采用 Top-2 gating network。

![](大模型加速优化9：MOE专家并行_img_06.jpg)

在此之外，GShard 还补充了多项设计：

● Expert capacity balancing：为每个 expert 设定处理 token 数的上下限，使其落在固定区间内。

● Local group dispatching：将同一 batch 内的所有 token 先行分组，再按组并行推进计算。

● Auxiliary loss：借助辅助损失缓解“赢者通吃”，让 token 尽量均匀地落到各个专家上。

● Random routing：在 Top-2 gating 的前提下，探索两个 expert 之间更高效的 routing 方式。

### Switch-Transformer

Switch-Transformer 以 T5 为底座融入 MoE 设计，并在 C4 数据集上完成预训练，最终得到一个兼顾速度与效果的预训练大模型。

Switch Transformer 把 MoE 的 routing 算法做了简化，计算效率因此大幅提升，具体见下图：

![](大模型加速优化9：MOE专家并行_img_07.jpg)

Switch Transformer 的设计准则很明确：用尽量简单、高效的实现，把 Transformer 的参数量尽可能推到更大。它与多数 MoE 模型的明显差别在于，其 gating network 每步只把 token route 到 1 个 expert，而其他模型通常至少要选 2 个。这使它成为稀疏程度最高的 MoE；仅就 MoE layer 的计算效率而言，也是其中最优的。

### GLaM

GLaM 由 Google 于 2021 年底发布，是一个超大模型：完整版本合计 1.2T 参数，共 32 个 MoE 层，每层含 64 个专家；不过在实际推理时，被激活的参数仅有 97B，约占总量的 8%。

从 GLaM 的体系架构看，每个输入 token 都会经过动态路由，从 64 个专家网络中挑出 2 个来完成预测，如下图所示。

![](大模型加速优化9：MOE专家并行_img_08.jpg)

GLaM 的体量是 GPT-3 的 7 倍，但得益于 Sparse MoE 的设计，其训练开销仅为 GPT-3 的三分之一，推理阶段的计算量也下降约一半；此外它还在 29 个 NLP 任务上取得了优于 GPT-3 的表现。

![](大模型加速优化9：MOE专家并行_img_09.jpg)

## 四、AI 训练框架中的 MOE 并行训练

翻看 Google 公开的诸多论文与千亿、万亿级参数模型，可以发现 MOE 架构几乎成了标配。与此同时，不少业界 AI 训练框架也把 MOE 并行纳入其中，例如 PaddlePaddle、DeepSpeed、ColossalAI 等。

### PaddlePaddle 中的 MOE 并行

下面给出一段示例，演示如何在动态图模式下用 PaddlePaddle 框架完成 MoE 架构的适配与训练。

```
# 导入需要的包
import paddle
from paddle.nn import Layer, LayerList, Linear, Dropout
from paddle.incubate.distributed.models.moe import MoELayer
from paddle.distributed.collective import Group
from paddle.distributed import fleet
import numpy as np

# 专家数
num_experts =8

d_model =512
d_hidden =2048


# 封装专家层
classExpertLayer(Layer):
def__init__(self, d_model, d_hidden, name=None):
super().__init__()
        self.htoh4 = Linear(d_model, d_hidden)
        self.h4toh = Linear(d_hidden, d_model)

defforward(self, x):
        x = self.htoh4(x)
        x = self.h4toh(x)
return x


# 初始化分布式环境，并构建 expert 通信组 moe_group
fleet.init(is_collective=True)
moe_group = paddle.distributed.new_group(list(range(fleet.worker_num())))


gate_config ={
"type":"gshard",
"top_k":2,
}


experts_list = LayerList()
for expi inrange(num_experts):
    exp_layer = ExpertLayer(d_model, d_hidden)
    experts_list.append(exp_layer)


# 调用 MoELayer API 封装并创建出 MoE 模型
classModel(Layer):
def__init__(self, d_model, d_hidden, name=None):
super().__init__()
	    self.linear1 = Linear(d_model, d_model)
	    self.moe_layer = MoELayer(d_model = d_model,
	                            experts=experts_list,
	                            gate=gate_config,
	                            moe_group=moe_group,
	                            recompute_interval=0)

	    self.linear2 = Linear(d_model, d_model)
	    self.dropout = Dropout(p=0.1)

defforward(self, x):
	    x = self.linear1(x)
	    x = self.moe_layer(x)
	    x = self.linear2(x)
	    x = self.dropout(x)
return x


model = Model(d_model, d_hidden)
optim = paddle.optimizer.SGD(parameters=model.parameters())

# 创建数据集，开始训练
for step inrange(1,100):
    x = paddle.rand([4,256, d_model])

    y = model(x)
    loss = y.mean()
    loss.backward()
    optim.step()

    optim.clear_grad()

print("=== step : {}, loss : {}".format(step, loss.numpy()))
```

### DeepSpeed 中的 MOE 并行

DeepSpeed 同样具备 MOE 并行能力。当前它提供五种不同的并行组合形式，且能够同时调用 GPU 与 CPU 的内存，详见下表。

![](大模型加速优化9：MOE专家并行_img_10.jpg)

以下是将 ZeRO-Offload（stage 2）与 DeepSpeed MOE 搭配使用的示例：

```
# MOE 模型架构
classNet(nn.Module):
def__init__(self):
super(Net, self).__init__()
        self.conv1 = nn.Conv2d(3,6,5)
        self.pool = nn.MaxPool2d(2,2)
        self.conv2 = nn.Conv2d(6,16,5)
        self.fc1 = nn.Linear(16*5*5,120)
        self.fc2 = nn.Linear(120,84)
if args.moe:
# MoE 层
            fc3 = nn.Linear(84,84)
            self.moe_layer_list =[]
for n_e in args.num_experts:
# 基于专家数创建 MOE 层
                self.moe_layer_list.append(
                    deepspeed.moe.layer.MoE(
                        hidden_size=84,
                        expert=fc3,
                        num_experts=n_e,
                        ep_size=args.ep_world_size,
                        use_residual=args.mlp_type =='residual',
                        k=args.top_k,
                        min_capacity=args.min_capacity,
                        noisy_gate_policy=args.noisy_gate_policy))
            self.moe_layer_list = nn.ModuleList(self.moe_layer_list)
            self.fc4 = nn.Linear(84,10)
else:
# 原始模型层
            self.fc3 = nn.Linear(84,10)

defforward(self, x):
        x = self.pool(F.relu(self.conv1(x)))
        x = self.pool(F.relu(self.conv2(x)))
        x = x.view(-1,16*5*5)
        x = F.relu(self.fc1(x))
        x = F.relu(self.fc2(x))
if args.moe:
# 将原始 FFN 层替换成 MoE 层
for layer in self.moe_layer_list:
                x, _, _ = layer(x)
            x = self.fc4(x)
else:
            x = self.fc3(x)
return x


net = Net()


# 组合 ZeRO-Offload (stage 2) 和 DeepSpeed MOE
defcreate_moe_param_groups(model):
from deepspeed.moe.utils import split_params_into_different_moe_groups_for_optimizer

    parameters ={
'params':[p for p in model.parameters()],
'name':'parameters'
}

return split_params_into_different_moe_groups_for_optimizer(parameters)


parameters =filter(lambda p: p.requires_grad, net.parameters())
if args.moe_param_group:
    parameters = create_moe_param_groups(net)


ds_config ={
"train_batch_size":16,
"steps_per_print":2000,
"optimizer":{
"type":"Adam",
"params":{
"lr":0.001,
"betas":[
0.8,
0.999
],
"eps":1e-8,
"weight_decay":3e-7
}
},
"scheduler":{
"type":"WarmupLR",
"params":{
"warmup_min_lr":0,
"warmup_max_lr":0.001,
"warmup_num_steps":1000
}
},
"gradient_clipping":1.0,
"prescale_gradients":False,
"bf16":{
"enabled": args.dtype =="bf16"
},
"fp16":{
"enabled": args.dtype =="fp16",
"fp16_master_weights_and_grads":False,
"loss_scale":0,
"loss_scale_window":500,
"hysteresis":2,
"min_loss_scale":1,
"initial_scale_power":15
},
"wall_clock_breakdown":False,
"zero_optimization":{
"stage": args.stage,
"allgather_partitions":True,
"reduce_scatter":True,
"allgather_bucket_size":50000000,
"reduce_bucket_size":50000000,
"overlap_comm":True,
"contiguous_gradients":True,
"cpu_offload":True
}
}

# 初始化
model_engine, optimizer, trainloader, __ = deepspeed.initialize(
    args=args, model=net, model_parameters=parameters, training_data=trainset, config=ds_config)
...
```

## 五、总结

本文对当前业界若干 MOE 并行方案做了简要梳理。如果说 Transformer 结构让模型参数量跨过了上亿量级，那么稀疏 MoE 结构则能在计算成本没有明显增加的前提下，把参数量再往前推一步，抵达千亿乃至万亿规模。MOE 的概念早在 1990 年前后便已提出，可以预见，它在通向 AGI 的道路上会承担愈发重要的角色。
