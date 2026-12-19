原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660639&idx=1&sn=ee28165c995d564758165294d8d6edb3&chksm=87cc9a7cb0bb136af3635126a757922bfbe2a3321df1ff351595c3bda35f19dd09f00760306e

# 小白LLM入门实战-从0训练掼蛋大模型3：数据准备——从对局日志到训练样本

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-09 18:11

![封面图](小白LLM入门实战-从0训练掼蛋大模型3：数据准备——从对局日志到训练样本_img_01.jpg)


> 对应代码：`001-prepare_dataset.py`。本篇定义"一条训练样本"，并把一份人类可读的对局日志无损重建成数据集。

## 1. 一条样本 = 一个决策点

DMC 口径下，每个决策点产出一条样本：


```
x = (token_ids, seq_lens, hand, action, self_abs)
y = reward
 
# 轮末回填，队友同值
```

| 字段 | 形状 | dtype | 含义 |
| --- | --- | --- | --- |
| token_ids | (T,) | int16 | 决策时刻之前的全部公开流水 + 末尾 <Pself> |
| hand | (54,) | int8 | 决策时刻的手牌计数，0/1/2 |
| action | (80,) | int8 | 实际执行的那一个动作 |
| self_abs | () | int8 | 决策座位 |
| reward | () | float32 | ±1/±2/±3 |

一轮能产出多少条？例子日志里：


```
87 个流水条目
├─ 80 个决策（出牌/过牌）  ← 产生样本
├─ 1 个进贡 + 1 个还贡      ← 也是决策，也产生样本
└─ 6 个标记（3 次出完 + 3 次接风）← 不是决策，只贡献 token
→ 82 条样本，标签只有 {-1, +1} 两个值
```

完整一局（打到过 A）通常 5～15 轮，即数百到上千条。

## 2. 输入：一份对局日志

data/1.txt 是人类可读日志（节选）：


```
打 5（红桃5 为配牌），seed=20240501，两副牌每人 27 张，P0/P2 vs P1/P3
  ① 发牌：
     P0 (27张): H2 C2 H3 C3 C3 H4 H6 S6 D6 ...
  ② 进贡 / 还贡：
     进贡 P1 -> P0: HR  tokens:    HR
     还贡 P0 -> P1: H2  tokens:    H2
  ③ 出牌：
     t  0 P0 出牌  剩 20 张  ->   <7> S5 D5 H6 S6 S7 D7
     t  4 P0 过牌  剩 20 张  ->
     t 75 P2 出完牌          ->
     t 76 接风               ->
  ④ 出完顺序: 头游=P2  二游=P1  三游=P3
```

关键洞察：DMC 只需要被选中的动作，不需要合法动作集。所以不用重开环境，日志本身就够重建全部数据。

## 3. 重建流程


```
解析日志 ─► 重建初始手牌（发牌 + 进贡/还贡）
         ─► 逐事件推进：
              决策事件 → 先产出样本（用推进前的状态）→ 再扣手牌、追加 token
              标记事件 → 只追加 token
         ─► 读出完顺序 → 计算奖励 → 回填所有样本的 y
         ─► 三重对账
```

核心循环（简化）：


```
seq = [RANK_OFFSET + level_idx] + tokenize_tribute_records(tribute)
 
# 前缀
for ev in rd.events:
    if ev[”kind”] == ”wind”:
        seq += [WIND]; continue
    if ev[”kind”] == ”finished”:
        seq += tokenize_finished(ev[”player”]); continue
 
    p, ptype, main_rank, cards = parse_play_tokens(ev[”toks”])
    vec = encode_action(cards, ptype, main_rank)
    push(seq, p, vec)
 
# ① 先产出样本：token_ids = seq + []
    for c in cards:
        hands[p].remove(c)
 
# ② 再推进状态
    seq += tokenize_play(vec, p, level_idx)
```

顺序很重要：样本必须用决策前的序列和手牌，否则就是"看着答案做题"。

## 4. 三重对账

日志是人写的（或别的程序生成的），不能盲信：

| 检查 | 方法 |
| --- | --- |
| token 还原 | 把解析出的动作重新分词，与日志里的 token 逐个比对 |
| 手牌推进 | 每步重建的手牌数 vs 日志"剩 N 张" |
| 终局对账 | 重建的剩余手牌 vs 日志 ④ |

这一步真抓到过 bug：日志生成器的进贡实现漏了"收贡方加牌"。


```
[warn] P0 声明 27 张，日志实际 26 张；日志生成器未执行收贡，丢弃 HR 校正
```

脚本用"首手后剩余张数 + 出牌张数"反推初始手牌数，自动校正，并给出告警。

## 5. 进贡也是样本

进贡/还贡是真实决策（贡哪张、还哪张），DanLM 也让模型来做。编码为"单张动作"：


```
vec = encode_action([card], ”single”, rank_index(card))
# 进贡：序列只有前缀 <级数>
# 还贡：序列 = <级数> + 进贡记录
```

用 phase 字段区分：0=出牌、1=进贡、2=还贡。不想要可加 --no-tribute。

## 6. 跑一下


```
python3 001-prepare_dataset.py -i data/1.txt --print 3
```

输出（节选）：


```
样本总数 82   出牌 80  进贡 1  还贡 1
序列长度 T : mean=180.7  max=327  min=2
y 取值集合 : [-1.0, 1.0]
 
phase=进贡  决策者 P1  打 5  序列 T=2
x.token_ids : <5>
x.hand      : H2 H2 H5 H5 H6 HT HJ HA S3 S4 ...
x.action    :  主牌= 牌=HR
y (DMC)     : -1.0
 
phase=还贡  决策者 P0  打 5  序列 T=6
x.token_ids : <5>    HR
x.action    :  主牌=<2> 牌=H2
y (DMC)     : +1.0
 
phase=出牌  决策者 P0  打 5  序列 T=10
x.token_ids : <5>    HR    H2
x.action    :  主牌=<7> 牌=H6 S5 S6 S7 D5 D7
y (DMC)     : +1.0
```

P2 头游，P0 是队友，所以 P0 的样本是 +1，P1 是 −1——同一轮里 y 只取决于座位属于哪队。

## 7. 落盘格式


```
token_ids   (82, 327)  int16   右填充 0，配合 seq_lens
seq_lens    (82,)      int32
hand        (82, 54)   int8
action      (82, 80)   int8
self_abs    (82,)      int8
reward      (82,)      float32
phase/level/round_id   (82,)
```

两个取舍：

- NTP 数据不单独存。各决策点的序列互为前缀，逐条存会重复十几倍；训练时现场切 `x=tok[:-1], y=tok[1:]` 即可。
- 合法动作集默认不存（`--with-legal` 可选）。存的话体积涨约 N 倍，而 DMC 训练用不到。

## 8. 本篇小结

- 一个决策点一条样本；y 在轮末回填；同一轮标签只有 2 个值。
- DMC 不需要合法动作集，所以"日志即数据"。
- 先产出样本、再推进状态；对账防脏数据。

日志能提供的数据量有限。真正的数据来源是自博弈（第 9 篇）。在那之前，先把序列编码讲透——下一篇：分词器。

## 代码


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
001-prepare_dataset.py —— 从掼蛋对局日志生成 DanLM 训练数据集
 
输入：demo_full_game() 风格的文本日志（见 data/1.txt）
输出：.npz，每条样本就是一个 DMC transition
 
    x = (token_ids, seq_lens, hand, action, self_abs)
    y = reward
 
# 整轮 MC 回报，轮末回填，队友同值
 
设计要点
--------
1. DMC 只存「被选中的那一个」动作 action[80]，不存 (N,80) 的合法动作矩阵。
   因此本脚本**不需要**合法动作枚举器，可直接从日志无损重建 —— 这是它与
   ”需要环境”的数据管线相比最大的优势：日志即数据。
2. token_ids 逐事件增量拼接，O(T) 而非每步 O(T^2) 重编码。
3. 手牌从发牌 + 进贡重建，逐手扣除，最后与日志「剩余手牌」对账。
   日志生成器漏了「收贡方加牌」时会自动检测并按实际手牌数校正。
4. 进贡/还贡也是模型决策（DanLM 的 select_tribute_*），同样产出样本，
   用 phase 字段区分（0=出牌 1=进贡 2=还贡）。两种进贡的决策者都是 giver。
 
用法
----
    python3 prepare_dataset.py
 
# 处理 data/*.txt
    python3 prepare_dataset.py -i data/1.txt --print 3
 
# 打印前 3 条样本的 x/y
    python3 prepare_dataset.py -i data/1.txt --ntp
 
# 额外导出 NTP 序列
    python3 prepare_dataset.py -i data/1.txt --no-tribute
    python3 prepare_dataset.py -i data/1.txt --with-legal
 
# 附带合法动作集（简化枚举）
”””
 
from __future__ import annotations
 
import argparse
import glob
import json
import os
import re
import sys
from dataclasses import dataclass, field
 
try:
    import numpy as np
    HAVE_NP = True
except ImportError:
 
# 无 numpy 时降级为 JSON 输出
    np = None
    HAVE_NP = False
 
_HERE = os.path.dirname(os.path.abspath(__file__))
 
def _load(mod_name: str, filename: str):
    ”””按文件名加载同目录模块（文件名带编号，不能直接 import）”””
    import importlib.util
    spec = importlib.util.spec_from_file_location(mod_name, os.path.join(_HERE, filename))
    mod = importlib.util.module_from_spec(spec)
    sys.modules[mod_name] = mod
    spec.loader.exec_module(mod)
    return mod
 
gt = _load(”guandan_tokenizer”, ”002-guandan_tokenizer.py”)
 
# noqa: E402
 
# ---------------------------------------------------------------------------
# 1. 日志解析
# ---------------------------------------------------------------------------
 
RE_LEVEL = re.compile(r”打\s*(10|[2-9TJQKA])”)
RE_DEAL = re.compile(r”^\s*P(\d)\s*\(\s*(\d+)\s*张\)\s*:\s*(.*?)\s*$”)
RE_TRIB = re.compile(r”^\s*(进贡|还贡)\s*P(\d)\s*->\s*P(\d)\s*:\s*(\S+?)(?:\s+tokens:\s*(.*))?\s*$”)
RE_PLAY = re.compile(r”^\s*t\s*(\d+)\s+P(\d)\s+(出牌|过牌)\s+剩\s*(\d+)\s*张\s*->\s*(.+?)\s*$”)
RE_FINISH = re.compile(r”^\s*t\s*(\d+)\s+P(\d)\s+出完牌\s*->\s*(.+?)\s*$”)
RE_WIND = re.compile(r”^\s*t\s*(\d+)\s+接风\s*->\s*(.+?)\s*$”)
RE_ORDER = re.compile(r”出完顺序:\s*头游=P(\d)\s+二游=P(\d)\s+三游=P(\d)”)
RE_REMAIN = re.compile(r”^\s*P(\d)\s+剩\s*(\d+)\s*张\s*:\s*(.*?)\s*$”)
 
LEVEL_CHARS = {”T”: 10, ”J”: 11, ”Q”: 12, ”K”: 13, ”A”: 14}
 
def parse_level(s: str) -> int:
    return LEVEL_CHARS[s] if s in LEVEL_CHARS else int(s)
 
def parse_cards(s: str) -> list[int]:
    s = s.strip()
    return [gt.C(x) for x in s.split()] if s else []
 
@dataclass
class Round:
    name: str = ””
    level: int = 2
    deal: list[list[int]] = field(default_factory=list)
 
# 进贡前的 4 家手牌
    tribute: list[dict] = field(default_factory=list)
 
# {kind,giver,receiver,card,toks}
    events: list[dict] = field(default_factory=list)
 
# 有序事件流
    finish_order: list[int] = field(default_factory=list)
 
# [头游,二游,三游]
    remain: dict[int, list[int]] = field(default_factory=dict)
 
def parse_round(path: str) -> Round:
    rd = Round(name=os.path.basename(path))
    deal: dict[int, list[int]] = {}
    for line in open(path, encoding=”utf-8”):
        m = RE_LEVEL.search(line)
        if m and rd.level == 2:
            rd.level = parse_level(m.group(1))
        m = RE_DEAL.match(line)
        if m:
            deal[int(m.group(1))] = parse_cards(m.group(3))
            continue
        m = RE_TRIB.match(line)
        if m:
            rd.tribute.append(dict(kind=”give” if m.group(1) == ”进贡” else ”back”,
                                   giver=int(m.group(2)), receiver=int(m.group(3)),
                                   card=gt.C(m.group(4)),
                                   toks=m.group(5).split() if m.group(5) else None))
            continue
        m = RE_PLAY.match(line)
        if m:
            rd.events.append(dict(kind=”play”, t=int(m.group(1)), player=int(m.group(2)),
                                  remain=int(m.group(4)), toks=m.group(5).split()))
            continue
        m = RE_FINISH.match(line)
        if m:
            rd.events.append(dict(kind=”finished”, t=int(m.group(1)),
                                  player=int(m.group(2)), toks=m.group(3).split()))
            continue
        m = RE_WIND.match(line)
        if m:
            rd.events.append(dict(kind=”wind”, t=int(m.group(1)), toks=m.group(2).split()))
            continue
        m = RE_ORDER.search(line)
        if m:
            rd.finish_order = [int(m.group(i)) for i in (1, 2, 3)]
            continue
        m = RE_REMAIN.match(line)
        if m:
            rd.remain[int(m.group(1))] = parse_cards(m.group(3))
    if len(deal) != 4:
        raise ValueError(f”{path}: 发牌解析失败，只得到 {len(deal)} 家”)
    rd.deal = [deal[i] for i in range(4)]
    return rd
 
# ---------------------------------------------------------------------------
# 2. token 串 <-> 动作向量
# ---------------------------------------------------------------------------
 
def toks_to_ids(toks: list[str]) -> list[int]:
    inv = {v: i for i, v in enumerate(gt.TOKEN_ID_TO_STR)}
    return [inv[t] for t in toks]
 
def parse_play_tokens(toks: list[str]) -> tuple[int, str, int | None, list[int]]:
    ”””  [Rank] 牌...  ->  (player, play_type, main_rank, cards)”””
    player = gt.TOKEN_ID_TO_STR.index(toks[0]) - gt.PLAYER_OFFSET
    ptype = toks[1].strip(”<>”).lower()
    if ptype == ”pass”:
        return player, ”pass”, None, []
    rest = toks[2:]
    main_rank = None
    if ptype != ”jokerbomb”:
        main_rank = gt.TOKEN_ID_TO_STR.index(rest[0]) - gt.RANK_OFFSET
        rest = rest[1:]
    return player, ptype, main_rank, [gt.C(c) for c in rest]
 
def compute_rewards(finish_order: list[int]) -> dict[int, float]:
    ”””名次奖励：胜方 +k / 负方 -k，队友同值。k: 双上3 / 头游+三游2 / 头游+末游1”””
    first, second, third = finish_order
    mate = {0: 2, 2: 0, 1: 3, 3: 1}
    k = 3 if mate[first] == second else (2 if mate[first] == third else 1)
    winners = {first, mate[first]}
    return {p: (float(k) if p in winners else float(-k)) for p in range(4)}
 
# ---------------------------------------------------------------------------
# 3. 重建轨迹并产出样本
# ---------------------------------------------------------------------------
 
def post_tribute_hands(rd: Round, warn) -> list[list[int]]:
    ”””发牌 + 进贡/还贡 -> 出牌开始时的手牌；与日志『剩 N 张』对账并校正”””
    hands = [list(rd.deal[p]) for p in range(4)]
    received: dict[int, list[int]] = {p: [] for p in range(4)}
    for tr in rd.tribute:
        g, r, c = tr[”giver”], tr[”receiver”], tr[”card”]
        if c in hands[g]:
            hands[g].remove(c)
        else:
            warn(f”转移牌 {gt.card_str(c)} 不在 P{g} 手上，跳过扣除”)
        hands[r].append(c)
        received[r].append(c)
 
 
 
# 由日志『剩 N 张』反推初始手牌数（首手之后 = 剩 + 出的张数）
    inferred: dict[int, int] = {}
    for ev in rd.events:
        if ev[”kind”] != ”play”:
            continue
        p = ev[”player”]
        if p in inferred:
            continue
        _, ptype, _, cards = parse_play_tokens(ev[”toks”])
        inferred[p] = ev[”remain”] + len(cards)
 
    for p in range(4):
        want = inferred.get(p)
        if want is None or want == len(hands[p]):
            continue
        diff = len(hands[p]) - want
        if diff > 0 and received[p]:
            warn(f”P{p} 声明 {len(hands[p])} 张，日志实际 {want} 张；”
                 f”日志生成器未执行收贡，丢弃 {gt.card_str(received[p][-1])} 校正”)
            hands[p].remove(received[p][-1])
        else:
            warn(f”P{p} 声明 {len(hands[p])} 张，日志实际 {want} 张，无法自动校正”)
    return hands
 
def build_samples(rd: Round, with_tribute=True, with_legal=False, warn=print):
    level_idx = gt.level_rank_index(rd.level)
    rewards = compute_rewards(rd.finish_order) if rd.finish_order else {p: 0.0 for p in range(4)}
    hands = post_tribute_hands(rd, warn)
    samples: list[dict] = []
 
    def hand_vec(p):
        v = [0] * 54
        for c in hands[p]:
            v[c] += 1
        return v
 
    def push(seq, player, action_vec, phase, legal=None):
        samples.append(dict(
            token_ids=list(seq) + [gt.PLAYER_OFFSET + player],
            hand=hand_vec(player), action=list(action_vec), self_abs=player,
            reward=rewards[player], phase=phase, level=rd.level, legal=legal,
        ))
 
    base = [gt.RANK_OFFSET + level_idx]
 
# 前缀：<级数>
 
 
 
# ---- 进贡 / 还贡：也是模型决策，决策者都是 giver ----
    give = next((t for t in rd.tribute if t[”kind”] == ”give”), None)
    give_toks = (gt.tokenize_tribute_give(give[”giver”], give[”receiver”], give[”card”])
                 if give else [])
    if with_tribute:
        for tr in rd.tribute:
            g, r, c = tr[”giver”], tr[”receiver”], tr[”card”]
            vec = gt.encode_action([c], ”single”, gt.rank_index(c))
            if tr[”kind”] == ”give”:
                mine = give_toks
                seq_for = base
 
# 进贡时尚无进贡记录
            else:
                mine = gt.tokenize_tribute_back(g, r, c)
 
#  <收方> <还方> <牌>
                seq_for = base + give_toks
 
# 还贡时已知进贡记录
            if tr[”toks”] is not None and toks_to_ids(tr[”toks”]) != mine:
                warn(f”进贡 token 与官方分词器不一致: ”
                     f”{' '.join(tr['toks'])} vs {gt.vis_tokens(mine)}”)
            push(seq_for, g, vec, 1 if tr[”kind”] == ”give” else 2)
 
 
 
# 出牌阶段的前缀 = 级数 + 全部进贡记录
    seq = list(base) + gt.tokenize_tribute_records(
        [(t[”kind”], t[”giver”], t[”receiver”], t[”card”]) for t in rd.tribute])
 
    finished: set[int] = set()
    prev_cand = None
    n_pass = 0
    for ev in rd.events:
        if ev[”kind”] == ”wind”:
            seq += [gt.WIND]
            continue
        if ev[”kind”] == ”finished”:
            seq += gt.tokenize_finished(ev[”player”])
            finished.add(ev[”player”])
            prev_cand, n_pass = None, 0
            continue
 
        p, ptype, main_rank, cards = parse_play_tokens(ev[”toks”])
        vec = gt.encode_action(cards, ptype, main_rank)
 
 
 
# 校验：解码后再分词应还原日志里的 token
        re_tok = gt.tokenize_play(vec, p, level_idx)
        if re_tok != toks_to_ids(ev[”toks”]):
            warn(f”t{ev['t']} 还原不一致: {gt.vis_tokens(re_tok)} != {' '.join(ev['toks'])}”)
 
        cands = None
        legal = None
        if with_legal:
            cands = gt.all_candidates(hands[p], level_idx)
            pool = cands if prev_cand is None else \
                [c for c in cands if gt.can_beat(c, prev_cand)]
            legal = [gt.encode_action(c[2], c[0], c[1]) for c in pool]
            if prev_cand is not None:
                legal.append(gt.encode_action([], ”pass”))
        push(seq, p, vec, 0, legal)
 
 
 
# ---- 推进状态 ----
        for c in cards:
            if c in hands[p]:
                hands[p].remove(c)
            else:
                warn(f”t{ev['t']} P{p} 打出的 {gt.card_str(c)} 不在其手牌中”)
        if ev[”remain”] != len(hands[p]):
            warn(f”t{ev['t']} 手牌数不符: 日志剩 {ev['remain']}，重建 {len(hands[p])}”)
        seq += re_tok
 
        if ptype == ”pass”:
            n_pass += 1
            if prev_cand is not None and n_pass >= 4 - len(finished) - 1:
                prev_cand, n_pass = None, 0
        else:
            prev_cand, n_pass = None, 0
            if cands is not None:
 
# 供后续 can_beat 使用
                prev_cand = next((c for c in cands
                                  if c[0] == ptype and sorted(c[2]) == sorted(cards)), None)
                if prev_cand is None:
                    warn(f”t{ev['t']} 未在枚举结果中定位该手牌，后续 can_beat 可能不准”)
 
 
 
# ---- 对账：终局剩余手牌 ----
    for p in range(4):
        if p in rd.remain and sorted(hands[p]) != sorted(rd.remain[p]):
            warn(f”P{p} 终局手牌不符: 重建 {[gt.card_str(c) for c in hands[p]]} ”
                 f”vs 日志 {[gt.card_str(c) for c in rd.remain[p]]}”)
    return samples
 
# ---------------------------------------------------------------------------
# 4. 落盘
# ---------------------------------------------------------------------------
 
def to_arrays(samples: list[dict], round_ids: list[int]):
    tmax = max(len(s[”token_ids”]) for s in samples)
    n = len(samples)
    tok = np.zeros((n, tmax), dtype=np.int16)
    for i, s in enumerate(samples):
        tok[i, :len(s[”token_ids”])] = s[”token_ids”]
    legal_flat: list[list[float]] = []
    legal_off = [0]
    for s in samples:
        if s[”legal”]:
            legal_flat.extend(s[”legal”])
        legal_off.append(len(legal_flat))
    return dict(
        token_ids=tok,
        seq_lens=np.array([len(s[”token_ids”]) for s in samples], dtype=np.int32),
        hand=np.array([s[”hand”] for s in samples], dtype=np.int8),
        action=np.array([s[”action”] for s in samples], dtype=np.int8),
        self_abs=np.array([s[”self_abs”] for s in samples], dtype=np.int8),
        reward=np.array([s[”reward”] for s in samples], dtype=np.float32),
        phase=np.array([s[”phase”] for s in samples], dtype=np.int8),
        level=np.array([s[”level”] for s in samples], dtype=np.int8),
        round_id=np.array(round_ids, dtype=np.int32),
        legal_actions=(np.array(legal_flat, dtype=np.int8).reshape(-1, 80)
                       if legal_flat else np.zeros((0, 80), dtype=np.int8)),
        legal_offsets=np.array(legal_off, dtype=np.int64),
    )
 
def ntp_arrays(samples: list[dict], round_ids: list[int]):
    ”””每轮只保留「最长的一条完整序列」-> x=seq[:-1], y=seq[1:]
 
    注意：各决策点的序列互为前缀，逐条存会重复十几倍。真正训练时其实
    **不需要单独落盘 NTP 数据** —— 直接从样本的 token_ids 现场切
    x=token_ids[:-1]、y=token_ids[1:] 即可。这里导出只是方便离线检查。
    ”””
    best: dict[int, list[int]] = {}
    for s, rid in zip(samples, round_ids):
        if rid not in best or len(s[”token_ids”]) > len(best[rid]):
            best[rid] = s[”token_ids”]
    seqs = [best[k] for k in sorted(best)]
    tmax = max(len(q) for q in seqs) - 1
    x = np.zeros((len(seqs), tmax), dtype=np.int16)
    y = np.zeros((len(seqs), tmax), dtype=np.int16)
    for i, q in enumerate(seqs):
        x[i, :len(q) - 1] = q[:-1]
        y[i, :len(q) - 1] = q[1:]
    return x, y, np.array([len(q) - 1 for q in seqs], dtype=np.int32)
 
def save_json(path: str, samples: list[dict], round_ids: list[int], with_ntp=False):
    ”””无 numpy 时的降级输出：不 padding，token_ids 保持变长”””
    obj = dict(
        n=len(samples),
        token_ids=[s[”token_ids”] for s in samples],
        hand=[s[”hand”] for s in samples],
        action=[s[”action”] for s in samples],
        self_abs=[s[”self_abs”] for s in samples],
        reward=[s[”reward”] for s in samples],
        phase=[s[”phase”] for s in samples],
        level=[s[”level”] for s in samples],
        round_id=round_ids,
        legal_actions=[s[”legal”] for s in samples] if samples[0][”legal”] else [],
    )
    if with_ntp:
        best: dict[int, list[int]] = {}
        for s, rid in zip(samples, round_ids):
            if rid not in best or len(s[”token_ids”]) > len(best[rid]):
                best[rid] = s[”token_ids”]
        seqs = [best[k] for k in sorted(best)]
        obj[”ntp_x”] = [q[:-1] for q in seqs]
        obj[”ntp_y”] = [q[1:] for q in seqs]
    with open(path, ”w”, encoding=”utf-8”) as f:
        json.dump(obj, f, ensure_ascii=False)
 
# ---------------------------------------------------------------------------
# 5. 打印 / 统计
# ---------------------------------------------------------------------------
 
PHASE_NAME = {0: ”出牌”, 1: ”进贡”, 2: ”还贡”}
 
def show_action(v) -> str:
    cards: list[str] = []
    for i in range(54):
        cards += [gt.TOKEN_ID_TO_STR[5 + i]] * int(v[i])
    ti = max(range(11), key=lambda i: v[54 + i])
    ptype = gt.TOKEN_ID_TO_STR[59 + ti]
    if any(v[65:80]):
        ri = max(range(15), key=lambda i: v[65 + i])
        rank = gt.TOKEN_ID_TO_STR[71 + ri]
    else:
        rank = None
    return f”{ptype} 主牌={rank} 牌={' '.join(cards) if cards else '—'}”
 
def print_samples(samples, k):
    for s in samples[:k]:
        tk = s[”token_ids”]
        print(”─” * 96)
        print(f”phase={PHASE_NAME[s['phase']]}  决策者 P{s['self_abs']}  打 {s['level']}  ”
              f”序列 T={len(tk)}”)
        print(f”x.token_ids : {gt.vis_tokens(tk[:20])}”
              + (f”  …  {gt.vis_tokens(tk[-6:])}” if len(tk) > 20 else ””))
        print(f”x.seq_lens  : [{len(tk)}]”)
        print(f”x.self_abs  : [{s['self_abs']}]   → 相对化 1=Self 2=Right 3=Team 4=Left”)
        hv = s[”hand”]
        print(”x.hand      : ” + ” ”.join(
            gt.TOKEN_ID_TO_STR[5 + i] for i in range(54) for _ in range(int(hv[i]))))
        print(f”x.action    : {show_action(s['action'])}”)
        print(f”y (DMC)     : {s['reward']:+.1f}”)
 
def stats(samples, arrays):
    n = len(samples)
    ls = [len(s[”token_ids”]) for s in samples]
    ph = [s[”phase”] for s in samples]
    print(”=” * 96)
    print(f”样本总数 {n}   出牌 {ph.count(0)}  进贡 {ph.count(1)}  还贡 {ph.count(2)}”)
    print(f”序列长度 T : mean={sum(ls) / n:.1f}  max={max(ls)}  min={min(ls)}”)
    print(f”y 取值集合 : {sorted(set(s['reward'] for s in samples))}   ”
          f”← {n} 条样本只有 {len(set(s['reward'] for s in samples))} 个不同标签”)
    for key, v in arrays.items():
        if HAVE_NP and isinstance(v, np.ndarray):
            print(f”  {key:<14} shape={str(v.shape):<16} dtype={v.dtype}”)
    print(”=” * 96)
 
# ---------------------------------------------------------------------------
# 6. main
# ---------------------------------------------------------------------------
 
def main():
    ap = argparse.ArgumentParser(description=”从掼蛋日志生成 DanLM 训练数据集”)
    ap.add_argument(”-i”, ”--input”, nargs=”+”, default=[”data/*.txt”],
                    help=”日志文件或通配符（默认 data/*.txt）”)
    ap.add_argument(”-o”, ”--out”, default=”data/danlm_dataset.npz”)
    ap.add_argument(”--print”, type=int, default=0, metavar=”N”, help=”打印前 N 条样本的 x/y”)
    ap.add_argument(”--ntp”, action=”store_true”, help=”额外导出 NTP 序列（每轮去重）”)
    ap.add_argument(”--no-tribute”, action=”store_true”, help=”不生成进贡/还贡样本”)
    ap.add_argument(”--with-legal”, action=”store_true”,
                    help=”附带合法动作集（简化枚举，不含配牌百搭展开，N 偏小）”)
    ap.add_argument(”--quiet”, action=”store_true”)
    args = ap.parse_args()
 
    paths: list[str] = []
    for pat in args.input:
        hits = sorted(glob.glob(pat))
        paths.extend(hits if hits else ([pat] if os.path.exists(pat) else []))
    if not paths:
        print(f”未找到输入文件: {args.input}”, file=sys.stderr)
        return 1
 
    warns: list[str] = []
 
    def warn(msg):
        warns.append(msg)
        if not args.quiet:
            print(f”  [warn] {msg}”)
 
    all_samples: list[dict] = []
    round_ids: list[int] = []
    for rid, path in enumerate(paths):
        rd = parse_round(path)
        ss = build_samples(rd, with_tribute=not args.no_tribute,
                           with_legal=args.with_legal, warn=warn)
        if not args.quiet:
            print(f”{os.path.basename(path)}: 打 {rd.level}，出完顺序 {rd.finish_order}，”
                  f”产出 {len(ss)} 条样本”)
        all_samples += ss
        round_ids += [rid] * len(ss)
 
    os.makedirs(os.path.dirname(os.path.abspath(args.out)), exist_ok=True)
    if HAVE_NP:
        arrays = to_arrays(all_samples, round_ids)
        if args.ntp:
            x, y, ln = ntp_arrays(all_samples, round_ids)
            arrays[”ntp_x”], arrays[”ntp_y”], arrays[”ntp_len”] = x, y, ln
        np.savez_compressed(args.out, **arrays)
        stats(all_samples, arrays)
    else:
        args.out = re.sub(r”\.npz$”, ”.json”, args.out)
        save_json(args.out, all_samples, round_ids, args.ntp)
        stats(all_samples, {})
 
    print(f”已保存 → {args.out}”
          + (”” if HAVE_NP else ”（未安装 numpy，降级为 JSON；训练环境用 venv 可存 npz）”))
    if args.print:
        print_samples(all_samples, args.print)
    if warns:
        print(f”\n共 {len(warns)} 条告警（数据一致性问题）”)
    return 0
 
if __name__ == ”__main__”:
    sys.exit(main())
```