原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660673&idx=1&sn=ea0c1067c5b2b3e00cb5a668618e4b78&chksm=87cc9a22b0bb1334ffa9d194b5fc2f8b36a452876ab40f6668eb2a443a34d05ac9a0dee62cca

# 小白LLM入门实战-从0训练掼蛋大模型6：Embedding 与输入表示

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-10 17:31

![封面图](小白LLM入门实战-从0训练掼蛋大模型6：Embedding_与输入表示_img_01.jpg)


> 对应代码：`004-danlm_model.py` 中的 `token_emb`、`to_relative`、`hand_mlp` 输入。本篇讲三路输入如何变成向量。

## 1. 三路输入，三种编码

| 输入 | 原始形态 | 编码方式 | 进入网络后 |
| --- | --- | --- | --- |
| 出牌流水 | token 序列 (B,T) | 查表 Embedding | (B,T,128) |
| 手牌 | 54 维计数 | 直接作为特征 | 与动作拼接 |
| 候选动作 | 80 维 multi-hot | 直接作为特征 | (B,N,134) → MLP |

为什么手牌和动作不做 Embedding？它们是定长、低维、语义明确的计数向量，直接喂 MLP 最省事；序列是变长、离散的，才需要查表。

## 2. Token Embedding


```
self.token_emb = nn.Embedding(91, 128, padding_idx=0)
```

就是一张 91 × 128 的表，共 11,648 个参数。token_ids=[71, 1] 查出两行，得到 (1, 2, 128)。

两个细节：

PAD 必须是零向量。padding_idx=0 让第 0 行不参与梯度更新；初始化时也显式置零：


```
@staticmethod
def _init(m):
    if isinstance(m, nn.Embedding):
        nn.init.normal_(m.weight, std=0.02)
        with torch.no_grad():
            m.weight[0].zero_()
 
# PAD 保持零
```

第 7 篇会看到，这是"不需要 padding mask"的前提之一。

小初始化。std=0.02 是 GPT 系惯例，配合 RMSNorm，前期训练稳定。

## 3. 位置信息不走 Embedding

传统做法是再加一张位置表 pos_emb[T, d]。我们不用，改用 RoPE（第 7 篇），在 attention 里旋转 Q/K。好处：

- 不占参数；
- 天然编码相对位置——"上一手是谁出的"比"这是第 137 个 token"更有意义；
- 序列长度从 2 到 550 变化很大，相对位置泛化更好。

## 4. 座位相对化：最容易漏掉的一步

序列里写的是绝对座位 ～。但对决策者来说，有意义的是"我、下家、对家、上家"。embedding 之前做一次改写：


```
@staticmethod
def to_relative(token_ids, self_abs):
    ”””绝对座位 token(1..4) → 相对：1=Self 2=Right 3=Team 4=Left”””
    mask = (token_ids >= 1) & (token_ids < 5)
    rel = (token_ids - 1 - self_abs.unsqueeze(1)) % 4 + 1
    return torch.where(mask, rel, token_ids)
```

例：P1 决策（self_abs=1）：


```
绝对:          =  [1, 2, 3, 4]
相对:  上家 自己 下家 对家      =  [4, 1, 2, 3]
```

P2 决策时，同一串 [1,2,3,4] 会变成 [3,4,1,2]。

为什么必须做：

1. 参数共享。四个座位用同一个模型自博弈。不相对化，模型得为每个座位分别学"谁是我队友"。
2. 数据效率翻 4 倍。P0 的经验能直接迁移到 P3。
3. 出牌顺序有意义。"下家"永远是我出完后第一个响应的人，压不压他是策略核心。

注意：只改写座位 token（1～4），牌、牌型、点数 token 不动。末尾  改写后总是 1。

## 5. 手牌：54 维计数，不是 one-hot


```
hand = [1,0,1,1,0,0,1,0,0,2,0,1, ...]
 
# 两副牌，同一张最多 2
```

两点注意：

- 值域是 {0,1,2}，别当 bool 处理。
- 用 float 输入，让 MLP 自己学"有一对"和"有一张"的差别。

## 6. 动作：80 维 multi-hot


```
[0:54]   具体牌计数（可多张）
[54:65]  牌型 one-hot（11 种）
[65:80]  主牌点数 one-hot（15 种：13 点数 + 小王 + 大王）
```

例：连对 334455：


```
v = encode_action([H3, S3, H4, S4, H5, S5], ”tube”)
nonzero = [1, 2, 3, 14, 15, 16, 59, 68]
#          H3 H4 H5 S3 S4 S5  │   └ 65+3 = 主牌点数 5
#                             └ 54+5 = 牌型 tube
```

和 token 序列里  <5> H3 S3 … 是同一份信息的两种形态：序列里给"历史"，动作向量给"候选"。两边的牌型枚举、主牌点数定义必须完全一致，否则模型会读到自相矛盾的输入。

## 7. 手牌和动作怎么合在一起

每个候选动作都要和手牌拼接，用广播：


```
def head_forward(self, ctx, hand, action):
 
# hand [B,54], action [B,N,80]
    N = action.size(1)
    hb = hand.unsqueeze(1).expand(-1, N, -1)
 
# [B,N,54]，不复制内存
    hv = self.hand_mlp(torch.cat([hb, action], dim=-1))
 
# [B,N,134] → [B,N,128]
    ...
```

为什么手牌和动作放一起编码，而不是手牌单独编码？因为"出了这手之后我还剩什么"才是关键。hand + action 让 MLP 能直接算出"打完后的手型"，例如拆不拆炸弹。

## 8. 形状速查


```
token_ids  (B,T)       ──to_relative──►  (B,T)  ──token_emb──►  (B,T,128)
hand       (B,54)      ──expand──►       (B,N,54) ┐
action     (B,N,80)                             ├─cat─► (B,N,134) ──hand_mlp──► (B,N,128)
```

## 9. 本篇小结

- 序列查表（91×128），手牌与动作直接作为特征。
- PAD 零向量、小初始化。
- 位置用 RoPE，不用位置表。
- 座位相对化是参数共享的前提；示例：`self_abs=1` 时 `[1,2,3,4] → [4,1,2,3]`。
- 动作 80 维与序列 token 共用同一套牌型/点数定义。

下一篇：序列向量如何在 Attention 里交互。

---

---

## 附录：本篇代码

> 依赖：`torch>=2.2`、`numpy`；第 10 篇的 Web 服务另需 `fastapi`、`uvicorn`、`pydantic`。所有 `00x-*.py` 需放在同一目录，彼此按文件名加载。

### 004-danlm_model.py（节选：3. 网络）

节选自 004-danlm_model.py 第 278～360 行（token_emb、_init、to_relative、encode、head_forward），为源码原文。完整文件见第 08 篇附录。


```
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
```