原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660757&idx=1&sn=98042f1fc3e66b0d114ff28a3239b0ca&chksm=87cc99f6b0bb10e0c7a519222d561b4621aa2fe670cbf5aa62648437f7aad359a0f33c717686

# 大模型加速优化26：MoE 路由、负载均衡与专家卸载

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-15 09:00

![封面图](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_10.jpg)


## 0. 引言

这一篇来梳理 deepseek 在 MoE（Mixture-of-Experts）上的演进脉络。DeepSeek 一直是 MoE 稀疏模型的忠实玩家，主版本模型从 DeepSeekMoE（V1） 到 DeepSeek V3，始终沿着 MoE 的技术路线走，并且不断有新的创新。本文参照 paper 并结合源码阅读，去理解 MoE 的演进过程和具体实现。

## 1.简述MoE的发展历程

不妨先简单回溯一下 MoE 的发展历史。早在 1991 年，一篇名为《Adaptive Mixtures of Local Experts 》的工作就最早给出了 Mixture of Experts 的原型框架，如图 1；直至今日，MoE 的框架依旧维持着这种形式。

![图1](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_01.jpg)

图1、Adaptive Mixtures of Local Experts 框图

**从结构上看，MoE(Mixture of Experts)属于网络层的一类实现，这一层主要由下面三个部分构成：**

- **专家网络(Expert Network)**：属于前馈网络，从逻辑上说，一个专家网络负责擅长处理某一类专项子任务，所有专家接收同一份输入，各自做特定的计算处理，产出互不相同的输出
- **门控网络(Gating Network)**：与专家网络拿到相同的输入，作用在于产出针对专家的偏好权重，用来指明面对某个输入时，各个专家的重要程度。
- **选择器(selector)**：依据专家权重来挑选专家的一种策略，既可以只取权重最高的 Top1 专家，也可以取 TopK 专家并把结果融合起来，得到最终输出。

此后的一段时间，MoE 的发展主要由 Google 在推动。进入 Transformer 时代之后，2020 年 Google 发表了《GShard》，并把模型训练到了 600B 的规模。GShard 刻画了在 Transformer 上做 MoE 的经典设计，主要包括 Transformer MoE 层设计和辅助负载均衡损失。

**Transformer MoE层**：用 MoE 层替换掉 Transformer 的 FFN 层，计算逻辑是：对一个 token，分别经门控网络和专家网络算出门控值与专家输出，再用门控值给多个专家输出加权，从而得到最终结果。具体如下：

- 门控计算：

[g_{s,1}, g_{s,2},..., g_{s,E}] = softmax(w_g. x_s) \tag1

- 专家计算（专家就是FFN网络）

FFN_e(x_s) = W_{o_e} . ReLU(W_{i_e} . x_s) \tag2

多专家结果加权求和，便得到 MoE 的输出 y_s = \sum_{e=1}^E g_{s,e} . FFN_e (x_s) \tag3

> 注：这里所说的专家是**token级专家**，并非样本粒度，每个 token 都要做一次专家路由。此外专家是**稀疏激活**的，即根据门控值取 topK 个专家，把结果融合之后算出最终输出。GShard 最多激活权重最高的 2 个专家。

**负载均衡-辅助损失**：之所以引入负载均衡损失，是为了解决多个专家之间 token 分布不均的问题。因为倘若完全按门控权重来选取 topk 专家，训练过程中就容易出现负载不均衡。比如：大多数 token 被分到少数几个专家，只有这几个专家的数据通信繁忙、形成拥堵，进而拖慢训练速度；同时其余专家也得不到充分训练。为处理这一问题，定义了一个辅助损失（aux_loss）来缓解负载不均衡。

那么，负载均衡的辅助损失该如何定义？

来看每个专家收到的 token 占总 token 的比例，分别为： \frac{c_{1}} {S}, \frac{c_{2}}{S}, ..., \frac{c_{E}}{S} ，其中 S 表示 token 的数量， \{1, 2, ..., E\} 表示专家集合， c_{e} 表示第 e 个专家接受的 token 数量。若负载是均衡的，那么每个专家收到的 token 一样多，token 比例 \frac{c_{i}} {S} 的值也就一样。

可以用每个专家收到的 token 比例的平方和来刻画负载均衡损失，如下公式 (4) 所示。当所有专家收到的 token 比例都相等时， l_{aux} 取到最小值。 \mathcal{l}_{aux} = \frac{1} {E} \sum_{e=1}^E(\frac {c_{e}}{S})^2 \tag 4

但公式 (1) 是与参数无关的量，没法做梯度更新。作者于是用每个专家的门控权重均值 m_e 来近似 \frac{c_{e}}{S} ，如公式 (5)

m_{e} = \frac{1}{S} \sum _{s=1}^Sg_{s,e} \tag 5

其中 g_{s,e} 是公式 (1) 针对 token s 算出的专家 e 的门控权重。

这里再顺带弄清楚两个问题：

---

问题1：公式 (5) 算出的 m_{e} 为什么可以视作 \frac{c_{e}}{S} 的近似？答：直观来看，假设极端情形下每个 token 最多分给 1 个专家，那么不妨认为被激活专家的权重可以是 1，其余专家权重都是 0，这样对专家 e 来说， 可以算得 m_e = \frac{c_{e}}{S} 。另外从定义上看， m_{e} = \frac{1}{S} \sum _{s=1}^Sg_{s,e} 表示 token 集合 S 分配给专家 e 的 token 概率，前提是不去考虑 token 分配的完整性。这其实就是 \frac{c_{e}}{S} 的定义。区别只在于 m_e 是 soft 的计算方式，而 \frac{c_{e}}{S} 是取 TopK 的 hard 计算。理解上还可再参照示例图：图中画了 6 个专家、在 6 个 token 上计算，取 Top1 专家激活。左图每一行是多专家 softmax 的结果。左边按列加和算 \sum _{s=1}^Sg_{s,e} = m_e \times S ，其实是在算分配给专家 e 的 token 数，属于 soft 计算；右边按列加和算 c_e ，同样是在算分配给专家 i 的 token 数，属于 hard 计算。 c_i 和 m_e \times S 的值相差不多（四舍五入取整的结果），也就是 c_e \approx m_e \times S ，所以 m_{e} 可以近似看成 \frac{c_{e}}{S} 。问题2：这样近似计算有什么好处？答：因为 m_{e} 的计算里引入了门控 g_{s,e} 项，而 g_{s,e} 的计算如公式(1)所示，含有可学习参数 w_g ，这就保证了它是一个可微的计算，能够做梯度更新。

---

用 m_{e} 把公式 (4) 改造一下，把平方项里的一个分量替换成 m_{e} ，即公式 (6) ：

\mathcal{l}_{aux} = \frac{1} {E} \sum_{e=1}^E(\frac {c_{e}}{S}) \times m_{e} \tag6公式 (6) 便是常见的负载均衡 loss 形式。这里还要留意，**对于专家级的负载均衡的loss是加到每个MoE层的，每层都有一个** l_{aux} **辅助损失。**

对 MoE 有了基本认识之后，下面来看 DeepSeek 在 MoE 方面的工作。

## 2.DeepSeek的工作

### 2.1. DeepSeek-moe(V1)

24 年 1 月 DeepSeek 发布了 V1 版 MoE 模型，作者指出现有方法存在两方面问题：

- **知识混合性**：现有 MoE 模型一般只用数量有限的专家（如 8 个或 16 个），而 token 承载的知识丰富多样，把多样的知识交给有限的专家，会使某个专家的 token 很可能涵盖多种知识，令专家变成杂糅多类知识的角色，这样就无法充分发挥专家的专业效果。
- **知识冗余性**：分给不同专家的 token 可能带有共同知识，于是多个专家可能在各自参数里学到同样的共享知识，造成专家参数冗余。这类问题同样阻碍了现有 MoE 实践中专家的专业化，限制了 MoE 模型的理论上限性能。

针对上述问题，DeepSeek 提出了一套为专家专业化而设计的创新 MoE 架构，主要包含两方面优化：

- **细粒度专家分割（Fine-Grained Expert Segmentation）**：在参数数量不变的前提下，作者通过切分 FFN 中间隐藏维度，把专家分割得更细。相应地，在计算成本不变的前提下，可以激活更多细粒度专家，让激活专家的组合具备更高的灵活性。细粒度专家分割使多样的知识得以被更细致地拆解，并更精确地学进不同的专家里，每个专家都能维持更高的专业化水平。
- **共享专家隔离（Shared Expert Isolation）**：把某些专家单独隔离出来，作为始终激活的共享专家，用来捕获不同上下文中的共同知识。把共同知识压缩进这些共享专家之后，其他路由专家之间的冗余便能减轻，参数效率得以提高，也确保每个路由专家专注不同方面、保持专业化。

如下图 2 所示。(b) 是在 (a) 的基础上把隐层切得更细，从而形成细粒度专家；(c) 又在 (b) 的基础上隔离出共享专家。DeepSeekMoE 模型的整个演进过程，一直延续着这两项创新设置。

![图2](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_02.jpg)

图2、DeepSeekMoE架构

DeepSeekMoE 架构的公式形式：

![图3](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_03.jpg)

图3、DeepSeekMoE计算公式

其中 K_s 是共享专家数量， mN - K_s 是路由专家数量， u_t^l 是第 l 层第 t 个 token 的输入，计算 h_t^l 的三个因子分别为：共享专家结果、路由专家结果、残差链接。 e_i^l 是 l 层专家 i 可学习的参数。 s_{i,t} 表示第 t 个 token 在第 i 个专家上的打分。 g_{i,t} 表示取 TopK 高的专家权重。

除模型架构上的改进外，随着 DeepSeek 从 V1 到 V3 的演进，在负载均衡上也做了不少工作。先看 V1 的负载均衡优化，它主要在计算负载均衡上着手，包含两个负载均衡的设置：

**1.以专家为单位的负载loss(Expert-Level Balance Loss)**

loss 计算如下所示

![图4](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_04.png)

图4、Expert-Level Balance Loss 计算

其中： \alpha_1 是超参数，用来调节它与主网络 loss 之间的权重； T 是专家要处理的全部 token 数；N^{'} = mN - K_s 表示去掉共享专家后的路由专家的数量； K^{'} = mK -K_s 表示激活路由专家的数量；\Bbb I 是指示函数。

仔细看上面这个公式，针对公式 (13) 里 f_i 的计算，稍稍有些不好懂。若参照第一节公式(6)， f_i 应该按下面这样算：

f_i = \frac{1}{T}\sum _{t=1}^T\Bbb I(Token\quad t \quad selects \quad Expert \quad i) \tag{15}

公式 (13) 相比公式 (15) ，分子多乘了一个路由专家数( N^{'} )，分母上多除了一项激活路由专家数（K^{'} ）。

**不妨看看为何要乘以** N^{'} **并除以一个** K^{'} **？**

**其实这里是为了保持计算损失的恒定，不随专家数量的变化而变化**。该怎么理解呢？

在 token 分配均匀的情形下，也就是说 T 个 token、每个 token 激活 K^{'} 个专家，共需分配 TK^{'} 个 token，平均摊给 N^{'} 个专家。每个专家分到的 token 数为 TK^{'}/N^{'} ，那么按公式 (15) 里 f_i 算出的专家 i 分配 token 率为： f_i = K^{'}/N^{'} ；

再看 P_i 的计算。当 token 均匀分配，且 s_{i,t} 经 softmax 计算后把权重均匀分给 K^{'} 个激活专家时，算出的权重类似于： [0, 1/K^{'}, 0, 0, 1/K^{'}, ...] _{N^{'}} 。 softmax 计算后的权重向量维度是 N^{'} ，其中 K^{'} 个位置为 1/K^{'} ，其余位置都是 0 。在 token 均匀分配时，每个专家有非零权重的 token 数为： TK^{'}/N^{'} 。按 P_i 公式计算有： P_i = \frac {1}{T} \times \frac{TK^{'}}{N^{'}} \times \frac {1} {K^{'}} = 1/N^{'}

所以来看 loss 计算： \mathcal L_{ExpBal} = \alpha_1 \sum_{i=1}^{N^{'}} (K^{'}/N^{'} \times 1/N^{'} ) = \alpha_1 \times K^{'}/N^{'} 。可以看到，最终 loss 里含有一个 K^{'}/N^{'} 项，它会随路由专家数（ N^{'} ）和激活路由专家数（ K^{'} ）的动态变化而变化。为了去掉这个动态变化的项，让 Loss 维持在一个恒定的量级，便对辅助 loss 整体乘以 N^{'} / K^{'} ，从而保持 loss 计算不随专家数变化而变化。

> 解释这么多，那么为何要让 Loss 的计算不随专家数量变化？这里我理解有两个好处
> 第一：超参 \alpha_1 调起来简单。超参 \alpha_1 用来平衡主 loss 和辅助 loss，既不能太大，也不能太小。太大了会干扰主 loss 的收敛，太小了又达不到负载平衡的目标。所以一旦辅助 loss 随专家数变化，调整超参 \alpha_1 就会比较麻烦
> 第二：做专家数对比消融实验时，若 loss 不受专家数设置影响，loss 收敛的绝对值就具备可比性。尤其在做细粒度专家效果对比时，不同实验的绝对 loss 值有参考意义，一组实验的 loss 绝对值低，就能说明效果更好。

**2.以设备为单位的负载loss(Device-Level Balance Loss)**

把专家分成 D 组 \{\mathcal E_1, \mathcal E_2, ..., \mathcal E_D\} ，每组专家放在一个设备上；为保证设备间的计算负载均衡，引入设备级负载 loss。设备级负载 loss 比专家级粒度更大，相当于在多组专家之间做负载均衡，主要用来平衡不同设备的计算负载。如下图公式所示

![图5](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_05.jpg)

图5、Device-Level Balance Loss 计算

V1 版 MoE 的升级基本讲完了。这里还剩一个问题：公式里 T 表示要处理的总 token 量，而实际模型训练是按 Batch 接收输入的，那么这个 T 的总 token 量到底是什么口径？ 是实际样本的总 token 量，还是随 Batch 累加出来的量，又或是每个 Batch 为一组、即时统计的 token 量。

来看一下 V1 的源码，**从源码中看，是以每个Batch为一组token计算负载loss的，** T **就是一个Batch的总token量**。核心代码

```
class MoEGate(nn.Module):     def forward(self, hidden_states):         bsz, seq_len, h = hidden_states.shape                 ############################         # 这里的hidden_states就是公式里的T，是一个Batch数据的全部token做计算，每个Batch会重新计算         ############################         hidden_states = hidden_states.view(-1, h)                  logits = F.linear(hidden_states, self.weight, None)         scores_for_aux = logits.softmax(dim=-1)                  topk_weight, topk_idx = torch.topk(scores_for_aux, k=self.top_k, dim=-1, sorted=False)         topk_idx_for_aux_loss = topk_idx.view(bsz, -1)         mask_ce = F.one_hot(topk_idx_for_aux_loss.view(-1), num_classes=self.n_routed_experts)         ce = mask_ce.float().mean(0)         ############################         # 计算Pi，fi 和 aux_loss。这里的计算并没有跨Batch累积，每个Batch单独计算         ############################               Pi = scores_for_aux.mean(0)         fi = ce * self.n_routed_experts         aux_loss = (Pi * fi).sum() * self.alpha
```

### 2.2. DeepSeek V2 MoE升级

DeepSeek V2 相对 V1 版，在 MoE 模块上主要就负载均衡做了三方面升级

**1.对可选设备范围施加约束的专家路由机制（*Device-Limited Routing*）**

随着 LLM 的 size 越来越大，训练 MoE 模型一般要采用专家并行(expert parallelism)来分布式加载模型，也就是把网络某一个 MoE 层的多个专家分配到多个设备上并行训练。由于 DeepSeek 的 MoE 做了细粒度专家设计，专家数量通常很多（V2 模型的路由专家数有 160 个，激活专家 6 个）。我们知道 MoE 层里多个专家的输入是一样的，都由当前层 Self-Attention 输出的隐层激活值充当 MoE 层的输入。一旦被激活的专家分布在多台机器上，就得把输入传到多台机器，势必带来成倍的通讯成本。

为解决这一问题，DeepSeekV2 引入了**设备受限的专家路由机制。**具体说，就是保证每个 token 的激活专家最多分布到 M 个设备上（ M 小于 TopK ），以此控制通信成本。具体做法分 2 步：

1. 对每个 token，先挑出门控分数(图3的公式11计算的 s_{i,t} ）最高的专家所在的 M 个设备，
2. 再把这 M 个设备上的全部专家作为备选集合，选出 TopK 个专家

DeepSeek 实际验证发现，当 M \ge 3 的时候，这种受限的选 TopK 操作与不受限的全局选 TopK 操作，在模型效果上大致相当。因此在 V2 模型上，DeepSeek 选择了 TopK = 6 ， M = 3 。

**2. 额外引入面向通信的负载均衡loss（Communication Balance Loss ）**

借助上面设备受限的路由机制，可以减轻从输入侧向多设备分发数据的压力，减少多扇出的通讯量。但在设备接收侧，仍可能出现专家集中落在少数几个设备上被激活的情况，造成通信拥堵。因此 V2 版模型相对 V1 版新增了一个通信负载均衡的 loss

![图6](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_06.jpg)

图6 、通信复杂均衡loss 公式

其中， \mathcal E_i 表示第 i 个设备上的一组专家， D 是设备数， M 是受限路由的设备数， T 是一个 Batch 的 token 数， a_3 是该辅助 loss 的超参。公式的计算过程与专家级负载均衡 loss 过程（如图 4）基本类似。对于 f_i^{''} 的计算，乘以 D 再除以 M ，同样是为了保证 loss 不随设备的增减或限制路由配置而动态变化。

> 设备受限的专家路由机制和通信负载均衡 loss，都是用来解决通信负载平衡的办法。两者的差别在于：**设备受限的专家路由机制是在通信分发端确保分发的一个上限；而通信负载均衡loss是在通信接收端确保接收的平衡，鼓励每个设备接收等量的token。所以通过这两种方法，可以确保设备输入、输出的通信负载均衡。**

**3. 在设备层面实施Token丢弃的策略（*Token-Dropping Strategy*）**

虽说多个负载均衡的 loss（包括专家、设备、通信）能引导模型在通信和计算上趋于平衡，却并不能严格做到负载均衡。为进一步实现计算的负载均衡，引入了设备级的 Token 丢弃策略。具体做法：

1. 先对一个 Batch 的输入 token，算出每个设备平均接收的 token 量，也就是设备的容量 C
2. 对每个设备实际分配的 token 量 T_d ，按路由打分(图3的公式11计算的 s_{i,t})降序排列
3. 如果 T_d \gt C 就把超过容量 C 的尾部 token 丢弃掉，不再做专家网络计算。

> 注：这里说的丢弃 Token，只是在单个 MoE 层里不对该 token 做计算，但这个 token 仍会经残差继续传入上层 Transformer 网络参与计算。所以被丢弃的 Token 依然带有 hidden_state 表征，只是这个表征并非专家输出+残差 merge 的结果，而仅有残差部分的结果。而且多层 Transformer MoE 的专家彼此并不耦合，某些层可能被丢弃，另一些层又参与专家计算。

为保持推理与训练的一致性，作者在训练阶段也保留 10% 的样本不做 Token 丢弃，以此保证推理阶段不做 token 丢弃时的效果。

### 2.3. DeepSeek V3 MoE升级

首先在基本的 MoE 框架上，延续了细粒度专家（finer-grained experts）和 共享专家（Shared Expert Isolation）的设计；在门控网络与负载均衡两方面也都有改进。具体如下：

**1.MoE门控打分由Softmax->Sigmoid切换**

V3 版 MoE 的计算框架如图 7 所示，相对前两版的计算框架，**主要是将门控网络从Softmax 升级到了 Sigmoid。**

![图7](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_07.jpg)

图7. DeepSeek V3 MoE网络层计算框架

从实现门控的效果看，Softmax 和 Sigmoid 都能完成筛选 TopK 的功能，也都能做概率分布的归一化处理。

**那么V3版为何要把门控打分从Softmax -> Sigmoid换掉？**

要解释这一点，先看看 V3 版相对 V2 版在专家设置上发生了哪些变化。

> V2 版：路由专家数： 160， 激活专家数： 6个， 模型总参数67B，激活参数21B
> V3 版：路由专家数： 256， 激活专家数： 8个， 模型总参数671B，激活参数37B

这里谈一点个人理解：V3 相对 V2 的路由专家数增加了近 100 个，考虑对一个较大维度做 softmax 操作，softmax 要在内部对所有维度的值做归一化，维度越大，算出的每个维度的值就越趋向于变小，因为所有维度加和要等于 1，所以维度越大，每个维度理论上分到的值就越小。这样在选取 TopK 个最大值时，会对更小的小数位敏感，出现数据区分度不高的问题，维度越大，问题越严重。而换成 Sigmoid 函数，它是对每个专家分别算一个 [0,1] 的打分，并不随专家维度变化而变化，理论上打分值域更宽、区分度更高。因此 V3 版在配置更多路由专家的情况下，采用了值域更宽的 Sigmoid 函数来计算专家激活权重。

**2.不借助辅助损失的负载均衡（Auxiliary-Loss-Free Load Balancing）**

DeepSeek 在 V1、V2 版 MoE 模型里，增加了专家级、设备级和设备通信级等平衡负载的辅助 loss。这些辅助 loss 只服务于计算、通讯的负载均衡，对模型效果调优并没有帮助。甚至辅助 loss 加得过多、loss 太大，还会影响主模型，令主模型效果受损。为减轻多辅助负载均衡 loss 对主模型的影响，V3 版把多个辅助 loss 都精简掉了，改为引入一个可动态调节的 bias 来实现负载均衡。

具体方法：V2 版是拿专家的门控权重 s_{i,t} 来取 TopK ，V3 版则为每个专家维护一个可动态调节的 bias( b_i )，改由 s_{i,t} +b_i 来选出 topK 个专家。当检测到某个专家处于过载状态，就减小该专家的 b_i ，把门控权重压低，从而减少路由到这个专家的 token 量；当检测到专家负载不足，就增大该专家的 bias( b_i )，把门控权重抬高，从而增加路由到该专家的 token 量。

> 论文里有些描述比较含糊，比如究竟用什么方式检测专家过载或负载不足，是拿专家平均分配到的 token 数作参考吗。我本想通过看 V3 的源码把细节弄清楚（Model源码），但没有找到... ，只看到把每个专家的 b_i 设成了一个可学习的参数。这跟论文里描述的增加和减少固定的 \lambda 量也不一致。可能是我没找对位置，这块后面会再搜集些信息，把具体实现弄明白。

**3. 面向sequence粒度的补充均衡损失（Complementary Sequence-Wise Auxiliary Loss）**

DeepSeek V3 还增加了一个 sequence 粒度的负载均衡损失，用来平衡单条 sequence 的 token 分配给各个专家。如下图公式所示

![图8](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_08.jpg)

图8、Sequence-Wise Auxiliary Loss计算

相对 V1 版的专家级辅助损失(Expert-Level Balance Loss)，其实只是作用粒度不同：Sequence-Wise 按单条样本粒度的 token 来计算，Expert-Level Balance 则按一个 Batch 里多条 Sequence 的 token 来计算。公式的计算形式并没有什么差异。

最后 DeepSeekV3 也强调，靠上面这套负载均衡策略能达到非常好的平衡效果，因此 V3 版并没有 Token 被 Drop 掉。

## 3. 总结

最后再来回顾一下 DeepSeek 在 MoE 方面的创新与演进过程

- V1 版为兼顾通用知识与细粒度领域知识的建模，引入了**共享专家（Shared Expert）和细粒度专家（Fine-Grained Expert）。**同时为平衡各个专家的计算负载，引入了专家级负载 loss （Expert-Level Balance Loss）和 设备级负载 loss（Device-Level Balance Loss）。
- V2 版主要在通信负载上做了些优化，通过引入**设备受限的专家路由机制**和**通信负载均衡loss**确保设备输入、输出的通信负载均衡。
- V3 版考虑到负载 loss 会影响主模型的优化，把辅助负载 loss 做了精简，改为在门控权重上增加一个可调的 bias 来解决通信和计算的负载。同时也引入了一个更细粒度的 sequence 负载均衡 loss。再者，随着路由专家增到 256 个，在门控权重计算上选择了值域更宽、打分差异更显著的 sigmoid 函数，替换掉原来的 softmax 函数。

整体演进过程如下图所示：

![图9](大模型加速优化26：MoE_路由、负载均衡与专家卸载_img_09.jpg)

DeepSeek MoE演进

## 4. 参考文献

1. Adaptive Mixtures of Local Experts
2. GShard: Scaling Giant Models with Conditional Computation and Automatic Sharding
3. DeepSeekMoE: Towards Ultimate Expert Specialization in Mixture-of-Experts Language Models
4. DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model
5. DeepSeek-V3 Technical Report
