原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660665&idx=1&sn=ee075b025877f07a84126e5c493bf846&chksm=87cc9a5ab0bb134c93fd17fbc44d8bbc4788edffca9026c39a4a470b44dab8f027658f6834ef

# 小白LLM入门实战-从0训练掼蛋大模型4：Tokenizer

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-10 14:53

![封面图](小白LLM入门实战-从0训练掼蛋大模型4：Tokenizer_img_01.jpg)


> 对应代码：`002-guandan_tokenizer.py`。目标：一份与官方 DanLM 分词器逐 token 一致的纯 Python 实现。

## 1. 设计原则

| 原则 | 做法 |
| --- | --- |
| 零领域知识 | 只编码"谁在什么级别下出了什么"，不算剩余牌等统计量 |
| 无损可读 | token 序列可完整还原牌局，可直接打印 |
| 结构统一 | 出牌、过牌、进贡、出完、接风、分圈，全在一个词表里 |
| 因果可学 | 严格按时间顺序拼接，适配 next-token prediction |

## 2. 词表（91 个）

| id | token | 数量 | 说明 |
| --- | --- | --- | --- |
| 0 | <pad> | 1 | 填充 |
| 1–4 | <P0>～<P3> | 4 | 座位 |
| 5–58 | H2…HAS2…SAC2…CAD2…DASBHR | 54 | 具体牌，id = 5 + card_int |
| 59–69 | <Pass><Single> … <Jokerbomb> | 11 | 牌型 |
| 70 | <Finished> | 1 | 出完 |
| 71–85 | <2>…<A><SB><HR> | 15 | 主牌点数 |
| 86–90 | <tri_give><tri_back><tri_oppo><sub><wind> | 5 | 进贡/还贡/双下进贡/分圈/接风 |

牌的编号：card_int = 花色×13 + 点数，花色顺序 H、S、C、D；52=小王，53=大王。


```
SUITS = (”H”, ”S”, ”C”, ”D”)
RANK_CHARS = (”2”,”3”,”4”,”5”,”6”,”7”,”8”,”9”,”T”,”J”,”Q”,”K”,”A”)
def card_int(suit, rank): return SUITS.index(suit) * 13 + RANK_CHARS.index(rank)
# H5 → 0*13+3 = 3 → token 8
```

## 3. 一手牌 = <谁> <牌型> <主牌点数> 牌1 牌2 …

例：P1 出连对 334455（打 2）：


```
tokens = [2, 64, 74, 6, 19, 7, 20, 8, 21]
           <5> H3 S3 H4 S4 H5 S5
```

三级解耦：牌型（抽象语义）、主牌点数（比大小的依据）、具体牌（花色，同花顺/配牌需要）分开，模型可以在不同粒度上学习。

主牌点数的取法：

| 牌型 | 主牌点数 |
| --- | --- |
| 单/对/三/炸弹 | 自身点数 |
| 三带对 | 三同张的点数 |
| 顺子/连对/飞机/同花顺 | 最大那张 |
| 天王炸 | 不输出 |
| 过牌 | 只有 <Pi> <Pass> 两个 token |

```
def tokenize_play(play, player_abs, level_idx=0):
    cards, play_type, main_rank = decode_action(play)
    out = [PLAYER_OFFSET + player_abs, PTYPE_OFFSET + PLAY_TYPES.index(play_type)]
    if play_type == ”pass”:
        return out
    if play_type != ”jokerbomb”:
        out.append(RANK_OFFSET + main_rank)
    out += [card_token(c) for c in order_cards_in_play(_counts(cards), play_type,
                                                      main_rank, level_idx)]
    return out
```

## 4. 规范化排序

同一手牌必须只有一种 token 串，否则模型要额外学"顺序无关"。规则：

- 普通牌型：点数升序，同点数按花色 H→S→C→D，王在最后。
- 连续牌型：按连续段从小到大，`A2345` 中 A 排最前。
- 多组牌型（三带对/连对/飞机）中，配牌（红桃级牌）排在它所补位的那组末尾。


```
顺子 A2345（乱序输入 H5 H2 HA H3 H4）→  <5> HA H2 H3 H4 H5
```

## 5. 状态序列 = 前缀 + 流水 + 查询位


```
<级数> [进贡记录…] [逐手流水…]
```

例（打 5，P1 进贡大王给 P0，P0 还 H2，P0 首出连对，轮到 P1）：


```
<5>    HR    H2
  <7> S5 D5 H6 S6 S7 D7
                                          ← 查询位
```

放在最后是整个设计的关键：因果 Transformer 最后一个位置天然聚合全部历史，取它的隐状态就是"当前决策者视角"的表征。同一局面换个人决策，只有最后一个 token 不同。

进贡记录格式（每条 4 个 token）：


```
<收方> <进贡方> <牌>      进贡
 <收方> <还贡方> <牌>      还贡
       HR         抗贡：自己给自己进贡大王
```

## 6. 一个踩出来的坑： 到底是什么

最初根据名字猜  是"配牌标志"。拿官方引擎随机跑一轮做对拍，结果对不上：


```
002 len 429   official len 453   相同: False
```

差 24 个 token。逐条二分定位，发现官方引擎的流水里有字符串标记 'subround'：


```
4  P0 Normalbomb
 5  P1 Pass
 6  P2 Pass
 7  P3 Pass
 8  MARKER 'subround'     ← 一圈结束、领出者重新领出之前
 9  P0 Fullhouse
```

结论：是"一圈结束"的分界符，每轮约 20 多个。补上后：


```
elif entry == ”subround”:
    toks += [SUB]
```

再对拍 10 局 × 4 个座位：40/40 完全一致。教训：逆向别人的格式，命名只能当线索，必须用实测数据对拍。

## 7. 长度有多长

| 场景 | token 数 |
| --- | --- |
| 开局空历史 | 2（<级数> <Pself>） |
| 一轮中位 | ~180～250 |
| 一轮最长（实测） | ~550 |
| 模型上限 max_seq_len | 1280 |

平均约 4～5 token/手。序列粒度是一轮，跨轮信息只通过前缀里的级数传递。

## 8. 必备工具：vis_tokens


```
print(vis_tokens([71, 1, 63, 80, 14, 40, 53, 8, 5]))
# <2>    HJ CJ DJ H5 H2
```

调试序列模型，九成时间花在"看数据对不对"。能把 token 打印成牌面，排查效率差一个数量级。

## 9. 本篇小结

- 91 词表：座位 4 + 牌 54 + 牌型 11 + 点数 15 + 事件 6 + PAD。
- 一手 = 谁 + 牌型 + 点数 + 牌；牌张规范化排序。
- 状态 = 前缀 + 流水 + 末尾查询位。
- `` 是分圈符，靠对拍才发现。

有了分词器，还需要一个能产出合法动作、推进对局的环境——下一篇：游戏引擎。

---

---

## 附录：本篇代码

> 依赖：`torch>=2.2`、`numpy`；第 10 篇的 Web 服务另需 `fastapi`、`uvicorn`、`pydantic`。所有 `00x-*.py` 需放在同一目录，彼此按文件名加载。

### 002-guandan_tokenizer.py

完整源码，共 820 行。运行：python3 002-guandan_tokenizer.py


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
guandan_tokenizer.py —— 掼蛋 Token 词表与分词器（DanLM 设计的纯 Python 复刻）
 
设计来源：dashidhy/DanLM 的 danzero.encoding.tokenizer（编译模块），
本文件按运行时实测结果重写为纯 Python，并可与官方实现逐 token 校验。
 
用法：
    python3 guandan_tokenizer.py
 
# 运行内置示例
    python3 guandan_tokenizer.py --full
 
# 完整牌局示例（发牌/进贡/出牌/状态序列）
    python3 guandan_tokenizer.py --verify
 
# 与官方分词器逐 token 对拍
 
对拍结果（随机 120 局 / 7200 手，级数 2/5/10/A）：仅 1 处不一致，
出现在”三带对的对子是双小王”这一极端情形（官方实现自身在该情形下也不稳定）。
 
词表大小 91：
    0
    1-4      ~          座位
    5-58     54 张牌             H2..HA S2..SA C2..CA D2..DA SB HR
    59-69    11 种牌型             ...
    70
    71-85    15 个点数           <2>..<A>
    86-90
”””
 
from __future__ import annotations
 
import argparse
import os
import random
import sys
from typing import Iterable, Sequence
 
# ---------------------------------------------------------------------------
# 1. 基础常量
# ---------------------------------------------------------------------------
 
SUITS = (”H”, ”S”, ”C”, ”D”)
 
# 黑桃用 S、梅花 C、方块 D、红桃 H
RANK_CHARS = (”2”, ”3”, ”4”, ”5”, ”6”, ”7”, ”8”, ”9”, ”T”, ”J”, ”Q”, ”K”, ”A”)
 
PLAY_TYPES = (
    ”pass”, ”single”, ”double”, ”triple”, ”fullhouse”,
    ”tube”, ”plate”, ”straight”, ”normalbomb”, ”flushbomb”, ”jokerbomb”,
)
 
PAD = 0
PLAYER_OFFSET = 1
CARD_OFFSET = 5
PTYPE_OFFSET = 59
FINISHED = 70
RANK_OFFSET = 71
TRI_GIVE = 86
TRI_BACK = 87
TRI_OPPO = 88
SUB = 89
WIND = 90
VOCAB_SIZE = 91
 
NUM_PLAYERS = 4
DIM_CARDS = 54
DIM_PLAY_TYPE = 11
NUM_RANKS = 13
NUM_RANK_TOKENS = 15
 
# 13 个点数 +  +
 
SMALL_JOKER = 52
 
# SB
BIG_JOKER = 53
 
# HR
 
DIM_ACTION = 80
 
# 动作向量：[0:54] 牌 + [54:65] 牌型 + [65:80] 主牌点数
 
# 连续型牌型：牌张数 = 每 rank 张数 × 连续 rank 数
CONSECUTIVE_META = {
 
# play_type -> (每 rank 张数, 连续 rank 数)
    ”straight”: (1, 5),
    ”flushbomb”: (1, 5),
    ”tube”: (2, 3),
 
# 连对（钢板）：3 个连续对子
    ”plate”: (3, 2),
 
# 三同连张（飞机）：2 个连续三同张
}
MULTI_RANK_TYPES = (”fullhouse”, ”tube”, ”plate”)
 
# 含多个 rank 的牌型
 
# ---------------------------------------------------------------------------
# 2. 牌 ↔ 整数 ↔ token
# ---------------------------------------------------------------------------
 
def card_int(suit: str, rank: str) -> int:
    ”””花色+点数 -> card_int，例如 ('H','2')->0, ('D','A')->51”””
    return SUITS.index(suit) * 13 + RANK_CHARS.index(rank)
 
def card_str(c: int) -> str:
    ”””card_int -> 字符串，例如 0->'H2', 52->'SB', 53->'HR'”””
    if c == SMALL_JOKER:
        return ”SB”
    if c == BIG_JOKER:
        return ”HR”
    return SUITS[c // 13] + RANK_CHARS[c % 13]
 
def rank_index(c: int) -> int:
    ”””card_int -> 点数索引：2..A 为 0..12，小王 13，大王 14”””
    if c == SMALL_JOKER:
        return 13
    if c == BIG_JOKER:
        return 14
    return c % 13
 
def suit_index(c: int) -> int:
    ”””card_int -> 花色索引：H,S,C,D 为 0..3，王为 4”””
    return 4 if c >= 52 else c // 13
 
def card_token(c: int) -> int:
    return CARD_OFFSET + c
 
def level_rank_index(level: int) -> int:
    ”””级数(2..14，14=A) -> 点数索引”””
    if not 2 <= level <= 14:
        raise ValueError(f”level 应在 2..14 之间，得到 {level}”)
    return level - 2
 
def _card_tokens_str() -> list[str]:
    out = []
    for s in SUITS:
        for r in RANK_CHARS:
            out.append(s + r)
    out += [”SB”, ”HR”]
    return out
 
TOKEN_ID_TO_STR: list[str] = (
    [””]
    + [f”” for i in range(NUM_PLAYERS)]
    + _card_tokens_str()
    + [”<” + t.capitalize() + ”>” for t in PLAY_TYPES]
    + [””]
    + [”<” + r + ”>” for r in RANK_CHARS] + [””, ””]
    + [””, ””, ””, ””, ””]
)
assert len(TOKEN_ID_TO_STR) == VOCAB_SIZE, len(TOKEN_ID_TO_STR)
 
def vis_tokens(token_ids: Iterable[int]) -> str:
    ”””把 token id 序列渲染成可读字符串”””
    return ” ”.join(TOKEN_ID_TO_STR[int(t)] for t in token_ids)
 
# ---------------------------------------------------------------------------
# 3. 动作向量（80 维）编解码
# ---------------------------------------------------------------------------
 
def encode_action(cards: Sequence[int], play_type: str, main_rank: int | None = None) -> list[float]:
    ”””构造 80 维动作向量：[0:54] 牌计数 + [54:65] 牌型 one-hot + [65:80] 主牌点数 one-hot”””
    v = [0.0] * DIM_ACTION
    for c in cards:
        v[int(c)] += 1.0
    if play_type != ”pass”:
        v[54 + PLAY_TYPES.index(play_type)] = 1.0
        if main_rank is None:
            main_rank = infer_main_rank(cards, play_type)
        if main_rank is not None:
            v[65 + main_rank] = 1.0
    else:
        v[54 + PLAY_TYPES.index(”pass”)] = 1.0
    return v
 
def decode_action(vec: Sequence[float]) -> tuple[list[int], str, int | None]:
    ”””80 维动作向量 -> (牌列表(含重复), 牌型, 主牌点数索引)”””
    cards: list[int] = []
    for i in range(DIM_CARDS):
        n = int(round(float(vec[i])))
        cards += [i] * n
    t_idx = max(range(DIM_PLAY_TYPE), key=lambda i: float(vec[54 + i]))
    play_type = PLAY_TYPES[t_idx]
    if play_type == ”jokerbomb”:
        main_rank = None
    else:
        r_part = [float(x) for x in vec[65:80]]
        main_rank = max(range(NUM_RANK_TOKENS), key=lambda i: r_part[i]) if any(r_part) else None
    return cards, play_type, main_rank
 
def infer_main_rank(cards: Sequence[int], play_type: str) -> int | None:
    ”””按牌型推断主牌点数索引（顺子/连对/飞机取最大牌；三带对取三同张）”””
    if play_type in (”pass”, ”jokerbomb”):
        return None
    if play_type == ”fullhouse”:
 
 
# 出现 3 次的点数
        cnt: dict[int, int] = {}
        for c in cards:
            cnt[rank_index(c)] = cnt.get(rank_index(c), 0) + 1
        for r, n in cnt.items():
            if n == 3:
                return r
        return max(rank_index(c) for c in cards)
    return max(rank_index(c) for c in cards)
 
# ---------------------------------------------------------------------------
# 4. 牌张排序：order_cards_in_play
# ---------------------------------------------------------------------------
 
def order_cards_in_play(cards_ec: Sequence[float], play_type: str,
                        main_rank: int | None, level_idx: int = 0) -> list[int]:
    ”””
    规范化牌张顺序。
 
    规则（与官方实现一致）：
      * 顺子/同花顺/连对/飞机：按”连续段”从起点到主牌点数的顺序排列（A 可作 1，A2345 合法）
      * 其它牌型：按点数升序
      * 同点数内：按花色 H,S,C,D；王在最后（SB 先于 HR）
      * 特别地：含多个点数的牌型（三带对/连对/飞机）中，若某点数==当前级牌点数，
        则该组内的**红桃级牌（配牌）排在该组最后**
    ”””
    cards: list[int] = []
    for i in range(min(DIM_CARDS, len(cards_ec))):
        n = int(round(float(cards_ec[i])))
        cards += [i] * n
    if not cards:
        return []
 
    groups: list[list[int]] = []
    if play_type in CONSECUTIVE_META and main_rank is not None and main_rank < NUM_RANKS:
 
 
# 连续段：由主牌点数回推 n 个 rank（A 可作 1，A-2-3-4-5 合法）
        per_rank, n_ranks = CONSECUTIVE_META[play_type]
        run = [(main_rank - n_ranks + 1 + i) % NUM_RANKS for i in range(n_ranks)]
        groups = [[] for _ in run]
        leftovers: list[int] = []
        for c in cards:
            r = rank_index(c)
            if c == level_idx:
                leftovers.append(c)
 
# 配牌（红桃级牌）留作补位
            elif r < NUM_RANKS and r in run and len(groups[run.index(r)]) < per_rank:
                groups[run.index(r)].append(c)
            else:
                leftovers.append(c)
 
# 王 / 其它补位牌
        for c in list(leftovers):
 
# 配牌去填补空缺的 rank 槽
            for g in groups:
                if len(g) < per_rank:
                    g.append(c)
                    leftovers.remove(c)
                    break
        groups += [[c] for c in leftovers]
    elif play_type == ”fullhouse” and main_rank is not None:
 
 
# 先三同张（主牌点数），再带的一对；配牌优先归入三同张
        main_g: list[int] = []
        other_g: list[int] = []
        wilds: list[int] = []
        for c in cards:
            if c == level_idx:
                wilds.append(c)
 
# 配牌先留出
            elif rank_index(c) == main_rank and len(main_g) < 3:
                main_g.append(c)
            else:
                other_g.append(c)
        while len(main_g) < 3 and wilds:
 
# 三同张不够 3 张时用配牌补
            main_g.append(wilds.pop(0))
        other_g += wilds
 
# 其余配牌属于带的一对
        groups = [main_g, other_g]
    else:
 
 
# 单/对/三/炸弹：整手牌属于同一个逻辑点数
        groups = [list(cards)]
 
    multi_group = sum(1 for g in groups if g) >= 2
    out: list[int] = []
    for g in groups:
        if g:
            out += _sort_rank_group(sorted(g, key=lambda c: (suit_index(c), c)), level_idx, multi_group)
    return out
 
def _sort_rank_group(group: list[int], level_idx: int, multi_group: bool) -> list[int]:
    ”””组内排序：花色 H,S,C,D；多组牌型里把红桃级牌（配牌）排到组尾”””
    if multi_group:
        wild = [c for c in group if c == level_idx]
        if wild:
            group = [c for c in group if c != level_idx] + wild
    return group
 
# ---------------------------------------------------------------------------
# 5. 分词：单手出牌
# ---------------------------------------------------------------------------
 
def tokenize_play(play: Sequence[float], player_abs: int, level_idx: int = 0) -> list[int]:
    ”””
    单手出牌 -> token 列表。
 
    格式： <牌型> [主牌点数] 牌1 牌2 ...
      * 过牌：
      * 天王炸：  SB HR
    ”””
    cards, play_type, main_rank = decode_action(play)
    out = [PLAYER_OFFSET + player_abs, PTYPE_OFFSET + PLAY_TYPES.index(play_type)]
    if play_type == ”pass”:
        return out
    if main_rank is None:
        main_rank = infer_main_rank(cards, play_type)
    if play_type == ”jokerbomb”:
 
 
# 天王炸：无点数 token，牌按 SB…HR 全部列出
        return out + [card_token(c) for c in
                      order_cards_in_play(_counts(cards), play_type, main_rank, level_idx)]
    if main_rank is not None:
        out.append(RANK_OFFSET + main_rank)
    ordered = order_cards_in_play(_counts(cards), play_type, main_rank, level_idx)
    out += [card_token(c) for c in ordered]
    return out
 
def _counts(cards: Sequence[int]) -> list[float]:
    v = [0.0] * DIM_CARDS
    for c in cards:
        v[int(c)] += 1.0
    return v
 
def tokenize_pass(player_abs: int) -> list[int]:
    return [PLAYER_OFFSET + player_abs, PTYPE_OFFSET + PLAY_TYPES.index(”pass”)]
 
def tokenize_finished(player_abs: int) -> list[int]:
    return [PLAYER_OFFSET + player_abs, FINISHED]
 
def tokenize_wind() -> list[int]:
    ”””接风标志”””
    return [WIND]
 
def tokenize_subround() -> list[int]:
    ”””一圈（trick）结束、新一轮领出前的分界标志 ->
 
    实测（真实引擎 danzero.engine.game）：global_play_history 在每圈结束时会
    插入字符串标记 'subround'，官方分词器为其产出 1 个 token (89)。
    例：P0 炸 -> P1/P2/P3 过 -> 'subround' -> P0 领出。
    ”””
    return [SUB]
 
# ---------------------------------------------------------------------------
# 6. 分词：进贡 / 还贡 / 抗贡
# ---------------------------------------------------------------------------
 
def tokenize_tribute_give(giver: int, receiver: int | None, card: int) -> list[int]:
    ”””进贡： <收贡方> <进贡方> <牌>”””
    recv = receiver if receiver is not None else giver
    return [TRI_GIVE, PLAYER_OFFSET + recv, PLAYER_OFFSET + giver, card_token(card)]
 
def tokenize_tribute_back(giver: int, receiver: int, card: int) -> list[int]:
    ”””还贡： <收方> <还贡方> <牌>”””
    return [TRI_BACK, PLAYER_OFFSET + receiver, PLAYER_OFFSET + giver, card_token(card)]
 
def tokenize_anti_tribute(player: int) -> list[int]:
    ”””抗贡：复用”自己给自己进贡大王”的结构”””
    return [TRI_GIVE, PLAYER_OFFSET + player, PLAYER_OFFSET + player, card_token(BIG_JOKER)]
 
def tokenize_tribute_records(records: Sequence[tuple[str, int, int, int]]) -> list[int]:
    ”””records: [('give'|'back', giver, receiver, card), ...]”””
    out: list[int] = []
    for kind, giver, receiver, card in records:
        if kind == ”give”:
            out += tokenize_tribute_give(giver, receiver, card)
        else:
            out += tokenize_tribute_back(giver, receiver, card)
    return out
 
# ---------------------------------------------------------------------------
# 7. 分词：完整状态序列
# ---------------------------------------------------------------------------
 
def tokenize_state_prefix(level: int, tribute_records: Sequence[tuple[str, int, int, int]] = ()) -> list[int]:
    ”””序列前缀：<当前级数> + 进贡记录”””
    return [RANK_OFFSET + level_rank_index(level)] + tokenize_tribute_records(tribute_records)
 
def tokenize_state(level: int,
                   tribute_records: Sequence[tuple[str, int, int, int]],
                   play_history: Sequence,
                   self_abs: int) -> list[int]:
    ”””
    完整状态序列：
        <级数> [进贡...] 逐手出牌...
 
    play_history 条目：
        (player, action_vec)  一手出牌 / 过牌
        (player, None)        该玩家已出完牌 ->
        ”wind”                接风 ->
    ”””
    level_idx = level_rank_index(level)
    toks = tokenize_state_prefix(level, tribute_records)
    for entry in play_history:
        if isinstance(entry, str):
            if entry == ”wind”:
                toks += tokenize_wind()
            elif entry == ”subround”:
                toks += tokenize_subround()
            continue
        player, vec = entry[0], entry[1]
        if vec is None:
            toks += tokenize_finished(player)
        else:
            toks += tokenize_play(vec, player, level_idx)
    toks.append(PLAYER_OFFSET + self_abs)
    return toks
 
# ---------------------------------------------------------------------------
# 8. 示例
# ---------------------------------------------------------------------------
 
def C(s: str) -> int:
    ”””便捷：'H5'/'SA'/'SB'/'HR' -> card_int”””
    if s in (”SB”, ”HR”):
        return SMALL_JOKER if s == ”SB” else BIG_JOKER
    return card_int(s[0], s[1:])
 
def demo() -> None:
    print(”=” * 78)
    print(”掼蛋 Token 词表与分词器 —— 纯 Python 复刻”)
    print(”=” * 78)
    print(f”词表大小: {VOCAB_SIZE}   动作向量: {DIM_ACTION} 维”)
    print(”分区: pad(1) 座位(4) 牌(54) 牌型(11) Finished(1) 点数(15) 事件(5)”)
    print(f”前 6 个 token : {[TOKEN_ID_TO_STR[i] for i in range(6)]}”)
    print(f”59-70        : {[TOKEN_ID_TO_STR[i] for i in range(59, 71)]}”)
    print(f”71-91        : {[TOKEN_ID_TO_STR[i] for i in range(71, 91)]}”)
 
    print(”\n” + ”-” * 78)
    print(”【示例 1】11 种牌型的分词（玩家 P0，当前打 2，level_idx=0）”)
    print(”-” * 78)
    samples = [
        (”过牌”,            [], ”pass”, None),
        (”单张 H5”,         [C(”H5”)], ”single”, None),
        (”对子 5”,          [C(”H5”), C(”S5”)], ”double”, None),
        (”三同张 5”,        [C(”H5”), C(”S5”), C(”C5”)], ”triple”, None),
        (”三带对 555+AA”,   [C(”H5”), C(”S5”), C(”C5”), C(”HA”), C(”SA”)], ”fullhouse”, None),
        (”连对 33 44 55”,   [C(x) for x in (”H3”, ”S3”, ”H4”, ”S4”, ”H5”, ”S5”)], ”tube”, None),
        (”飞机 444 555”,    [C(x) for x in (”H4”, ”S4”, ”C4”, ”H5”, ”S5”, ”C5”)], ”plate”, None),
        (”顺子 5-9”,        [C(x) for x in (”H5”, ”H6”, ”H7”, ”H8”, ”H9”)], ”straight”, None),
        (”炸弹 5555”,       [C(”H5”), C(”S5”), C(”C5”), C(”D5”)], ”normalbomb”, None),
        (”同花顺 H5-H9”,    [C(x) for x in (”H5”, ”H6”, ”H7”, ”H8”, ”H9”)], ”flushbomb”, None),
        (”天王炸”,          [SMALL_JOKER, SMALL_JOKER, BIG_JOKER, BIG_JOKER], ”jokerbomb”, None),
        (”单张大 SB”,       [SMALL_JOKER], ”single”, None),
    ]
    for name, cards, ptype, mr in samples:
        vec = encode_action(cards, ptype, mr)
        toks = tokenize_play(vec, 0, 0)
        print(f”  {name:<16} {str(toks):<40} {vis_tokens(toks)}”)
 
    print(”\n” + ”-” * 78)
    print(”【示例 2】A 作 1 的环绕顺子，以及级牌组排序（当前打 5，level_idx=3）”)
    print(”-” * 78)
    wrap = [C(x) for x in (”H5”, ”H2”, ”HA”, ”H3”, ”H4”)]
 
# 故意乱序输入
    vec = encode_action(wrap, ”straight”, 3)
    print(f”  顺子 A2345 (乱序输入) -> {vis_tokens(tokenize_play(vec, 0, 3))}”)
    fh = [C(x) for x in (”H5”, ”S5”, ”C5”, ”HA”, ”SA”)]
 
# 5 是级牌，红桃5为配牌
    vec = encode_action(fh, ”fullhouse”, 3)
    print(f”  三带对 555+AA        -> {vis_tokens(tokenize_play(vec, 0, 3))}”)
    print(”  （红桃5 是配牌，排在 5 这一组的最后）”)
 
    print(”\n” + ”-” * 78)
    print(”【示例 3】进贡 / 还贡 / 抗贡 / 出完牌 / 接风”)
    print(”-” * 78)
    print(f”  进贡 P1->P3 大王 : {vis_tokens(tokenize_tribute_give(1, 3, BIG_JOKER))}”)
    print(f”  还贡 P3->P1 梅花3: {vis_tokens(tokenize_tribute_back(3, 1, C('C3')))}”)
    print(f”  抗贡 P1         : {vis_tokens(tokenize_anti_tribute(1))}”)
    print(f”  P2 出完牌       : {vis_tokens(tokenize_finished(2))}”)
    print(f”  接风            : {vis_tokens(tokenize_wind())}”)
 
    print(”\n” + ”-” * 78)
    print(”【示例 4】完整状态序列：一局模拟对局（打 2，self=P0）”)
    print(”-” * 78)
    history = [
        (0, encode_action([C(x) for x in (”H3”, ”S3”, ”C3”, ”H5”, ”S5”)], ”fullhouse”, 0)),
        (1, encode_action([C(”H7”), C(”S7”), C(”C7”), C(”H9”), C(”S9”)], ”fullhouse”, 5)),
        (2, encode_action([C(”HJ”), C(”SJ”), C(”CJ”), C(”DJ”)], ”normalbomb”, 9)),
        (3, encode_action([], ”pass”)),
        (0, encode_action([C(”S6”), C(”S7”), C(”S8”), C(”S9”), C(”ST”)], ”flushbomb”, 8)),
        (1, None),
 
# P1 出完
        (2, encode_action([C(”C2”), C(”D2”)], ”double”, 0)),
        (3, encode_action([C(”D9”)], ”single”, 7)),
    ]
    for i, e in enumerate(history):
        if e[1] is None:
            print(f”  t{i}  P{e[0]} 出完牌       -> {vis_tokens(tokenize_finished(e[0]))}”)
        else:
            print(f”  t{i}  P{e[0]}               -> {vis_tokens(tokenize_play(e[1], e[0], 0))}”)
    tribute = [(”give”, 1, 3, BIG_JOKER), (”back”, 3, 1, C(”C3”))]
    full = tokenize_state(2, tribute, history, 0)
    print(f”\n  状态序列（含进贡，self=P0），共 {len(full)} 个 token：”)
    print(”   ” + vis_tokens(full))
    print(f”\n  同一局面 self=P2 时，仅最后一个 token 变化：”)
    print(”   ... ” + vis_tokens(tokenize_state(2, tribute, history, 2)[-3:]))
 
    print(”\n” + ”-” * 78)
    print(”【示例 5】完整牌局：发牌 → 进贡/还贡 → 出牌到分出胜负 → 状态序列”)
    print(”-” * 78)
    demo_full_game()
 
# ---------------------------------------------------------------------------
# 8.5 完整牌局示例：发牌 -> 进贡/还贡 -> 出牌 -> 状态序列
# ---------------------------------------------------------------------------
#
# 为了能自动打完一整局，这里附带一个极简的”合法出牌”引擎：
#   * 牌型大小：天王炸 > 同花顺 > 炸弹 > 普通牌型
#   * 普通牌型同型同张数比较主牌点数：大王 > 小王 > 级牌 > A > ... > 2
#   * 顺子 A2345 视为最小顺子
#   * 级牌中的红桃级牌（配牌）本示例只按”级牌点数”使用，不做百搭替换
# ---------------------------------------------------------------------------
 
BOMB_CLASS = {”normalbomb”: 4, ”flushbomb”: 5, ”jokerbomb”: 6}
 
def rank_power(r: int, level_idx: int) -> int:
    ”””点数大小：大王 202 > 小王 201 > 级牌 100 > A(12) > ... > 2(0)”””
    if r == 14:
        return 202
    if r == 13:
        return 201
    if r == level_idx:
        return 100
    return r
 
def sort_hand(cards: Iterable[int], level_idx: int = 0) -> list[int]:
    return sorted(cards, key=lambda c: (rank_power(rank_index(c), level_idx), suit_index(c)))
 
def hand_str(cards: Iterable[int], level_idx: int = 0) -> str:
    return ” ”.join(card_str(c) for c in sort_hand(cards, level_idx))
 
def _by_rank(hand: Sequence[int]) -> dict[int, list[int]]:
    d: dict[int, list[int]] = {}
    for c in sorted(hand):
        d.setdefault(rank_index(c), []).append(c)
    return d
 
def all_candidates(hand: Sequence[int], level_idx: int) -> list[tuple[str, int | None, list[int], int]]:
    ”””枚举手牌所有可选牌型，返回 (牌型, 主牌点数, 牌, 大小权值)”””
    byr = _by_rank(hand)
    out: list[tuple[str, int | None, list[int], int]] = []
 
    def pw(r: int) -> int:
        return rank_power(r, level_idx)
 
    for r, cs in byr.items():
        out.append((”single”, r, [cs[0]], pw(r)))
        if r < NUM_RANKS:
            if len(cs) >= 2:
                out.append((”double”, r, cs[:2], pw(r)))
            if len(cs) >= 3:
                out.append((”triple”, r, cs[:3], pw(r)))
            if len(cs) >= 4:
                out.append((”normalbomb”, r, cs[:4], pw(r)))
 
    ranks = [r for r in byr if r < NUM_RANKS]
    for r3 in ranks:
 
# 三带对
        if len(byr[r3]) < 3:
            continue
        for r2 in ranks:
            if r2 == r3 or len(byr[r2]) < 2:
                continue
            out.append((”fullhouse”, r3, byr[r3][:3] + byr[r2][:2], pw(r3)))
    for s in range(0, NUM_RANKS - 2):
 
# 连对（3 个连续对子）
        rr = [s, s + 1, s + 2]
        if all(len(byr.get(x, ())) >= 2 for x in rr):
            out.append((”tube”, s + 2, [c for x in rr for c in byr[x][:2]], pw(s + 2)))
    for s in range(0, NUM_RANKS - 1):
 
# 飞机（2 个连续三同张）
        rr = [s, s + 1]
        if all(len(byr.get(x, ())) >= 3 for x in rr):
            out.append((”plate”, s + 1, [c for x in rr for c in byr[x][:3]], pw(s + 1)))
    for s in list(range(0, NUM_RANKS - 4)) + [12]:
 
# 顺子（A2345 允许）
        rr = [(s + i) % NUM_RANKS for i in range(5)]
        if all(len(byr.get(x, ())) >= 1 for x in rr):
            out.append((”straight”, rr[-1], [byr[x][0] for x in rr], -1 if s == 12 else pw(rr[-1])))
    present = set(hand)
 
# 同花顺（5 张同花色连续）
    for si in range(4):
        for s in range(0, NUM_RANKS - 4):
            cs = [si * NUM_RANKS + x for x in range(s, s + 5)]
            if all(c in present for c in cs):
                out.append((”flushbomb”, s + 4, cs, pw(s + 4)))
    if len(byr.get(13, ())) >= 2 and len(byr.get(14, ())) >= 2:
 
# 天王炸
        out.append((”jokerbomb”, None, [SMALL_JOKER, SMALL_JOKER, BIG_JOKER, BIG_JOKER], 999))
    return out
 
def can_beat(cand: tuple, prev: tuple) -> bool:
    ”””cand 能否压过 prev（两者均为 all_candidates 的 4 元组）”””
    if prev is None:
        return True
    ptype, _main, cards, power = cand
    c, cp = BOMB_CLASS.get(ptype, 0), BOMB_CLASS.get(prev[0], 0)
    if c >= 4:
        return c > cp
    if cp >= 4:
        return False
    return ptype == prev[0] and len(cards) == len(prev[2]) and power > prev[3]
 
def choose_play(hand: Sequence[int], prev: tuple | None, level_idx: int):
    ”””选一手牌：领出优先走张数多的牌型；跟牌取能压过的最小牌”””
    cands = all_candidates(hand, level_idx)
    if not cands:
        return None
    if prev is None:
        lead = [c for c in cands if c[0] not in BOMB_CLASS] or cands
        lead.sort(key=lambda c: (-len(c[2]), c[3]))
        return lead[0]
    ok = [c for c in cands if can_beat(c, prev)]
    if not ok:
        return None
    ok.sort(key=lambda c: (BOMB_CLASS.get(c[0], 0), c[3]))
    return ok[0]
 
def print_tokens(toks: Sequence[int], width: int = 11, indent: str = ”    ”,
                 show_ids: bool = True) -> None:
    ”””分行渲染 token 序列，带下标；show_ids=True 时同时打印整数 id”””
    n = len(str(len(toks)))
    toks = [int(t) for t in toks]
    for i in range(0, len(toks), width):
        chunk = toks[i:i + width]
        print(f”{indent}[{i:>{n}}] ” + vis_tokens(chunk))
        if show_ids:
            print(f”{indent}{' ' * (n + 2)} ” + ” ”.join(str(t) for t in chunk))
 
def demo_full_game(seed: int = 20240501, level: int = 5) -> None:
    ”””完整一局：发牌 -> 进贡/还贡 -> 打到一方双上 -> 完整状态序列”””
    level_idx = level_rank_index(level)
    rng = random.Random(seed)
    deck = list(range(DIM_CARDS)) * 2
    rng.shuffle(deck)
    hands = [sort_hand(deck[i * 27:(i + 1) * 27], level_idx) for i in range(4)]
 
    print(f”  设置：打 {RANK_CHARS[level_idx]}（红桃{RANK_CHARS[level_idx]} 为配牌），”
          f”seed={seed}，两副牌每人 27 张，P0/P2 vs P1/P3”)
    print(”  ① 发牌：”)
    for i in range(4):
        print(f”     P{i} ({len(hands[i]):>2}张): {hand_str(hands[i], level_idx)}”)
 
    print(”  ② 进贡 / 还贡（本局为上一局的下一局：P1 末游 -> P0 头游）：”)
    loser, winner = 1, 0
    give_card = max(hands[loser], key=lambda c: (rank_power(rank_index(c), level_idx), c))
    hands[loser].remove(give_card)
    hands[winner].append(give_card)
 
# 收贡方拿到这张牌
    hands[winner] = sort_hand(hands[winner], level_idx)
    tribute = [(”give”, loser, winner, give_card)]
    print(f”     进贡 P{loser} -> P{winner}: {card_str(give_card):<3} ”
          f”tokens: {vis_tokens(tokenize_tribute_give(loser, winner, give_card))}”)
    back_card = min(hands[winner], key=lambda c: (rank_power(rank_index(c), level_idx), c))
    hands[winner].remove(back_card)
    hands[loser].append(back_card)
    hands[loser] = sort_hand(hands[loser], level_idx)
    tribute.append((”back”, winner, loser, back_card))
    print(f”     还贡 P{winner} -> P{loser}: {card_str(back_card):<3} ”
          f”tokens: {vis_tokens(tokenize_tribute_back(winner, loser, back_card))}”)
 
    print(”  ③ 出牌（还贡后由头游 P0 先出；一家出完后下家接风）：”)
    cur, prev, passes, last_player = winner, None, 0, winner
    finished: set[int] = set()
    finish_order: list[int] = []
    history: list = []
    step = 0
    while step < 400:
        if len(finish_order) >= 3 or {0, 2} <= finished or {1, 3} <= finished:
            break
        if cur in finished:
            cur = (cur + 1) % 4
            continue
        step += 1
        p = cur
        play = choose_play(hands[p], prev, level_idx)
        if play is None:
            vec = encode_action([], ”pass”)
            history.append((p, vec))
            print(f”     t{len(history) - 1:>3} P{p} 过牌      剩 {len(hands[p]):>2} 张  -> ”
                  f”{vis_tokens(tokenize_play(vec, p, level_idx))}”)
            passes += 1
        else:
            ptype, main, cards, _pw = play
            vec = encode_action(cards, ptype, main)
            history.append((p, vec))
            for c in cards:
                hands[p].remove(c)
            print(f”     t{len(history) - 1:>3} P{p} 出牌      剩 {len(hands[p]):>2} 张  -> ”
                  f”{vis_tokens(tokenize_play(vec, p, level_idx))}”)
            prev, passes, last_player = play, 0, p
            if not hands[p]:
                finished.add(p)
                finish_order.append(p)
                history.append((p, None))
                print(f”     t{len(history) - 1:>3} P{p} 出完牌                -> ”
                      f”{vis_tokens(tokenize_finished(p))}”)
                prev, passes = None, 0
                partner = (p + 2) % 4
 
# 接风：由出完牌者的对家领下一轮
                if partner not in finished:
                    history.append(”wind”)
                    print(f”     t{len(history) - 1:>3} 接风(P{partner} 领出)        -> ”
                          f”{vis_tokens(tokenize_wind())}”)
                    cur = partner
                else:
                    cur = (p + 1) % 4
                continue
        cur = (cur + 1) % 4
        if prev is not None and passes >= 4 - len(finished) - 1:
            cur, prev, passes = last_player, None, 0
 
    names = (”头游”, ”二游”, ”三游”, ”末游”)
    print(”  ④ 结果与剩余手牌：”)
    print(f”     出完顺序: ” + ”  ”.join(f”{names[i]}=P{q}” for i, q in enumerate(finish_order)))
    for i in range(4):
        print(f”     P{i} 剩 {len(hands[i]):>2} 张: {hand_str(hands[i], level_idx)}”)
 
    full = tokenize_state(level, tribute, history, 0)
    print(f”  ⑤ 完整状态序列（self=P0），共 {len(full)} 个 token：”)
    print_tokens(full)
    print(f”     同一局面 self=P3：末尾从 ”
          f”{vis_tokens(tokenize_state(level, tribute, history, 0)[-1:])} 变为 ”
          f”{vis_tokens(tokenize_state(level, tribute, history, 3)[-1:])}”)
    return full
 
# ---------------------------------------------------------------------------
# 9. 与官方实现对拍
# ---------------------------------------------------------------------------
 
def verify(danlm_path: str, games: int = 30) -> int:
    ”””用官方 tokenizer 对拍：随机对局中逐手比对 token”””
    sys.path.insert(0, os.path.abspath(danlm_path))
    import numpy as np
 
# noqa: WPS433
    from danzero.encoding import tokenizer as T
 
# noqa: WPS433
    from danzero.engine.game import GuanDanRound
 
# noqa: WPS433
 
    rng = random.Random(1234)
    total = mism_play = mism_state = 0
    first_bad: list[str] = []
 
    for g in range(games):
        deck = list(range(54)) * 2
        rng.shuffle(deck)
        hands = [np.zeros(54, dtype=np.int8) for _ in range(4)]
        for i, c in enumerate(deck):
            hands[i // 27][c] += 1
        level = rng.choice([2, 5, 10, 14])
        env = GuanDanRound(level, hands, first_player=rng.randrange(4))
        history: list[tuple[int, list[float] | None]] = []
        lvl_idx = level - 2
        for _ in range(60):
            obs = env.get_observation()
            legal = np.asarray(obs.legal_plays)
            idx = int(rng.randrange(legal.shape[0]))
            vec = [float(x) for x in legal[idx]]
            p = int(obs.player)
 
            vec_np = np.asarray(vec)
            mine = tokenize_play(vec, p, lvl_idx)
            real = list(T.tokenize_play(vec_np, p, lvl_idx))
            total += 1
            if mine != real:
                mism_play += 1
                if len(first_bad) < 5:
                    first_bad.append(
                        f”play: mine={vis_tokens(mine)} | real={T.vis_tokens(real)}”
                    )
 
 
 
# 每积累若干手，比一次完整状态序列
            if len(history) % 4 == 3:
                ms = tokenize_state(level, [], history, 0)
                rs = list(T.tokenize_state(level, [], [(q, np.asarray(v)) for q, v in history], 0))
                if ms != rs:
                    mism_state += 1
                    if len(first_bad) < 5:
                        first_bad.append(f”state: len {len(ms)} vs {len(rs)}”)
 
            history.append((p, vec))
            env.step(idx)
            if env.done:
                break
 
    print(”=” * 78)
    print(f”对拍结果：{games} 局 / {total} 手”)
    print(f”  tokenize_play  不一致: {mism_play}/{total}”)
    print(f”  tokenize_state 不一致: {mism_state}”)
    for b in first_bad:
        print(”  ✗”, b)
    print(”=” * 78)
    return 0 if (mism_play == 0 and mism_state == 0) else 1
 
def main() -> int:
    ap = argparse.ArgumentParser(description=”掼蛋 Token 词表与分词器（DanLM 复刻）”)
    ap.add_argument(”--verify”, metavar=”DANLM_PATH”,
                    help=”与官方 DanLM 分词器对拍（需要可 import danzero）”)
    ap.add_argument(”--games”, type=int, default=30, help=”对拍局数”)
    ap.add_argument(”--full”, action=”store_true”, help=”只运行完整牌局示例”)
    ap.add_argument(”--seed”, type=int, default=20240501, help=”完整牌局示例的发牌随机种子”)
    ap.add_argument(”--level”, type=int, default=5, help=”完整牌局示例的级数(2..14)”)
    args = ap.parse_args()
    if args.verify:
        return verify(args.verify, args.games)
    if args.full:
        demo_full_game(args.seed, args.level)
        return 0
    demo()
    return 0
 
if __name__ == ”__main__”:
    sys.exit(main())
```