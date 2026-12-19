原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660062&idx=1&sn=7a52f2ad8dec026cc72124486853701e&chksm=87cca4bdb0bb2dab5f756f53927f33daafc0afa1c9a85ff072fc561131339a9acbbd7a701450

# 大模型推理优化5：KV cache量化

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-10-08 23:35

![封面图](大模型推理优化5：KV_cache量化_img_01.jpg)


本文主要为大模型加速优化：常用的量化算法这篇文章的补充。针对KV cache的量化技术主要有4类：

A. 将其量化为低bit表示。

B. 量化窗口。

C. 省略反量化K_new。

D. 优化Outliers。

### 1.1 kv量化为低bit

我们讲两篇有代表性的技术：

- 1. Quantization on Quantizatio方法（QoQ），论文为《Qserve: W4a8kv4 quantization and system co-design for efficient llmserving.》
- 2. 《Kivi : Plug-and play2bit kv cache quantization with streaming asymmetric quantization.》

#### 1.1.1 QoQ

主要将KV缓存压缩到4bit，在计算的过程中引入SmoothAttension机制，减少低bit量化带来的注意力误差。

A. 4 比特 KV 量化传统的 KV 缓存通常使用 16 比特（FP16）或 8 比特（INT8）存储。QoQ 进一步压缩到 4 比特，大幅减少了存储开销。

B. SmoothAttention在计算注意力时，由于 KV 被量化，会导致注意力得分偏差。SmoothAttention 通过在注意力计算中引入“平滑因子”，缓解因量化引起的信息损失和分布偏移。

假设我们有一个长度为 4 的序列，每个键（K）和值（V）的维度为 3：

步骤 1：量化到 4 比特使用均匀量化或非均匀量化方法，将数值映射到 4 比特（16 个等级）。假设量化范围为 [-2, 2]，则每个等级间隔为：

```
间隔 = (2 - (-2)) / 16 = 0.25
```

量化后（取整到最近等级）：

```
# 原始 K（FP16）
K_orig=[
[1.2,0.8,-0.5,0.3],
[0.4,1.5,2.1,-0.2],
[-1.0,0.2,0.9,0.7]
]

# 量化后 K（4-bit，已反量化）
K_quant=[
[1.25,0.75,-0.5,0.25],   # 有量化误差
[0.25,1.5,2.0,-0.25],    # 2.1→2.0
[-1.0,0.25,0.75,0.75]    # 0.2→0.25,0.7→0.75
]

# 当前查询 Q
Q=[0.5,1.0,-0.3,0.8]

E=K_orig-K_quant=[
[-0.05,0.05,0.0,0.05],
[0.15,0.0,0.1,0.05],
[0.0,-0.05,0.15,-0.05]
]
# 通过这个E强制补偿量化带来的误差损失
 
```

存储时只存索引（0~15），极大节省空间。

步骤 2：SmoothAttention 计算在计算 Attention(Q, K_q4, V_q4) 时，引入一个平滑因子S（例如对注意力得分做平滑校准），减少因量化带来的误差累积。

```
S= α · (Q·Eᵀ)+ β · M
其中：
M[i][j]=1/N, 对于所有i,j
即M的每个元素都等于1/序列长度
```

其中：

● α：误差权重因子（可学习或固定）

● β：分布平滑因子

● M：均匀分布矩阵（起正则化作用）

```
# 1. 计算 Q·Eᵀ
Q_dot_E_T = Q · Eᵀ = [0.5, 1.0, -0.3, 0.8] · Eᵀ

# 矩阵乘法结果：
# 对于第一个位置：0.5*(-0.05) + 1.0*0.05 + (-0.3)*0.0 + 0.8*0.05 = 0.065
# 第二个位置：0.5*0.15 + 1.0*0.0 + (-0.3)*0.1 + 0.8*0.05 = 0.085
# 第三个位置：0.5*0.0 + 1.0*(-0.05) + (-0.3)*0.15 + 0.8*(-0.05) = -0.105

Q_dot_E_T = [0.065, 0.085, -0.105]

# 2. 构建均匀分布矩阵 M
# 对于长度为 N 的序列，M 的每个元素为 1/N
M = [1/3, 1/3, 1/3] = [0.333, 0.333, 0.333]

# 3. 设置参数（假设 α=0.5, β=0.1）
α, β = 0.5, 0.1

# 4. 计算平滑因子 S
S = α * Q_dot_E_T + β * M
S = [0.5*0.065, 0.5*0.085, 0.5*(-0.105)] + [0.0333, 0.0333, 0.0333]
S = [0.0325, 0.0425, -0.0525] + [0.0333, 0.0333, 0.0333]
S = [0.0658, 0.0758, -0.0192]
 
```

步骤 3：应用SmoothAttension

```
# 传统注意力计算（有量化）
raw_scores = Q · K_quantᵀ / √d
# 计算：d=4, √d=2
raw_scores = [
    0.5*1.25 + 1.0*0.75 + (-0.3)*(-0.5) + 0.8*0.25,
    0.5*0.25 + 1.0*1.5 + (-0.3)*2.0 + 0.8*(-0.25),
    0.5*(-1.0) + 1.0*0.25 + (-0.3)*0.75 + 0.8*0.75
] / 2
raw_scores = [1.375, 0.625, 0.425] / 2
raw_scores = [0.6875, 0.3125, 0.2125]

# SmoothAttention：加入平滑因子
smoothed_scores = raw_scores + S
smoothed_scores = [0.6875+0.0658, 0.3125+0.0758, 0.2125+(-0.0192)]
smoothed_scores = [0.7533, 0.3883, 0.1933]

# 计算 softmax
def softmax(x):
    exp_x = np.exp(x - np.max(x))
    return exp_x / exp_x.sum()

# 传统注意力分布
attn_original = softmax([0.6875, 0.3125, 0.2125])
# 结果：[0.506, 0.285, 0.209]

# SmoothAttention 分布
attn_smoothed = softmax([0.7533, 0.3883, 0.1933])
# 结果：[0.495, 0.328, 0.177]
 
```

#### 1.1.2KIVI方法

2bit量化KV方法，将 KV 缓存压缩到 2 比特（4 个等级），这是目前较为激进的量化策略之一，并且KIVI 通过设计一种自适应的量化策略，避免大多数低比特量化方法需要训练或校准来适应分布。由于 KV 缓存常是长序列中的瓶颈，2 比特量化能大幅降低内存，支持更长上下文。

假设同样的 K 矩阵：

```
# 当前时间步 t=1
K_new =[[1.2, 0.8, -0.5, 0.3]]# 形状:(1,4)
V_new =[[0.5, 1.2, -0.3, 0.8]]
```

1) 2 比特量化（4 个等级）

KIVI使用分组量化+动态范围确定策略，假设分组为2，将K_new分为2组：

```
# 原始 K_new
[1.2, 0.8, -0.5, 0.3]
 
# 分组
Group1 = [1.2, 0.8]   # 元素0-1
Group2 = [-0.5, 0.3]  # 元素2-3
 
```

确定自适应范围：

```
defget_quant_range(group_values, num_bits=2):
"""
    KIVI 的核心：无需统计校准的动态范围确定
    使用最大值绝对值的缩放版本作为范围
    """
    abs_max =max(abs(min(group_values)),abs(max(group_values)))
# KIVI 的缩放因子经验公式：α = 1.2（缓解截断效应）
    α =1.2
    range_max = α * abs_max
return[-range_max, range_max]

# 意味着有如下具体计算：
# Group1: [1.2, 0.8]
abs_max1 =max(abs(1.2),abs(0.8))=1.2
range1 =[-1.2*1.2,1.2*1.2]=[-1.44,1.44]

# Group2: [-0.5, 0.3]
abs_max2 =max(abs(-0.5),abs(0.3))=0.5
range2 =[-0.5*1.2,0.5*1.2]=[-0.6,0.6]
 
```

2) 2-bit 量化映射

```
KIVI使用对称量化，4个等级：
defkivi_quantize(value, q_min, q_max, num_bits=2):
    num_levels =2**num_bits  # 4
    scale =(q_max - q_min)/(num_levels -1)# 3个间隔

# 2-bit 的4个等级（对称）
# 等级映射：0,1,2,3 对应 q_min, ..., q_max
    clipped =max(min(value, q_max), q_min)
    quantized =round((clipped - q_min)/ scale)
returnint(quantized)
# 意味着有如下计算：
# Group1 范围: [-1.44, 1.44], scale = (1.44 - (-1.44)) / 3 = 2.88 / 3 = 0.96
# 元素 1.2 → (1.2 - (-1.44)) / 0.96 = 2.64/0.96 = 2.75 → round(2.75)=3
# 元素 0.8 → (0.8 - (-1.44)) / 0.96 = 2.24/0.96 = 2.33 → round(2.33)=2
quantized_group1 =[3,2]# 2-bit 表示

# Group2 范围: [-0.6, 0.6], scale = (0.6 - (-0.6)) / 3 = 1.2 / 3 = 0.4
# 元素 -0.5 → (-0.5 - (-0.6)) / 0.4 = 0.1/0.4 = 0.25 → round(0.25)=0
# 元素 0.3 → (0.3 - (-0.6)) / 0.4 = 0.9/0.4 = 2.25 → round(2.25)=2
quantized_group2 =[0,2]# 2-bit 表示

K_quant_indices =[3,2,0,2]# 每个元素仅占2比特
 
```

3) 存储量化参数

KIVI 为每个分组存储：

a. 量化索引：2-bit 整数（0-3）

b. 范围参数：每个组的 (min, max) 或 (abs_max, scale)

```
# 存储格式（每2个元素为一组）
KV_cache_entry ={
'quant_indices':[3, 2, 0, 2],  # 2-bit 存储
'group_params':[
{'abs_max':1.2, 'scale':0.96},    # Group1
{'abs_max':0.5, 'scale':0.4}# Group2
]
}
```

4) 反量化过程

当需要计算注意力时，动态反量化：

```
defkivi_dequantize(quant_idx, group_param):
"""KIVI 反量化：使用存储的参数重建浮点值"""
    q_min =-group_param['abs_max']*1.2
    scale = group_param['scale']
return q_min + quant_idx * scale

# 重建 K_new
K_reconstructed =[]
for i inrange(4):
    group_idx = i //2# 确定所属分组
    param = group_params[group_idx]
    val = kivi_dequantize(K_quant_indices[i], param)
    K_reconstructed.append(val)

# 计算结果：
# 索引[3,2,0,2] 反量化为：
K_reconstructed =[1.44,0.48,-0.6,0.6]
# 原始: [1.2, 0.8, -0.5, 0.3]
 
```

但KIVI 在注意力计算中使用了量化感知的优化，我们直接使用量化形式计算点积。可以修改上述流程为：

```
# 我们假设α = 1.2
# 预计算每个量化等级对应的值
level_values =[
-param['abs_max']*1.2,# 等级0
-param['abs_max']*1.2+ param['scale'],# 等级1
-param['abs_max']*1.2+2*param['scale'],# 等级2
-param['abs_max']*1.2+3*param['scale']# 等级3
]
defquantized_dot_product(Q, K_quant_indices, group_params):
"""
    直接在量化空间计算 Q·Kᵀ 的近似值
    避免完全反量化
    """
    result =0
for j inrange(len(K_quant_indices)):
        group_idx = j //2
        param = group_params[group_idx]
        result += Q[j]* level_values[K_quant_indices[j]]
return result
 
```

累积误差补偿，由于 2-bit 量化误差较大，KIVI 引入轻量级补偿项，在注意力得分上添加一个与位置相关的偏置，补偿项使远处 token 获得稍高的注意力概率，补偿了量化带来的信息衰减。

```
# 补偿项公式
compensation_j = β × (position_j / L_max)
# 在注意力计算中应用
score_j = Q·K_jᵀ + compensation_j
```

其中：

● β：补偿强度系数（通常 0.01-0.1）

● position_j：token j 在序列中的位置

● L_max：最大序列长度或当前序列长度

### 1.2 量化窗口(Quantizing Window)

量化窗口核心思路是，不立即量化新生成的KV对，而是先保留其原始精度（如FP16/BF16）。当累积的未量化KV对数量达到一个预设的窗口大小时，再对这些KV进行批量量化，并更新到量化后的KV缓存中。这样可以减少频繁量化带来的误差累积，尤其保护了最近生成的、对当前预测影响更大的KV对的精度。

```
时间步 ────────────────────────────────▶
KV缓存:[Quant][Quant][Quant]|[FP][FP][FP][FP]|...
                                     ↑
                                  窗口边界
```

● 窗口内：保留全精度（FP）的近期KV对。

● 窗口外：较早的KV对已被量化为低比特（如INT8/INT4）。

● 窗口滑动：当新Token生成时，窗口向前滑动，超出窗口的KV对被批量量化。

这种方法在长文本生成、对话系统等场景中表现良好，能显著降低KV缓存内存占用，同时避免明显的精度下降。

这种方法代表性工作有为SKVQ方法。《Skvq:Sliding-window key and value cache quantization for large languagemodels.》

利用两种缓存结果：

```
┌─────────────────────────────────────────────────────────┐
│                     KV缓存存储结构                        │
├─────────────┬───────────────────────────────────────────┤
│ 全精度窗口    │               量化缓存区                    │
│ (FP Window) │           (Quantized Cache)               │
│             │                                           │
│ 最近W个token │      W之前的所有token（已量化）              │
│ 的KV对      │                                           │
└─────────────┴───────────────────────────────────────────┘
```

比如我们现在开始利用SKVQ方法进行推理，首先获得注意力计算的KV：

```
defget_attention_inputs():
"""
    为注意力计算准备KV输入
    """
# 需要反量化历史KV + 全精度近期KV
# 1. 反量化所有量化缓存
    dequantized_history =[]
for quant_kv in quant_kv_cache:
        dequant_kv = dequantize_kv_pair(quant_kv)
        dequantized_history.append(dequant_kv)

# 2. 合并所有KV 两个缓冲区
    all_k = torch.cat([kv['key']for kv in dequantized_history + fp_kv_cache], dim=2)
    all_v = torch.cat([kv['value']for kv in dequantized_history + fp_kv_cache], dim=2)

return all_k, all_v
```

在具体利用两个量化存储区时：

```
# 初始化参数
window_size =1024# 滑动窗口大小
quant_bits =8# 量化位数
min_max_history =[]# 记录极值历史

# 创建两个存储区
fp_kv_cache =[]# 全精度KV缓存（窗口内）
quant_kv_cache =[]# 量化KV缓存（窗口外）

defprocess_kv_for_new_token(k_new, v_new, sequence_position):
"""
    处理新生成token的KV对
    """
# 步骤1：将新KV加入全精度窗口
    fp_kv_cache.append({
'key': k_new,# 形状: [batch, head, dim]
'value': v_new,# 形状: [batch, head, dim]
'position': sequence_position
})

# 步骤2：检查窗口是否溢出
iflen(fp_kv_cache)> window_size:
# 步骤3：计算量化参数（基于窗口内数据）
        quant_params = compute_quantization_params(fp_kv_cache)

# 步骤4：量化并移出最早KV对
        kv_to_quantize = fp_kv_cache.pop(0)# FIFO: 移出最早的元素

        quantized_kv = quantize_kv_pair(
            kv_to_quantize,
            quant_params,
            bits=quant_bits
)

# 步骤5：存储量化结果
        quant_kv_cache.append(quantized_kv)

return get_attention_inputs()
```

### 1.3 Skipping the dequantization of K_new

这种方法和上文提到的windows方法有点类似，也是对最细的kv不做量化直接与历史反量化的kv直接使用，这样可以减少当前kv的量化误差，从而一定程度上提升精度（主要原因还是当前token对自身的注意力计算最为重要）。有的工作结合这种方法，对kv进行高效量化，比如2D-Quantization：

● Token维度：不同位置的token值分布不同。

● Channel维度（hidden）：不同通道（特征）的范围差异大。

2D-Quantization使用静态通道平滑+动态token-wise量化：

1) 静态通道平滑

```
输入：KV矩阵 Y ∈ R^(T×C)
步骤1：通道平滑 → Y_smooth = (Y - δ) ⊘ s  （消除通道间差异）
步骤2：token-wise量化 → 对Y_smooth的每一行单独量化
```

原始投影公式：Y = XW + B，引入可学习参数：

● δ ∈ R^(1×C)：通道偏移量

● s ∈ R^(1×C)：通道缩放因子

```
Ȳ = (Y - δ) ⊘ s
```

其中

● 符号⊘:表示逐元素的除法。

● 偏移量δ：对齐每个通道的中心（均值）

● 缩放因子s：调整每个通道的范围（方差）

比如有如下计算细节：

```
通道1：[-100, -50, 0, 50, 100]  范围200
通道2：[-1, -0.5, 0, 0.5, 1]    范围2
通道3：[0, 10, 20, 30, 40]      范围40
# 参数
δ = [0, 0, 20]    # 通道3中心在20
s = [100, 1, 10]  # 缩放因子
# 平滑后
通道1：[-1, -0.5, 0, 0.5, 1]   # (-100-0)/100 = -1
通道2：[-1, -0.5, 0, 0.5, 1]   # (-1-0)/1 = -1
通道3：[-2, -1, 0, 1, 2]       # (0-20)/10 = -2
```

现在所有通道都在相似范围内，就可以用统一的量化参数。

2) 动态 token-wise 细粒度量化

```
对于每个token的向量Ȳ_t ∈ R^C：
1. 计算均值：m =mean(Ȳ_t)
2. 中心化：Ȳ_t'= Ȳ_t - m
3. 计算最大绝对值：max_abs =max(|Ȳ_t'|)
4. 计算缩放因子：n = max_abs /(2^{N-1})
5. 量化：Q_t =clamp(round(Ȳ_t'/ n),-2^{N-1},2^{N-1}-1)
```

我们可以将2D-Quantization 与不量化当前kv结合使用：

```
1. 历史KV Cache（token 1到t-1）：
- 已用2D-Quantization量化存储
- 每个token（或每组）存储：量化值 + m + n

2. 当前token（第t个）：
- 计算K_t, V_t（FP16全精度）
- 不量化，直接用于注意力计算

3. 注意力计算前：
- 反量化历史KV：对每个token，Q_t × n + m → FP16
- 拼接：[历史KV_FP16, (K_t_FP16, V_t_FP16)]

4. 计算注意力

5. 量化存储当前KV：
- 应用2D-Quantization到K_t, V_t
- 计算m_t, n_t，量化到4-bit
- 存储到cache
```

### 1.4 优化离群值

离群值指的是在KV中某些特定token的激活值显著大于其他token的值。这些离群值在量化过程中会导致精度损失，传统的均匀量化会为了覆盖极端值而扩大范围，从而导致大部分正常值被量化过粗，丢失信息。比如如下数据：

```
[-0.2, 0.1, 0.3, -0.1, 0.4, 0.05, 8.7, 0.2, -0.3, 0.15]
```

这里8.7就是一个明显的离群值。如果我们用 4-bit 量化（16个量化级别）来量化这个向量，为了覆盖-0.3到8.7的范围，每个量化区间宽度会很大，导致大部分正常值（在-0.3到0.4之间）的表示非常粗糙。 现在有几种流行的解决方法：

1) 离群值分离存储

将离群值单独用高精度（比如fp16）存储，其余值用低精度（如int4）存储。比如具体实现流程：

● 通过统计数据分布，确定离群值阈值。

● 将超过阈值的值视为离群值，保留为高精度。其余值进行低bit量化。

● 在计算时，将离群值与量化值都提升至高精度进行注意力计算。

2) 离群值抑制

利用某种方法来减少离群值幅度，使其不破坏整体量化范围。比如：

● 将超过阈值的值截断到阈值。

● 对数值进行对数缩放，压缩动态范围（前面文章提过）

3) 混合精度量化

前文提过对不同网络位置的参数（比如利用Hessian感知离群值）进行量化。
