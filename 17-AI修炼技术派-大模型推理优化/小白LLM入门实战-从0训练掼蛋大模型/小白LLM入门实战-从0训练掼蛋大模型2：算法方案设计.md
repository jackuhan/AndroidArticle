原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660634&idx=1&sn=6fc1290843a4652cba0bb825f6d4e0b8&chksm=87cc9a79b0bb136f1efdddeb43ec0870d1cfb1c864d7944116045555d8d25ab2a5afa8b088d1

# 小白LLM入门实战-从0训练掼蛋大模型2：算法方案设计

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-09 17:44

![封面图](小白LLM入门实战-从0训练掼蛋大模型2：算法方案设计_img_01.jpg)


> 本篇回答三个问题：用什么 RL 算法？状态怎么表示？整体工程怎么拆？

## 1. 为什么是 DMC

先看主流算法在掼蛋上各自卡在哪：

| 算法 | 卡点 |
| --- | --- |
| DQN | 目标里有 max_a' Q(s',a')，开局近千个动作取 max，系统性过估计 |
| PPO / A3C | 要输出 π(a\|s)，动作集每步变化且有结构（牌型/点数/张数），固定维度 softmax 表达不了 |
| 任何 TD 方法 | 一轮 100+ 步、中间奖励全 0，自举误差沿链条累积 |

DMC（Deep Monte-Carlo）来自 DouZero（斗地主），DanZero 搬到掼蛋：


```
DQN: y_t = r_t + γ · max_a' Q_target(s_{t+1}, a')   ← 自举
DMC: y_t = 整轮结束时的真实回报                      ← 无自举
```

损失就是最朴素的 MSE：

三个优点正好对上掼蛋的三个难点：不取 max（无过估计）、动作作输入（变长动作集）、不自举（长回合无所谓）。

代价是方差大。例：一轮结束，rewards = {P0:+2, P1:-2, P2:+2, P3:-2}，这一轮 116 条样本全部回填同一组标签：


```
t=0    P0  y=+2      t=1   P1  y=-2
t=2    P2  y=+2      ...
t=115  P2  y=+2
```

同一个动作这轮赢了是 +2，下轮输了是 −2。DMC 的解药只有一个：海量采样。DanLM 官方用了20.2 亿 transitions、3327 万轮。

## 2. 奖励设计

| 本队名次 | 奖励 |
| --- | --- |
| 头游 + 二游（双上） | ±3 |
| 头游 + 三游 | ±2 |
| 头游 + 末游 | ±1 |

胜方取正，负方取负，队友同值。所以 Q 的量纲就是 [−3, 3]，q_head 末层不需要缩放。

代码（003-guandan_engine.py）：


```
def level_up_k(finish_order):
    first = finish_order[0]; mate = MATE[first]
    if mate in finish_order:
        pos = finish_order.index(mate)
        return 3 if pos == 1 else (2 if pos == 2 else 1)
    return 1
 
def compute_rewards(finish_order):
    k = level_up_k(finish_order)
    win = {finish_order[0], MATE[finish_order[0]]}
    return {p: (k if p in win else -k) for p in range(4)}
```

## 3. 状态表示：手工特征 vs token 序列

|  | DanZero | DanLM（本项目） |
| --- | --- | --- |
| 状态 | 513 维手工特征 | 出牌流水 token 序列 |
| 内容 | 剩余牌、对家最后一手、配牌 flag、三家已出牌计数… | "谁、什么牌型、多大、哪几张" |
| 历史顺序 | 丢失（只有计数） | 完整保留 |
| 网络 | 4 层 MLP | 3 层因果 Transformer + MLP |
| 领域知识 | 大量 | 几乎为零 |

一句话：手工特征是压缩后的结论，token 序列是原始证据。后者能让模型自己学出"外面还剩几张 K""对手可能有炸弹"，代价是需要更多数据。

## 4. NTP 辅助任务

既然状态是 token 序列，就可以顺手做语言模型的 next-token prediction：

作用是表征正则：DMC 的标签只有几个离散值，信号极弱；NTP 每个位置都有监督，逼着 Transformer 学"牌局动力学"（例如  后面必然跟点数和 6 张牌）。NTP 的 x/y 直接从同一条序列切出，零额外采集成本：


```
x = token_ids[0:T-1]   <2>    HJ CJ ...
y = token_ids[1:T]        HJ CJ DJ ...
```

## 5. 网络总览


```
token_ids [B,T] → 座位相对化 → Embedding(91,128) → 3×Block → RMSNorm
                                                     │
                                       取最后一位() → ctx [B,128]
hand [B,54] ┐                                                  │
            ├ concat [B,N,134] → hand_mlp → [B,N,128]          │
action[B,N,80]┘                              └── concat [B,N,256] ── q_head ── Q [B,N]
                                       全部隐状态 → ntp_head → [B,T,91]（仅训练）
```

v1 配置共3,932,417参数（官方 3,921,153，差的是 QK-norm 和 NTP 头是否绑定，后文详述）。

## 6. 训练循环


```
loop cycle:
    ① 自博弈：K 局并行，四座位共享模型，ε-greedy（Top-10 内探索）
       每个决策点存 (token_ids, hand, chosen_action, self_abs)，reward 先挂起
    ② 轮末回填 reward，写入回放缓冲
    ③ 从缓冲按长度分桶采样，算 DMC + 0.02·NTP，Adam 更新
    ④ 定期存 ckpt、评估
```

注意训练时只存被选中的那一个动作[80]，不存 [N,80]。推理需要 N 个动作，训练只需要实际执行的那个。

## 7. 工程拆分


```
001-prepare_dataset.py   对局日志 → 训练样本（离线数据 / 冒烟测试）
002-guandan_tokenizer.py 91 词表分词器
003-guandan_engine.py    掼蛋引擎：合法动作枚举、对局、进贡、升级
004-danlm_model.py       DanLM 网络（Embedding/Attention/Transformer/Q 头）
005-dataset.py           回放缓冲、长度分桶、collate
006-selfplay.py          批量自博弈（单进程 / 多进程 actor）
007-train.py             DMC + NTP 训练主循环
008-evaluate.py          对规则/随机基线评估
009-web_game.py          Web 人机对战
```

依赖只有 torch / numpy / fastapi / uvicorn / pydantic。

## 8. 本篇小结

- DMC：动作作输入、不取 max、不自举，正好克服掼蛋三个难点；代价是方差，用采样量换。
- 状态用 token 序列代替手工特征，NTP 作辅助损失。
- 训练只存被选中的动作，推理才需要全部候选。

下一篇从数据开始：一条训练样本到底长什么样，怎么从对局日志里重建出来。