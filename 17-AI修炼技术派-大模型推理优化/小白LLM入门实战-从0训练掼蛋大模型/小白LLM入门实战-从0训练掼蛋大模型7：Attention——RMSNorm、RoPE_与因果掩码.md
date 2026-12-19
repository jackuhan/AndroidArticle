原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660737&idx=1&sn=fe5892a1d5e741a1f1e9428aebeced10&chksm=87cc99e2b0bb10f4775c5cf2873bdaed8e2748795e92f37f5d73ebb843e5d2912a4f59f6c449

# 小白LLM入门实战-从0训练掼蛋大模型7：Attention——RMSNorm、RoPE 与因果掩码

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-11 14:44

![封面图](小白LLM入门实战-从0训练掼蛋大模型7：Attention——RMSNorm、RoPE_与因果掩码_img_01.jpg)


> 对应代码：`004-danlm_model.py` 中的 `RMSNorm`、`_rope`、`Attention`。本篇从零写一个现代 attention 层，并用实验验证每个性质。

## 1. 一层 Attention 的完整流程


```
x [B,T,128]
 ├─ q_proj → [B,T,3×64]  → view [B,3,T,64]  ┐
 ├─ k_proj → [B,T,3×64]  → view [B,3,T,64]  ├─(可选 QK-norm)→ RoPE
 └─ v_proj → [B,T,3×128] → view [B,3,T,128] ┘
          SDPA(q, k, v, is_causal=True) → [B,3,T,128]
          → reshape [B,T,384] → out_proj → [B,T,128]
```

v1 的超参：3 个头，qk_dim=64，v_dim=128。注意v 的维度比 q/k 大：q/k 只决定"看谁"，用 64 维够了；v 承载"看到的内容"，给宽一点。一层 attention 参数 147,456 个。

## 2. RMSNorm

比 LayerNorm 少了减均值和偏置，只按均方根缩放：


```
class RMSNorm(nn.Module):
    def __init__(self, d, eps=1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(d))
    def forward(self, x):
        return x * torch.rsqrt(x.pow(2).mean(-1, keepdim=True) + self.eps) * self.weight
```

还有一个对我们很关键的性质：零向量进、零向量出。PAD 的 embedding 是 0，过 RMSNorm 和无 bias 的线性层仍是 0（第 4 节用到）。

## 3. 投影：全部无 bias


```
self.q_proj   = nn.Linear(128, 3*64,  bias=False)
self.k_proj   = nn.Linear(128, 3*64,  bias=False)
self.v_proj   = nn.Linear(128, 3*128, bias=False)
self.out_proj = nn.Linear(3*128, 128, bias=False)
```

无 bias 是现代 LLM 的惯例，也保证了"零进零出"。

想省显存可以用 GQA：n_kv_heads < n_heads，多个 q 头共享一组 k/v：


```
if Hk != H:
    rep = H // Hk
    k = k.repeat_interleave(rep, dim=1)
    v = v.repeat_interleave(rep, dim=1)
```

v1 用的是 3/3（即普通多头），代码保留了这个开关。

## 4. RoPE：把位置"转"进 Q 和 K

思路：把每个头的向量两两配对，按位置 m 旋转角度 m·θ_i。旋转后的点积只依赖位置差。


```
def _rope(x, theta=1e4):
 
# x [B,H,T,D]
    B, H, T, D = x.shape
    half = D // 2
    inv = 1.0 / (theta ** (torch.arange(0, half) / half))
 
# 每对维度一个频率
    ang = torch.einsum(”t,d->td”, torch.arange(T), inv)
 
# [T, half]
    cos, sin = ang.cos(), ang.sin()
    x1, x2 = x[..., :half], x[..., half:]
    rot = torch.cat([-x2, x1], dim=-1)
    return x * torch.cat([cos, cos], -1) + rot * torch.cat([sin, sin], -1)
```

实验：把同一对 q、k 放在不同位置，算点积：


```
q@ 3 · k@ 1 (距离2) = -11.2493
q@10 · k@ 8 (距离2) = -11.2493
q@17 · k@15 (距离2) = -11.2493
q@ 5 · k@ 1 (距离4) =  -7.3284
```

距离相同，点积完全相同。对掼蛋来说，"上一手""上一圈"这种相对关系比绝对下标重要得多，RoPE 天然契合。

## 5. 因果掩码

位置 t 只能看 ≤ t 的 token。不然训练时模型能偷看未来的出牌，loss 很好看，上线直接崩。


```
out = F.scaled_dot_product_attention(q, k, v, is_causal=True)
```

is_causal=True 让 PyTorch 内部生成下三角掩码，还能走 FlashAttention 等快路径。

实验：把第 20 位之后的 token 全改掉，看隐状态：


```
前 20 位隐状态最大差 0.0        ← 完全不受未来影响
第 25 位差          2.43       ← 后面的位置当然变了
```

## 6. 右填充不需要 padding mask

batch 里序列长短不一，短的右边补 0。通常要再加一个 padding mask。我们不需要，原因是三件事叠加：

1. 填充在右边；
2. 因果掩码保证真实 token（左边）永远看不到右边；
3. 我们只取最后一个真实 token 的隐状态（第 8 篇），填充位置的输出根本不用。

实验：同一条 30 token 的序列，补 0 个和补 50 个 PAD：


```
pad 0 个 vs 50 个: Q 最大差 0.0
```

好处：省掉 mask 构造，还能保持 is_causal=True 的快路径（显式传 mask 会让很多后端退回慢实现）。

注意这个结论只对右填充成立。左填充必须加 mask。

## 7. QK-Norm（官方 DanLM 的做法）

官方 ckpt 里每层多了 q_norm、k_norm 两个 64 维权重：在投影后、RoPE 前，对每个头的 q、k 各做一次 RMSNorm。


```
if self.use_qk_norm:
    q, k = self.q_norm(q), self.k_norm(k)
q, k = _rope(q, theta), _rope(k, theta)
```

作用是限制注意力 logits 的尺度，防止训练中某个头的点积爆炸。3 层 × (64+64) =384 个参数——正好是我们的 v1（无 QK-norm）与官方参数量的差。加载官方权重时打开这个开关（第 10 篇）。

位置放错（比如放在 RoPE 之后）数值就会对不上，这是我们用官方网络做数值对拍才确认的。

## 8. 完整代码


```
class Attention(nn.Module):
    def forward(self, x):
        B, T, _ = x.shape
        q = self.q_proj(x).view(B, T, H, qk).transpose(1, 2)
        k = self.k_proj(x).view(B, T, Hk, qk).transpose(1, 2)
        v = self.v_proj(x).view(B, T, Hk, vd).transpose(1, 2)
        if self.use_qk_norm:
            q, k = self.q_norm(q), self.k_norm(k)
        q, k = _rope(q, self.rope_theta), _rope(k, self.rope_theta)
        if Hk != H:
            k = k.repeat_interleave(H // Hk, 1); v = v.repeat_interleave(H // Hk, 1)
        out = F.scaled_dot_product_attention(q, k, v, is_causal=True)
        return self.out_proj(out.transpose(1, 2).reshape(B, T, -1))
```

## 9. 计算量

注意力是 O(T²)。掼蛋一轮最长约 550 token，550² ≈ 30 万，3 个头 3 层，CPU 完全吃得下。实测 v1 在 CPU 上编码 8 条 250 token 的序列约 25ms，是推理的主要开销（第 8 篇有拆分数据）。

## 10. 本篇小结

- RMSNorm + 无 bias 投影：零进零出。
- RoPE：点积只依赖相对位置，实验验证距离相同点积相同。
- `is_causal=True`：未来 token 改动对前缀隐状态影响为 0。
- 右填充 + 因果 + 取最后真实位 → 不需要 padding mask，实测 Q 差值 0.0。
- QK-norm 是官方的稳定性技巧，384 个参数。

下一篇把 attention 堆成 Transformer，并接上 Q 头。

---

---

## 附录：本篇代码

> 依赖：`torch>=2.2`、`numpy`；第 10 篇的 Web 服务另需 `fastapi`、`uvicorn`、`pydantic`。所有 `00x-*.py` 需放在同一目录，彼此按文件名加载。

### 004-danlm_model.py（节选：2. 组件）

节选自 004-danlm_model.py 第 182～277 行（RMSNorm、_rope、Attention、FFN、Block），为源码原文。完整文件见第 08 篇附录。


```
# ---------------------------------------------------------------------------
# 2. 组件
# ---------------------------------------------------------------------------
 
class RMSNorm(nn.Module):
    def __init__(self, d: int, eps: float = 1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(d))
 
    def forward(self, x):
        return x * torch.rsqrt(x.pow(2).mean(-1, keepdim=True) + self.eps) * self.weight
 
def _rope(x: torch.Tensor, theta: float) -> torch.Tensor:
    ”””RoPE：x [B,H,T,D]，D 为偶数”””
    B, H, T, D = x.shape
    half = D // 2
    dev, dt = x.device, x.dtype
    inv = 1.0 / (theta ** (torch.arange(0, half, device=dev, dtype=torch.float32) / half))
    pos = torch.arange(T, device=dev, dtype=torch.float32)
    ang = torch.einsum(”t,d->td”, pos, inv)
 
# [T, half]
    cos, sin = ang.cos().to(dt), ang.sin().to(dt)
    x1, x2 = x[..., :half], x[..., half:]
    rot = torch.cat([-x2, x1], dim=-1)
    cos = cos.unsqueeze(0).unsqueeze(0)
    sin = sin.unsqueeze(0).unsqueeze(0)
    return x * torch.cat([cos, cos], -1) + rot * torch.cat([sin, sin], -1)
 
class Attention(nn.Module):
    def __init__(self, cfg: ModelConfig):
        super().__init__()
        d = cfg.d_model
        self.n_heads, self.n_kv = cfg.n_heads, cfg.n_kv_heads
        self.qk_dim, self.v_dim = cfg.qk_dim, cfg.v_dim
        self.q_proj = nn.Linear(d, cfg.n_heads * cfg.qk_dim, bias=False)
        self.k_proj = nn.Linear(d, cfg.n_kv_heads * cfg.qk_dim, bias=False)
        self.v_proj = nn.Linear(d, cfg.n_kv_heads * cfg.v_dim, bias=False)
        self.out_proj = nn.Linear(cfg.n_kv_heads * cfg.v_dim, d, bias=False)
        self.rope_theta = cfg.rope_theta
        self.scale = cfg.qk_dim ** -0.5
        if cfg.qk_norm:
 
# 官方 DanLM 的 QK-RMSNorm
            self.q_norm = RMSNorm(cfg.qk_dim, cfg.norm_eps)
            self.k_norm = RMSNorm(cfg.qk_dim, cfg.norm_eps)
        self.use_qk_norm = cfg.qk_norm
 
    def forward(self, x):
        B, T, _ = x.shape
        H, Hk, qk, vd = self.n_heads, self.n_kv, self.qk_dim, self.v_dim
        q = self.q_proj(x).view(B, T, H, qk).transpose(1, 2)
        k = self.k_proj(x).view(B, T, Hk, qk).transpose(1, 2)
        v = self.v_proj(x).view(B, T, Hk, vd).transpose(1, 2)
        if self.use_qk_norm:
            q, k = self.q_norm(q), self.k_norm(k)
        q, k = _rope(q, self.rope_theta), _rope(k, self.rope_theta)
        if Hk != H:
 
# GQA：复制 kv 头
            rep = H // Hk
            k = k.repeat_interleave(rep, dim=1)
            v = v.repeat_interleave(rep, dim=1)
        out = F.scaled_dot_product_attention(q, k, v, is_causal=True)
        return self.out_proj(out.transpose(1, 2).reshape(B, T, -1))
 
class FFN(nn.Module):
    ”””SwiGLU”””
    def __init__(self, cfg: ModelConfig):
        super().__init__()
        self.gate = nn.Linear(cfg.d_model, cfg.ffn_dim, bias=False)
        self.up = nn.Linear(cfg.d_model, cfg.ffn_dim, bias=False)
        self.down = nn.Linear(cfg.ffn_dim, cfg.d_model, bias=False)
 
    def forward(self, x):
        return self.down(F.silu(self.gate(x)) * self.up(x))
 
class Block(nn.Module):
    def __init__(self, cfg: ModelConfig):
        super().__init__()
        self.attn_norm = RMSNorm(cfg.d_model, cfg.norm_eps)
        self.ffn_norm = RMSNorm(cfg.d_model, cfg.norm_eps)
        self.attn = Attention(cfg)
        self.ffn = FFN(cfg)
 
    def forward(self, x):
        x = x + self.attn(self.attn_norm(x))
        return x + self.ffn(self.ffn_norm(x))
 
def _mlp(dims: list[int]) -> nn.Sequential:
    layers = []
    for a, b in zip(dims, dims[1:]):
        layers += [nn.Linear(a, b), nn.SiLU()]
    return nn.Sequential(*layers[:-1])
```