# YOLO 实操指南

> 原文链接：https://juejin.cn/post/7651966621628284991
> 站点：掘金
> 发布时间：2026-06-17

---

面向已掌握机器学习/深度学习基础的工程师，从打标到训练到推理部署的完整 YOLO11 实操手册。**与本项目解耦**，可作为通用参考。

如果你想看本项目内 YOLO 是怎么配置和调用的，去看 [YOLO完整流程.md](YOLO%E5%AE%8C%E6%95%B4%E6%B5%81%E7%A8%8B.md)；如果你想理解 YOLO 通用流程、之后能迁到任何项目，看这份。

---

## 目录

1.  [版本与模型尺寸怎么选](#1-%E7%89%88%E6%9C%AC%E4%B8%8E%E6%A8%A1%E5%9E%8B%E5%B0%BA%E5%AF%B8%E6%80%8E%E4%B9%88%E9%80%89)
2.  [环境装机](#2-%E7%8E%AF%E5%A2%83%E8%A3%85%E6%9C%BA)
3.  [数据标注](#3-%E6%95%B0%E6%8D%AE%E6%A0%87%E6%B3%A8)
4.  [数据集组织与 yaml 配置](#4-%E6%95%B0%E6%8D%AE%E9%9B%86%E7%BB%84%E7%BB%87%E4%B8%8E-yaml-%E9%85%8D%E7%BD%AE)
5.  [训练](#5-%E8%AE%AD%E7%BB%83)
6.  [训练监控](#6-%E8%AE%AD%E7%BB%83%E7%9B%91%E6%8E%A7)
7.  [验证与评估](#7-%E9%AA%8C%E8%AF%81%E4%B8%8E%E8%AF%84%E4%BC%B0)
8.  [推理：整图 / 滑窗 / 视频](#8-%E6%8E%A8%E7%90%86%E6%95%B4%E5%9B%BE--%E6%BB%91%E7%AA%97--%E8%A7%86%E9%A2%91)
9.  [导出与部署](#9-%E5%AF%BC%E5%87%BA%E4%B8%8E%E9%83%A8%E7%BD%B2)
10.  [常见坑与对策](#10-%E5%B8%B8%E8%A7%81%E5%9D%91%E4%B8%8E%E5%AF%B9%E7%AD%96)
11.  [模式选择速查表](#11-%E6%A8%A1%E5%BC%8F%E9%80%89%E6%8B%A9%E9%80%9F%E6%9F%A5%E8%A1%A8)

---

## 1\. 版本与模型尺寸怎么选

### 1.1 YOLO 版本族谱

| 版本 | 出品方 | 协议 | 现状 |
| --- | --- | --- | --- |
| YOLOv5 | Ultralytics | AGPL-3.0 | 仍在维护，生态最广，老代码多 |
| YOLOv8 | Ultralytics | AGPL-3.0 | 上一代主力，文档教程最多 |
| **YOLO11** | Ultralytics | AGPL-3.0 | **当前推荐**，2024 年发布，同精度下参数更少 |
| YOLOv9/YOLOv10 | 学界 | GPL | 论文新颖但生态弱，工业落地谨慎 |
| YOLO-World | 腾讯 | AGPL-3.0 | 开放词汇检测，零样本特殊场景用 |

**默认选 YOLO11**——API 跟 v8 兼容，PIP 包就是 `ultralytics`。

> **AGPL 协议警告**：商用部署需要开源你的代码或买商业 license。内部自用没问题，对外提供服务（含 SaaS）要注意。

### 1.2 尺寸怎么选

YOLO11 提供 5 个尺寸，命名规则：`yolo11<n|s|m|l|x>.pt`。

| 尺寸 | 参数量 | COCO mAP50-95 | 推理速度 (T4 GPU) | 适用场景 |
| --- | --- | --- | --- | --- |
| n (nano) | 2.6M | 39.5 | 1.5ms | 边缘设备、Jetson、CPU 推理 |
| s (small) | 9.4M | 47.0 | 2.5ms | 移动端、CPU 服务、原型快迭代 |
| m (medium) | 20.1M | 51.5 | 4.7ms | **首选**：常规 GPU 服务 |
| l (large) | 25.3M | 53.4 | 6.2ms | 高精度需求 |
| x (xlarge) | 56.9M | 54.7 | 11.3ms | 极限精度，预算管够 |

**选型口诀**：

-   不知道选啥 → `s` 起步打通流程，再按需放大
-   CPU 推理 → 只能 `n` 或 `s`
-   小目标多 / 类别细 → 大一档（数据集小别贪大，会过拟合）
-   mAP 涨不动了再换大尺寸，不要从 `x` 开始

---

## 2\. 环境装机

### 2.1 装 ultralytics

```bash
# 选项 A：pip
pip install ultralytics

# 选项 B：uv（更快）
uv pip install ultralytics

# 选项 C：从源码（要改 ultralytics 内部逻辑时）
git clone https://github.com/ultralytics/ultralytics
cd ultralytics && pip install -e .
```

### 2.2 torch + CUDA 对齐

ultralytics 会自动拉一个 torch，但**默认拉的可能是 CPU 版**。GPU 训练必须先手动装匹配的 torch：

```bash
# 1. 查驱动支持的 CUDA 版本上限
nvidia-smi   # 看右上角 CUDA Version: 12.x

# 2. 去 pytorch.org 选对应版本
# CUDA 12.1（兼容 12.x 驱动）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu121

# CUDA 11.8（老卡）
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu118

# 3. 验证
python -c "import torch; print(torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

**避坑**：

-   `torch.cuda.is_available() == False` 几乎一定是 torch 拉成 CPU 版了，重装时加 `--index-url`
-   Windows 用户用 conda 管 CUDA 会更省心：`conda install pytorch torchvision pytorch-cuda=12.1 -c pytorch -c nvidia`
-   M1/M2 Mac 用 `mps` 设备：`device="mps"`，但 ultralytics 对 mps 支持仍有 bug，复杂模型 fallback CPU

### 2.3 验证装机

```bash
# 跑预训练模型推理一张图，确认整条链路通了
yolo predict model=yolo11n.pt source='https://ultralytics.com/images/bus.jpg'
```

成功后 `runs/detect/predict/` 下会有标好框的图。

---

## 3\. 数据标注

### 3.1 选标注工具

| 工具 | 优势 | 劣势 | 适合 |
| --- | --- | --- | --- |
| **Label Studio** | Web 端、多人协作、能接 ML pre-label | 设备装机略重 | 团队、需要多人审核 |
| **X-AnyLabeling** | 桌面端、内置 YOLO 半自动标注 | 单机版，无协作 | 一个人快速干完 |
| CVAT | 老牌 Web 工具、特性最全 | 部署最复杂 | 大规模、有运维支持 |
| labelImg | 极简、PyPI 一行装 | 已停更，UI 老 | 几百张图的小活 |
| Roboflow | SaaS、零运维 | 数据要上传到云、付费 | 不在乎数据敏感性 |

**默认推荐**：少量数据 X-AnyLabeling、团队协作 Label Studio。

### 3.2 YOLO 标签格式

YOLO 用 **txt 文件**记标签，**每张图对应一个同名 txt**：

```bash
images/train/0001.jpg
labels/train/0001.txt   ← 跟图片同名，扩展名换 .txt
```

txt 每行一个目标，格式：

```xml
<class_id> <cx> <cy> <w> <h>
```

-   `class_id`：整数，从 0 起编
-   `cx, cy`：bbox **中心点** 相对图片宽高的归一化坐标，范围 `[0, 1]`
-   `w, h`：bbox **宽高** 相对图片宽高的归一化值，范围 `[0, 1]`

例子：

```
0 0.512 0.347 0.124 0.089
2 0.876 0.654 0.067 0.108
```

第一行：class 0 的目标，中心在图片中央偏左上一点。

**注意**：

-   是中心点 + 宽高，**不是** xyxy 角点（COCO 是 xywh-corner，VOC 是 xyxy，YOLO 是 cxcywh-center，互相不能混）
-   空 txt 也要存在（表示这张图是负样本，没目标），不要省略
-   文件名严格大小写一致，Linux 上 `0001.JPG` 和 `0001.jpg` 是两张图

### 3.3 半自动标注流程

数据量大（>500 张）时建议：

1.  手标前 100 张
2.  用这 100 张训一个 baseline（即使 mAP 30 也行）
3.  让 baseline 对剩余图出预标
4.  人工只改错的（速度比纯手标快 5-10×）
5.  加入新标过的图再训一轮，重复

X-AnyLabeling 直接内置这个功能（加载自己的 `.pt` 文件），Label Studio 需要起 ML backend。

### 3.4 标注质量要点

-   **bbox 边界紧贴目标**，不要留余白，也不要切掉一截
-   **遮挡处理**：被遮挡 < 50% 仍标完整 bbox；> 80% 通常不标
-   **类内一致性**：所有"水泵"必须按同一标准框（如全部"含底座+管接头"或全部"只含泵体"），中途换标准等于给模型加噪音
-   **困难样本要标**：模糊、偏色、半遮挡——不标的话模型上线遇到就崩
-   **类间不平衡**：某类样本数 < 总数 1%，要么补数据要么砍掉这个类

---

## 4\. 数据集组织与 yaml 配置

### 4.1 标准目录布局

```bash
dataset/
├── images/
│   ├── train/        # 训练集图片
│   ├── val/          # 验证集图片（训练中每个 epoch 评估）
│   └── test/         # 测试集图片（训练全结束后跑一次）
├── labels/
│   ├── train/        # 跟 images/train/ 同名 .txt
│   ├── val/
│   └── test/
└── data.yaml         # 数据集配置（路径 + 类名）
```

**比例参考**：train 70% / val 20% / test 10%（数据少时 80/20，不留 test）。

> **拆分原则**：按**图片** 7:2:1，不能按 bbox。同一张图的所有 bbox 要在同一集合里，否则数据泄漏。

### 4.2 data.yaml 模板

```yaml
# 数据集根目录（绝对路径 or 相对 ultralytics 工作目录）
path: /abs/path/to/dataset

# 图片子目录（相对 path）
train: images/train
val: images/val
test: images/test       # 可选

# 类别数与类名（顺序就是 class_id）
nc: 4
names:
  0: chiller
  1: pump
  2: cooling_tower
  3: heat_exchanger
```

新版 ultralytics 不要求 `nc`（会从 `names` 推），但写上不会出错。

### 4.3 快速拆数据集

```python
# split_dataset.py
import random, shutil
from pathlib import Path

src = Path("dataset/all")                  # 所有图都在这
img_files = list(src.glob("images/*.jpg"))
random.seed(42)
random.shuffle(img_files)

n = len(img_files)
splits = {
    "train": img_files[:int(n * 0.7)],
    "val":   img_files[int(n * 0.7):int(n * 0.9)],
    "test":  img_files[int(n * 0.9):],
}

dst = Path("dataset")
for split, files in splits.items():
    (dst / f"images/{split}").mkdir(parents=True, exist_ok=True)
    (dst / f"labels/{split}").mkdir(parents=True, exist_ok=True)
    for img in files:
        shutil.copy(img, dst / f"images/{split}" / img.name)
        lbl = src / "labels" / (img.stem + ".txt")
        if lbl.exists():
            shutil.copy(lbl, dst / f"labels/{split}" / lbl.name)
```

---

## 5\. 训练

### 5.1 CLI 一行起训

```bash
yolo train \
  model=yolo11s.pt \
  data=dataset/data.yaml \
  epochs=100 \
  imgsz=640 \
  batch=16 \
  device=0
```

输出在 `runs/detect/train/`：

-   `weights/best.pt` — val mAP 最高的权重
-   `weights/last.pt` — 最后一个 epoch 的权重
-   `results.png` — 损失/mAP 曲线图
-   `confusion_matrix.png` — 混淆矩阵
-   `train_batch0.jpg` — 训练数据增强后的样子（必看）

### 5.2 Python 起训（更灵活）

```python
from ultralytics import YOLO

model = YOLO("yolo11s.pt")        # 加载预训练权重

results = model.train(
    data="dataset/data.yaml",
    epochs=100,
    imgsz=640,
    batch=16,
    device=0,                      # GPU id；多卡 "0,1,2,3"；CPU "cpu"
    workers=8,                     # DataLoader 进程数
    patience=30,                   # early stopping：30 epoch 没进步就停
    seed=42,
    project="runs/detect",
    name="exp1",                   # 输出子目录名
    exist_ok=False,                # 重名报错（默认）
    pretrained=True,
    optimizer="auto",              # SGD / Adam / AdamW，auto 让 ultralytics 自选
    lr0=0.01,                      # 初始学习率
    lrf=0.01,                      # 最终学习率 = lr0 * lrf
    momentum=0.937,
    weight_decay=0.0005,
    warmup_epochs=3,
    cos_lr=False,                  # 余弦退火 LR
    close_mosaic=10,               # 最后 N epoch 关 mosaic 增强
    amp=True,                      # 混合精度，省显存
    cache=False,                   # "ram"/"disk" 缓存数据集，IO 瓶颈时开
)
```

### 5.3 关键参数怎么调

| 参数 | 默认 | 调整逻辑 |
| --- | --- | --- |
| `epochs` | 100 | 数据少 (<1k 张) 用 150-300；数据多用 50-100 |
| `imgsz` | 640 | **小目标必须放大到 1280 / 1536**，但显存翻倍 |
| `batch` | 16 | `-1` 让 ultralytics 自选最大；imgsz 翻倍 batch 减半 |
| `patience` | 100 | 数据少时调到 30-50 防过拟合 |
| `lr0` | 0.01 | SGD 用 0.01；Adam/AdamW 用 0.001 |
| `mosaic` | 1.0 | 小目标场景调到 0.5 或关掉（mosaic 会把目标缩得更小） |
| `degrees` | 0 | 旋转增强，OCR / 文档类调到 0；通用目标可开 5-15 |
| `hsv_h/s/v` | 0.015/0.7/0.4 | 灰度/二值图把 hsv\_s, hsv\_v 调到 0 |

### 5.4 数据增强（关键！）

ultralytics 默认开的增强：

-   **Mosaic**：4 图拼一张，对小目标负效应
-   **Mixup**：两图叠加，强正则
-   **Random affine**：平移/缩放/旋转
-   **HSV jitter**：色彩抖动
-   **Flip**：水平翻转（垂直翻转默认关）

**调整原则**：

-   文档/工程图（方向有语义） → `flipud=0, fliplr=0, degrees=0`
-   灰度/二值图 → `hsv_h=0, hsv_s=0, hsv_v=0`
-   小目标 → `mosaic=0.5` 或更低
-   训练后期掉点 → 最后 10 epoch `close_mosaic=10` 关 mosaic 让模型聚焦真实分布

### 5.5 续训

```bash
# 上次中断 / 想多训几轮
yolo train resume model=runs/detect/exp1/weights/last.pt
```

或换成 best 继续训（用 best 比 last 更稳）：

```python
model = YOLO("runs/detect/exp1/weights/best.pt")
model.train(data="dataset/data.yaml", epochs=50, ...)
```

---

## 6\. 训练监控

### 6.1 实时看进度

训练时 stdout 每个 epoch 一行：

```scss
Epoch    GPU_mem   box_loss  cls_loss  dfl_loss  Instances   Size
 10/100   8.42G     1.234    0.876     1.123        47       640
                Class   Images  Instances   Box(P    R   mAP50  mAP50-95)
                  all      120        523    0.78  0.65  0.71    0.42
```

-   `box_loss`：bbox 回归损失，应稳步下降
-   `cls_loss`：分类损失
-   `dfl_loss`：distribution focal loss（边界精度）
-   `P / R / mAP50 / mAP50-95`：val 集指标（每 epoch 跑一次）

### 6.2 看 results.png

训练结束自动生成在 `runs/detect/exp1/results.png`，10 个子图：

-   三条 loss 曲线（box / cls / dfl）—— 应单调下降，平台期说明该停了
-   三条 val loss —— 跟 train loss 差距大说明过拟合
-   P / R / mAP50 / mAP50-95 —— 应单调上升
-   **关键观察**：train loss 还在降但 val mAP 不动 → 过拟合，加增强或减 epochs

### 6.3 TensorBoard

```bash
# 训练时另开终端
tensorboard --logdir runs/detect

# 浏览器打开 http://localhost:6006
```

ultralytics 默认会写 TensorBoard 日志。

### 6.4 Weights & Biases（可选）

```bash
pip install wandb
wandb login
# 训练时指定
yolo train ... project=wandb_proj_name
```

W&B 比 TensorBoard 强在：能跨多次实验对比、超参搜索、远程同步。免费个人账户够用。

---

## 7\. 验证与评估

### 7.1 跑 val

```bash
yolo val model=runs/detect/exp1/weights/best.pt data=dataset/data.yaml
```

输出每个类的 P / R / mAP50 / mAP50-95，**别只看总指标**：某一类指标特别差通常是该类数据不够或标签质量差。

### 7.2 关键指标含义

-   **Precision (P)**：预测出的框里有多少是对的（误报率的反面）
-   **Recall (R)**：所有真实目标里有多少被检出（漏检率的反面）
-   **mAP50**：IoU 阈值 0.5 时的平均精度。**这是公认最常用的指标**
-   **mAP50-95**：IoU 从 0.5 到 0.95，每 0.05 一档，10 个值平均。更严格，反映定位精度

经验值（COCO 上）：

-   mAP50 > 0.7 → 工业可用
-   mAP50 > 0.5 → 给 LLM 当辅助清单可用
-   mAP50 < 0.3 → 不要部署，再标数据或换模型

### 7.3 混淆矩阵

`confusion_matrix.png` 是评估**类间混淆**最直观的图。横轴预测、纵轴真实，对角线就是对的。**关注非对角线大数字**——比如 chiller 总被预测成 cooling\_tower，说明两者视觉特征过近，要么扩数据要么合并类。

### 7.4 错例分析

```python
# 把 val 集所有错例拎出来人工看
from ultralytics import YOLO
model = YOLO("runs/detect/exp1/weights/best.pt")
metrics = model.val(data="dataset/data.yaml", save_json=True, save_hybrid=True)
# 看 runs/detect/val/labels/ 下生成的预测 + 真实对比图
```

**这一步比看数字重要**：理解模型为什么错，比知道错了多少更能指导下一步。

---

## 8\. 推理：整图 / 滑窗 / 视频

### 8.1 整图推理

```python
from ultralytics import YOLO

model = YOLO("best.pt")

# 单图
results = model.predict(
    source="test.jpg",
    conf=0.25,        # 置信度阈值
    iou=0.45,         # NMS IoU 阈值
    imgsz=640,        # 推理时缩放到的边长（必须是 32 的倍数）
    device=0,
    max_det=300,      # 单图最大输出框数
    save=True,        # 落盘可视化结果
    save_txt=True,    # 落盘 YOLO txt 格式预测
    save_conf=True,   # txt 里带置信度
)

# 解析结果
for r in results:
    boxes = r.boxes
    for box in boxes:
        cls_id = int(box.cls)
        conf = float(box.conf)
        x1, y1, x2, y2 = box.xyxy[0].tolist()
        print(f"class={cls_id}, conf={conf:.2f}, bbox=({x1:.0f},{y1:.0f},{x2:.0f},{y2:.0f})")
```

### 8.2 批量推理目录

```python
results = model.predict(source="test_images/", save=True)
# 或 glob
results = model.predict(source="test_images/*.jpg", save=True)
```

### 8.3 滑窗推理（大图小目标必备）

整图推理会缩到 `imgsz`（默认 640）——4000×3000 的图缩到 640 后，原本 30px 的小目标变成 5px，模型看不见。

**滑窗方案**：切片推理 + 跨片合并。

```python
from ultralytics import YOLO
from PIL import Image
import numpy as np

def slide_predict(model, image_path, window=1280, step=640, conf=0.25):
    """滑窗推理，返回原图坐标系下的所有检测框"""
    img = Image.open(image_path).convert("RGB")
    W, H = img.size

    # 右下 padding 到 step 整数倍，保证窗口覆盖
    pad_w = ((W + step - 1) // step) * step + (window - step) - W
    pad_h = ((H + step - 1) // step) * step + (window - step) - H
    if pad_w > 0 or pad_h > 0:
        arr = np.array(img)
        arr = np.pad(arr, ((0, max(0, pad_h)), (0, max(0, pad_w)), (0, 0)),
                     mode="constant", constant_values=255)
        img = Image.fromarray(arr)

    all_boxes = []   # (cls, conf, x1, y1, x2, y2) 在原图坐标系
    PW, PH = img.size
    for y in range(0, PH - window + 1, step):
        for x in range(0, PW - window + 1, step):
            chip = img.crop((x, y, x + window, y + window))
            results = model.predict(source=np.array(chip), conf=conf, verbose=False)
            for r in results:
                for box in r.boxes:
                    bx1, by1, bx2, by2 = box.xyxy[0].tolist()
                    # 坐标加偏移回原图，并裁剪到原图范围
                    all_boxes.append((
                        int(box.cls), float(box.conf),
                        max(0, bx1 + x), max(0, by1 + y),
                        min(W, bx2 + x), min(H, by2 + y),
                    ))
    return merge_overlapping_boxes(all_boxes)

def merge_overlapping_boxes(boxes, iou_thresh=0.3):
    """跨窗口合并：用单边重叠比而非标准 IoU，处理小框被大框包含的情况"""
    if not boxes:
        return []
    items = list(boxes)
    while True:
        visited = [False] * len(items)
        updated = []
        merged_any = False
        for i, cur in enumerate(items):
            if visited[i]:
                continue
            visited[i] = True
            cid, conf, x1, y1, x2, y2 = cur
            largest = (x2 - x1) * (y2 - y1)
            for j in range(i + 1, len(items)):
                if visited[j]:
                    continue
                cid2, conf2, jx1, jy1, jx2, jy2 = items[j]
                if cid != cid2:
                    continue
                # 单边重叠比
                xx1, yy1 = max(x1, jx1), max(y1, jy1)
                xx2, yy2 = min(x2, jx2), min(y2, jy2)
                inter = max(0, xx2 - xx1) * max(0, yy2 - yy1)
                a1 = max(1e-9, (x2 - x1) * (y2 - y1))
                a2 = max(1e-9, (jx2 - jx1) * (jy2 - jy1))
                if max(inter / a1, inter / a2) > iou_thresh:
                    visited[j] = True
                    merged_any = True
                    area_j = (jx2 - jx1) * (jy2 - jy1)
                    if area_j > largest:
                        largest = area_j
                        cid, conf = cid2, conf2
                    x1, y1 = min(x1, jx1), min(y1, jy1)
                    x2, y2 = max(x2, jx2), max(y2, jy2)
            updated.append((cid, conf, x1, y1, x2, y2))
        items = updated
        if not merged_any:
            break
    return items
```

**滑窗参数经验**：

-   `window` = 训练 imgsz（如果训练 imgsz=1280，window 取 1280）
-   `step` = window × 0.5（50% 重叠，目标框跨边界时仍有窗口能完整捕获）
-   重叠率 < 25% 会丢边缘目标，> 75% 计算量翻倍但收益递减

### 8.4 视频 / 摄像头

```python
# 视频文件
model.predict(source="video.mp4", save=True)

# 摄像头实时
model.predict(source=0, show=True, stream=True)  # 0 是默认摄像头

# RTSP
model.predict(source="rtsp://192.168.1.100:554/stream", stream=True)
```

`stream=True` 用生成器逐帧返回，避免一次性把视频读进内存。

---

## 9\. 导出与部署

### 9.1 导出格式对照

| 格式 | 平台 | 速度提升 | 何时用 |
| --- | --- | --- | --- |
| `.pt` | PyTorch | \- | 开发、Python 服务 |
| `.onnx` | 跨框架 | 1.5× CPU | 跨平台部署、转中间格式 |
| `.engine` | TensorRT (NVIDIA) | 3-5× GPU | NVIDIA GPU 极致性能 |
| `_openvino_model/` | OpenVINO (Intel) | 3× CPU | Intel CPU/iGPU 服务 |
| `.tflite` | TFLite | \- | Android / 嵌入式 |
| `.mlpackage` | CoreML | \- | iOS / macOS |

### 9.2 导出命令

```bash
# ONNX
yolo export model=best.pt format=onnx imgsz=640 simplify=True opset=12

# TensorRT（必须在目标 GPU 上导出！）
yolo export model=best.pt format=engine imgsz=640 device=0 half=True

# OpenVINO
yolo export model=best.pt format=openvino imgsz=640
```

`half=True` 用 FP16，速度翻倍精度损失 < 1% mAP50。INT8 量化需要校准数据集。

### 9.3 用导出后的模型推理

```python
# ultralytics 透明加载所有格式
model = YOLO("best.onnx")        # 跟 best.pt 一样的接口
model.predict(source="test.jpg")
```

### 9.4 部署清单

落地服务前必查：

-   [ ]  训练 imgsz 跟推理 imgsz **完全一致**（否则定位错位）
-   [ ]  训练数据的预处理（灰度/二值/归一化）在推理端复刻
-   [ ]  NMS 阈值（conf / iou）从 val 集调出最佳值，别用默认
-   [ ]  显存 / 内存峰值压测：连续推 100 张图看有无泄漏
-   [ ]  异常输入兜底：空图、纯黑、超大图（>20MB）、损坏文件
-   [ ]  日志：每次推理记 `(image_id, detection_count, latency_ms, max_conf)`

---

## 10\. 常见坑与对策

### 10.1 训练发散（loss 变 NaN）

-   **学习率太大**：`lr0` 减半（0.01 → 0.005）
-   **batch 太小** (<4)：增大或开梯度累积
-   **AMP 数值不稳**：`amp=False` 关混合精度试试
-   **数据有脏标签**：bbox 超出 \[0,1\] 范围、宽高为负 → 跑一遍校验脚本

### 10.2 过拟合（train mAP 很高、val 很低）

-   加增强：mosaic / mixup / random affine
-   减小模型尺寸（n/s → 不要硬上 l/x）
-   加 `weight_decay`（0.0005 → 0.001）
-   减 epochs，靠 `patience` 早停

### 10.3 某类完全检不到

按可能性排：

1.  该类样本数太少（< 总数 1%）→ 补数据或合并类
2.  该类目标特别小（< 10×10 px）→ 提升 imgsz
3.  该类标注质量差 → 抽查标签
4.  该类视觉跟另一类太像 → 看混淆矩阵确认

### 10.4 小目标 mAP 低

-   `imgsz` 提到 1280 / 1536（最有效）
-   用滑窗推理，不要整图缩
-   关 mosaic（mosaic 会让小目标更小）
-   升级模型尺寸到 m 或 l
-   数据增强用 `copy_paste`（小目标多复制几份贴到别处）

### 10.5 大图 OOM

-   减 `batch`：`batch=4` 或 `batch=2`
-   减 `imgsz`：但小目标场景不能减太多
-   开 `amp=True`（混合精度，省 30-50% 显存）
-   用 `accumulate` 梯度累积模拟大 batch（ultralytics 内部自动）

### 10.6 推理慢

按优先级：

1.  **导出到 TensorRT/OpenVINO**（3-5×）
2.  **half=True** FP16（2×，几乎无精度损失）
3.  降低 `imgsz`（640 → 416，速度 1.5×）
4.  模型尺寸降一档（m → s，速度 2-3×）
5.  批量推理（batch 推理比单张循环快 5-10×）

### 10.7 标签文件位置错

ultralytics 找 labels 的规则：把 `images/` 替换为 `labels/`，**这是硬编码**。所以必须：

```bash
.../my_dataset/images/train/0001.jpg
.../my_dataset/labels/train/0001.txt   ← 必须在 labels/ 而不是 annotations/
```

放别处再软链 / data.yaml 里指都不行。

### 10.8 类别表对不齐

训练数据集的 `class_id` 顺序必须**严格跟** data.yaml 里 `names` 顺序一致。如果中途加新类：

-   **永远在末尾追加**，不要插中间。插中间会让历史标签语义偏移。
-   删掉某类时，**不要重排剩余类的 id**，而是在 names 里留空位（或重新跑一遍标签转换脚本）。

### 10.9 训练数据预处理跟推理不一致

最隐蔽的坑。比如训练时把图二值化（threshold=127）了，推理时直接喂彩色图——模型看到的是训练分布外的输入，mAP 暴跌。

**对策**：把预处理写成可复用函数，训练/推理都调它：

```python
def preprocess(img_pil):
    gray = np.array(img_pil.convert("L"))
    return np.where(gray >= 127, 255, 0).astype(np.uint8)
```

---

## 11\. 模式选择速查表

### 11.1 整图 vs 滑窗

| 场景 | 选 |
| --- | --- |
| 图片 ≤ 训练 imgsz × 2 | 整图 |
| 图片 > 训练 imgsz × 2 且目标小（占图 < 5%） | 滑窗 |
| 实时视频流 | 整图（滑窗慢） |
| 单张图能等 1-10 秒 | 滑窗（精度优先） |

### 11.2 单通道 vs 三通道

YOLO 默认 ch=3，**改 ch=1 的代价远大于收益**——除非：

-   输入本来就是单通道（红外、X 光、激光雷达投影）
-   显存 / 算力极限敏感（边缘设备）

通常做法是**ch=3 但三通道复制灰度值**，比专门训 ch=1 模型省事得多。

### 11.3 conf / iou 怎么调

-   **conf**（置信度阈值）：
    -   默认 0.25 偏低，会有较多误报
    -   工业部署常用 0.5-0.7（误报敏感）
    -   召回敏感场景 0.1-0.25（漏检敏感）
-   **iou**（NMS 阈值）：
    -   默认 0.45 适合一般场景
    -   密集小目标（人群、车流）调 0.6-0.7（保留重叠目标）
    -   单目标稀疏场景 0.3（去重更狠）

调法：跑一次 val，看 P-R 曲线，选 F1 最高对应的 conf。

### 11.4 device 速查

| device 设置 | 含义 |
| --- | --- |
| `0` | 单 GPU (id=0) |
| `0,1,2,3` | 多 GPU DDP 训练 |
| `cpu` | CPU |
| `mps` | Apple Silicon |
| `""` (空) | ultralytics 自动（有 GPU 用 GPU） |

多 GPU 训练必须用 `python -m torch.distributed.run` 启动，或者用 ultralytics CLI 自动处理：

```bash
yolo train model=yolo11s.pt data=data.yaml device=0,1,2,3 batch=64
```

`batch` 是**总 batch**，会均分到各卡。

---

## 附：一份"最小可跑"端到端脚本

放这里方便复制即用。假设数据已经按 §4.1 布局好。

```python
# train_and_eval.py
from ultralytics import YOLO

# 1. 训练
model = YOLO("yolo11s.pt")
model.train(
    data="dataset/data.yaml",
    epochs=100,
    imgsz=1280,
    batch=8,
    device=0,
    patience=30,
    seed=42,
    name="exp_v1",
)

# 2. 验证
metrics = model.val()
print(f"mAP50: {metrics.box.map50:.3f}")
print(f"mAP50-95: {metrics.box.map:.3f}")

# 3. 推理一张图
results = model.predict("test.jpg", conf=0.5, save=True)
for r in results:
    print(f"检出 {len(r.boxes)} 个目标")

# 4. 导出 ONNX 上线
model.export(format="onnx", imgsz=1280, simplify=True)
```

跑通这个脚本你就掌握了 YOLO 训练 → 评估 → 推理 → 导出的完整链路。
