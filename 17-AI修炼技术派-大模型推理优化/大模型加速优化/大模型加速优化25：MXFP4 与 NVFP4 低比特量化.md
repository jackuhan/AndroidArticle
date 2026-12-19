原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660753&idx=1&sn=9c2fa316d3108b63bd8b959228898d87&chksm=87cc99f2b0bb10e472150ca9b8af60082799ac69b62d950750eac7ca82279a0413af32e50ce2

# 大模型加速优化25：MXFP4 与 NVFP4 低比特量化

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-14 09:00

![封面图](大模型加速优化25：MXFP4_与_NVFP4_低比特量化_img_04.jpg)


Openai的两个开源 LLM 模型 gpt-oss-120b 与 gpt-oss-20b，重新开始拥抱开源。发布当天，这两个模型便很快攀升至 HugggingFace 热搜榜的前三位（在我写这篇文章时，kimi 已经被挤到了第三）

![图1](大模型加速优化25：MXFP4_与_NVFP4_低比特量化_img_01.jpg)

gpt-oss 发布当天 HF 热搜

该模型的一大特色，是对MOE做了 4 bit 量化，采用的数据类型是 MXFP4。就像 DeepSeek-V3/R1 借助 FP8 量化把 FP8 这个数据类型带火了一样，估计也会有不少大厂因为 gpt-oss 的发布而着手尝试、推出 MXFP4 的模型。别的不提，4 bit 量化的压缩效果实在太过出色。120b 的版本，模型大小仅有 60.8 GB，能够放进 80G 显存。20b 的版本只有 12.8 GB，可以放入16 G 显存或主存（[oai_gpt-oss_model_card.pdf](file:///C:/Users/weiwenxi/OneDrive%20-%20Intel%20Corporation/Documents/oai_gpt-oss_model_card.pdf)）。

## MXFP4 数据类型

MXFP4 属于一系列 MX 数据类型中的一种，而 MX 即 micro scaling 的缩写。2023年，业内若干软硬件大厂联合发布了这篇技术报告：ocp-microscaling-formats-mx-v1-0-spec-final-pdf，相当于确立了这些数据类型的标准。

MX 意味着这些数据类型需要分组进行缩放。说得通俗些，它们都是用来做量化的数据类型，量化的粒度为 per group。

MXFP4 被定义为 4 bit 浮点类型，其中1个符号位(S)，2个指数位(E)，1个尾数位(M)，即 E2M1。它的数值范围为 [-6, 6]，无法表示 inf 和 NaN。Group size 为 32，也就是每32个数共用一个 scale。Scale 用 8 bit 存储，8位全是指数位，即 E8M0，范围为 [2^-127, 2^127]。下表列出了 MXFP4 所能表示的数值（不考虑 scale）。

| Binary encoding | Value |
| --- | --- |
| 0000 | +0.0 |
| 0001 | 0.5 |
| 0010 | 1.0 |
| 0011 | 1.5 |
| 0100 | 2.0 |
| 0101 | 3.0 |
| 0110 | 4.0 |
| 0111 | 6.0 |
| 1000 | -0.0 |
| 1001 | -0.5 |
| 1010 | -1.0 |
| 1011 | -1.5 |
| 1100 | -2.0 |
| 1101 | -3.0 |
| 1110 | -4.0 |
| 1111 | -6.0 |

按照 openai 的报告，他们是在 post training 的时候将 MOE 压缩为 MXFP4 的。其余部分（如 attention）则依旧保持 BF16。

在 Gpt-oss 于 HF 上的 checkpoint 里，MXFP4 的数据一律用 uint8 储存（两个数压缩到一个 uint8），与之对应的 scale 同样用 uint8 储存。

![图2](大模型加速优化25：MXFP4_与_NVFP4_低比特量化_img_02.jpg)

gpt-oss-20b checkpoints

## NVFP4 数据类型

顾名思义，这是英伟达推出的 FP4 方案（Introducing NVFP4 for Efficient and Accurate Low-Precision Inference | NVIDIA Technical Blog）。NVFP4 与 MXFP4 的 binary encoding 完全一致（也就是上面那张表）。

英伟达官方给出的对比如下：

| Feature | FP4 (E2M1) | MXFP4 | NVFP4 |
| --- | --- | --- | --- |
| Format Structure | 4 bits (1 sign, 2 exponent, 1 mantissa) plus software scaling factor | 4 bits (1 sign, 2 exponent, 1 mantissa) plus 1 shared power-of-two scale per 32 value block | 4 bits (1 sign, 2 exponent, 1 mantissa) plus 1 shared FP8 scale per 16 value block |
| Accelerated Hardware Scaling | No | Yes | Yes |
| Memory | ~25% of FP16 |  |  |
| Accuracy | Risk of noticeable accuracy drop compared to FP8 | Risk of noticeable accuracy drop compared to FP8 | Lower risk of noticeable accuracy drop particularly for larger models |

英伟达称 NVFP4 方案相较 MXFP4 精度更优，主要原因在于

1. MXFP4 的 scale 偏粗（只能取2的幂），而 NVFP4 的 scale 以 FP8_E4M3 表示，粒度更细。
2. 由于 FP8 本身的取值范围较小（±448）而且表示的数值也比较粗（稀疏），为了能表达更大和更精细的 scale 范围，NVFP4 还需要额外一个 per tensor 的 scale（FP32）。换言之，NVFP4 需要两层 scale，分别是 per group scale (FP8) 和 per tensor scale (FP32)。
3. NVFP4 的 group size 为 16，粒度更细，而 MXFP4 是 32。

![图3](大模型加速优化25：MXFP4_与_NVFP4_低比特量化_img_03.jpg)

NVFP4 two-level scaling per-block and per-tensor precision structure

总结起来，两者的区别主要体现在以下几个方面：

| Difference | Group size | Scale dtype | Additional per tensor scale |
| --- | --- | --- | --- |
| MXFP4 | 32 | 8 bit E8M0 | No |
| NVFP4 | 16 | FP8 E4M3 | Yes |

## 计算方式

最新的英伟达 B 系列显卡支持直接用 NVFP4 计算，也就是在推理时，把 activation 从 16 bit 动态量化到 NVFP4，再与同为 NVFP4 的 weight 进行 GEMM 计算，之后用 16 bit 输出。由于 MXFP4 和 NVFP4 的编码一致，只是 scale 和 group size 不同，提前把 scale 做好转换即可，因此 MXFP4 也可直接计算。

对于不支持 MXFP4/NVFP4 直接计算的平台，可以采用 weight only quantization, WOQ，在推理时由 runtime 把 weight 反量化为 16 bit 进行计算，即 A16W4。另一种思路是用 int8/fp8 进行计算，也就是把 activation 动态量化成 int8/fp8，并把 weight 反量化成 int8/fp8，用 16 bit 输出，即 DA8W4。好处是 8 bit 计算比 16 bit 计算快，不过增加了动态量化 activation 以及反量化 weight 的开销，需要根据实际情况进行权衡。
