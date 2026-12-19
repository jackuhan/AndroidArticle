原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660740&idx=1&sn=46e852f553fc2c363aba979050a81565&chksm=87cc99e7b0bb10f1d796b4eeae109269fee749fd022598d2fc9b185ab7f435510d089768f936

# 小白LLM入门实战-从0训练掼蛋大模型10：评估与 Web 部署

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-11 17:56

![封面图](小白LLM入门实战-从0训练掼蛋大模型10：评估与_Web_部署_img_01.jpg)


> 对应代码：`008-evaluate.py`、`009-web_game.py`，以及 `004` 中的 ckpt 适配。本篇量化模型强弱，加载官方 SOTA 做对照，最后把模型做成网页并部署。

## 1. 评估方法

基线

| 基线 | 策略 |
| --- | --- |
| random | 合法动作里均匀随机 |
| rule | 领出走"张数多、点数小"；跟牌用能压过的最小牌；不轻易用炸弹 |

复式对局：同样的牌，模型先坐 P0/P2，再换到 P1/P3，消除座位和牌运偏差。

指标：单轮胜率（本队拿头游）和平均名次奖励（±1/±2/±3 的均值，比胜率更平滑）。

模型 agent 要在每轮内增量维护 token 序列：


```
class ModelAgent:
    def select(self, rnd, obs, state):
        seq = self._tokens(rnd, state) + [PLAYER_OFFSET + rnd.current]
        q = self.model.q_values(tok(seq), hand, obs.legal_plays, lens, sab)
        return int(torch.argmax(q[0]))
 
# 评估不探索
```

一个隐蔽的坑：最早用 id(rnd) 做缓存键。Python 对象被回收后 id 可能被新对象复用，新一轮就会读到上一轮残留的序列。改成"每轮新建一个 state 字典"，由对局循环显式传入。

另一个容易误判的地方：随机初始化网络对规则 bot 胜率只有 8%，这不是 bug——规则 bot 本来就比随机强得多。判断评估是否正常，要看它对random基线是否 ≈0.5（实测 0.492）。


```
python3 008-evaluate.py --model ckpt/danlm_v1_step16000.pt --vs rule --rounds 200 --device mps
```

## 2. 结果

| 模型 | vs random | vs rule | 平均奖励（vs rule） |
| --- | --- | --- | --- |
| tiny 随机初始化 | 0.492 | 0.083 | −2.31 |
| v1 随机初始化 | — | 0.000 | −2.94 |
| tiny，320 步 | 0.600 | 0.092 | −2.03 |
| v1，16000 步（自训） | 0.617 | 0.217 | −1.42 |
| 官方 DanLM v1 | — | 1.000 | +2.87 |

（每格 120～400 轮复式对局）

结论很直接：自训模型确实在学（规则 bot 胜率 0% → 21.7%），但离官方差很远。差距对应数据量：205 万 vs 20.2 亿 transitions。

## 3. 加载官方 SOTA：四处差异全部抹平

官方 ckpt 结构和我们几乎一样，差四处：

| 差异 | 处理 |
| --- | --- |
| FFN 命名 gate_proj/up_proj/down_proj | 改名为 gate/up/down |
| 多出 rope_cos/rope_sin 缓存 | 丢弃，我们动态计算 |
| NTP 头与 embedding 绑定，没有独立的键 | tie_ntp=True + 补别名 |
| 每层多 q_norm/k_norm | qk_norm=True |

```
def load_official_danlm(path):
    ck = torch.load(path, map_location=”cpu”, weights_only=False)
    c = ck[”config”]
    cfg = ModelConfig(d_model=c[”state_token_dim”], n_blocks=c[”n_attn_blocks”], ...,
                      qk_norm=True, tie_ntp=True)
    sd = {}
    for k, v in ck[”model”].items():
        if k in (”rope_cos”, ”rope_sin”): continue
        sd[k.replace(”.gate_proj.”, ”.gate.”).replace(”.up_proj.”, ”.up.”)
            .replace(”.down_proj.”, ”.down.”)] = v
    sd[”ntp_head.weight”] = sd[”token_emb.weight”]
    model = DanLM(cfg); model.load_state_dict(sd, strict=True)
    return model
```

数值对拍：实例化官方网络和我们的网络，喂同样的输入：


```
参数量   官方 3,921,153   适配后 3,921,153
Q 值     官方 -0.5733439   适配 -0.5733433
最大误差 5.96e-07
```

这次对拍的意义不止于"能加载"：官方模型是在它自己的 Cython 引擎和分词器上训的，在我们纯 Python 的引擎 + 分词器上直接跑出400 轮全胜——反向证明了第 4～6 篇的整套数据契约（ 分圈、80 维动作、座位相对化、配牌处理）是对的。

另外 008 会自动识别 ckpt 类型。例如误传 DanZero 的 MLP 权重（q_net.*），会直接提示正确路径，而不是抛出一长串 size mismatch。

## 4. Web 对战：009-web_game.py

单文件：FastAPI 后端 + 内联 HTML/CSS/JS。人坐 P0，队友 P2，三个 AI 座位共享一个模型。


```
python3 009-web_game.py \
  --model danzero/DanLM/ckpts/DanLM_v1/dansformer_v1_best_eval.pt --device mps
# 打开 http://127.0.0.1:8000
```

结构：


```
浏览器 ──POST /api/play {cards}──► 匹配合法动作 → 引擎 step
        ◄──state JSON──────────
        ──GET /api/state（每 0.7s 轮询）
后台任务 _run_ai_turns：延迟 0.7s → Brain.choose → step，直到轮到人
```

接口：/api/new-game、/api/state、/api/play、/api/pass、/api/hint（模型 Top-3 及 Q 值）、/api/auto-play、/api/next-round、/api/restart。

做网页时遇到的四个坑：

| 坑 | 现象 | 修法 |
| --- | --- | --- |
| 两副牌有完全相同的牌 | 点一张，两张一起被选中 | 选中状态按手牌下标而非 card_int |
| 同一组牌多种打法 | 5 张同花连牌可以是顺子或同花顺 | 后端返回候选，让玩家选 |
| 多个接口都启动 AI 任务 | AI 被并发重复推进 | ai_running 标记防重入 |
| 轮末弹窗点"关闭"无效 | 轮询 0.7 秒后又弹出来 | 每轮结果带 uid，关闭后记住，同 uid 不再弹 |

最后一个是典型的"状态驱动 UI + 轮询"问题：render 每次都按状态把弹窗设为显示，用户的关闭操作被下一次轮询覆盖。用无头 Chrome 验证修复：


```
BEFORE=show | CLOSE=hidden | POLL=hidden | NEW=show
```

## 5. 部署

需要的文件只有 5 个，不需要官方 danzero/ 目录和它的 .so：


```
deploy/
├── 002-guandan_tokenizer.py
├── 003-guandan_engine.py
├── 004-danlm_model.py
├── 009-web_game.py
└── ckpts/danlm_v1_slim.pt
```

四个 .py 必须放在同一目录、保持原文件名（模块按文件名加载）。因为全部是纯 Python + PyTorch，摆脱了官方"macOS arm64 + Python 3.12"的绑定，Linux/Windows 都能跑。

精简 ckpt：去掉训练用的 optimizer 状态，47.4 MB → 16.0 MB：


```
ck = torch.load(”dansformer_v1_best_eval.pt”, map_location=”cpu”, weights_only=False)
torch.save({k: v for k, v in ck.items() if k != ”optimizer”}, ”danlm_v1_slim.pt”)
```

依赖：


```
torch>=2.2
 
# 需要 scaled_dot_product_attention
numpy>=1.24
fastapi>=0.100
uvicorn>=0.23
pydantic>=2.0
```

启动（Web 场景每次只给 1 个决策点打分，CPU 足够）：


```
python3 009-web_game.py --model ckpts/danlm_v1_slim.pt --device cpu --port 8000
```

注意必须用 python3 009-web_game.py 启动：模型在 main() 里加载，直接 uvicorn 009-web_game:app 会跳过加载，AI 退化成规则 bot。

上线前的四个限制：

| 项 | 说明 |
| --- | --- |
| 单 worker | 会话存在进程内字典，多 worker 会串号；扩容需改成 Redis |
| 无认证 | 默认只监听 127.0.0.1；对外须加反向代理 + 认证 + TLS |
| 会话不回收 | 长时间运行内存增长，需加 TTL 或定期重启 |
| License | 官方 ckpt 为 Apache 2.0 + 非商用限制，商用需授权 |

## 6. 系列回顾

| 篇 | 关键结论 |
| --- | --- |
| 01 | 模型契约：(序列, 手牌, 候选动作, 座位) → 每个动作一个 Q |
| 02 | DMC：动作作输入、不取 max、不自举；用采样量换方差 |
| 03 | 一个决策点一条样本；DMC 不需要合法动作集，日志即数据 |
| 04 | 91 词表；<Pself> 放最后；<sub> 是分圈符，对拍才发现 |
| 05 | 配牌靠借牌预算；规范化把动作空间压 4 倍 |
| 06 | 座位相对化是参数共享的前提 |
| 07 | RoPE 只依赖相对位置；右填充 + 因果 → 不需要 padding mask |
| 08 | Q 头占 60% 参数，但推理大头在序列编码；NTP 绑定会梯度爆炸 |
| 09 | 瓶颈 97% 在 forward，多进程不提速，用 MPS/CUDA |
| 10 | 自训 21.7% vs 官方 100%；差距在 1000 倍的数据量 |

## 7. 往下走的三个方向

1. 从官方 SOTA 微调，而不是从零开始：      `bash    python3 007-train.py --config v1 --device mps --num-games 16 \      --init danzero/DanLM/ckpts/DanLM_v1/dansformer_v1_best_eval.pt \      --ntp-weight 0 --lr 1e-5 --cycles 50`
2. 进贡阶段交给模型：目前进贡由规则执行，数据管线已经支持进贡样本（第 3 篇）。
3. DanZero+ 的 PPO Top-k 精调：用 DMC 模型筛出 Top-2 候选，再用 PPO 在两者间做选择，论文中不到 1 天就能看到提升。

---

---

## 附录：本篇代码

> 依赖：`torch>=2.2`、`numpy`；第 10 篇的 Web 服务另需 `fastapi`、`uvicorn`、`pydantic`。所有 `00x-*.py` 需放在同一目录，彼此按文件名加载。

### 008-evaluate.py

完整源码，共 265 行。运行：python3 008-evaluate.py --model ckpt/danlm_v1_step16000.pt --vs rule --rounds 200 --device mps


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
008-evaluate.py —— 评估：模型 vs 基线 / 模型 vs 模型
基线
----
* random：合法动作里均匀随机（含过牌），很弱但能验证”能打赢随机”
* rule：启发式规则 bot（领出走最大张数最小点数；跟牌用能压过的最小牌，压不起就过）
指标
----
* 单轮胜率：本轮是否拿到头游（等价 team reward > 0）
* 平均名次奖励：±1/±2/±3 的均值，比胜率更平滑
* 复式对局：模型轮流坐 {0,2} 与 {1,3}，消除座位偏差
用法
----
    ./danzero/DanLM/.venv/bin/python 008-evaluate.py --model ckpt/danlm_tiny_final.pt \
        --vs rule --rounds 200 --config tiny
    ./danzero/DanLM/.venv/bin/python 008-evaluate.py --vs random --rounds 100
# 随机网络当参照
”””
from __future__ import annotations
import argparse
import os
import random
import sys
from dataclasses import asdict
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
dm = _load(”danlm_model”, ”004-danlm_model.py”)
# ---------------------------------------------------------------------------
# 1. Agent
# ---------------------------------------------------------------------------
class Agent:
    def select(self, rnd: eng.Round, obs, state: dict) -> int:
        ”””state：每轮一个 dict，供有状态的 agent 缓存增量 token 序列”””
        raise NotImplementedError
class RandomAgent(Agent):
    def __init__(self, seed=0):
        self.rng = random.Random(seed)
    def select(self, rnd, obs, state=None):
        return self.rng.randrange(obs.legal_plays.shape[0])
class RuleAgent(Agent):
    ”””启发式：领出走「张数多且点数小」，跟牌用能压过的最小牌，压不起就过。
    炸弹留着不用，除非只剩炸弹。”””
    def select(self, rnd, obs, state=None):
        n = obs.legal_plays.shape[0]
        if n == 1:
            return 0
        plays = obs.legal
        not_bomb = [(i, p) for i, p in enumerate(plays)
                    if p.ptype not in (”pass”, ”normalbomb”, ”flushbomb”, ”jokerbomb”)]
        bombs = [(i, p) for i, p in enumerate(plays)
                 if p.ptype in (”normalbomb”, ”flushbomb”, ”jokerbomb”)]
        if not_bomb:
# 领出：张数多优先、点数小优先；跟牌：点数小优先
            not_bomb.sort(key=lambda ip: (-ip[1].size, ip[1].power))
            return not_bomb[0][0]
        if bombs:
            bombs.sort(key=lambda ip: ip[1].power)
# 跟牌时能过就过（留炸弹），领出时只能出
            can_pass = any(p.ptype == ”pass” for p in plays)
            if can_pass:
                return [i for i, p in enumerate(plays) if p.ptype == ”pass”][0]
            return bombs[0][0]
        return [i for i, p in enumerate(plays) if p.ptype == ”pass”][0]
class ModelAgent(Agent):
    ”””用 DanLM 给所有合法动作打分，取 argmax（评估时不探索）”””
    def __init__(self, model, device, max_seq_len=1280):
        self.model = model
        self.device = device
        self.max_seq_len = max_seq_len
    def _tokens(self, rnd: eng.Round, state: dict):
        seq, mark = state.get(”seq”), state.get(”mark”, 0)
        if seq is None:
            seq = list(gt.tokenize_state_prefix(rnd.level, [
                (k, g, r, c) for (k, g, r, c) in rnd.tribute_records if k in (”give”, ”back”)
            ]))
            mark = 0
        for e in rnd.history[mark:]:
            if isinstance(e, str):
                seq += gt.tokenize_subround() if e == ”subround” else gt.tokenize_wind()
            elif e[1] is None:
                seq += gt.tokenize_finished(e[0])
            else:
                seq += gt.tokenize_play(np.asarray(e[1]), e[0], rnd.level_idx)
        mark = len(rnd.history)
        if len(seq) > self.max_seq_len - 1:
            seq = seq[-(self.max_seq_len - 1):]
        state[”seq”], state[”mark”] = seq, mark
        return seq
    @torch.no_grad()
    def select(self, rnd, obs, state):
        p = rnd.current
        seq = self._tokens(rnd, state) + [gt.PLAYER_OFFSET + p]
        T = len(seq)
        tok = torch.tensor([seq], dtype=torch.long, device=self.device)
        lens = torch.tensor([T], dtype=torch.long, device=self.device)
        hand = torch.asarray(obs.hand, dtype=torch.float32).unsqueeze(0).to(self.device)
        act = torch.asarray(obs.legal_plays, dtype=torch.float32).unsqueeze(0).to(self.device)
        sab = torch.tensor([p], dtype=torch.long, device=self.device)
        q = self.model.q_values(tok, hand, act, lens, sab)
        return int(torch.argmax(q[0]))
# ---------------------------------------------------------------------------
# 2. 对局
# ---------------------------------------------------------------------------
def run_rounds(agents: dict[int, Agent], n_rounds: int, seed: int = 0,
               model_team: int = 0, max_steps: int = 4000):
    ”””agents: seat -> Agent。返回统计。”””
    rng = random.Random(seed)
    wins = 0
    rewards = []
    firsts = 0
    for i in range(n_rounds):
        g = eng.Game(seed=seed * 100003 + i)
        rnd = g.play_round()
        state = {}
# 本轮的增量 token 缓存（每轮新建，避免 id 复用）
        steps = 0
        while not rnd.done and steps < max_steps:
            steps += 1
            p = rnd.current
            obs = rnd.get_observation()
            rnd.step(agents[p].select(rnd, obs, state))
        if not rnd.done:
            continue
        fo = rnd.finish_order
        team_of_first = eng.TEAM[fo[0]]
        if team_of_first == model_team:
            wins += 1
        if fo[0] in ([0, 2] if model_team == 0 else [1, 3]):
            firsts += 1
# 队友同值，取队内任一人的奖励即可
        rewards.append(rnd.rewards[0 if model_team == 0 else 1])
    n = len(rewards)
    return dict(rounds=n, win_rate=wins / max(n, 1), first_rate=firsts / max(n, 1),
                mean_reward=float(np.mean(rewards)) if n else 0.0)
def main():
    ap = argparse.ArgumentParser(description=”DanLM 评估”)
    ap.add_argument(”--model”, default=””, help=”ckpt 路径；留空=随机初始化的网络（参照组）”)
    ap.add_argument(”--vs”, choices=(”random”, ”rule”), default=”rule”)
    ap.add_argument(”--config”, choices=(”auto”, ”tiny”, ”v1”), default=”auto”,
                    help=”auto=从 ckpt 的 cfg 自动还原架构（推荐）”)
    ap.add_argument(”--device”, default=”cpu”)
    ap.add_argument(”--rounds”, type=int, default=200)
    ap.add_argument(”--seed”, type=int, default=0)
    args = ap.parse_args()
    torch.manual_seed(args.seed)
    device = torch.device(args.device)
    requested = None if args.config == ”auto” else (
        dm.ModelConfig.tiny() if args.config == ”tiny” else dm.ModelConfig.danlm_v1())
    ck = None
    if args.model:
        if not os.path.exists(args.model):
            print(f”找不到 ckpt: {args.model}”, file=sys.stderr)
            return 1
        ck = torch.load(args.model, map_location=”cpu”, weights_only=False)
    flavor = dm.detect_ckpt_flavor(ck) if ck is not None else ”none”
    model = None
    tag = ”随机初始化网络”
    if flavor == ”danzero_mlp”:
        print(”这个 ckpt 是 DanZero V1T 的 MLP 权重（q_net.*），不是 DanLM Transformer，\n”
              ”架构不兼容。官方 DanLM 的权重在这里：\n”
              ”  danzero/DanLM/ckpts/DanLM_v1/dansformer_v1_best_eval.pt\n”
              ”对应命令：\n”
              ”  python3 008-evaluate.py --model ”
              ”danzero/DanLM/ckpts/DanLM_v1/dansformer_v1_best_eval.pt ”
              ”--vs rule --rounds 200 --device mps”, file=sys.stderr)
        return 1
    if flavor == ”official_danlm”:
# 权重决定架构，忽略 --config
        if requested is not None:
            print(f”[提示] 官方 ckpt 自带架构，忽略 --config {args.config}”)
        try:
            model, meta = dm.load_official_danlm(args.model)
        except (RuntimeError, ValueError) as e:
            print(f”加载官方 ckpt 失败：{e}”, file=sys.stderr)
            return 1
        cfg = model.cfg
        tag = (f”官方 DanLM v1 (step {meta['step']:,}, ”
               f”{meta['transitions']:,} transitions)”)
    else:
        cfg = dm.config_from_checkpoint(ck or {}) if ck is not None else None
        if cfg is not None and requested is not None and asdict(cfg) != asdict(requested):
            print(f”[提示] --config {args.config} 与 ckpt 架构不一致；”
                  f”权重决定架构，已按 ckpt 的 d_model={cfg.d_model}/blocks={cfg.n_blocks} 加载。”)
        cfg = cfg or requested or dm.ModelConfig.tiny()
        model = dm.DanLM(cfg)
        if ck is not None:
            try:
                model.load_state_dict(ck[”model”])
            except (RuntimeError, KeyError) as e:
                print(f”ckpt 与架构不匹配：{e}\n”
                      f”识别为 {flavor}，ckpt cfg = {ck.get('cfg')}”, file=sys.stderr)
                return 1
            tag = f”{args.model} (step {ck.get('step', '?')}, d_model={cfg.d_model})”
    model.to(device).eval()
    print(f”模型: {tag}   {model.n_params():,} 参数”)
    print(f”基线: {args.vs}   轮数: {args.rounds}×2（复式，双方交换座位）\n”)
    def build(model_team):
        base = RandomAgent(seed=args.seed + 1) if args.vs == ”random” else RuleAgent()
        ag = {}
        for p in range(4):
            ag[p] = ModelAgent(model, device) if eng.TEAM[p] == model_team else base
        return ag
    rows = []
    for mt in (0, 1):
        r = run_rounds(build(mt), args.rounds, seed=args.seed, model_team=mt)
        rows.append(r)
        print(f”  模型坐 P{'0/2' if mt == 0 else '1/3'}: ”
              f”轮数={r['rounds']:>3}  单轮胜率={r['win_rate']:.3f}  ”
              f”头游率={r['first_rate']:.3f}  平均奖励={r['mean_reward']:+.3f}”)
    n = sum(r[”rounds”] for r in rows)
    wr = sum(r[”win_rate”] * r[”rounds”] for r in rows) / max(n, 1)
    mr = sum(r[”mean_reward”] * r[”rounds”] for r in rows) / max(n, 1)
    print(f”\n合计 {n} 轮：单轮胜率 {wr:.3f}   平均名次奖励 {mr:+.3f}”)
    print(”（随机初始化的网络 ≈ 0.5；明显高于 0.5 说明学到了东西）”)
    return 0
if __name__ == ”__main__”:
    sys.exit(main())
```

### 009-web_game.py

完整源码，共 859 行。运行：python3 009-web_game.py --model danzero/DanLM/ckpts/DanLM_v1/dansformer_v1_best_eval.pt --device mps


```
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
”””
009-web_game.py —— 掼蛋 Web 对战（人对 AI），单文件、自带前端
参考 danzero/DanLM/ui/server.py 的 API 结构，但完全跑在我们自己的栈上：
    002 分词器 + 003 引擎 + 004 模型 —— 不依赖官方 Cython 引擎。
人类坐 P0（可用 --seat 改），队友 P2，对手 P1/P3；三个 AI 座位共享同一模型。
用法
----
# 用官方 SOTA（推荐）
    python3 009-web_game.py \
        --model danzero/DanLM/ckpts/DanLM_v1/dansformer_v1_best_eval.pt \
        --device mps
# 用自己训的
    python3 009-web_game.py --model ckpt/danlm_v1_step16000.pt --device mps
# 不加载模型，AI 走规则 bot
    python3 009-web_game.py --ai rule
# 其它：--port 8000 --seat 0 --seed 42 --delay 0.6 --level 2
    打开 http://127.0.0.1:8000
功能
----
* 点选手牌 → 自动匹配合法动作；多义时弹出候选；也可直接展开全部合法动作点选
* 「提示」给出模型 Q 值 Top-3
* AI 自动连走，前端轮询；「自动代打」可让 AI 接管自己
* 一轮结束展示名次/奖励，可「下一轮」继续（级数、进贡由 003 引擎自动处理）
”””
from __future__ import annotations
import argparse
import asyncio
import importlib.util
import os
import random
import sys
import threading
import time
import uuid
from dataclasses import asdict
import numpy as np
import torch
HERE = os.path.dirname(os.path.abspath(__file__))
def _load(mod_name: str, filename: str):
    spec = importlib.util.spec_from_file_location(mod_name, os.path.join(HERE, filename))
    mod = importlib.util.module_from_spec(spec)
    sys.modules[mod_name] = mod
    spec.loader.exec_module(mod)
    return mod
gt = _load(”guandan_tokenizer”, ”002-guandan_tokenizer.py”)
eng = _load(”guandan_engine”, ”003-guandan_engine.py”)
dm = _load(”danlm_model”, ”004-danlm_model.py”)
from fastapi import FastAPI, HTTPException
# noqa: E402
from fastapi.responses import HTMLResponse
# noqa: E402
from pydantic import BaseModel
# noqa: E402
TYPE_CN = {
    ”pass”: ”过牌”, ”single”: ”单张”, ”double”: ”对子”, ”triple”: ”三同张”,
    ”fullhouse”: ”三带对”, ”tube”: ”连对”, ”plate”: ”飞机”, ”straight”: ”顺子”,
    ”normalbomb”: ”炸弹”, ”flushbomb”: ”同花顺”, ”jokerbomb”: ”天王炸”,
}
SUIT_CN = {”H”: ”♥”, ”S”: ”♠”, ”C”: ”♣”, ”D”: ”♦”}
SUIT_ORDER = ”HSCD”
RANK_CHARS = (”2”, ”3”, ”4”, ”5”, ”6”, ”7”, ”8”, ”9”, ”10”, ”J”, ”Q”, ”K”, ”A”)
OFFICIAL_CKPT = os.path.join(
    HERE, ”danzero/DanLM/ckpts/DanLM_v1/dansformer_v1_best_eval.pt”)
# ---------------------------------------------------------------------------
# 1. 全局配置 & 模型
# ---------------------------------------------------------------------------
ARGS = None
MODEL = None
DEVICE = torch.device(”cpu”)
MODEL_TAG = ”规则 bot”
def load_model(path: str, device: str):
    ”””支持三种来源：官方 DanLM / 自训 ckpt / 空（规则 bot）”””
    global MODEL, DEVICE, MODEL_TAG
    DEVICE = torch.device(device)
    if path == ”auto”:
        path = OFFICIAL_CKPT if os.path.exists(OFFICIAL_CKPT) else ””
    if not path:
        MODEL, MODEL_TAG = None, ”规则 bot（未加载模型）”
        return
    if not os.path.exists(path):
        raise FileNotFoundError(path)
    ck = torch.load(path, map_location=”cpu”, weights_only=False)
    flavor = dm.detect_ckpt_flavor(ck)
    if flavor == ”danzero_mlp”:
        raise ValueError(f”{path} 是 DanZero V1T 的 MLP 权重，架构不兼容”)
    if flavor == ”official_danlm”:
        model, meta = dm.load_official_danlm(path)
        MODEL_TAG = (f”官方 DanLM v1（{meta['transitions']:,} transitions）”)
    else:
        cfg = dm.config_from_checkpoint(ck) or dm.ModelConfig.danlm_v1()
        model = dm.DanLM(cfg)
        model.load_state_dict(ck[”model”])
        MODEL_TAG = (f”{os.path.basename(path)}（step {ck.get('step', '?')}, ”
                     f”d_model={cfg.d_model}）”)
    MODEL = model.to(DEVICE).eval()
    print(f”模型: {MODEL_TAG}   {MODEL.n_params():,} 参数   设备 {DEVICE}”)
# ---------------------------------------------------------------------------
# 2. Agent：模型打分 / 规则 / 随机
# ---------------------------------------------------------------------------
class Brain:
    ”””一轮一个实例；增量维护 token 序列，给所有座位共用。”””
    def __init__(self, mode: str):
        self.mode = mode
        self.rng = random.Random(ARGS.seed + 999)
        self.seq: list[int] = []
        self.mark = 0
    def reset(self, rnd: eng.Round):
        self.seq = list(gt.tokenize_state_prefix(rnd.level, [
            (k, g, r, c) for (k, g, r, c) in rnd.tribute_records if k in (”give”, ”back”)
        ]))
        self.mark = 0
        self.sync(rnd)
    def sync(self, rnd: eng.Round):
        ”””把引擎新增的事件转成 token 追加（每次 step 后调用一次）”””
        for e in rnd.history[self.mark:]:
            if isinstance(e, str):
                self.seq += gt.tokenize_subround() if e == ”subround” else gt.tokenize_wind()
            elif e[1] is None:
                self.seq += gt.tokenize_finished(e[0])
            else:
                self.seq += gt.tokenize_play(np.asarray(e[1]), e[0], rnd.level_idx)
        self.mark = len(rnd.history)
        if len(self.seq) > ARGS.max_seq_len - 1:
            self.seq = self.seq[-(ARGS.max_seq_len - 1):]
    @torch.no_grad()
    def scores(self, rnd: eng.Round, obs, p: int):
        ”””返回该座位每个合法动作的 Q（无模型时返回 None）”””
        if self.mode != ”model” or MODEL is None:
            return None
        seq = self.seq + [gt.PLAYER_OFFSET + p]
        tok = torch.tensor([seq], dtype=torch.long, device=DEVICE)
        lens = torch.tensor([len(seq)], dtype=torch.long, device=DEVICE)
        hand = torch.asarray(obs.hand, dtype=torch.float32).unsqueeze(0).to(DEVICE)
        act = torch.asarray(obs.legal_plays, dtype=torch.float32).unsqueeze(0).to(DEVICE)
        sab = torch.tensor([p], dtype=torch.long, device=DEVICE)
        return MODEL.q_values(tok, hand, act, lens, sab)[0].cpu().numpy()
    def choose(self, rnd, obs, p):
        if self.mode == ”random”:
            return self.rng.randrange(obs.legal_plays.shape[0])
        q = self.scores(rnd, obs, p)
        if q is not None:
            return int(np.argmax(q))
# 规则 bot：领出走张数多且点数小，跟牌用能压过的最小牌，压不起就过
        plays = obs.legal
        not_bomb = [(i, a) for i, a in enumerate(plays)
                    if a.ptype not in (”pass”, ”normalbomb”, ”flushbomb”, ”jokerbomb”)]
        if not_bomb:
            not_bomb.sort(key=lambda ia: (-ia[1].size, ia[1].power))
            return not_bomb[0][0]
        passes = [i for i, a in enumerate(plays) if a.ptype == ”pass”]
        if passes:
            return passes[0]
        bombs = [(i, a) for i, a in enumerate(plays) if a.ptype != ”pass”]
        bombs.sort(key=lambda ia: ia[1].power)
        return bombs[0][0]
# ---------------------------------------------------------------------------
# 3. 会话
# ---------------------------------------------------------------------------
def card_obj(c: int, level_idx: int) -> dict:
    if c == 52:
        return dict(c=c, label=”小王”, suit=”JOKER”, rank=”小王”, red=False,
                    wild=False, level=False)
    if c == 53:
        return dict(c=c, label=”大王”, suit=”JOKER”, rank=”大王”, red=True,
                    wild=False, level=False)
    s, r = c // 13, c % 13
    return dict(c=c, label=SUIT_CN[SUIT_ORDER[s]] + RANK_CHARS[r],
                suit=SUIT_ORDER[s], rank=RANK_CHARS[r],
                red=s in (0, 3), wild=(c == level_idx), level=(r == level_idx))
def play_label(pl) -> str:
    name = TYPE_CN.get(pl.ptype, pl.ptype)
    if pl.ptype == ”pass”:
        return ”过牌”
    rank = RANK_CHARS[pl.main_rank] if pl.main_rank is not None and pl.main_rank < 13 else ””
    return f”{name} {rank}”.strip()
class Session:
    def __init__(self, level: int, seat: int, ai_mode: str):
        self.id = uuid.uuid4().hex[:8]
        self.seat = seat
        self.lock = threading.RLock()
        self.game = eng.Game(seed=ARGS.seed + random.randrange(10 ** 6),
                             start_level=level)
        self.brain = Brain(ai_mode)
        self.auto_play = False
        self.ai_running = False
# 防止多个接口并发启动后台 AI 任务
        self.message = ””
        self.last_result = None
        self.legal_cache: list = []
        self.new_round()
# -- 轮管理 --
    def new_round(self):
        self.rnd = self.game.play_round()
        self.brain.reset(self.rnd)
        tr = [f”{'进贡' if k == 'give' else '还贡' if k == 'back' else '抗贡'} ”
              f”P{g}→P{r} {gt.card_str(c)}”
              for k, g, r, c in self.rnd.tribute_records]
        self.message = (”  ｜  ”.join(tr) if tr else ”新的一轮，开始！”)
        self.last_result = None
        self.legal_cache = []
        return self.state()
    def next_round(self):
        over = self.game.finish_round(self.rnd)
        if over:
            self.last_result = dict(over=True, text=”本局结束（一方过 A），点击「新的一局」重开”)
        return self.new_round()
    def restart(self):
        self.game = eng.Game(seed=random.randrange(10 ** 9),
                             start_level=ARGS.level)
        return self.new_round()
# -- 单步推进 --
    def step(self, idx: int):
        p = self.rnd.current
        self.rnd.step(idx)
        self.brain.sync(self.rnd)
        if self.rnd.done:
            fo = self.rnd.finish_order
            names = [”头游”, ”二游”, ”三游”, ”末游”]
            order = ” ”.join(f”{names[i]}=P{q}” for i, q in enumerate(fo))
            win = fo[0] in (self.seat, eng.MATE[self.seat])
            self.last_result = dict(
                over=True, win=win, order=order,
                reward=self.rnd.rewards[self.seat],
                uid=uuid.uuid4().hex,
# 每轮结果唯一，前端据此避免重复弹窗
                text=f”{'你的队伍获胜' if win else '本轮失利'}”)
            self.message = ”本轮结束”
    def ai_turn_once(self) -> bool:
        ”””推进一步 AI；返回是否确实推进了”””
        with self.lock:
            if self.rnd.done:
                return False
            obs = self.rnd.get_observation()
            p = obs.player
            if p == self.seat and not self.auto_play:
                return False
            idx = self.brain.choose(self.rnd, obs, p)
            self.step(idx)
            return True
# -- 状态序列化 --
    def history_json(self, k=14):
        out = []
        for e in self.rnd.history[-k:]:
            if isinstance(e, str):
                out.append(dict(player=-1, label=”— 新的一圈 —” if e == ”subround” else ”接风”,
                                cards=[]))
            elif e[1] is None:
                out.append(dict(player=e[0], label=”出完牌”, cards=[]))
            else:
                cards, ptype, main = gt.decode_action(e[1])
                pl = eng.Play(ptype, main, tuple(cards), 0)
                out.append(dict(player=e[0], label=play_label(pl),
                                cards=[card_obj(c, self.rnd.level_idx) for c in
                                       sorted(cards, key=lambda x: (x % 13 if x < 52 else 99,
                                                                    x // 13))]))
        return out
    def legal_json(self, obs, scores=None):
        out = []
        for i, pl in enumerate(obs.legal):
            out.append(dict(
                idx=i, label=play_label(pl),
                cards=[int(c) for c in pl.cards],
                card_objs=[card_obj(c, self.rnd.level_idx) for c in pl.cards],
                q=float(scores[i]) if scores is not None else None,
            ))
        return out
    def state(self):
        with self.lock:
            rnd, done = self.rnd, self.rnd.done
            li = rnd.level_idx
            obs = None if done else rnd.get_observation()
            is_human = (not done and obs.player == self.seat)
            legal, hints = [], []
            if is_human:
                scores = self.brain.scores(rnd, obs, self.seat) \
                    if (self.brain.mode == ”model” and MODEL is not None) else None
                self.legal_cache = obs.legal
                legal = self.legal_json(obs, scores)
                if scores is not None:
                    top = np.argsort(scores)[::-1][:3]
                    hints = [dict(label=legal[int(i)][”label”],
                                  q=float(scores[i]),
                                  cards=legal[int(i)][”cards”]) for i in top]
            lead = None
            if rnd.lead_play is not None:
                pl = rnd.lead_play
                lead = dict(player=rnd.lead_player, label=play_label(pl),
                            cards=[card_obj(c, li) for c in pl.cards])
            hand = []
            for c in rnd.hands[self.seat]:
                hand.append(card_obj(c, li))
            hand.sort(key=lambda x: (eng.rank_power(
                eng.rank_index(x[”c”]), li), x[”c”]))
            return dict(
                game_id=self.id, phase=”over” if done else ”playing”,
                level=rnd.level, level_rank=RANK_CHARS[li],
                round_no=self.game.round_no,
                team_levels=list(self.game.team_levels),
                seat=self.seat, current=rnd.current,
                is_human_turn=is_human, auto_play=self.auto_play,
                hand=hand, counts=[len(h) for h in rnd.hands],
                finished=list(rnd.finish_order),
                lead=lead, history=self.history_json(),
                legal=legal, hints=hints, message=self.message,
                result=self.last_result, model=MODEL_TAG,
            )
# ---------------------------------------------------------------------------
# 4. FastAPI
# ---------------------------------------------------------------------------
app = FastAPI(title=”DanLM GuanDan Web Game”)
sessions: dict[str, Session] = {}
_sessions_lock = threading.Lock()
def get(game_id: str) -> Session:
    s = sessions.get(game_id)
    if s is None:
        raise HTTPException(404, ”对局不存在，请刷新页面”)
    return s
class NewReq(BaseModel):
    game_id: str = ””
class IdReq(BaseModel):
    game_id: str
class PlayReq(BaseModel):
    game_id: str
    cards: list[int] | None = None
    action_index: int | None = None
class AutoReq(BaseModel):
    game_id: str
    enabled: bool
@app.get(”/api/info”)
async def info():
    return dict(model=MODEL_TAG, seat=ARGS.seat, level=ARGS.level,
                ai=ARGS.ai, device=str(DEVICE),
                official=os.path.exists(OFFICIAL_CKPT))
@app.post(”/api/new-game”)
async def new_game(req: NewReq):
    with _sessions_lock:
        if req.game_id and req.game_id in sessions:
            del sessions[req.game_id]
        s = Session(ARGS.level, ARGS.seat, ARGS.ai)
        sessions[s.id] = s
    asyncio.create_task(_run_ai_turns(s))
    return s.state()
@app.get(”/api/state”)
async def state(game_id: str):
    return get(game_id).state()
@app.post(”/api/play”)
async def play(req: PlayReq):
    s = get(req.game_id)
    with s.lock:
        if s.rnd.done:
            raise HTTPException(400, ”本轮已结束”)
        obs = s.rnd.get_observation()
        if obs.player != s.seat:
            raise HTTPException(400, ”还没轮到你”)
        idx = req.action_index
        if idx is None:
            if req.cards is None:
                raise HTTPException(400, ”缺少 cards 或 action_index”)
            target = sorted(int(c) for c in req.cards)
            matches = [i for i, pl in enumerate(obs.legal)
                       if sorted(pl.cards) == target]
            if not matches:
                return dict(error=”这几张牌无法组成合法牌型（或压不过上家）”,
                            state=s.state())
            if len(matches) > 1:
                return dict(ambiguous=True,
                            choices=[dict(idx=i, label=play_label(obs.legal[i]),
                                          cards=[int(c) for c in obs.legal[i].cards])
                                     for i in matches],
                            state=s.state())
            idx = matches[0]
        if idx < 0 or idx >= obs.legal_plays.shape[0]:
            raise HTTPException(400, ”非法动作下标”)
        s.step(int(idx))
        st = s.state()
    if st[”phase”] == ”playing” and not st[”is_human_turn”]:
        asyncio.create_task(_run_ai_turns(s))
    return dict(state=st)
@app.post(”/api/pass”)
async def pass_action(req: IdReq):
    s = get(req.game_id)
    with s.lock:
        obs = s.rnd.get_observation()
        idx = next((i for i, pl in enumerate(obs.legal) if pl.ptype == ”pass”), None)
        if idx is None:
            raise HTTPException(400, ”本轮你是领出，不能过牌”)
        s.step(idx)
        st = s.state()
    if st[”phase”] == ”playing” and not st[”is_human_turn”]:
        asyncio.create_task(_run_ai_turns(s))
    return dict(state=st)
@app.post(”/api/hint”)
async def hint(req: IdReq):
    s = get(req.game_id)
    return dict(state=s.state())
@app.post(”/api/auto-play”)
async def auto_play(req: AutoReq):
    s = get(req.game_id)
    s.auto_play = req.enabled
    st = s.state()
    if req.enabled and st[”phase”] == ”playing”:
        asyncio.create_task(_run_ai_turns(s))
    return dict(state=st)
@app.post(”/api/next-round”)
async def next_round(req: IdReq):
    s = get(req.game_id)
    st = s.next_round()
    if st[”phase”] == ”playing” and not st[”is_human_turn”]:
        asyncio.create_task(_run_ai_turns(s))
    return dict(state=st)
@app.post(”/api/restart”)
async def restart(req: IdReq):
    s = get(req.game_id)
    st = s.restart()
    if st[”phase”] == ”playing” and not st[”is_human_turn”]:
        asyncio.create_task(_run_ai_turns(s))
    return dict(state=st)
@app.post(”/api/ai-step”)
async def ai_step(req: IdReq):
    ”””手动推进一步 AI（当自动任务未启动时的兜底）”””
    s = get(req.game_id)
    s.ai_turn_once()
    return dict(state=s.state())
async def _run_ai_turns(s: Session):
    ”””参考官方 server.py：后台带延迟连走，直到轮到人类或本轮结束。”””
    with s.lock:
        if s.ai_running:
            return
        s.ai_running = True
    try:
        while True:
            with s.lock:
                if s.rnd.done:
                    break
                obs = s.rnd.get_observation()
                if obs.player == s.seat and not s.auto_play:
                    break
            await asyncio.sleep(ARGS.delay)
            if not s.ai_turn_once():
                break
    except Exception as e:
        s.message = f”AI 异常：{e}”
    finally:
        with s.lock:
            s.ai_running = False
@app.get(”/”, response_class=HTMLResponse)
async def index():
    return HTML
# ---------------------------------------------------------------------------
# 5. 前端（内联）
# ---------------------------------------------------------------------------
CSS = r”””
*{box-sizing:border-box;margin:0;padding:0}
:root{--felt:#0d5c43;--felt2:#08402f;--gold:#e8c56a;--ink:#12211d;--red:#d8453f;--line:rgba(255,255,255,.14)}
body{font-family:-apple-system,BlinkMacSystemFont,”PingFang SC”,”Microsoft YaHei”,sans-serif;
 background:radial-gradient(ellipse at 50% 35%,#12775a 0%,var(--felt2) 70%,#04251b 100%);
 color:#f3f6f4;min-height:100vh;overflow-x:hidden}
.wrap{max-width:1180px;margin:0 auto;padding:14px 18px 28px}
header{display:flex;align-items:center;gap:16px;flex-wrap:wrap;margin-bottom:12px}
h1{font-size:20px;letter-spacing:2px;color:var(--gold);font-weight:700}
.tag{font-size:12px;padding:4px 10px;border:1px solid var(--line);border-radius:20px;opacity:.85}
.tag b{color:var(--gold);font-weight:600}
.spacer{flex:1}
button{cursor:pointer;border:1px solid var(--line);background:rgba(255,255,255,.09);color:#fff;
 padding:8px 15px;border-radius:9px;font-size:13px;transition:.15s}
button:hover:not(:disabled){background:rgba(255,255,255,.2);transform:translateY(-1px)}
button:disabled{opacity:.38;cursor:not-allowed}
button.primary{background:linear-gradient(135deg,#e8c56a,#c99a3d);color:#2b1d05;border:none;font-weight:700}
button.ghost{background:transparent}
.table{position:relative;border:2px solid rgba(232,197,106,.35);border-radius:22px;
 background:radial-gradient(ellipse at 50% 50%,rgba(255,255,255,.06),rgba(0,0,0,.16));
 min-height:470px;padding:14px;box-shadow:inset 0 0 60px rgba(0,0,0,.28),0 14px 40px rgba(0,0,0,.25)}
.seats{display:grid;grid-template-columns:1fr 1fr 1fr;grid-template-rows:auto 1fr auto;
 gap:8px;height:100%;min-height:440px}
.seat{display:flex;flex-direction:column;align-items:center;gap:6px;justify-content:center}
.seat.top{grid-column:2;grid-row:1}.seat.left{grid-column:1;grid-row:2}
.seat.right{grid-column:3;grid-row:2}.seat.bottom{grid-column:2;grid-row:3}
.badge{display:flex;align-items:center;gap:8px;background:rgba(0,0,0,.32);
 padding:7px 14px;border-radius:30px;font-size:13px;border:1px solid var(--line)}
.badge.me{border-color:var(--gold);box-shadow:0 0 0 1px rgba(232,197,106,.3)}
.badge.active{background:rgba(232,197,106,.22);border-color:var(--gold)}
.dot{width:8px;height:8px;border-radius:50%;background:#6fd39b}
.dot.turn{background:var(--gold);box-shadow:0 0 8px var(--gold);animation:pulse 1s infinite}
@keyframes pulse{50%{opacity:.35}}
.cardback{display:flex;gap:3px}
.cb{width:18px;height:26px;border-radius:3px;background:linear-gradient(135deg,#2b6ea8,#173d63);
 border:1px solid rgba(255,255,255,.4)}
.center{grid-column:2;grid-row:2;display:flex;flex-direction:column;align-items:center;
 justify-content:center;gap:10px;text-align:center}
.center .lead{background:rgba(0,0,0,.3);border:1px solid var(--line);border-radius:14px;
 padding:10px 14px;max-width:520px}
.center .lead .who{font-size:11px;opacity:.7;margin-bottom:6px}
.cards{display:flex;flex-wrap:wrap;gap:5px;justify-content:center}
.card{width:38px;height:54px;border-radius:6px;background:#fbfaf5;color:var(--ink);
 display:flex;flex-direction:column;align-items:center;justify-content:center;
 font-weight:700;font-size:15px;line-height:1;box-shadow:0 2px 5px rgba(0,0,0,.3);
 border:1px solid #d8d5c8;user-select:none;position:relative;flex:none}
.card.red{color:var(--red)}
.card.wild{outline:2px solid var(--gold);outline-offset:-2px}
.card.wild::after{content:”配”;position:absolute;top:-6px;right:-5px;background:var(--gold);
 color:#2b1d05;font-size:9px;padding:1px 3px;border-radius:4px;font-weight:800}
.card.level{border-bottom:3px solid var(--gold)}
.card.joker{font-size:11px;width:38px}
.hand{display:flex;flex-wrap:wrap;gap:1px;justify-content:center;margin:12px 0 6px;min-height:62px}
.hand .card{width:40px;height:58px;font-size:16px;cursor:pointer;transition:transform .12s;
 box-shadow:0 3px 6px rgba(0,0,0,.35)}
.hand .card:hover{transform:translateY(-7px)}
.hand .card.sel{transform:translateY(-12px);outline:3px solid var(--gold);outline-offset:1px}
.panel{display:flex;gap:8px;align-items:center;justify-content:center;flex-wrap:wrap;margin-top:6px}
.msg{text-align:center;font-size:13px;opacity:.85;min-height:20px;margin:6px 0}
.msg.err{color:#ffb3a7}.msg.ok{color:var(--gold)}
.side{display:grid;grid-template-columns:1.35fr 1fr;gap:12px;margin-top:12px}
.box{background:rgba(0,0,0,.24);border:1px solid var(--line);border-radius:14px;padding:12px 14px}
.box h3{font-size:12px;letter-spacing:1px;color:var(--gold);margin-bottom:9px;font-weight:600}
.log{max-height:190px;overflow:auto;font-size:12px;line-height:1.85}
.log .row{display:flex;gap:8px;padding:2px 0;border-bottom:1px dashed rgba(255,255,255,.06)}
.log .who{width:34px;flex:none;opacity:.65}
.log .cards2{display:flex;gap:2px;flex-wrap:wrap}
.mini{font-size:11px;padding:1px 5px;border-radius:4px;background:rgba(255,255,255,.1);
 border:1px solid var(--line);color:#f3f6f4}
.mini.red{color:var(--red)}
.legal{max-height:190px;overflow:auto;display:flex;flex-direction:column;gap:5px}
.lrow{display:flex;gap:7px;align-items:center;font-size:12px;background:rgba(255,255,255,.06);
 border-radius:7px;padding:5px 8px;cursor:pointer;border:1px solid transparent}
.lrow:hover{background:rgba(232,197,106,.18);border-color:var(--gold)}
.lrow .q{margin-left:auto;color:var(--gold);font-variant-numeric:tabular-nums}
.hint{font-size:12px;opacity:.9;line-height:1.9}
.overlay{position:fixed;inset:0;background:rgba(0,0,0,.62);display:none;
 align-items:center;justify-content:center;z-index:20}
.overlay.show{display:flex}
.modal{background:#12362b;border:1px solid var(--gold);border-radius:18px;padding:26px 32px;
 text-align:center;max-width:420px;box-shadow:0 20px 60px rgba(0,0,0,.5)}
.modal h2{color:var(--gold);font-size:22px;margin-bottom:10px}
.modal p{font-size:13px;opacity:.9;line-height:1.8;margin-bottom:16px}
footer{text-align:center;font-size:11px;opacity:.5;margin-top:14px}
@media(max-width:760px){.side{grid-template-columns:1fr}.card{width:32px;height:46px;font-size:13px}
 .hand .card{width:36px;height:52px;font-size:14px}.table{min-height:390px}}
”””
JS = r”””
let S=null, gid='', selected=new Set(), busy=false, timer=null;
let lastSig='', stuck=0;
let resultUid='', dismissedUid='';   // 结果弹窗：同一 uid 关闭后不再重复弹出
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/[&<>]/g,c=>({'&':'&','<':'<','>':'>'}[c]));
function cardHTML(c){
  const cls=['card',c.red?'red':'',c.wild?'wild':'',c.level?'level':'',c.suit==='JOKER'?'joker':''].join(' ');
  return `${esc(c.rank)}${c.suit==='JOKER'?'':`${esc(c.label[0])}`}`;
}
function miniHTML(c){
  return `${esc(c.label)}`;
}
async function api(path, body){
  const r=await fetch(path,{method:'POST',headers:{'Content-Type':'application/json'},
    body:JSON.stringify(body||{})});
  if(!r.ok){const t=await r.text();throw new Error(t)}
  return r.json();
}
function msg(t,cls=''){const m=$('#msg');m.textContent=t;m.className='msg '+cls}
function render(state){
  S=state; gid=state.game_id;
  $('#model').innerHTML=`${esc(state.model)}`;
  $('#meta').innerHTML=`打 ${esc(state.level_rank)} ｜ 第 ${state.round_no} 轮 ｜ 级数 ${state.team_levels.join(' : ')}`;
  // 屏幕位置固定：上=对家，右=下家，左=上家，下=自己；按人类座位换算绝对座位
  const layout=[['s2','cb2',(state.seat+2)%4,'对家'],
                ['s1','cb1',(state.seat+1)%4,'下家'],
                ['s3','cb3',(state.seat+3)%4,'上家']];
  layout.forEach(([bid,cid,p,rel])=>{
    const b=$('#'+bid);
    b.className='badge'+(p===state.current&&state.phase==='playing'?' active':'');
    b.innerHTML=`
      P${p} ${rel} ${state.counts[p]} 张
      ${state.finished.includes(p)?'✅':''}`;
    $('#'+cid).innerHTML=Array.from({length:Math.min(8,state.counts[p])},()=>'').join('');
  });
  const me=$('#s0');
  me.className='badge me'+(state.current===state.seat&&state.phase==='playing'?' active':'');
  me.innerHTML=`
    你（P${state.seat}） ${state.counts[state.seat]} 张
    ${state.finished.includes(state.seat)?'✅':''}`;
  // 两副牌存在完全相同的牌，选中状态必须按「手牌下标」而非 card_int
  $('#hand').innerHTML=state.hand.map((c,i)=>
    `${esc(c.rank)}${c.suit==='JOKER'?'':`${esc(c.label[0])}`}`).join('');
  const lead=$('#lead');
  lead.innerHTML=state.lead
    ? `P${state.lead.player} 领出 · ${esc(state.lead.label)}
       ${state.lead.cards.map(cardHTML).join('')}`
    : `新一轮，自由领出 ✨`;
  $('#log').innerHTML=state.history.map(h=>
    `${h.player<0?'·':'P'+h.player}
     ${esc(h.label)}${h.cards.map(miniHTML).join('')}`).join('');
  const lg=$('#log'); lg.scrollTop=lg.scrollHeight;
  const can=state.phase==='playing'&&state.is_human_turn&&!state.auto_play;
  $('#btnPlay').disabled=!can; $('#btnPass').disabled=!can||!state.legal.some(l=>l.label==='过牌');
  $('#btnClear').disabled=!can; $('#btnHint').disabled=!can||!state.hints.length;
  $('#legal').innerHTML=can
    ? state.legal.map(l=>`
        ${esc(l.label)}${l.card_objs.map(miniHTML).join('')}
        ${l.q!==null&&l.q!==undefined?`${l.q.toFixed(2)}`:''}`).join('')
    : `${state.phase==='over'?'本轮结束':'AI 思考中…'}`;
  $('#hints').innerHTML=state.hints.length
    ? state.hints.map((h,i)=>`${i+1}. ${esc(h.label)} (${h.q.toFixed(2)})`).join('')
    : '（加载模型后可用）';
  msg(state.message||'');
  const ov=$('#overlay');
  resultUid = (state.phase==='over'&&state.result) ? (state.result.uid||'') : '';
  // 轮末仍在轮询，只有「新结果」且「未被用户关闭」时才弹；否则保持关闭
  if(resultUid && resultUid!==dismissedUid){
    ov.classList.add('show');
    $('#resultTitle').textContent=state.result.win?'🎉 你的队伍获胜':'本轮失利';
    $('#resultText').innerHTML=`${esc(state.result.order||'')}你的名次奖励 ${state.result.reward>0?'+':''}${state.result.reward}`;
  } else ov.classList.remove('show');
  if(can) clearInterval(timer), timer=null;
  else if(!timer) timer=setInterval(poll,700);
}
function toggleCard(i){
  if(!S||!S.is_human_turn)return;
  if(selected.has(i))selected.delete(i);else selected.add(i);
  render(S);
}
async function poll(){
  if(!gid||busy)return;
  try{
    const r=await fetch('/api/state?game_id='+gid), st=await r.json();
    const sig=st.phase+'|'+st.current+'|'+st.history.length;
    render(st);
    // 兜底：后台 AI 任务若未启动/被丢弃，停滞 3 次轮询后由前端手动推进一步
    if(st.phase==='playing'&&!st.is_human_turn){
      stuck = (sig===lastSig) ? stuck+1 : 0; lastSig=sig;
      if(stuck>=3){stuck=0; await api('/api/ai-step',{game_id:gid});}
    } else {stuck=0; lastSig='';}
  }catch(e){}
}
async function doPlay(body){
  busy=true;msg('出牌中…');
  try{
    const r=await api('/api/play',Object.assign({game_id:gid},body));
    if(r.error){msg(r.error,'err');render(r.state);return}
    if(r.ambiguous){
      const pick=r.choices.map(c=>`${esc(c.label)}`).join(' ');
      msg('这几张牌有多种打法，请选择： '+pick,'ok');
      // 用按钮替换提示文本
      $('#msg').innerHTML='这几张牌有多种打法： '+pick;
      render(r.state);
      $('#msg').innerHTML='这几张牌有多种打法： '+pick;
      return;
    }
    selected.clear();render(r.state);
  }catch(e){msg('出错：'+e.message,'err')}finally{busy=false}
}
function playIdx(i){doPlay({action_index:i})}
function playSelected(){
  if(!selected.size){msg('请先点选手牌','err');return}
  doPlay({cards:[...selected].map(i=>S.hand[i].c)});
}
async function act(path,extra){
  busy=true;
  try{const r=await api(path,Object.assign({game_id:gid},extra||{}));selected.clear();render(r.state)}
  catch(e){msg('出错：'+e.message,'err')}finally{busy=false}
}
async function newGame(){
  busy=true;selected.clear();
  try{const r=await api('/api/new-game',{});render(r)}catch(e){msg(e.message,'err')}finally{busy=false}
}
window.onload=()=>{
  $('#btnPlay').onclick=playSelected;
  $('#btnPass').onclick=()=>act('/api/pass');
  $('#btnClear').onclick=()=>{selected.clear();render(S)};
  $('#btnHint').onclick=()=>act('/api/hint');
  $('#btnAuto').onclick=()=>{const on=!S.auto_play;act('/api/auto-play',{enabled:on})};
  $('#btnNext').onclick=()=>act('/api/next-round');
  $('#btnRestart').onclick=()=>act('/api/restart');
  $('#btnNew').onclick=newGame;
  $('#btnClose').onclick=()=>{
    dismissedUid=resultUid;                    // 记住已关闭的这轮结果
    $('#overlay').classList.remove('show');
  };
  fetch('/api/info').then(r=>r.json()).then(i=>{$('#dev').textContent=i.device});
  newGame();
};
”””
HTML = ”””<!DOCTYPE html>
掼蛋 · DanLM 人机对战””” + CSS + ”””
  🃏 掼蛋 · DanLM 人机对战
  加载中
  新开一局
     P0 / P2 一队　·　P1 / P3 一队
   你（P0）
  出牌 ▶
  过牌
  清空选择
  提示 Q 值
  自动代打
  下一轮
  重开
  出牌流水
  合法动作（点击即出）
    模型建议 Top-3
 002 分词器 · 003 引擎 · 004 DanLM · 009 Web UI　｜　红桃级牌为配牌（金色边框）
 下一轮 ▶
 关闭
””” + JS + ””””””
# ---------------------------------------------------------------------------
# 6. main
# ---------------------------------------------------------------------------
def main():
    global ARGS
    ap = argparse.ArgumentParser(description=”掼蛋 Web 人机对战（DanLM）”)
    ap.add_argument(”--model”, default=”auto”,
                    help=”ckpt 路径；auto=自动用官方 DanLM；''=不加载模型”)
    ap.add_argument(”--device”, default=”cpu”, help=”cpu / mps / cuda”)
    ap.add_argument(”--ai”, choices=(”model”, ”rule”, ”random”), default=”model”,
                    help=”AI 策略；--model '' 时自动退回 rule”)
    ap.add_argument(”--vs”, choices=(”model”, ”rule”, ”random”), default=None,
                    help=”--ai 的别名，与 008-evaluate.py 的调用习惯一致”)
    ap.add_argument(”--host”, default=”127.0.0.1”)
    ap.add_argument(”--port”, type=int, default=8000)
    ap.add_argument(”--seat”, type=int, default=0, choices=(0, 1, 2, 3))
    ap.add_argument(”--seed”, type=int, default=20240501)
    ap.add_argument(”--level”, type=int, default=2, help=”起始级数 2..14”)
    ap.add_argument(”--delay”, type=float, default=0.7, help=”AI 思考延迟（秒）”)
    ap.add_argument(”--max-seq-len”, type=int, default=1280)
    ARGS = ap.parse_args()
    if ARGS.vs:
        ARGS.ai = ARGS.vs
    random.seed(ARGS.seed)
    torch.manual_seed(ARGS.seed)
    load_model(ARGS.model, ARGS.device)
    if MODEL is None:
        ARGS.ai = ”rule”
        print(”未加载模型 → AI 使用规则 bot”)
    if ARGS.ai == ”model” and MODEL is None:
        ARGS.ai = ”rule”
    print(f”AI 策略: {ARGS.ai}　人类座位: P{ARGS.seat}　起始级数: 打 {ARGS.level}”)
    print(f”打开  http://{ARGS.host}:{ARGS.port}”)
    import uvicorn
    uvicorn.run(app, host=ARGS.host, port=ARGS.port, log_level=”warning”)
if __name__ == ”__main__”:
    main()
```