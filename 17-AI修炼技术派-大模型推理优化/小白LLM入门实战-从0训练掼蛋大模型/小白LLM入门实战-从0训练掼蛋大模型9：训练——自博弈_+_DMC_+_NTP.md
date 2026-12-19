原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660739&idx=1&sn=9e889ca689674aebb4bb314e966c929b&chksm=87cc99e0b0bb10f64e0828c7adf9db444234553e396ffcf3db115d5b4261d269579b643d1b56

# 小白LLM入门实战-从0训练掼蛋大模型9：训练——自博弈 + DMC + NTP

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-11 16:56

![封面图](小白LLM入门实战-从0训练掼蛋大模型9：训练——自博弈_+_DMC_+_NTP_img_01.jpg)


> 对应代码：`005-dataset.py`（回放缓冲）、`006-selfplay.py`（自博弈）、`007-train.py`（训练主循环）。本篇把前面所有零件串起来，并给出真实的训练数据和性能踩坑。

## 1. 一个 cycle 做什么


```
① 自博弈采样 4096 条  ── 006：K 局并行，四座位共享模型
② 轮末回填 reward      ── 006：一轮结束才知道名次
③ 写入回放缓冲         ── 005：环形，容量 20 万
④ 训练 32 步           ── 007：长度分桶采样，DMC + 0.02·NTP
⑤ 每 10 cycle 存 ckpt
```

## 2. 回放缓冲与长度分桶

缓冲是固定容量的环形数组；token 序列变长，单独用 list 存 int16：


```
class ReplayBuffer:
    def add(self, token_ids, hand, action, self_abs, reward, level, round_id):
        i = self._pos
        self._tok[i] = np.asarray(token_ids, dtype=np.int16)
 
# 变长
        self._hand[i], self._act[i] = hand, action
 
# 定长 int8
        self._rew[i] = reward
        self._pos = (self._pos + 1) % self.capacity
```

序列长度从 2 到 550，随机凑 batch 会被最长那条拖累。按长度分桶，桶内凑 batch：


```
buckets = (128, 256, 384, 512, 768, 1280)
# 每个 epoch：打乱 → 按长度归桶 → 桶内切 batch → 打乱 batch 顺序
```

实测有效 token 占比：


```
batch_size=32  分桶 0.776   不分桶 0.516
```

省下约三分之一的无效计算。collate 时右填充，action 只有被选中那一个，形状 [B,1,80]。

## 3. 自博弈：一次 forward 服务 K 局

逐局逐步调用模型太慢。SelfPlayRunner 同时开 K 局，每一 tick 把 K 个待决策点拼成一个 batch：


```
def _tick(self):
    reqs = []
    for s in self.slots:
 
# K 局
        obs = s.rnd.get_observation()
        self._sync_tokens(s)
 
# 增量追加新事件的 token
        reqs.append((s, s.rnd.current, obs, self._clip(s.seq)))
    self._forward_and_step(reqs)
 
# 一次 forward，K 局各走一步
```

每局维护增量token 序列，只追加新事件，避免每步 O(T) 重新分词。实测推理次数压缩 8×（8 局并行）。

探索：ε-greedy，但探索时只在 Q 值 Top-10 里随机，ε 按余弦从 0.05 衰减到 0：


```
if rng.random() < eps and n > 1:
    top = torch.topk(q, min(10, n)).indices.tolist()
    idx = top[rng.randrange(len(top))]
else:
    idx = int(torch.argmax(q))
```

开局近千个动作里全空间随机，大概率抽到"拆炸弹出单张"这种荒谬动作，学不到东西。

奖励回填：


```
s.pending.append(dict(token_ids=..., hand=..., action=chosen, self_abs=p, reward=0.0))
...
def _finish_round(self, s):
    rew = s.rnd.rewards
    for t in s.pending:
        t[”reward”] = rew[t[”self_abs”]]
 
# 轮末统一填
```

## 4. 一步训练


```
def train_step(model, batch, opt, ntp_weight=0.02, grad_clip=1.0):
    q, logits = model.forward(tok, hand, act, lens, sab, return_ntp=True)
    dmc = F.mse_loss(q.squeeze(-1), rew)
 
# Q 回归真实回报
 
    m = torch.arange(T - 1).unsqueeze(0) < (lens - 1).unsqueeze(1)
 
# 去掉 PAD
    ntp = F.cross_entropy(logits[:, :-1][m], tok[:, 1:][m])
 
# 预测下一个 token
 
    loss = dmc + ntp_weight * ntp
    opt.zero_grad(); loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), grad_clip)
    opt.step()
```

NTP 数据不用另外准备：x=tok[:-1]、y=tok[1:] 现场切。

## 5. 先冒烟，再正式训练

第一步：离线过拟合。用第 3 篇从日志里得到的 83 条样本：


```
python3 007-train.py --mode offline --npz data/danlm_dataset.npz --config tiny --steps 300 --batch-size 16
```


```
step  32  dmc=4.0024
step 160  dmc=0.0034
step 300  dmc=0.0001          ← 能把 83 条背下来，说明链路通
```

第二步：tiny 在线训练（CPU，约 3 分钟）：


```
python3 007-train.py --config tiny --cycles 10 --sample-per-cycle 2048 \
    --steps-per-cycle 32 --num-games 8 --batch-size 128
```

dmc 从 5.17 降到 3.49，对随机策略胜率 0.49 → 0.60。

第三步：v1 正式训练：


```
python3 007-train.py --config v1 --device mps --num-games 16 \
    --cycles 500 --batch-size 256
```

16000 步、约 205 万 transitions，结果见第 10 篇。

## 6. 踩坑一：NTP 头绑定导致梯度爆炸

第 8 篇讲过：官方把 NTP 头和输入 embedding 绑定。我们最早也这么做，日志里梯度范数一路飙升：


```
step  32  gn=0.58
step 160  gn=41.9
step 320  gn=86.6        ntp 4.34 → 4.36 不降
```

把 --ntp-weight 设为 0，gn 立刻回到 0.42——锁定是 NTP 的问题。解绑后 gn 降到 12，NTP 正常下降。诊断方法值得记住：怀疑哪个损失，就把它的权重置 0 对照。

## 7. 踩坑二：多进程没有提速

直觉是"引擎是纯 Python，慢，上多进程"。先 profile：


```
games=8 : 139 trans/s | forward 占 97%，引擎仅 0.20s
```

97% 时间在模型 forward，引擎只占 3%。实测多进程（每个 worker 一份模型副本）：

| 方案 | 吞吐（v1，trans/s） |
| --- | --- |
| 单进程 CPU，8 局 | 139 |
| 多进程 CPU，W=2/4/8 | 126 / 133 / 140 |
| 主进程集中推理，W=4，MPS | 192 |
| 单进程 MPS，16 局 | 293 |

单进程 10 线程已经吃满这台 Mac 的 CPU，多进程只是重新切分同样的核。多进程（MultiProcessActorRunner）保留在代码里，适用于几十核 Linux + GPU learner 的场景。

另一个反直觉点：并行局数不是越多越好。MPS 上 16 局最优，32/64 局反而降到 184/112——batch 要 pad 到最长序列和最多动作数，局数越多浪费越大。

## 8. 踩坑三：设备选择

v1、batch 256 的每步训练耗时：


```
CPU (10 线程): 1.9～2.2 s/step
MPS          : 0.57 s/step      ← 3.8×
```

500 cycle 的总时长估算：

| 设备 | 每 cycle | 500 cycle |
| --- | --- | --- |
| CPU | 采样 25s + 训练 ~65s | ~13 小时 |
| MPS，16 局 | 采样 ~14s + 训练 ~18s | ~4 小时 |

有 Apple Silicon 就加 --device mps --num-games 16，有 NVIDIA 用 --device cuda。

## 9. 超参对照

| 超参 | 本项目 | 官方 DanLM |
| --- | --- | --- |
| lr / 优化器 | 1e-4 / Adam | 1e-4 / Adam |
| batch | 256 | 8192 |
| ε / 探索 | 0.05 余弦衰减，Top-10 | 0.02 余弦衰减，Top-10 |
| NTP 权重 | 0.02 | 0.02 |
| 梯度裁剪 | 1.0 | 1.0 |
| 并行 | 1 进程 × 16 局 | 15 actor × 8 局 |
| 总数据量 | ~205 万 transitions | 20.2 亿 |

差距主要不在算法，而在数据量：我们是官方的 0.1%。

## 10. 本篇小结

- cycle = 自博弈采样 → 轮末回填 → 缓冲 → 分桶训练。
- K 局并行一次 forward；Top-k 探索；增量 token。
- 先离线过拟合验证链路，再在线训练。
- 三个坑：NTP 绑定致梯度爆炸；瓶颈在 forward 不在引擎，多进程不提速；用 MPS/CUDA。

下一篇：训练出来的模型有多强？怎么和官方 SOTA 对比？怎么做成网页给人玩？

---

---

## 附录：本篇代码

> 依赖：`torch>=2.2`、`numpy`；第 10 篇的 Web 服务另需 `fastapi`、`uvicorn`、`pydantic`。所有 `00x-*.py` 需放在同一目录，彼此按文件名加载。

### 005-dataset.py

完整源码，共 266 行。运行：python3 005-dataset.py

# 自检


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
005-dataset.py —— 经验回放缓冲 / Dataset / 分桶 collate
 
一条 transition 的字段（DMC 口径，只存被选中的那一个动作）：
 
    token_ids  list[int]   变长，值域 0..90，末尾是
    hand       (54,)       手牌计数 0/1/2
    action     (80,)       被选中动作的编码
    self_abs   int         决策座位 0..3
    reward     float       ±1/±2/±3，轮末回填
    level      int         本轮级数（调试/分桶统计用）
    round_id   int         所属轮（采样时用于跨轮打散）
 
两条重要设计
------------
1. **NTP 不需要单独落盘**。x=token_ids[:-1]、y=token_ids[1:] 现场切即可，
   训练时按 seq_lens 把 padding 位置 mask 掉。
2. **序列长度分桶**（DanLM 的 seq_buckets）。掼蛋序列长度从 2 到 400+ 跨两个
   数量级，不分桶的话一个 batch 会被最长那条拖垮。训练时 N（合法动作数）不参与
   batch，因为只算被选中的那个动作 —— 这点与推理不同。
 
自检
----
    python3 005-dataset.py
”””
 
from __future__ import annotations
 
import os
import random
import sys
from typing import Iterable, Sequence
 
import numpy as np
import torch
from torch.utils.data import Dataset, Sampler
 
def _load(mod_name: str, filename: str):
    import importlib.util
    here = os.path.dirname(os.path.abspath(__file__))
    spec = importlib.util.spec_from_file_location(mod_name, os.path.join(here, filename))
    mod = importlib.util.module_from_spec(spec)
    sys.modules[mod_name] = mod
    spec.loader.exec_module(mod)
    return mod
 
gt = _load(”guandan_tokenizer”, ”002-guandan_tokenizer.py”)
 
FIELDS = (”token_ids”, ”hand”, ”action”, ”self_abs”, ”reward”, ”level”, ”round_id”)
 
# ---------------------------------------------------------------------------
# 1. 环形缓冲
# ---------------------------------------------------------------------------
 
class ReplayBuffer:
    ”””固定容量的环形缓冲。token_ids 变长，用 list 存 int16 数组。”””
 
    def __init__(self, capacity: int = 200_000):
        self.capacity = int(capacity)
        self._tok: list[np.ndarray] = []
        self._hand = np.zeros((self.capacity, gt.DIM_CARDS), dtype=np.int8)
        self._act = np.zeros((self.capacity, gt.DIM_ACTION), dtype=np.int8)
        self._sab = np.zeros(self.capacity, dtype=np.int8)
        self._rew = np.zeros(self.capacity, dtype=np.float32)
        self._lvl = np.zeros(self.capacity, dtype=np.int8)
        self._rid = np.zeros(self.capacity, dtype=np.int32)
        self._pos = 0
        self._size = 0
        self.total_added = 0
 
    def __len__(self) -> int:
        return self._size
 
    @property
    def n_transitions_seen(self) -> int:
        return self.total_added
 
    def add(self, token_ids, hand, action, self_abs, reward, level=2, round_id=0):
        i = self._pos
        if self._size < self.capacity:
            self._tok.append(np.asarray(token_ids, dtype=np.int16))
            self._size += 1
        else:
            self._tok[i] = np.asarray(token_ids, dtype=np.int16)
        self._hand[i] = np.asarray(hand, dtype=np.int8)
        self._act[i] = np.asarray(action, dtype=np.int8)
        self._sab[i] = int(self_abs)
        self._rew[i] = float(reward)
        self._lvl[i] = int(level)
        self._rid[i] = int(round_id)
        self._pos = (self._pos + 1) % self.capacity
        self.total_added += 1
 
    def add_many(self, samples: Iterable[dict]):
        for s in samples:
            self.add(s[”token_ids”], s[”hand”], s[”action”], s[”self_abs”],
                     s[”reward”], s.get(”level”, 2), s.get(”round_id”, 0))
 
    def get(self, i: int) -> dict:
        i = int(i)
        return dict(token_ids=self._tok[i], hand=self._hand[i], action=self._act[i],
                    self_abs=int(self._sab[i]), reward=float(self._rew[i]),
                    level=int(self._lvl[i]), round_id=int(self._rid[i]))
 
    def lengths(self) -> np.ndarray:
        return np.fromiter((len(t) for t in self._tok), dtype=np.int32, count=self._size)
 
    def reward_stats(self) -> dict:
        r = self._rew[:self._size]
        return dict(n=int(self._size), mean=float(r.mean()),
                    values=sorted(set(np.round(r, 3).tolist())))
 
    def memory_mb(self) -> float:
        toks = sum(t.nbytes for t in self._tok)
        fixed = (self._hand.nbytes + self._act.nbytes + self._sab.nbytes
                 + self._rew.nbytes + self._lvl.nbytes + self._rid.nbytes)
        return (toks + fixed) / 1024 ** 2
 
    @classmethod
    def from_npz(cls, path: str, capacity: int | None = None) -> ”ReplayBuffer”:
        ”””加载 001 产出的 npz（离线冒烟训练用）”””
        d = np.load(path)
        n = int(d[”token_ids”].shape[0])
        buf = cls(capacity or max(n, 1024))
        lens = d[”seq_lens”]
        for i in range(n):
            buf.add(d[”token_ids”][i][:lens[i]], d[”hand”][i], d[”action”][i],
                    d[”self_abs”][i], d[”reward”][i],
                    d[”level”][i] if ”level” in d else 2,
                    d[”round_id”][i] if ”round_id” in d else 0)
        return buf
 
# ---------------------------------------------------------------------------
# 2. Dataset
# ---------------------------------------------------------------------------
 
class DMCDataset(Dataset):
    def __init__(self, buffer: ReplayBuffer):
        self.buf = buffer
 
    def __len__(self):
        return len(self.buf)
 
    def __getitem__(self, i):
        return self.buf.get(i)
 
def collate(batch: Sequence[dict]) -> dict:
    ”””右填充对齐。返回训练所需的全部张量。”””
    B = len(batch)
    T = max(len(b[”token_ids”]) for b in batch)
    tok = torch.zeros(B, T, dtype=torch.long)
    for i, b in enumerate(batch):
        t = torch.as_tensor(np.asarray(b[”token_ids”]), dtype=torch.long)
        tok[i, :t.numel()] = t
    return dict(
        token_ids=tok,
        seq_lens=torch.tensor([len(b[”token_ids”]) for b in batch], dtype=torch.long),
        hand=torch.tensor(np.stack([np.asarray(b[”hand”]) for b in batch]), dtype=torch.float32),
        action=torch.tensor(np.stack([np.asarray(b[”action”]) for b in batch]),
                            dtype=torch.float32).unsqueeze(1),
 
# [B,1,80]
        self_abs=torch.tensor([b[”self_abs”] for b in batch], dtype=torch.long),
        reward=torch.tensor([b[”reward”] for b in batch], dtype=torch.float32),
    )
 
# ---------------------------------------------------------------------------
# 3. 长度分桶采样器
# ---------------------------------------------------------------------------
 
class LengthBucketSampler(Sampler):
    ”””按序列长度分桶：桶内凑 batch，减少 padding。
 
    每次 __iter__ 打乱桶内顺序与桶的顺序；由于每轮都会重新排序，
    不同 epoch 的 batch 组成不同。
    ”””
 
    def __init__(self, lengths: Sequence[int], batch_size: int,
                 buckets=(128, 256, 384, 512, 768, 1280), shuffle: bool = True, seed: int = 0):
        self.lengths = np.asarray(lengths, dtype=np.int64)
        self.batch_size = int(batch_size)
        self.buckets = tuple(buckets)
        self.shuffle = shuffle
        self.seed = seed
        self.epoch = 0
 
    def _bucket_of(self, n: int) -> int:
        for i, b in enumerate(self.buckets):
            if n <= b:
                return i
        return len(self.buckets)
 
    def __iter__(self):
        rng = random.Random(self.seed + self.epoch)
        self.epoch += 1
        idx = list(range(len(self.lengths)))
        rng.shuffle(idx)
        groups: dict[int, list[int]] = {}
        for i in idx:
            groups.setdefault(self._bucket_of(int(self.lengths[i])), []).append(i)
        batches = []
        for k in sorted(groups):
            g = groups[k]
            for s in range(0, len(g), self.batch_size):
                batches.append(g[s:s + self.batch_size])
        if self.shuffle:
            rng.shuffle(batches)
        return iter(batches)
 
    def __len__(self):
        n = len(self.lengths)
        return (n + self.batch_size - 1) // self.batch_size
 
def padding_efficiency(batches: Sequence[Sequence[int]], lengths: Sequence[int]) -> float:
    ”””有效 token 占比，用来衡量分桶效果”””
    real = sum(int(lengths[i]) for b in batches for i in b)
    padded = sum(len(b) * max(int(lengths[i]) for i in b) for b in batches)
    return real / max(padded, 1)
 
# ---------------------------------------------------------------------------
# 4. 自检
# ---------------------------------------------------------------------------
 
def _selftest():
    rng = random.Random(0)
    buf = ReplayBuffer(capacity=1000)
    for i in range(1200):
 
# 超过容量，验证环形覆盖
        L = rng.randint(2, 400)
        buf.add([rng.randrange(1, 90) for _ in range(L)],
                [0] * 54, [0] * 80, i % 4, float(rng.choice([-2, 2])), 2, i // 60)
    assert len(buf) == 1000 and buf.n_transitions_seen == 1200
    print(f”缓冲: size={len(buf)} seen={buf.n_transitions_seen} 内存={buf.memory_mb():.1f}MB”)
    print(f”奖励统计: {buf.reward_stats()}”)
 
    ds = DMCDataset(buf)
    lens = buf.lengths()
    for bs in (32, 64):
        buck = LengthBucketSampler(lens, bs)
        batches = list(buck)
        plain = [list(range(i, min(i + bs, len(ds)))) for i in range(0, len(ds), bs)]
        print(f”batch_size={bs:>3}  分桶后 padding 效率 {padding_efficiency(batches, lens):.3f}”
              f”   不分桶 {padding_efficiency(plain, lens):.3f}   ”
              f”({len(batches)} batch)”)
 
    b = collate([ds[i] for i in range(8)])
    print(”collate:”, {k: tuple(v.shape) for k, v in b.items()})
    assert b[”action”].shape == (8, 1, 80)
 
 
# NTP 目标现场切
    tok, lens_ = b[”token_ids”], b[”seq_lens”]
    x, y = tok[:, :-1], tok[:, 1:]
    mask = torch.arange(x.size(1), device=tok.device).unsqueeze(0) < (lens_ - 1).unsqueeze(1)
    assert mask.any()
    print(f”NTP: x{tuple(x.shape)} y{tuple(y.shape)} 有效位置 {int(mask.sum())}/{mask.numel()}”)
    print(”自检通过”)
 
if __name__ == ”__main__”:
    _selftest()
```

### 006-selfplay.py

完整源码，共 721 行。运行：python3 006-selfplay.py

# 自检


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
006-selfplay.py —— 批量自博弈采样（Actor）
 
对应 DanLM 的 num_actors × ring_size：**同时开 K 局**，每轮把 K 个待决策点
凑成一个 batch 做**一次 forward**，而不是逐局逐动作调用模型。这是 CPU 上能跑
起来的关键（推理次数从”决策点数”降到”决策轮数”）。
 
四个座位共享同一份模型参数（self-play），座位信息靠序列末尾的  +
self_abs 相对化区分。
 
探索策略（对齐 DanLM）：ε-greedy，ε 余弦衰减到 0；探索时优先在 **Top-k**
里随机（eps_top_k=10），而不是全动作空间随机 —— 避免在开局近千个动作里
抽到荒谬的动作。
 
奖励：**轮末回填**。决策时 reward 未知，先把 transition 挂起，等本轮结束
按座位把 r 填进去。同一轮内所有 transition 的 y 只有 2 个取值（队友同值）。
 
两种多进程实现（006 内均提供）
-----------------------------
* `MultiProcessActorRunner`（**生产实现**）：W 个独立 worker，各持模型副本 +
  若干并行局，只在 cycle 首尾通信（下发参数 / 批量回传样本）。
  另有 `start_generate` / `wait_generate` 可把采样与训练流水线重叠。
* `CentralActorRunner`（对照实现）：worker 只跑引擎，主进程集中推理 + 二维分桶。
  实测更慢（逐决策同步屏障 + 队列往返），保留作对比。
 
⚠ 实测结论（Apple Silicon / v1 模型 / 1024 条）
------------------------------------------------
  单进程 CPU  games=8   : 139 trans/s   ← 引擎仅占 3%，97% 是 forward
  单进程 MPS  games=16  : 293 trans/s   ← 本机最优
  多进程 CPU  W=2/4/8   : 126/133/140 trans/s（CPU 核已饱和，不提速）
  集中推理    W=4 MPS   : 192 trans/s
 
  即：**这台机器上不要用多进程**，直接用 `--device mps --num-games 16`。
  多进程的收益场景是多核 Linux 服务器（几十核）或 CUDA learner + CPU actor：
  此时 CPU 核有富余，且采样可与 GPU 训练重叠。MPS 下 fork 前会自动把主模型
  临时移到 CPU，避免子进程继承 MPS context 后卡死。
 
自检
----
    python3 006-selfplay.py
”””
 
from __future__ import annotations
 
import math
import os
import random
import sys
import time
from dataclasses import dataclass, field
 
import numpy as np
import torch
 
def _load(mod_name: str, filename: str):
    import importlib.util
    here = os.path.dirname(os.path.abspath(__file__))
    spec = importlib.util.spec_from_file_location(mod_name, os.path.join(here, filename))
    mod = importlib.util.module_from_spec(spec)
    sys.modules[mod_name] = mod
    spec.loader.exec_module(mod)
    return mod
 
gt = _load(”guandan_tokenizer”, ”002-guandan_tokenizer.py”)
eng = _load(”guandan_engine”, ”003-guandan_engine.py”)
 
# ---------------------------------------------------------------------------
# 1. 一个并行局位
# ---------------------------------------------------------------------------
 
@dataclass
class Slot:
    gid: int
    game: eng.Game
    rnd: eng.Round | None = None
    seq: list[int] = field(default_factory=list)
 
# 本轮已累积的 token（不含 ）
    hist_mark: int = 0
 
# 已消费的 history 长度
    pending: list[dict] = field(default_factory=list)
 
# 本轮挂起的 transition
    rid: int = 0
 
class SelfPlayRunner:
    def __init__(self, model, device=”cpu”, num_games=8, seed=0,
                 eps=0.02, eps_top_k=10, eps_min=0.0, max_seq_len=1280,
                 chunk_size=64, tribute_policy=”rule”):
        self.model = model
        self.device = device
        self.num_games = int(num_games)
        self.rng = random.Random(seed)
        self.eps0, self.eps, self.eps_min = eps, eps, eps_min
        self.eps_top_k = int(eps_top_k)
        self.max_seq_len = int(max_seq_len)
        self.chunk_size = int(chunk_size)
        self.tribute_policy = tribute_policy
        self.slots: list[Slot] = []
        self._rid = 0
        self.stats = dict(rounds=0, games=0, decisions=0, forwards=0)
        for i in range(self.num_games):
            self.slots.append(self._new_slot(i, seed=seed * 1024 + i))
 
    def _new_slot(self, gid: int, seed: int) -> Slot:
        g = eng.Game(seed=seed)
        s = Slot(gid=gid, game=g)
        self._start_round(s)
        return s
 
    def _start_round(self, s: Slot):
        s.rnd = s.game.play_round()
        li = s.rnd.level_idx
        s.seq = list(gt.tokenize_state_prefix(s.rnd.level, [
            (k, g, r, c) for (k, g, r, c) in s.rnd.tribute_records if k in (”give”, ”back”)
        ]))
        s.hist_mark = 0
        s.pending = []
        s.rid = self._rid
        self._rid += 1
 
 
 
# -- 把引擎新产生的事件转成 token 追加到序列 --
    def _sync_tokens(self, s: Slot):
        rnd = s.rnd
        li = rnd.level_idx
        for e in rnd.history[s.hist_mark:]:
            if isinstance(e, str):
                if e == ”subround”:
                    s.seq += gt.tokenize_subround()
                elif e == ”wind”:
                    s.seq += gt.tokenize_wind()
            elif e[1] is None:
                s.seq += gt.tokenize_finished(e[0])
            else:
                s.seq += gt.tokenize_play(np.asarray(e[1]), e[0], li)
        s.hist_mark = len(rnd.history)
 
 
 
# -- 截断：保留最近的历史 --
    def _clip(self, seq: list[int]) -> list[int]:
        if len(seq) <= self.max_seq_len - 1:
            return seq
        return seq[-(self.max_seq_len - 1):]
 
    def set_eps(self, progress: float):
        ”””余弦衰减”””
        self.eps = self.eps_min + 0.5 * (self.eps0 - self.eps_min) * (
            1 + math.cos(math.pi * min(max(progress, 0.0), 1.0)))
 
 
 
# -----------------------------------------------------------------
    @torch.no_grad()
    def generate(self, n_transitions: int, buffer=None) -> list[dict]:
        ”””采到至少 n_transitions 条为止。返回本批样本。”””
        self.model.eval()
        out: list[dict] = []
        while len(out) < n_transitions:
            out += self._tick()
        if buffer is not None:
            buffer.add_many(out)
        return out
 
    def _tick(self) -> list[dict]:
        ”””推进一批决策点（每个局位一步），返回本轮结束落地的样本”””
        done_samples: list[dict] = []
 
 
# ① 收集待决策点
        reqs = []
        for s in self.slots:
            if s.rnd is None or s.rnd.done:
                continue
            p = s.rnd.current
            obs = s.rnd.get_observation()
            self._sync_tokens(s)
            base = self._clip(s.seq)
            reqs.append((s, p, obs, base))
 
        if not reqs:
            for s in self.slots:
                done_samples += self._finish_round(s)
            return done_samples
 
 
 
# ② 按 N 降序切块，减少动作维 padding
        reqs.sort(key=lambda r: -r[2].legal_plays.shape[0])
        for i in range(0, len(reqs), self.chunk_size):
            done_samples += self._forward_and_step(reqs[i:i + self.chunk_size])
        self.stats[”decisions”] += len(reqs)
 
 
 
# ③ 收尾已结束的轮
        for s in self.slots:
            if s.rnd is not None and s.rnd.done:
                done_samples += self._finish_round(s)
        return done_samples
 
    def _forward_and_step(self, reqs) -> list[dict]:
        B = len(reqs)
        T = max(len(r[3]) for r in reqs) + 1
 
# +1 =
        N = max(int(r[2].legal_plays.shape[0]) for r in reqs)
        tok = torch.zeros(B, T, dtype=torch.long)
        lens = torch.zeros(B, dtype=torch.long)
        hand = torch.zeros(B, gt.DIM_CARDS)
        act = torch.zeros(B, N, gt.DIM_ACTION)
        sab = torch.zeros(B, dtype=torch.long)
        nmask = torch.zeros(B, N, dtype=torch.bool)
 
# 合法动作掩码
        for i, (s, p, obs, base) in enumerate(reqs):
            seq = base + [gt.PLAYER_OFFSET + p]
            lens[i] = len(seq)
            tok[i, :len(seq)] = torch.tensor(seq, dtype=torch.long)
            hand[i] = torch.asarray(obs.hand, dtype=torch.float32)
            n = int(obs.legal_plays.shape[0])
            act[i, :n] = torch.asarray(obs.legal_plays, dtype=torch.float32)
            nmask[i, :n] = True
            sab[i] = p
 
        q = self.model.q_values(tok.to(self.device), hand.to(self.device),
                                act.to(self.device), lens.to(self.device),
                                sab.to(self.device)).cpu()
        q = q.masked_fill(~nmask, -1e9)
        self.stats[”forwards”] += 1
 
        done_samples = []
        for i, (s, p, obs, base) in enumerate(reqs):
            n = int(obs.legal_plays.shape[0])
            qi = q[i, :n]
 
 
# ε-greedy，探索时优先在 Top-k 里随机
            if self.rng.random() < self.eps and n > 1:
                k = min(self.eps_top_k, n)
                top = torch.topk(qi, k).indices.tolist()
                idx = top[self.rng.randrange(k)]
            else:
                idx = int(torch.argmax(qi))
            s.pending.append(dict(
                token_ids=list(base) + [gt.PLAYER_OFFSET + p],
                hand=obs.hand.copy(), action=obs.legal_plays[idx].copy(),
                self_abs=p, reward=0.0, level=s.rnd.level, round_id=s.rid,
            ))
            s.rnd.step(idx)
            if s.rnd.done:
                done_samples += self._finish_round(s)
        return done_samples
 
    def _finish_round(self, s: Slot) -> list[dict]:
        if s.rnd is None:
            return []
        rew = s.rnd.rewards
        out = []
        for t in s.pending:
            t[”reward”] = float(rew[t[”self_abs”]])
            out.append(t)
        self.stats[”rounds”] += 1
        over = s.game.finish_round(s.rnd)
        if over:
            self.stats[”games”] += 1
            self.slots[s.gid] = self._new_slot(s.gid, seed=self.rng.randrange(10 ** 9))
            return out
        self._start_round(s)
        return out
 
# ---------------------------------------------------------------------------
# 2. 多进程 Actor（actor-learner 架构）
# ---------------------------------------------------------------------------
#
# 实测结论（v1 模型 / 1024 条）：单进程里 97% 时间花在 forward，引擎只占 3%。
# 因此「把引擎搬到多进程」本身几乎没收益 —— 多进程的价值在于让**推理更饱和**：
#
#   * W 个 worker 进程只跑引擎、构造请求，不持有模型（参数零同步）
#   * 主进程收集 W×K 个待决策点，按 (序列长度, 动作数) 二维分桶后集中推理
#   * 分桶把 padding 从「全局 max T/N」降到「桶内 max T/N」，这是主要提速来源
#   * 主进程可用 MPS；worker 只用 CPU/numpy（fork 与 MPS 共存已实测）
#
# 用 fork 而不是 spawn：006 是按文件名加载的模块，spawn 无法 unpickle 其中的函数。
# ---------------------------------------------------------------------------
 
import collections
 
# noqa: E402
import torch.multiprocessing as mp
 
# noqa: E402
 
_LEN_BUCKETS = (128, 256, 384, 512, 768, 1280)
_N_BUCKETS = (16, 32, 64, 128, 256, 1024)
 
def _bucket(v: int, edges) -> int:
    for i, e in enumerate(edges):
        if v <= e:
            return i
    return len(edges)
 
class _DummyModel:
    ”””worker 不持有模型，仅用于满足 SelfPlayRunner 的接口”””
    def eval(self):
        return self
 
    def q_values(self, *a, **kw):
        raise RuntimeError(”worker 不应调用 q_values”)
 
class _RemoteQ:
    ”””把一批待决策请求发给主进程，阻塞等 Q 返回”””
 
    def __init__(self, wid: int, req_q, resp_q):
        self.wid, self.req_q, self.resp_q = wid, req_q, resp_q
        self.sent = False
 
    def __call__(self, reqs):
        payload = []
        for (s, p, obs, base) in reqs:
            payload.append(dict(
                tok=np.asarray(base + [gt.PLAYER_OFFSET + p], dtype=np.int16),
                hand=np.asarray(obs.hand, dtype=np.int8),
                act=np.asarray(obs.legal_plays, dtype=np.int8),
                sab=int(p),
            ))
        self.sent = True
        self.req_q.put((”req”, self.wid, payload))
        return self.resp_q.get()
 
def _remote_forward_and_step(runner, reqs, remote, state):
    ”””替代 SelfPlayRunner._forward_and_step：Q 来自主进程，其余逻辑完全一致”””
    msg = remote(reqs)
    qs = msg[”qs”]
    eps = msg[”eps”]
    state[”stop”] = bool(msg.get(”stop”, False))
    done = []
    for i, (s, p, obs, base) in enumerate(reqs):
        n = int(obs.legal_plays.shape[0])
        q = torch.asarray(np.asarray(qs[i][:n], dtype=np.float32))
        if runner.rng.random() < eps and n > 1:
            k = min(runner.eps_top_k, n)
            top = torch.topk(q, k).indices.tolist()
            idx = top[runner.rng.randrange(k)]
        else:
            idx = int(torch.argmax(q))
        s.pending.append(dict(
            token_ids=list(base) + [gt.PLAYER_OFFSET + p],
            hand=obs.hand.copy(), action=obs.legal_plays[idx].copy(),
            self_abs=p, reward=0.0, level=s.rnd.level, round_id=s.rid,
        ))
        s.rnd.step(idx)
        if s.rnd.done:
            done += runner._finish_round(s)
    return done
 
def _actor_entry(wid, req_q, resp_q, num_games, seed, eps_top_k,
                 max_seq_len, tribute_policy):
    ”””子进程入口：只跑引擎，模型推理全部外包给主进程”””
    torch.set_num_threads(1)
    runner = SelfPlayRunner(_DummyModel(), device=”cpu”, num_games=num_games,
                            seed=seed, eps_top_k=eps_top_k,
                            max_seq_len=max_seq_len,
                            chunk_size=max(num_games, 4096),
                            tribute_policy=tribute_policy)
    remote = _RemoteQ(wid, req_q, resp_q)
    state = {”stop”: False}
    runner._forward_and_step = lambda reqs: _remote_forward_and_step(
        runner, reqs, remote, state)
    while True:
        remote.sent = False
        samples = runner._tick()
        if not remote.sent:
 
# 本 tick 无决策点，也要发空请求保持屏障同步
            remote.sent = True
            req_q.put((”req”, wid, []))
            msg = resp_q.get()
            state[”stop”] = bool(msg.get(”stop”, False))
        req_q.put((”samples”, wid, samples, dict(runner.stats)))
        if state[”stop”]:
            req_q.put((”done”, wid))
            break
 
@torch.no_grad()
def _forward_all(model, device, flat, max_batch=48):
    ”””按 (L, N) 二维分桶集中推理，返回每个请求的 Q 数组与实际 forward 次数”””
    groups = collections.defaultdict(list)
    for i, r in enumerate(flat):
        key = (_bucket(len(r[”tok”]), _LEN_BUCKETS),
               _bucket(int(r[”act”].shape[0]), _N_BUCKETS))
        groups[key].append(i)
    out = [None] * len(flat)
    n_fwd = 0
    model.eval()
    for idxs in groups.values():
        for s in range(0, len(idxs), max_batch):
            sub = idxs[s:s + max_batch]
            B = len(sub)
            T = max(len(flat[i][”tok”]) for i in sub)
            N = max(int(flat[i][”act”].shape[0]) for i in sub)
            tok = np.zeros((B, T), dtype=np.int64)
            hand = np.zeros((B, gt.DIM_CARDS), dtype=np.float32)
            act = np.zeros((B, N, gt.DIM_ACTION), dtype=np.float32)
            lens = np.zeros(B, dtype=np.int64)
            sab = np.zeros(B, dtype=np.int64)
            for j, i in enumerate(sub):
                r = flat[i]
                L, n = len(r[”tok”]), int(r[”act”].shape[0])
                tok[j, :L] = r[”tok”]
                lens[j] = L
                hand[j] = r[”hand”]
                act[j, :n] = r[”act”]
                sab[j] = r[”sab”]
            q = model.q_values(
                torch.as_tensor(tok, device=device),
                torch.as_tensor(hand, device=device),
                torch.as_tensor(act, device=device),
                torch.as_tensor(lens, device=device),
                torch.as_tensor(sab, device=device),
            ).detach().cpu().numpy()
            n_fwd += 1
            for j, i in enumerate(sub):
                out[i] = q[j, :int(flat[i][”act”].shape[0])].astype(np.float32)
    return out, n_fwd
 
class CentralActorRunner:
    ”””【对照实现】主进程集中推理版。接口同 SelfPlayRunner。
 
    实测比下面的 MultiProcessActorRunner 慢：逐决策同步屏障 + 队列往返
    吃掉了收益，且请求数少时二维分桶反而把一次 forward 拆成多次。
    保留用于对比，生产使用请改用 MultiProcessActorRunner。
    ”””
 
    def __init__(self, model, device=”cpu”, num_actors=4, games_per_actor=8,
                 seed=0, eps=0.05, eps_top_k=10, eps_min=0.0,
                 max_seq_len=1280, tribute_policy=”rule”, max_batch=48):
        self.model = model
        self.device = torch.device(device)
        self.W = int(num_actors)
        self.eps0, self.eps, self.eps_min = eps, eps, eps_min
        self.max_batch = int(max_batch)
        self._dec = 0
        self._fwd = 0
        self._wstats: dict[int, dict] = {}
        self._closed = False
 
 
# fork：子进程只读 CPU/numpy，与父进程 MPS 共存已实测
        ctx = mp.get_context(”fork”)
        self.req_q = ctx.Queue()
        self.resp_qs = [ctx.Queue() for _ in range(self.W)]
        self.procs = []
        for wid in range(self.W):
            p = ctx.Process(
                target=_actor_entry,
                args=(wid, self.req_q, self.resp_qs[wid], int(games_per_actor),
                      seed * 1000 + wid * 7919 + 1, int(eps_top_k),
                      int(max_seq_len), tribute_policy),
                daemon=True)
            p.start()
            self.procs.append(p)
 
    @property
    def stats(self):
        return dict(rounds=sum(w.get(”rounds”, 0) for w in self._wstats.values()),
                    games=sum(w.get(”games”, 0) for w in self._wstats.values()),
                    decisions=self._dec, forwards=self._fwd)
 
    def set_eps(self, progress: float):
        self.eps = self.eps_min + 0.5 * (self.eps0 - self.eps_min) * (
            1 + math.cos(math.pi * min(max(progress, 0.0), 1.0)))
 
    def generate(self, n_transitions: int, buffer=None) -> list[dict]:
        out: list[dict] = []
        while True:
            reqs = [None] * self.W
            got = 0
            while got < self.W:
                m = self.req_q.get()
                if m[0] == ”samples”:
                    out.extend(m[2])
                    self._wstats[m[1]] = m[3]
                    continue
                if m[0] == ”done”:
                    continue
                reqs[m[1]] = m[2]
                got += 1
 
            flat, owner = [], []
            for wid, payload in enumerate(reqs):
                for k, r in enumerate(payload):
                    flat.append(r)
                    owner.append(wid)
            qs, nf = _forward_all(self.model, self.device, flat, self.max_batch) \
                if flat else ([], 0)
            per = [[] for _ in range(self.W)]
            for wid, q in zip(owner, qs):
                per[wid].append(q)
 
# 同 wid 内按 payload 顺序追加，k 顺序保持不变
            self._dec += len(flat)
            self._fwd += nf
 
            stop = len(out) >= n_transitions
            for wid in range(self.W):
                self.resp_qs[wid].put(dict(qs=per[wid], eps=self.eps, stop=stop))
            if stop:
                break
 
        remaining = self.W
        while remaining > 0:
            m = self.req_q.get()
            if m[0] == ”samples”:
                out.extend(m[2])
                self._wstats[m[1]] = m[3]
            elif m[0] == ”done”:
                remaining -= 1
        if buffer is not None:
            buffer.add_many(out)
        return out
 
    def close(self):
        if self._closed:
            return
        self._closed = True
        for p in self.procs:
            p.join(timeout=2)
            if p.is_alive():
                p.terminate()
                p.join(timeout=1)
 
    def __del__(self):
        try:
            self.close()
        except Exception:
            pass
 
# ---------------------------------------------------------------------------
# 2b. 多进程独立 Actor（生产实现，推荐）
# ---------------------------------------------------------------------------
#
# 每个 worker 持有：
#   * 一份模型副本（CPU，actor_threads 通常设为 1，避免线程超订）
#   * 若干并行局（复用 SelfPlayRunner）
# 只在两处通信：cycle 开始时下发「参数 + 采多少条」，结束时批量回传样本。
# 没有逐决策往返、没有同步屏障 —— 这是它比 CentralActorRunner 快的原因。
#
# 额外收益：worker 用 CPU 采样，主进程可用 MPS 训练，二者物理资源不冲突，
# 通过 start_generate / wait_generate 还能把采样与训练流水线重叠。
# ---------------------------------------------------------------------------
 
def _independent_actor_entry(wid, cmd_q, res_q, cfg_dict, init_state,
                             num_games, seed, eps_top_k, max_seq_len,
                             actor_threads, tribute_policy):
    torch.set_num_threads(actor_threads)
    dmod = _load(”danlm_model_in_worker”, ”004-danlm_model.py”)
    model = dmod.DanLM(dmod.ModelConfig(**cfg_dict))
    if init_state is not None:
        model.load_state_dict(init_state)
    runner = SelfPlayRunner(model, device=”cpu”, num_games=num_games, seed=seed,
                            eps_top_k=eps_top_k, max_seq_len=max_seq_len,
                            tribute_policy=tribute_policy)
    while True:
        msg = cmd_q.get()
        if msg[0] == ”stop”:
            res_q.put((”done”, wid))
            break
        n, eps, state = msg[1], msg[2], msg[3]
        if state is not None:
 
# 同步 learner 最新参数
            model.load_state_dict(state)
        runner.eps = eps
        samples = runner.generate(n)
        res_q.put((”samples”, wid, samples, dict(runner.stats)))
 
class MultiProcessActorRunner:
    ”””多进程自博弈。对外接口与 SelfPlayRunner 一致：
    generate / start_generate / wait_generate / set_eps / stats / close
    ”””
 
    def __init__(self, model, device=”cpu”, num_actors=4, games_per_actor=8,
                 seed=0, eps=0.05, eps_top_k=10, eps_min=0.0,
                 max_seq_len=1280, tribute_policy=”rule”, actor_threads=1,
                 cfg=None):
        from dataclasses import asdict
        self.model = model
 
# 只用于取 state_dict，worker 用 CPU 副本
        self.W = int(num_actors)
        self.eps0, self.eps, self.eps_min = eps, eps, eps_min
        self._wstats: dict[int, dict] = {}
        self._closed = False
        self._pending = 0
        cfg_dict = asdict(cfg if cfg is not None else model.cfg)
 
 
 
# fork 前把主模型临时挪到 CPU：子进程继承干净的 CPU 状态，避免
 
 
# MPS context 跨 fork 后初始化冲突（实测会让 worker 卡死/极慢）
        orig_dev = next(model.parameters()).device
        if orig_dev.type == ”mps”:
            model.to(”cpu”)
            torch.mps.synchronize()
        init_state = {k: v.detach().cpu().clone() for k, v in model.state_dict().items()}
 
        ctx = mp.get_context(”fork”)
 
# macOS：fork 让 worker 继承已加载模块
        self.cmd_qs = [ctx.Queue() for _ in range(self.W)]
        self.res_q = ctx.Queue()
        self.procs = []
        for wid in range(self.W):
            p = ctx.Process(
                target=_independent_actor_entry,
                args=(wid, self.cmd_qs[wid], self.res_q, cfg_dict, init_state,
                      int(games_per_actor), seed * 1000 + wid * 7919 + 1,
                      int(eps_top_k), int(max_seq_len), int(actor_threads),
                      tribute_policy),
                daemon=True)
            p.start()
            self.procs.append(p)
        if orig_dev.type == ”mps”:
 
# 恢复主进程模型设备，训练照常用 MPS
            model.to(orig_dev)
 
    @property
    def stats(self):
        return dict(rounds=sum(w.get(”rounds”, 0) for w in self._wstats.values()),
                    games=sum(w.get(”games”, 0) for w in self._wstats.values()),
                    decisions=sum(w.get(”decisions”, 0) for w in self._wstats.values()),
                    forwards=sum(w.get(”forwards”, 0) for w in self._wstats.values()))
 
    def set_eps(self, progress: float):
        self.eps = self.eps_min + 0.5 * (self.eps0 - self.eps_min) * (
            1 + math.cos(math.pi * min(max(progress, 0.0), 1.0)))
 
    def _broadcast(self, n_transitions: int):
        ”””下发本 cycle 的参数 + 采样量（参数通过共享内存传，不阻塞）”””
        state = {k: v.detach().cpu().clone() for k, v in self.model.state_dict().items()}
        base, rem = divmod(int(n_transitions), self.W)
        for wid in range(self.W):
            n = base + (1 if wid < rem else 0)
            self.cmd_qs[wid].put((”generate”, n, self.eps, state))
        self._pending = self.W
 
    def start_generate(self, n_transitions: int):
        ”””非阻塞启动采样 —— 可与主进程的训练重叠”””
        self._broadcast(n_transitions)
 
    def wait_generate(self, buffer=None, timeout=120.0) -> list[dict]:
        ”””收集所有 worker 结果。带超时保护，worker 崩溃时给出清晰错误而不是永久挂起。”””
        import queue
        out: list[dict] = []
        for _ in range(self._pending):
            try:
                m = self.res_q.get(timeout=timeout)
            except queue.Empty:
                dead = [(i, p.exitcode) for i, p in enumerate(self.procs)
                        if not p.is_alive()]
                raise RuntimeError(
                    f”actor 采样超时 {timeout}s；已退出 worker={dead}。”
                    f”若为 MPS 训练，建议改用 --actors 1 + --device mps”) from None
            if m[0] == ”samples”:
                out.extend(m[2])
                self._wstats[m[1]] = m[3]
        self._pending = 0
        if buffer is not None:
            buffer.add_many(out)
        return out
 
    def generate(self, n_transitions: int, buffer=None) -> list[dict]:
        self.start_generate(n_transitions)
        return self.wait_generate(buffer)
 
    def close(self):
        if self._closed:
            return
        self._closed = True
        for q in self.cmd_qs:
            try:
                q.put((”stop”,))
            except Exception:
                pass
        for p in self.procs:
            p.join(timeout=3)
            if p.is_alive():
                p.terminate()
                p.join(timeout=1)
 
    def __del__(self):
        try:
            self.close()
        except Exception:
            pass
 
# ---------------------------------------------------------------------------
# 3. 自检
# ---------------------------------------------------------------------------
 
def _selftest():
    dm = _load(”danlm_model”, ”004-danlm_model.py”)
    torch.manual_seed(0)
    net = dm.DanLM(dm.ModelConfig.tiny())
    runner = SelfPlayRunner(net, num_games=8, seed=1, eps=0.05)
    t0 = time.time()
    samples = runner.generate(3000)
    dt = time.time() - t0
    assert len(samples) >= 3000
    lens = [len(s[”token_ids”]) for s in samples]
    rews = sorted(set(s[”reward”] for s in samples))
    print(f”自博弈: {len(samples)} 条 / {dt:.1f}s  → {len(samples)/dt:.0f} transitions/s”)
    print(f” 轮数={runner.stats['rounds']} 决策={runner.stats['decisions']} ”
          f”forward={runner.stats['forwards']}  ”
          f”(推理次数压缩 {runner.stats['decisions']/max(runner.stats['forwards'],1):.1f}×)”)
    print(f” 序列长度 mean={np.mean(lens):.0f} max={max(lens)} min={min(lens)}”)
    print(f” reward 取值 {rews}”)
 
 
# 校验：序列可被 vis_tokens 还原
    s0 = samples[len(samples) // 2]
    assert all(0 <= t < gt.VOCAB_SIZE for t in s0[”token_ids”])
    print(” 样例序列尾部:”, gt.vis_tokens(s0[”token_ids”][-12:]))
    print(” 样例 action :”, [gt.TOKEN_ID_TO_STR[59 + int(np.argmax(s0[”action”][54:65]))]])
 
 
 
# ---- 多进程 actor smoke ----
    mp_runner = MultiProcessActorRunner(net, num_actors=2, games_per_actor=4,
                                        seed=2, eps=0.05, actor_threads=1)
    try:
        t1 = time.time()
        ms = mp_runner.generate(512)
        dt1 = time.time() - t1
        assert len(ms) >= 512, len(ms)
        assert all(0 <= t < gt.VOCAB_SIZE for t in ms[0][”token_ids”])
        assert any(x[”reward”] != 0 for x in ms), ”奖励未回填”
        print(f”多进程 actor: {len(ms)} 条 / {dt1:.1f}s → {len(ms)/dt1:.0f} transitions/s ”
              f”(W=2, worker 1 线程)”)
        print(f” worker 状态 {[p.is_alive() for p in mp_runner.procs]}  stats={mp_runner.stats}”)
    finally:
        mp_runner.close()
    print(”自检通过”)
 
if __name__ == ”__main__”:
    _selftest()
```

### 007-train.py

完整源码，共 285 行。运行：python3 007-train.py --config v1 --device mps --num-games 16 --cycles 500 --batch-size 256


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
007-train.py —— DanLM 训练主循环（DMC + NTP），默认 CPU
 
损失
----
    L = MSE(Q(s,a), r)
 
# DMC：回归整轮 MC 回报，无自举
      + λ · CE(next_token_logits, token)
 
# NTP：表征正则，λ=0.02
 
两条实践要点
------------
* **同一轮的样本高度相关**（共享同一个 r）。用长度分桶 sampler + 每轮重排，
  并尽量让一个 batch 跨多个 round_id，避免梯度一起朝同一个标量冲。
* **Q 的量纲是 ±1/±2/±3**，不是任意实数。q_head 末层无缩放，lr 按此定标。
 
两种模式
--------
* `--mode offline`：只读 001 产出的 npz 训练，用于**秒级验证整条链路**。
* `--mode online`：自博弈采样 + 训练交替（默认）。
 
用法
----
 
 
# 冒烟：用现成的 83 条数据验证链路
    ./danzero/DanLM/.venv/bin/python 007-train.py --mode offline \
        --npz data/danlm_dataset.npz --config tiny --steps 300
 
 
 
# 真正训练（CPU）
    ./danzero/DanLM/.venv/bin/python 007-train.py --config tiny \
        --cycles 20 --sample-per-cycle 4096 --steps-per-cycle 32 --num-games 8
”””
 
from __future__ import annotations
 
import argparse
import os
import sys
import time
from dataclasses import asdict
 
import numpy as np
import torch
import torch.nn.functional as F
from torch.utils.data import DataLoader
 
def _load(mod_name: str, filename: str):
    import importlib.util
    here = os.path.dirname(os.path.abspath(__file__))
    spec = importlib.util.spec_from_file_location(mod_name, os.path.join(here, filename))
    mod = importlib.util.module_from_spec(spec)
    sys.modules[mod_name] = mod
    spec.loader.exec_module(mod)
    return mod
 
gt = _load(”guandan_tokenizer”, ”002-guandan_tokenizer.py”)
dm = _load(”danlm_model”, ”004-danlm_model.py”)
ds = _load(”danlm_dataset”, ”005-dataset.py”)
 
# ---------------------------------------------------------------------------
# 1. 一步训练
# ---------------------------------------------------------------------------
 
def train_step(model, batch, opt, ntp_weight, device, grad_clip=1.0):
    tok = batch[”token_ids”].to(device)
    lens = batch[”seq_lens”].to(device)
    hand = batch[”hand”].to(device)
    act = batch[”action”].to(device)
    sab = batch[”self_abs”].to(device)
    rew = batch[”reward”].to(device)
 
    q, logits = model.forward(tok, hand, act, lens, sab, return_ntp=True)
    q = q.squeeze(-1)
 
# [B,1] -> [B]
    dmc = F.mse_loss(q, rew)
 
 
 
# NTP：x=tok[:-1] 预测 y=tok[1:]，padding 位置 mask 掉
    T = tok.size(1)
    x_logits = logits[:, :-1, :]
 
# [B, T-1, V]
    y = tok[:, 1:]
 
# [B, T-1]
    m = torch.arange(T - 1, device=device).unsqueeze(0) < (lens - 1).unsqueeze(1)
    if m.any():
        ntp = F.cross_entropy(x_logits[m], y[m])
    else:
        ntp = torch.zeros((), device=device)
 
    loss = dmc + ntp_weight * ntp
    opt.zero_grad(set_to_none=True)
    loss.backward()
    gn = torch.nn.utils.clip_grad_norm_(model.parameters(), grad_clip)
    opt.step()
    return dict(loss=loss.item(), dmc=dmc.item(), ntp=ntp.item(),
                gn=float(gn), q_mean=q.mean().item(), r_mean=rew.mean().item())
 
def make_loader(buffer, batch_size, seed=0):
    dataset = ds.DMCDataset(buffer)
    sampler = ds.LengthBucketSampler(buffer.lengths(), batch_size, seed=seed)
    return DataLoader(dataset, batch_sampler=sampler, collate_fn=ds.collate,
                      num_workers=0)
 
# ---------------------------------------------------------------------------
# 2. 主流程
# ---------------------------------------------------------------------------
 
def pick_device(name: str) -> torch.device:
    if name == ”auto”:
        if torch.cuda.is_available():
            return torch.device(”cuda”)
        if getattr(torch.backends, ”mps”, None) and torch.backends.mps.is_available():
            return torch.device(”mps”)
        return torch.device(”cpu”)
    return torch.device(name)
 
def main():
    ap = argparse.ArgumentParser(description=”DanLM 训练（DMC + NTP）”)
    ap.add_argument(”--mode”, choices=(”offline”, ”online”), default=”online”)
    ap.add_argument(”--npz”, default=”data/danlm_dataset.npz”)
    ap.add_argument(”--config”, choices=(”tiny”, ”v1”), default=”tiny”)
    ap.add_argument(”--device”, default=”cpu”)
    ap.add_argument(”--threads”, type=int, default=0)
    ap.add_argument(”--seed”, type=int, default=0)
 
    ap.add_argument(”--lr”, type=float, default=1e-4)
    ap.add_argument(”--batch-size”, type=int, default=256)
    ap.add_argument(”--ntp-weight”, type=float, default=0.02)
    ap.add_argument(”--grad-clip”, type=float, default=1.0)
 
    ap.add_argument(”--cycles”, type=int, default=20)
    ap.add_argument(”--steps-per-cycle”, type=int, default=32)
    ap.add_argument(”--sample-per-cycle”, type=int, default=4096)
    ap.add_argument(”--num-games”, type=int, default=8, help=”单进程 actor 的并行局数（MPS 建议 16）”)
    ap.add_argument(”--actors”, type=int, default=1, help=”>1 启用多进程独立 actor”)
    ap.add_argument(”--actor-games”, type=int, default=0, help=”每个 worker 的并行局数，0=同 --num-games”)
    ap.add_argument(”--actor-threads”, type=int, default=1, help=”每个 worker 的 torch 线程数”)
    ap.add_argument(”--eps”, type=float, default=0.05)
    ap.add_argument(”--steps”, type=int, default=0, help=”offline 模式下的总步数”)
 
    ap.add_argument(”--buffer”, type=int, default=200_000)
    ap.add_argument(”--out”, default=”ckpt”)
    ap.add_argument(”--save-every”, type=int, default=10)
    ap.add_argument(”--init”, default=””, help=”从 ckpt 继续训练”)
    args = ap.parse_args()
 
    if args.threads:
        torch.set_num_threads(args.threads)
    torch.manual_seed(args.seed)
    device = pick_device(args.device)
    print(f”设备: {device}   线程: {torch.get_num_threads()}”)
 
    cfg = dm.ModelConfig.tiny() if args.config == ”tiny” else dm.ModelConfig.danlm_v1()
    model = None
    ck = None
    if args.init:
        if not os.path.exists(args.init):
            print(f”找不到 --init ckpt: {args.init}”, file=sys.stderr)
            return 1
        ck = torch.load(args.init, map_location=”cpu”, weights_only=False)
        flavor = dm.detect_ckpt_flavor(ck)
        if flavor == ”danzero_mlp”:
            print(”--init 指向的是 DanZero V1T 的 MLP 权重，架构不兼容；”
                  ”请用 ckpts/DanLM_v1/ 下的官方 DanLM ckpt。”, file=sys.stderr)
            return 1
        if flavor == ”official_danlm”:
            model, meta = dm.load_official_danlm(args.init)
            cfg = model.cfg
            print(f”已从官方 DanLM v1 初始化 (step {meta['step']:,}, ”
                  f”{meta['transitions']:,} transitions)”)
            print(”  注意：官方权重是 NTP 头绑定 + QK-norm；绑定的 NTP 梯度较大，”
                  ”建议 --ntp-weight 0 或调小 --grad-clip。”)
            ck = None
 
# 已由适配器加载
        else:
            from_ck = dm.config_from_checkpoint(ck)
            if from_ck is not None:
                if asdict(from_ck) != asdict(cfg):
                    print(f”[提示] --config {args.config} 与 ckpt 架构不一致，按 ckpt 还原 ”
                          f”(d_model={from_ck.d_model}, n_blocks={from_ck.n_blocks})”)
                cfg = from_ck
    if model is None:
        model = dm.DanLM(cfg)
    if ck is not None:
        model.load_state_dict(ck[”model”])
        print(f”已从 {args.init} 载入参数 (step {ck.get('step', '?')})”)
    model.to(device)
    print(f”模型: {model.n_params():,} 参数  (d_model={cfg.d_model}, n_blocks={cfg.n_blocks})”)
 
    opt = torch.optim.Adam(model.parameters(), lr=args.lr)
    os.makedirs(args.out, exist_ok=True)
 
 
# 文件名按「实际架构」而非命令行参数（--init 从 ckpt 还原时二者可能不同）
    arch = ”v1” if (cfg.d_model == 128 and cfg.n_blocks == 3) else f”d{cfg.d_model}x{cfg.n_blocks}”
 
    buffer = ds.ReplayBuffer(capacity=args.buffer)
    if args.mode == ”offline”:
        if not os.path.exists(args.npz):
            print(f”找不到 {args.npz}，请先运行 001-prepare_dataset.py”, file=sys.stderr)
            return 1
        buffer = ds.ReplayBuffer.from_npz(args.npz)
        print(f”离线数据: {len(buffer)} 条  {buffer.reward_stats()}”)
 
    runner = None
    if args.mode == ”online”:
        sp = _load(”selfplay”, ”006-selfplay.py”)
        if args.actors > 1:
            print(f”多进程 actor: {args.actors} 个 worker × ”
                  f”{args.actor_games or args.num_games} 局，{args.actor_threads} 线程/worker”)
            print(”  注意：Apple Silicon 单机上实测多进程不提速（CPU 已饱和），”
                  ”它主要面向多核 Linux + CUDA learner 场景。”)
            runner = sp.MultiProcessActorRunner(
                model, device=device, num_actors=args.actors,
                games_per_actor=args.actor_games or args.num_games,
                seed=args.seed, eps=args.eps,
                actor_threads=args.actor_threads, cfg=cfg)
        else:
            runner = sp.SelfPlayRunner(model, device=device, num_games=args.num_games,
                                       seed=args.seed, eps=args.eps)
        if device.type == ”mps” and args.actors == 1 and args.num_games < 16:
            print(”  提示：MPS 下 --num-games 16 比 8 快约 24%（实测 293 vs 237 trans/s）”)
 
    total_steps = args.steps if args.mode == ”offline” else args.cycles * args.steps_per_cycle
    step = 0
    t0 = time.time()
    agg = {}
 
    def log(tag, extra=””):
        parts = ”  ”.join(f”{k}={np.mean(v):.4f}” for k, v in agg.items() if v)
        print(f”[{tag}] step {step:>6}/{total_steps}  {parts}  {extra}”)
        agg.clear()
 
    while step < total_steps:
        if args.mode == ”online”:
            cycle = step // max(args.steps_per_cycle, 1)
            runner.set_eps(cycle / max(args.cycles, 1))
            ts = time.time()
            runner.generate(args.sample_per_cycle, buffer)
            gen_dt = time.time() - ts
            n_steps = min(args.steps_per_cycle, total_steps - step)
            extra = (f”| buffer={len(buffer)} 采样 {args.sample_per_cycle} 条/{gen_dt:.1f}s ”
                     f”eps={runner.eps:.3f}”)
        else:
            n_steps = min(args.steps_per_cycle, total_steps - step)
            extra = ””
 
        if len(buffer) == 0:
            print(”缓冲为空，跳过”, file=sys.stderr)
            break
        loader = make_loader(buffer, min(args.batch_size, len(buffer)), seed=args.seed + step)
        it = iter(loader)
        for _ in range(n_steps):
            try:
                batch = next(it)
            except StopIteration:
                it = iter(make_loader(buffer, min(args.batch_size, len(buffer)),
                                      seed=args.seed + step))
                batch = next(it)
            info = train_step(model, batch, opt, args.ntp_weight, device, args.grad_clip)
            for k, v in info.items():
                agg.setdefault(k, []).append(v)
            step += 1
        log(f”{args.mode}”, extra)
 
        if args.mode == ”online” and args.save_every and \
                (step // max(args.steps_per_cycle, 1)) % args.save_every == 0:
            path = os.path.join(args.out, f”danlm_{arch}_step{step}.pt”)
            torch.save(dict(model=model.state_dict(), cfg=asdict(cfg),
                            step=step, args=vars(args)), path)
            print(f”  已保存 {path}”)
 
    dt = time.time() - t0
    print(f”\n完成 {step} 步，用时 {dt:.1f}s  ({step / max(dt, 1e-9):.1f} steps/s)”)
    path = os.path.join(args.out, f”danlm_{arch}_final.pt”)
    torch.save(dict(model=model.state_dict(), cfg=asdict(cfg), step=step,
                    args=vars(args)), path)
    print(f”最终模型: {path}”)
    if runner is not None:
        print(f”自博弈统计: {runner.stats}”)
        if hasattr(runner, ”close”):
            runner.close()
    return 0
 
if __name__ == ”__main__”:
    sys.exit(main())
```