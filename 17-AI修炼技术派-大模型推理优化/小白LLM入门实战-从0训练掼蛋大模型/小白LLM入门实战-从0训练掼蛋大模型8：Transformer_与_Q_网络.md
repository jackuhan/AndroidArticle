原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660738&idx=1&sn=1ab9260c9bad7f3cdba91309af78c604&chksm=87cc99e1b0bb10f71d226f917f7719b677abf10024b88b1b3fe00a6924e9ebc80b852be37e24

# 小白LLM入门实战-从0训练掼蛋大模型8：Transformer 与 Q 网络

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-11 15:50

![封面图](小白LLM入门实战-从0训练掼蛋大模型8：Transformer_与_Q_网络_img_01.jpg)


> 对应代码：`004-danlm_model.py` 的 `FFN`、`Block`、`DanLM`。本篇把 attention 堆成网络，接上 Q 头和 NTP 头，并逐项数清 393 万参数花在哪。

## 1. SwiGLU 前馈


```
class FFN(nn.Module):
    def __init__(self, cfg):
        super().__init__()
        self.gate = nn.Linear(128, 384, bias=False)
        self.up   = nn.Linear(128, 384, bias=False)
        self.down = nn.Linear(384, 128, bias=False)
    def forward(self, x):
        return self.down(F.silu(self.gate(x)) * self.up(x))
```

比普通 Linear-ReLU-Linear 多一个门控分支：silu(gate(x)) 决定每个隐藏单元"开多大"，up(x) 提供内容。参数 3×128×384 = 147,456，和 attention 一样多。

## 2. Block：Pre-Norm 残差


```
class Block(nn.Module):
    def forward(self, x):
        x = x + self.attn(self.attn_norm(x))
        return x + self.ffn(self.ffn_norm(x))
```

Norm 放在子层之前（Pre-Norm），残差主干上不做归一化，深层训练更稳。一个 Block = 295,168 参数，堆 3 层。

## 3. 序列编码：只取最后一个位置


```
def encode(self, token_ids, seq_lens=None, self_abs=None, return_hidden=False):
    if self_abs is not None:
        token_ids = self.to_relative(token_ids, self_abs)
 
# 第 6 篇
    h = self.token_emb(token_ids)
    for blk in self.blocks:
        h = blk(h)
    h = self.final_norm(h)
    idx = (seq_lens - 1).clamp(min=0)
 
# 最后一个真实 token
    ctx = h[torch.arange(h.size(0)), idx]
 
# [B,128]
    return (ctx, h) if return_hidden else ctx
```

最后一个真实 token 是 （第 4 篇）。因果注意力下它能看到全部历史，所以它的隐状态就是"轮到我时的局面摘要"。不用 mean pooling，也不用 [CLS]。

## 4. Q 头：给每个候选动作打分


```
def head_forward(self, ctx, hand, action):
 
# ctx [B,128] hand [B,54] action [B,N,80]
    N = action.size(1)
    hb = hand.unsqueeze(1).expand(-1, N, -1)
    hv = self.hand_mlp(torch.cat([hb, action], -1))
 
# [B,N,128]
    z  = torch.cat([ctx.unsqueeze(1).expand(-1, N, -1), hv], -1)
 
# [B,N,256]
    return self.q_head(z).squeeze(-1)
 
# [B,N]
```

两个 MLP（SiLU 激活）：


```
hand_mlp : 134 → 512 → 512 → 512 → 128
q_head   : 256 → 1024 → 1024 → 1024 → 1
```

一次 forward 给 N 个动作打分。例：


```
q = net.q_values(token_ids=(1,250), hand=(1,54), action=(1,240,80),
                 seq_lens=(1,), self_abs=(1,))
q.shape
 
# (1, 240)
```

序列只编码一次，N 个动作共享 ctx。还可以拆开调用：先 encode 得到 ctx，再对不同动作集调 q_values_from_context。

## 5. 参数都花在哪了

| 模块 | 参数 | 占比 |
| --- | --- | --- |
| token_emb | 11,648 | 0.3% |
| 3 × Block | 885,504 | 22.5% |
| final_norm | 128 | — |
| hand_mlp | 660,096 | 16.8% |
| q_head | 2,363,393 | 60.1% |
| ntp_head | 11,648 | 0.3% |
| 合计 | 3,932,417 |  |

一个反直觉的事实：Transformer 只占 22%，60% 的参数在 Q 头。原因是 Q 头要对每个候选动作做精细的价值判断（拆不拆炸弹、压不压队友），而序列编码只需提炼一个 128 维摘要。

但参数多不等于算得慢。实测（CPU，B=8，T=250）：


```
N=  8: encode 25.0ms  head  1.6ms   head 占 6%
N= 64: encode 25.7ms  head  4.5ms   head 占 15%
N=240: encode 25.5ms  head 10.4ms   head 占 29%
```

Q 头参数虽多，但每个动作只是几次 [1024×1024] 矩阵乘；序列编码要对 250 个位置做 attention 和 FFN，计算量反而更大。推理大头在 encode，这也是"序列只编码一次、N 个动作共享 ctx"这个设计的价值所在——如果每个动作都重新编码一次序列，开局 240 个动作就要慢 240 倍。

## 6. NTP 头与一个关键取舍


```
self.ntp_head = nn.Linear(128, 91, bias=False)
if cfg.tie_ntp:
    self.ntp_head.weight = self.token_emb.weight
 
# 与输入 embedding 共享
```

官方实现是绑定的（省参数，常见做法）。我们实测绑定的后果：


```
绑定:  梯度范数 gn 0.58 → 85    NTP loss 4.34 → 4.36（基本不降）
解绑:  梯度范数 gn 0.33 → 12    NTP loss 4.35 → 3.92（正常下降）
```

原因：NTP 在每个位置都有损失，几百个位置的梯度经由共享的 embedding 灌回整个网络，压过了 DMC 的信号，只能靠 max_grad_norm=1.0 硬裁。所以默认 tie_ntp=False，加载官方权重时再打开。

## 7. 两套配置


```
@classmethod
def danlm_v1(cls): return cls()
 
# d=128, 3 层, 3 头, ffn 384, hand 512×3, q 1024×3
 
@classmethod
def tiny(cls):
    return cls(d_model=64, n_blocks=2, n_heads=2, n_kv_heads=2, qk_dim=32, v_dim=64,
               ffn_dim=128, hand_hidden=128, hand_layers=2, q_hidden=256, q_layers=2)
```

|  | 参数 | 用途 |
| --- | --- | --- |
| v1 | 3,932,417 | 正式训练，对齐官方 |
| tiny | 251,393 | CPU 上分钟级验证链路 |

## 8. 自检：三条性质


```
q  = net.q_values(tok, hand, act, lens, sab)
assert q.shape == (B, N)
 
# 形状
q2 = net.q_values(更多右填充的 tok, hand, act, lens, sab)
assert torch.allclose(q, q2)
 
# 填充无关
rel = DanLM.to_relative([[1,2,3,4,70]], self_abs=[2])
assert rel == [[3,4,1,2,70]]
 
# 相对化
```

输出：


```
danlm_v1: 参数 3,932,417  shape ok / padding 无关性 ok / 相对化 ok
    tiny: 参数   251,393  shape ok / padding 无关性 ok / 相对化 ok
NTP logits shape = (4, 37, 91)
```

## 9. 本篇小结

- Pre-Norm Block = RMSNorm + Attention + RMSNorm + SwiGLU，堆 3 层。
- 取 `` 位置的隐状态作为局面摘要。
- Q 头把"局面摘要 + 手牌 + 候选动作"映射成一个分数；它占 60% 参数，但推理耗时的大头是序列编码。
- NTP 头权重绑定会导致梯度爆炸，默认解绑。

网络就绪。下一篇：让它自己和自己打，训练起来。

---

---

## 附录：本篇代码

> 依赖：`torch>=2.2`、`numpy`；第 10 篇的 Web 服务另需 `fastapi`、`uvicorn`、`pydantic`。所有 `00x-*.py` 需放在同一目录，彼此按文件名加载。

### 004-danlm_model.py

完整源码，共 399 行。运行：python3 004-danlm_model.py

# 自检


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
004-danlm_model.py —— DanLM 网络（PyTorch，CPU/GPU 通用）
 
结构（对齐 DanLM V1 实测）：
    token_ids [B,T] -> token_emb(91,d_model)  -> N × Block -> final RMSNorm
                                                                |
                                            取最后一个非 PAD 位置 -> context [B,d_model]
    hand [B,54] ┐
                ├─ concat -> [B,N,134] -> hand_mlp -> [B,N,128]
    action [B,N,80] ┘                                            |
                    concat(context 广播, hand) = [B,N,256] -> q_head -> Q [B,N]
                                                     |
                                                     └─ ntp_head(weight tied) -> [B,T,V]
 
关键契约（务必与 002/003 保持一致）
-------------------------------
* PAD = 0 且为**右填充**。因果注意力保证真实 token 永远看不到尾部 padding，
  因此**不需要 padding mask**（官方 .so 注释明确如此，可走 Flash 快路径）。
* context = 最后一个非 padding token 的隐状态 —— 对应序列末尾的  查询位。
* 座位 token 在 embedding **之前**做相对化：1=Self 2=Right 3=Team 4=Left。
  这是四个座位共享一份参数、自博弈成立的前提。
* 动作是**网络输入**而非输出，所以 N（合法动作数）可变且不影响网络结构。
 
自检
----
    python3 004-danlm_model.py
”””
 
from __future__ import annotations
 
import os
import sys
from dataclasses import dataclass, asdict, fields
 
import torch
import torch.nn as nn
import torch.nn.functional as F
 
def _load(mod_name: str, filename: str):
    import importlib.util
    here = os.path.dirname(os.path.abspath(__file__))
    spec = importlib.util.spec_from_file_location(mod_name, os.path.join(here, filename))
    mod = importlib.util.module_from_spec(spec)
    sys.modules[mod_name] = mod
    spec.loader.exec_module(mod)
    return mod
 
gt = _load(”guandan_tokenizer”, ”002-guandan_tokenizer.py”)
 
# ---------------------------------------------------------------------------
# 1. 配置
# ---------------------------------------------------------------------------
 
@dataclass
class ModelConfig:
    vocab_size: int = gt.VOCAB_SIZE
 
# 91
    d_model: int = 128
    n_blocks: int = 3
    n_heads: int = 3
 
# q 头数
    n_kv_heads: int = 3
 
# kv 头数（< n_heads 即 GQA）
    qk_dim: int = 64
 
# 每个 q/k 头的维度
    v_dim: int = 128
 
# 每个 v 头的维度
    ffn_dim: int = 384
    max_seq_len: int = 1280
    rope_theta: float = 1e4
    norm_eps: float = 1e-6
 
    hand_dim: int = gt.DIM_CARDS
 
# 54
    action_dim: int = gt.DIM_ACTION
 
# 80
    hand_hidden: int = 512
    hand_layers: int = 3
    q_hidden: int = 1024
    q_layers: int = 3
 
 
 
# NTP 头是否与输入 embedding 权重绑定。
 
 
# 官方实现是绑定的；但实测绑定后 NTP 的梯度会经 embedding 灌回整个网络
 
 
# （长序列上几万个位置累加），梯度范数会比纯 DMC 大两个数量级，需要靠
 
 
# max_grad_norm=1.0 硬裁，且会让 NTP 的更新方向压过 DMC。
 
 
# 解绑后训练更稳、NTP 也能正常下降。默认解绑，可用 tie_ntp=True 复现官方。
    tie_ntp: bool = False
 
 
 
# 官方 DanLM 在 q/k 投影后、RoPE 前，对每个 head 的 qk_dim 做 RMSNorm。
 
 
# 我们自训的模型没有（默认 False，保证老 ckpt 可直接加载）；
 
 
# 加载官方 ckpt 时置 True —— 参数量会正好多 3×(64+64)=384。
    qk_norm: bool = False
 
    @classmethod
    def danlm_v1(cls) -> ”ModelConfig”:
        ”””复刻 DanLM V1（约 3.9M 参数）”””
        return cls()
 
    @classmethod
    def tiny(cls) -> ”ModelConfig”:
        ”””冒烟/CPU 快速迭代用（约 0.2M 参数）”””
        return cls(d_model=64, n_blocks=2, n_heads=2, n_kv_heads=2,
                   qk_dim=32, v_dim=64, ffn_dim=128,
                   hand_hidden=128, hand_layers=2, q_hidden=256, q_layers=2)
 
def config_from_checkpoint(ck: dict, default: ”ModelConfig | None” = None):
    ”””从 ckpt 的 ``cfg`` 字段还原 ModelConfig。
 
    007 保存 ckpt 时会写入 ``asdict(cfg)``。加载权重前必须用它重建网络，
    否则会出现 tiny/v1 混用导致的 size mismatch。字段走白名单过滤，
    以兼容早期版本（缺字段用默认值）以及未来新增字段。
    ”””
    raw = ck.get(”cfg”)
    if not raw:
        return default
    valid = {f.name for f in fields(ModelConfig)}
    return ModelConfig(**{k: v for k, v in raw.items() if k in valid})
 
def detect_ckpt_flavor(ck: dict) -> str:
    ”””识别 ckpt 来源，避免把 DanZero 的 MLP 权重误塞进 Transformer。”””
    if not isinstance(ck, dict):
        return ”unknown”
    sd_ms = ck.get(”model_state_dict”)
    if isinstance(sd_ms, dict) and any(k.startswith(”q_net.”) for k in sd_ms):
        return ”danzero_mlp”
    sd = ck.get(”model”) or sd_ms or {}
    if isinstance(sd, dict) and (
            ”rope_cos” in sd or ”blocks.0.attn.q_norm.weight” in sd):
        return ”official_danlm”
    if isinstance(ck.get(”cfg”), dict) and ”d_model” in ck[”cfg”]:
        return ”ours”
    return ”unknown”
 
def load_official_danlm(path: str, map_location=”cpu”):
    ”””加载 dashidhy/DanLM 官方 ckpt，返回 (model, meta)。
 
    官方权重与 004 网络的差异仅有三处，这里全部抹平：
      * FFN 命名 gate_proj/up_proj/down_proj  →  gate/up/down
      * 多出 rope_cos/rope_sin 缓存（我们是动态计算）→ 丢弃
      * NTP 头与 token_emb 权重绑定，ckpt 里没有单独键 → 补一个别名
    另外官方有 QK-RMSNorm（qk_norm=True），自训模型默认没有。
    ”””
    ck = torch.load(path, map_location=map_location, weights_only=False)
    flavor = detect_ckpt_flavor(ck)
    if flavor == ”danzero_mlp”:
        raise ValueError(
            ”这是 DanZero V1T 的 MLP 权重（q_net.*），不是 DanLM Transformer，”
            ”架构不兼容，无法加载。DanLM 官方 ckpt 在 ckpts/DanLM_v1/。”)
    if flavor != ”official_danlm”:
        raise ValueError(f”不是官方 DanLM ckpt（识别为 {flavor}）：{path}”)
 
    c = ck[”config”]
    cfg = ModelConfig(
        d_model=c[”state_token_dim”], n_blocks=c[”n_attn_blocks”],
        n_heads=c[”n_query_heads”], n_kv_heads=c[”n_kv_heads”],
        qk_dim=c[”qk_dim”], v_dim=c[”v_dim”], ffn_dim=c[”ffn_hidden”],
        max_seq_len=c[”max_seq_len”],
        hand_hidden=c[”hand_hidden_dim”], hand_layers=c[”n_hand_hiddens”],
        q_hidden=c[”q_head_hidden_dim”], q_layers=c[”n_q_head_hiddens”],
        rope_theta=float(c.get(”rope_theta”, 1e4)),
        norm_eps=float(c.get(”norm_eps”, 1e-6)),
        qk_norm=True, tie_ntp=True,
    )
    model = DanLM(cfg)
    sd = {}
    for k, v in ck[”model”].items():
        if k in (”rope_cos”, ”rope_sin”):
            continue
        k = (k.replace(”.ffn.gate_proj.”, ”.ffn.gate.”)
               .replace(”.ffn.up_proj.”, ”.ffn.up.”)
               .replace(”.ffn.down_proj.”, ”.ffn.down.”))
        sd[k] = v
    sd[”ntp_head.weight”] = sd[”token_emb.weight”]
 
# 权重绑定
    model.load_state_dict(sd, strict=True)
    meta = dict(step=ck.get(”train_step_count”), cycles=ck.get(”cycle_count”),
                episodes=ck.get(”episode_count”),
                transitions=ck.get(”total_transitions”), source=”official DanLM v1”)
    return model, meta
 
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
 
# ---------------------------------------------------------------------------
# 3. 网络
# ---------------------------------------------------------------------------
 
class DanLM(nn.Module):
    def __init__(self, cfg: ModelConfig | None = None):
        super().__init__()
        self.cfg = cfg or ModelConfig()
        c = self.cfg
        self.token_emb = nn.Embedding(c.vocab_size, c.d_model, padding_idx=0)
        self.blocks = nn.ModuleList([Block(c) for _ in range(c.n_blocks)])
        self.final_norm = RMSNorm(c.d_model, c.norm_eps)
 
        self.hand_mlp = _mlp([c.hand_dim + c.action_dim] + [c.hand_hidden] * c.hand_layers
                             + [c.d_model])
        self.q_head = _mlp([2 * c.d_model] + [c.q_hidden] * c.q_layers + [1])
 
 
# NTP 头：官方实现与 token_emb 绑定；默认解绑以获得稳定梯度（见 ModelConfig 注释）
        self.ntp_head = nn.Linear(c.d_model, c.vocab_size, bias=False)
        if c.tie_ntp:
            self.ntp_head.weight = self.token_emb.weight
        self.apply(self._init)
 
    @staticmethod
    def _init(m):
        if isinstance(m, nn.Linear):
            nn.init.normal_(m.weight, std=0.02)
            if m.bias is not None:
                nn.init.zeros_(m.bias)
        elif isinstance(m, nn.Embedding):
            nn.init.normal_(m.weight, std=0.02)
            with torch.no_grad():
                m.weight[0].zero_()
 
# PAD 保持零
 
 
 
# -- 座位相对化 --
    @staticmethod
    def to_relative(token_ids: torch.Tensor, self_abs: torch.Tensor) -> torch.Tensor:
        ”””绝对座位 token(1..4) -> 相对：1=Self 2=Right 3=Team 4=Left”””
        mask = (token_ids >= gt.PLAYER_OFFSET) & (token_ids < gt.PLAYER_OFFSET + 4)
        rel = (token_ids - gt.PLAYER_OFFSET - self_abs.unsqueeze(1)) % 4 + gt.PLAYER_OFFSET
        return torch.where(mask, rel, token_ids)
 
 
 
# -- 序列编码 --
    def encode(self, token_ids, seq_lens=None, self_abs=None, return_hidden=False):
        if self_abs is not None:
            token_ids = self.to_relative(token_ids, self_abs)
        h = self.token_emb(token_ids)
        for blk in self.blocks:
            h = blk(h)
        h = self.final_norm(h)
        if seq_lens is None:
            seq_lens = (token_ids != 0).sum(1).clamp(min=1)
 
 
# 最后一个非 padding token = 序列末尾的  查询位
        idx = (seq_lens - 1).clamp(min=0)
        ctx = h[torch.arange(h.size(0), device=h.device), idx]
        return (ctx, h) if return_hidden else ctx
 
 
 
# -- Q 头 --
    def head_forward(self, ctx: torch.Tensor, hand: torch.Tensor, action: torch.Tensor):
        ”””ctx [B,d]  hand [B,54]  action [B,N,80] -> Q [B,N]”””
        N = action.size(1)
        hb = hand.unsqueeze(1).expand(-1, N, -1)
        hv = self.hand_mlp(torch.cat([hb, action], dim=-1))
        z = torch.cat([ctx.unsqueeze(1).expand(-1, N, -1), hv], dim=-1)
        return self.q_head(z).squeeze(-1)
 
    def q_values(self, token_ids, hand, action, seq_lens=None, self_abs=None):
        ctx = self.encode(token_ids, seq_lens, self_abs)
        return self.head_forward(ctx, hand, action)
 
    def q_values_from_context(self, ctx, hand, action):
        return self.head_forward(ctx, hand, action)
 
    def forward(self, token_ids, hand, action, seq_lens=None, self_abs=None,
                return_ntp=False):
        if return_ntp:
            ctx, h = self.encode(token_ids, seq_lens, self_abs, return_hidden=True)
            return self.head_forward(ctx, hand, action), self.ntp_head(h)
        return self.q_values(token_ids, hand, action, seq_lens, self_abs)
 
    def n_params(self) -> int:
        return sum(p.numel() for p in self.parameters())
 
# ---------------------------------------------------------------------------
# 4. 自检
# ---------------------------------------------------------------------------
 
def _selftest():
    torch.manual_seed(0)
    for name, cfg in ((”danlm_v1”, ModelConfig.danlm_v1()), (”tiny”, ModelConfig.tiny())):
        net = DanLM(cfg)
        B, T, N = 4, 37, 12
        tok = torch.randint(1, 90, (B, T))
        tok[:, -6:] = 0
 
# 右填充
        lens = torch.full((B,), T - 6, dtype=torch.long)
        hand = torch.zeros(B, 54); hand[:, :5] = 1
        act = torch.zeros(B, N, 80); act[:, :, 54] = 1
        sab = torch.arange(B) % 4
 
        q = net.q_values(tok, hand, act, lens, sab)
        assert q.shape == (B, N), q.shape
 
 
# PAD 不应影响结果：把填充长度改变后，前 B 行结果不变
        tok2 = torch.cat([tok[:, :T - 6], torch.zeros(B, 6, dtype=torch.long)], dim=1)
        q2 = net.q_values(tok2, hand, act, lens, sab)
        assert torch.allclose(q, q2, atol=1e-6), ”padding 影响了输出”
 
 
 
# 相对化
 
 
# self_abs=2（P2 是自己）：P0=对家(3) P1=上家(4) P2=自己(1) P3=下家(2)
        rel = DanLM.to_relative(torch.tensor([[1, 2, 3, 4, 70]]), torch.tensor([2]))
        assert rel.tolist() == [[3, 4, 1, 2, 70]], rel
        print(f”{name:>9}: 参数 {net.n_params():>9,}  Q[0,:3]={q[0, :3].tolist()}  ”
              f”shape ok / padding 无关性 ok / 相对化 ok”)
 
 
 
# NTP 形状
    net = DanLM(ModelConfig.tiny())
    q, lg = net.forward(tok, hand, act, lens, sab, return_ntp=True)
    assert lg.shape == (B, T, gt.VOCAB_SIZE), lg.shape
    print(f”NTP logits shape = {tuple(lg.shape)}  (logits 覆盖 0..90，训练时对 PAD 位置 mask)”)
 
if __name__ == ”__main__”:
    _selftest()
```