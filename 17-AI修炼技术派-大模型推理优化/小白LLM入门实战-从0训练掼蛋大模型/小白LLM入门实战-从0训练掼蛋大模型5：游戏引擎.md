原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660669&idx=1&sn=743c05a761effa71cc5dc0dd60e04c38&chksm=87cc9a5eb0bb134882e6ad9c62ffb33517b55d6677087920cd9a21fbcbb623642908e175123c

# 小白LLM入门实战-从0训练掼蛋大模型5：游戏引擎

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-10 16:37

![封面图](小白LLM入门实战-从0训练掼蛋大模型5：游戏引擎_img_01.jpg)


> 引擎的作用就是合法动作枚举与对局流程，也就是掼蛋时怎么玩的，有什么规则，如何比大小，判断输赢。对应代码：`003-guandan_engine.py`（约 550 行，纯 Python）。自博弈的数据全部来自它，引擎错一处，模型就学错一处。

## 1. 引擎要对外提供什么

只为模型服务，接口极简：


```
rnd = game.play_round()
 
# 发牌 + 进贡 + 确定首出
while not rnd.done:
    obs = rnd.get_observation()
 
# 当前决策者的观测
    rnd.step(idx)
 
# 执行 obs.legal_plays[idx]
rewards = rnd.rewards
 
# {0:+2, 1:-2, 2:+2, 3:-2}
game.finish_round(rnd)
 
# 升级、记录下一轮进贡
```

观测契约（与模型输入对齐）：

| 字段 | 形状 | 说明 |
| --- | --- | --- |
| player | int | 当前决策座位 |
| hand | (54,) int8 | 手牌计数 |
| legal_plays | (N, 80) int8 | 候选动作编码 |
| legal | list[Play] | 与上一行一一对应的结构化对象 |
| is_leading | bool | 是否领出 |

rnd.history 直接喂给分词器：(p, vec80) 出牌、(p, None) 出完、'subround' 一圈结束、'wind' 接风。

## 2. 一手牌：Play 与比大小


```
@dataclass(frozen=True)
class Play:
    ptype: str
 
# 11 种之一
    main_rank: int | None
 
# 主牌点数
    cards: tuple[int, ...]
    power: int
 
# 比大小的数值
```

点数大小：大王 202 > 小王 201 > 级牌 100 > A(12) > … > 2(0)。


```
def beats(a, b):
    if a.ptype == ”jokerbomb”: return b.ptype != ”jokerbomb”
    if b.ptype == ”jokerbomb”: return False
    if a.ptype == ”normalbomb”:
        if b.ptype == ”normalbomb”: return (a.size, a.power) > (b.size, b.power)
        if b.ptype == ”flushbomb”:  return a.size >= 6
 
# 6 张以上炸压同花顺
        return True
    if a.ptype == ”flushbomb”:
        if b.ptype == ”flushbomb”:  return a.power > b.power
        if b.ptype == ”normalbomb”: return b.size < 6
 
# 同花顺压 4/5 张炸
        return True
    if b.ptype in BOMB_LIKE: return False
    return a.ptype == b.ptype and a.size == b.size and a.power > b.power
```

一个函数就把第 1 篇的大小关系表完整编码了。

## 3. 合法动作枚举：难点全在配牌

配牌（红桃级牌）可以替代任意非王牌。核心是一个"借牌"函数：


```
def take(r, k, budget):
    ”””取点数 r 的 k 张：优先用自然牌，不够再用配牌”””
    have = nat[r]
 
# 点数 r 的自然牌（不含配牌）
    n_use = min(k, len(have))
    need = k - n_use
 
# 需要配牌补的张数
    if need > budget:
        return None
    return tuple(have[:n_use]) + (level_idx,) * need, need
```

所有牌型都由它组合：对/三/炸弹调一次，三带对调两次（第二次预算要减去第一次用掉的），连对/飞机/顺子沿连续段累加。

例：打 2，手牌 H2 S5 C5 D5（H2 是配牌）：


```
single  2   [H2]
single  5   [S5]  single 5 [C5]  single 5 [D5]
double  5   [S5 C5]
triple  5   [S5 C5 D5]
normalbomb 5 [S5 C5 D5 H2]      ← 配牌补成 4 张炸
```

三张 5 + 一张配牌 = 炸弹。这是手工特征时代 DanZero 专门加"配牌 flag"的原因；在我们这里，它直接体现在候选动作里。

一个真实 bug：最初同花顺的写法是"遇到配牌位置就当自然牌用"，同时缺牌时又用配牌补——同一张配牌被用了两次，跑自检时 list.remove(x): x not in list。修正：


```
for i in range(5):
    c = s * 13 + start + i
    if c != level_idx and counts[c] > 0:
        cards.append(c)
    else:
        missing += 1
 
# 配牌自身的位置也计入”缺”，统一走预算
if missing <= wild_n:
    out.append(Play(”flushbomb”, start + 4, tuple(cards + [level_idx]*missing), ...))
```

## 4. 规范化：动作空间压缩 4 倍

同点数不同花色的组合（如 S5 C5 与 C5 D5 两个对子）对胜负几乎等价。我们只保留一种（优先 H→S→C→D 顺序的前几张），只有同花顺按花色单独枚举。

|  | 开局合法动作数 |
| --- | --- |
| 官方引擎（全枚举） | 235～996 |
| 本引擎（规范化） | 峰值 240 |

收益：每步 forward 的动作维缩小数倍，CPU 训练快得多。代价：丢失"保留哪种花色以凑同花顺"的细微选择。官方 DanLM 模型在本引擎上仍然 100% 胜规则 bot（第 10 篇），说明这个简化可接受。

## 5. 一轮的流程

step() 只做三件事：


```
def step(self, idx):
    p, play = self.current, self._last_legal[idx]
    if play.ptype == ”pass”:
        self.history.append((p, PASS.vec80())); self.passes += 1
    else:
        for c in play.cards: self.hands[p].remove(c)
        self.history.append((p, play.vec80()))
        self.lead_play, self.lead_player, self.passes = play, p, 0
 
    if not self.hands[p]:
 
# ① 出完：记名次，下家接风
        self.finish_order.append(p)
        self.history.append((p, None))
        self.history.append(”wind”)
        ...
    elif self.lead_play and self.passes >= len(self.active) - 1:
        self.history.append(”subround”)
 
# ② 一圈结束：领出者重新领出
        self.current = self.lead_player; self.lead_play = None
    else:
        self.current = 下一个还有牌的人
 
# ③ 正常轮转
```

终止条件：三家出完，或同一队两人都出完。

第二个真实 bug：最初断言"一轮至少 3 人出完"，结果双上时只有 2 人出完就结束，断言失败，奖励函数也越界。这就是 level_up_k 里要处理"对家不在出完名单中"的原因。

## 6. 一局：进贡与升级


```
def finish_round(self, rnd):
    k = level_up_k(rnd.finish_order)
    self.team_levels[TEAM[first]] += k
    self._prev = dict(first=first, last=last_place(fo), double_down=(k == 3), ...)
    if self.team_levels[team] > 14: self.over = True
```

下一轮开局时，_tribute() 按规则处理：末游贡最大牌（配牌除外）、头游还最小牌、双下两人都贡、握两张大王抗贡。当前进贡由规则执行，不经过模型。

## 7. 自检：用不变量兜底


```
[自检] 30 局 / 331 轮 / 45442 个决策点
[自检] 合法动作数峰值 N = 240
[自检] 全部通过：轮轮终止、牌数守恒、序列可分词
[自检] 耗时 3.1s
```

四条不变量：

1. 每轮一定终止；
2. 出完顺序无重复；
3. 已出牌 + 剩余手牌 = 108 张；
4. `history` 喂给分词器，所有 token 都在 0～90 内。

随机策略最容易走到奇怪的分支，用它跑几万个决策点，比手写用例更能抓 bug。

## 8. 本篇小结

- 引擎接口只有 `get_observation / step / rewards`，观测与模型输入一一对应。
- 配牌靠"借牌预算"统一处理；同一张配牌不能用两次。
- 规范化把动作空间压缩约 4 倍，是 CPU 可训练的前提之一。
- 用不变量 + 随机策略做自检。

下一篇进入模型：token、手牌、动作怎么变成向量。

---

---

## 附录：本篇代码

> 依赖：`torch>=2.2`、`numpy`；第 10 篇的 Web 服务另需 `fastapi`、`uvicorn`、`pydantic`。所有 `00x-*.py` 需放在同一目录，彼此按文件名加载。

### 003-guandan_engine.py

完整源码，共 545 行。运行：python3 003-guandan_engine.py

# 自检


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
003-guandan_engine.py —— 掼蛋游戏引擎（纯 Python，无第三方依赖）
 
为自博弈提供环境。输出与 DanLM 的数据契约对齐：
 
    obs.player          当前决策座位 0..3
    obs.hand            (54,) int8    手牌计数，取值 0/1/2（两副牌）
    obs.legal_plays     (N,80) int8   候选动作，80 维 = 牌(54)+牌型(11)+主牌点数(15)
    obs.is_leading      是否领出
 
    rnd.history         可直接喂给 002 的 tokenize_state 的列表
                        元素：(player, vec80) / (player, None)=出完 / 'subround'=一圈结束 / 'wind'=接风
 
规则口径（与 002 及官方引擎实测一致）
-----------------------------------
* A 可作 1：允许 A2345 顺子、A23 连对、A2 飞机（最小）
* 红桃级牌 = 配牌（百搭），可替代任意非王牌；不可替王
* 级牌（全部四门花色的级牌点数）大于 A，小于小王
* 大小：天王炸 > 6 张及以上炸弹 > 同花顺 > 5 张及以下炸弹 > 普通牌型
* 普通牌型：同牌型、同张数、比主牌点数
* 接风：出完牌者下家领出（与 001 数据一致）
* 一轮终止：三家出完，或同一方两人都出完
* 简化：一局中双方级数各自推进，但**每轮只用一个级数**（= 该轮首出方所在队的级数）
  作为本轮的级牌/配牌口径，与 tokenize_state 只接受单个 level 的契约一致。
 
用法
----
    python3 003-guandan_engine.py
 
# 自检：随机策略跑若干局
”””
 
from __future__ import annotations
 
import os
import random
import sys
from dataclasses import dataclass, field
from typing import Iterable, Sequence
 
import numpy as np
 
def _load(mod_name: str, filename: str):
    import importlib.util
    here = os.path.dirname(os.path.abspath(__file__))
    spec = importlib.util.spec_from_file_location(mod_name, os.path.join(here, filename))
    mod = importlib.util.module_from_spec(spec)
    sys.modules[mod_name] = mod
    spec.loader.exec_module(mod)
    return mod
 
gt = _load(”guandan_tokenizer”, ”002-guandan_tokenizer.py”)
 
DIM_CARDS = 54
SB, HR = 52, 53
MATE = {0: 2, 2: 0, 1: 3, 3: 1}
TEAM = {0: 0, 2: 0, 1: 1, 3: 1}
 
# ---------------------------------------------------------------------------
# 1. 牌 / 点数大小
# ---------------------------------------------------------------------------
 
def rank_index(c: int) -> int:
    ”””2..A -> 0..12，小王 13，大王 14”””
    return gt.rank_index(c)
 
def rank_power(r: int, level_idx: int) -> int:
    ”””大王 202 > 小王 201 > 级牌 100 > A(12) > ... > 2(0)”””
    if r == 14:
        return 202
    if r == 13:
        return 201
    if r == level_idx:
        return 100
    return r
 
def is_wild(c: int, level_idx: int) -> bool:
    return c == level_idx
 
# ---------------------------------------------------------------------------
# 2. 一手牌
# ---------------------------------------------------------------------------
 
@dataclass(frozen=True)
class Play:
    ptype: str
 
# gt.PLAY_TYPES 之一
    main_rank: int | None
 
# 主牌点数索引（天王炸为 None）
    cards: tuple[int, ...]
    power: int
 
# 比大小用
    size: int = 0
 
# 张数
 
    def __post_init__(self):
        object.__setattr__(self, ”size”, len(self.cards))
 
    def vec80(self) -> list[float]:
        return gt.encode_action(list(self.cards), self.ptype, self.main_rank)
 
PASS = Play(”pass”, None, (), -10 ** 6)
 
BOMB_LIKE = (”normalbomb”, ”flushbomb”, ”jokerbomb”)
 
def beats(a: Play, b: Play) -> bool:
    ”””a 能否压过 b”””
    if a.ptype == ”pass”:
        return False
    if a.ptype == ”jokerbomb”:
        return b.ptype != ”jokerbomb”
    if b.ptype == ”jokerbomb”:
        return False
    if a.ptype == ”normalbomb”:
        if b.ptype == ”normalbomb”:
            return (a.size, a.power) > (b.size, b.power)
        if b.ptype == ”flushbomb”:
            return a.size >= 6
 
# 6 张及以上炸弹可压同花顺
        return True
    if a.ptype == ”flushbomb”:
        if b.ptype == ”flushbomb”:
            return a.power > b.power
        if b.ptype == ”normalbomb”:
            return b.size < 6
 
# 同花顺可压 4/5 张炸
        return True
    if b.ptype in BOMB_LIKE:
        return False
    return a.ptype == b.ptype and a.size == b.size and a.power > b.power
 
# ---------------------------------------------------------------------------
# 3. 合法动作枚举（含配牌百搭）
# ---------------------------------------------------------------------------
 
# 连续牌型的 rank 序列（含 A 作 1 的环绕）
def _runs(n: int, wrap: bool):
    out = [[(s + i) % 13 for i in range(n)] for s in range(0, 13 - n + 1)]
    if wrap:
        out.append([(12 + i) % 13 for i in range(n)])
    return out
 
CONSEC = {
    ”straight”: (1, _runs(5, True)),
 
# 顺子 5 连
    ”tube”: (2, _runs(3, True)),
 
# 连对 3 连对
    ”plate”: (3, _runs(2, True)),
 
# 飞机 2 连三
}
 
def enumerate_plays(counts: Sequence[int], level_idx: int) -> list[Play]:
    ”””枚举手牌全部可选牌型（不含 pass）。配牌按需用量，不浪费。”””
    wild_n = int(counts[level_idx]) if 0 <= level_idx < 13 else 0
 
 
# 各点数的自然牌（不含配牌），按 card_int 升序 = H,S,C,D
    nat: list[list[int]] = [[] for _ in range(13)]
    for r in range(13):
        for s in range(4):
            c = s * 13 + r
            if c == level_idx:
                continue
            nat[r] += [c] * int(counts[c])
 
    out: list[Play] = []
 
    def take(r: int, k: int, budget: int):
        ”””取点数 r 的 k 张：优先自然牌，不足用配牌。返回 (cards, 用掉的配牌数) 或 None”””
        have = nat[r]
        n_use = min(k, len(have))
        need = k - n_use
        if need > budget:
            return None
        return tuple(have[:n_use]) + (level_idx,) * need, need
 
    def pw(r: int) -> int:
        return rank_power(r, level_idx)
 
 
 
# --- 单张：手上每种牌各一个动作（保留”打哪张”的选择，含是否消耗配牌）---
    for c in range(DIM_CARDS):
        if counts[c]:
            r = rank_index(c)
            out.append(Play(”single”, r, (c,), pw(r)))
 
 
 
# --- 同点数组合：对 / 三 / 炸弹(4..8 张) ---
    for r in range(13):
        total = len(nat[r]) + wild_n
        for k in (2, 3):
            if total >= k:
                got = take(r, k, wild_n)
                if got:
                    out.append(Play(”double” if k == 2 else ”triple”, r, got[0], pw(r)))
        for k in range(4, min(8, total) + 1):
            got = take(r, k, wild_n)
            if got:
                out.append(Play(”normalbomb”, r, got[0], pw(r)))
 
 
 
# --- 三带对 ---
    for r3 in range(13):
        g3 = take(r3, 3, wild_n)
        if not g3:
            continue
        for r2 in range(13):
            if r2 == r3:
                continue
            g2 = take(r2, 2, wild_n - g3[1])
            if g2:
                out.append(Play(”fullhouse”, r3, g3[0] + g2[0], pw(r3)))
 
 
 
# --- 连对 / 飞机 / 顺子 ---
    for ptype, (per, runs) in CONSEC.items():
        for run in runs:
            cards: list[int] = []
            used = 0
            ok = True
            for r in run:
                got = take(r, per, wild_n - used)
                if not got:
                    ok = False
                    break
                cards += list(got[0])
                used += got[1]
            if not ok:
                continue
            main = run[-1]
 
 
# A 作 1 的环绕牌型是最小的（与 002 的口径一致）
            power = -1 if (run[0] == 12 and ptype == ”straight”) else pw(main)
            out.append(Play(ptype, main, tuple(cards), power))
 
 
 
# --- 同花顺：5 张同花色连续，配牌可补缺（配牌取该花色）---
    for s in range(4):
        for start in range(0, 13 - 5 + 1):
            cards, missing = [], 0
            for i in range(5):
                c = s * 13 + start + i
 
 
# 配牌（红桃级牌）本身也要占用配牌预算，不能既当自然牌又当百搭
                if c != level_idx and counts[c] > 0:
                    cards.append(c)
                else:
                    missing += 1
            if missing <= wild_n:
                out.append(Play(”flushbomb”, start + 4,
                                tuple(cards + [level_idx] * missing), pw(start + 4)))
 
 
 
# --- 天王炸：双小王 + 双大王 ---
    if counts[SB] >= 2 and counts[HR] >= 2:
        out.append(Play(”jokerbomb”, None, (SB, SB, HR, HR), 999))
 
 
 
# 去重（配牌替换可能产生相同组合）
    seen, uniq = set(), []
    for p in out:
        key = (p.ptype, p.main_rank, tuple(sorted(p.cards)))
        if key in seen:
            continue
        seen.add(key)
        uniq.append(p)
    return uniq
 
# ---------------------------------------------------------------------------
# 4. 观测
# ---------------------------------------------------------------------------
 
@dataclass
class Obs:
    player: int
    hand: np.ndarray
 
# (54,) int8
    legal: list[Play]
 
# 与 legal_plays 行一一对应
    legal_plays: np.ndarray
 
# (N,80) int8
    is_leading: bool
    finish_order: list[int]
 
# ---------------------------------------------------------------------------
# 5. 一轮
# ---------------------------------------------------------------------------
 
class Round:
    ”””一轮掼蛋。level 决定级牌/配牌。”””
 
    def __init__(self, level: int, hands: Sequence[Sequence[int]], first_player: int,
                 team_levels: tuple[int, int] = (2, 2), tribute_records: Iterable = ()):
        self.level = int(level)
        self.level_idx = self.level - 2
        self.hands = [sorted(int(c) for c in h) for h in hands]
        self.first_player = int(first_player)
        self.team_levels = tuple(team_levels)
        self.tribute_records = list(tribute_records)
 
        self.current = self.first_player
        self.lead_play: Play | None = None
 
# 本圈要压的牌
        self.lead_player: int | None = None
        self.passes = 0
        self.finish_order: list[int] = []
        self.history: list = []
 
# 供 tokenize_state 使用
        self.done = False
        self._last_legal: list[Play] = []
 
 
 
# -- 基本查询 --
    def _counts(self, p: int) -> list[int]:
        v = [0] * DIM_CARDS
        for c in self.hands[p]:
            v[c] += 1
        return v
 
    @property
    def active(self) -> list[int]:
        return [p for p in range(4) if self.hands[p]]
 
    def legal_actions(self, p: int) -> list[Play]:
        ”””领出：全部牌型；跟牌：能压过的 + 过牌”””
        cands = enumerate_plays(self._counts(p), self.level_idx)
        if self.lead_play is None:
            return cands
        out = [c for c in cands if beats(c, self.lead_play)]
        out.append(PASS)
        return out
 
    def get_observation(self, player: int | None = None) -> Obs:
        p = self.current if player is None else player
        legal = self.legal_actions(p)
        self._last_legal = legal
        mat = np.zeros((len(legal), gt.DIM_ACTION), dtype=np.int8)
        for i, pl in enumerate(legal):
            mat[i] = np.asarray(pl.vec80(), dtype=np.int8)
        return Obs(player=p,
                   hand=np.asarray(self._counts(p), dtype=np.int8),
                   legal=legal, legal_plays=mat,
                   is_leading=self.lead_play is None,
                   finish_order=list(self.finish_order))
 
 
 
# -- 推进 --
    def step(self, idx: int, player: int | None = None) -> None:
        p = self.current if player is None else player
        play = self._last_legal[idx]
 
        if play.ptype == ”pass”:
            self.history.append((p, PASS.vec80()))
            self.passes += 1
        else:
            for c in play.cards:
                self.hands[p].remove(c)
            self.history.append((p, play.vec80()))
            self.lead_play, self.lead_player, self.passes = play, p, 0
 
 
 
# ① 出完牌
        if not self.hands[p]:
            self.finish_order.append(p)
            self.history.append((p, None))
            rest = self.active
            if rest:
                step = min((q - p) % 4 for q in rest)
                self.current = (p + step) % 4
                self.history.append(”wind”)
 
# 接风：下家领出
                self.lead_play, self.lead_player, self.passes = None, None, 0
            self._check_done()
            return
 
 
 
# ② 一圈结束：其余人都过牌
        others = len(self.active) - 1
 
# 自己还在场
        if self.lead_play is not None and self.passes >= max(1, others):
            self.history.append(”subround”)
 
# 一圈结束，领出者重新领出
            self.current = self.lead_player
            self.lead_play, self.lead_player, self.passes = None, None, 0
        else:
            step = min((q - p) % 4 for q in self.active if q != p)
            self.current = (p + step) % 4
 
        self._check_done()
 
    def _check_done(self):
        fin = set(self.finish_order)
        if len(fin) >= 3 or {0, 2} <= fin or {1, 3} <= fin:
            self.done = True
 
    def team_of(self, p: int) -> int:
        return TEAM[p]
 
    @property
    def rewards(self) -> dict[int, float]:
        return compute_rewards(self.finish_order)
 
def level_up_k(finish_order: Sequence[int]) -> int:
    ”””头游方升几级：对家二游3 / 三游2 / 末游或未出完1”””
    if len(finish_order) < 2:
        return 1
    first = finish_order[0]
    mate = MATE[first]
    if mate in finish_order:
        pos = finish_order.index(mate)
        return 3 if pos == 1 else (2 if pos == 2 else 1)
    return 1
 
# 对家未出完 -> 末游
 
def last_place(finish_order: Sequence[int]) -> int:
    ”””末游：未出完者优先，否则名次最后一位”””
    fin = set(finish_order)
    rest = [p for p in range(4) if p not in fin]
    return rest[0] if rest else finish_order[-1]
 
def compute_rewards(finish_order: Sequence[int]) -> dict[int, float]:
    ”””胜方 +k / 负方 -k，队友同值”””
    if len(finish_order) < 2:
        return {p: 0.0 for p in range(4)}
    k = level_up_k(finish_order)
    first = finish_order[0]
    win = {first, MATE[first]}
    return {p: (float(k) if p in win else float(-k)) for p in range(4)}
 
# ---------------------------------------------------------------------------
# 6. 一局（多轮 + 升级 + 进贡）
# ---------------------------------------------------------------------------
 
class Game:
    def __init__(self, seed: int | None = None, start_level: int = 2, max_rounds: int = 200):
        self.rng = random.Random(seed)
        self.team_levels = [start_level, start_level]
        self.round_no = 0
        self.over = False
        self.max_rounds = max_rounds
        self._prev: dict | None = None
 
# {'first': 头游, 'last': 末游, 'double_down': bool}
 
    def _deal(self) -> list[list[int]]:
        deck = list(range(DIM_CARDS)) * 2
        self.rng.shuffle(deck)
        return [sorted(deck[i * 27:(i + 1) * 27]) for i in range(4)]
 
    def _tribute(self, hands: list[list[int]]) -> tuple[list[tuple], int]:
        ”””进贡/还贡。返回 (records, first_player)。record=(kind,giver,receiver,card)”””
        recs: list[tuple] = []
        if self._prev is None:
            return recs, self.rng.randrange(4)
 
        winner, loser = self._prev[”first”], self._prev[”last”]
        lvl = self.team_levels[TEAM[winner]]
        li = lvl - 2
        first = winner
 
# 头游先出
 
        def biggest(p):
            pool = [c for c in hands[p] if not is_wild(c, li)]
            pool = pool or list(hands[p])
            return max(pool, key=lambda c: (rank_power(rank_index(c), li), c))
 
        def smallest(p):
            return min(hands[p], key=lambda c: (rank_power(rank_index(c), li), c))
 
 
 
# 抗贡：末游方持双大王
        if self._prev.get(”double_down”):
            givers = [p for p in range(4) if TEAM[p] == self._prev[”losers_team”]]
        else:
            givers = [loser]
        for g in givers:
            if hands[g].count(SB) >= 2 and hands[g].count(HR) >= 2:
                recs.append((”anti”, g, g, HR))
                continue
            card = biggest(g)
            hands[g].remove(card)
            hands[winner].append(card)
            recs.append((”give”, g, winner, card))
 
 
# 还贡：头游给每个进贡者还一张小牌
        for kind, g, w, card in [r for r in recs if r[0] == ”give”]:
            if not hands[winner]:
                break
            back = smallest(winner)
            hands[winner].remove(back)
            hands[g].append(back)
            recs.append((”back”, winner, g, back))
        for p in range(4):
            hands[p] = sorted(hands[p])
        return recs, first
 
    def play_round(self) -> Round:
        hands = self._deal()
        recs, first = self._tribute(hands)
        level = self.team_levels[TEAM[first]]
 
# 本轮级牌口径 = 首出方所在队级数
        rnd = Round(level, hands, first, tuple(self.team_levels), tribute_records=recs)
        self.round_no += 1
        return rnd
 
    def finish_round(self, rnd: Round) -> bool:
        fo = rnd.finish_order
        if not fo:
            return False
        first = fo[0]
        team = TEAM[first]
        k = level_up_k(fo)
        self.team_levels[team] += k
        self._prev = dict(first=first, last=last_place(fo), double_down=(k == 3),
                          losers_team=1 - team)
        if self.team_levels[team] > 14 or self.round_no >= self.max_rounds:
            self.over = True
        return self.over
 
# ---------------------------------------------------------------------------
# 7. 自检
# ---------------------------------------------------------------------------
 
def _selfcheck(n_games: int = 30, n_rounds: int = 200, seed: int = 0):
    rng = random.Random(seed)
    tot_rounds = tot_dec = 0
    maxN = 0
    for gi in range(n_games):
        g = Game(seed=seed + gi)
        r = 0
        while r < n_rounds and not g.over:
            r += 1
            rnd = g.play_round()
            steps = 0
            while not rnd.done and steps < 4000:
                steps += 1
                obs = rnd.get_observation()
                maxN = max(maxN, obs.legal_plays.shape[0])
                rnd.step(rng.randrange(obs.legal_plays.shape[0]))
            assert rnd.done, f”一轮未终止 (game {gi}, round {r})”
 
 
# 一方双上时只有 2 人出完即终止
            assert len(rnd.finish_order) >= 2, f”出完顺序异常: {rnd.finish_order}”
            assert len(set(rnd.finish_order)) == len(rnd.finish_order), ”出完顺序有重复”
 
 
# 手牌守恒
            played = 0
            for e in rnd.history:
                if isinstance(e, tuple) and e[1] is not None:
                    played += int(np.asarray(e[1])[:54].sum())
            assert played + sum(len(h) for h in rnd.hands) == 108, ”牌数不守恒”
 
 
# token 序列可分词
            toks = gt.tokenize_state(rnd.level, rnd.tribute_records, rnd.history, 0)
            assert all(0 <= t < gt.VOCAB_SIZE for t in toks)
            tot_dec += len([e for e in rnd.history if isinstance(e, tuple) and e[1] is not None])
            if g.finish_round(rnd):
                break
        tot_rounds += r
    print(f”[自检] {n_games} 局 / {tot_rounds} 轮 / {tot_dec} 个决策点”)
    print(f”[自检] 合法动作数峰值 N = {maxN}”)
    print(”[自检] 全部通过：轮轮终止、牌数守恒、序列可分词”)
 
if __name__ == ”__main__”:
    import time
    t0 = time.time()
    _selfcheck()
    print(f”[自检] 耗时 {time.time() - t0:.1f}s”)
```