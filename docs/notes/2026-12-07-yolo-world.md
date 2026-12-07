---
title: YOLO-World 论文精读
date: 2026-12-07
tags: [论文笔记, YOLO-World, 开放词汇检测]
description: 从整体框架到 RepVL-PAN、对比头、Box Head：一篇可以按模块展开的 YOLO-World 精读笔记。
outline: false
---

## 论文信息

| 项目 | 内容 |
| --- | --- |
| 标题 | YOLO-World: Real-Time Open-Vocabulary Object Detection |
| 作者 | Tianheng Cheng, Lin Song, Yixiao Ge, Wenyu Liu, Xinggang Wang, Ying Shan |
| 单位 | 腾讯 AI Lab / ARC Lab / 华中科技大学 |
| 会议 | CVPR 2024 |
| arXiv | [2401.17270](https://arxiv.org/abs/2401.17270) |

YOLO-World 把「文本编码器 + 跨模态特征融合 + 对比匹配头」接到 YOLOv8 上，让一个轻量检测器可以用任意文本当类别，在 V100 上跑到 **35.4 AP / 52 FPS**（LVIS 零样本）。

下面按四个模块展开，点标题即可展开对应内容。

::: details 一、整体框架与推理流程

### 它要解决什么问题

传统检测器是**闭集**的：训练时定义了多少类，部署时就只能检测多少类。已有的开放词汇检测器（GLIP、Grounding DINO）能力够，但模型大、推理慢。

YOLO-World 的思路相反：**保持 YOLO 的轻量结构，只加一个足够便宜的双向融合模块**。

### 整体结构

<img src="/images/yolo-world/overview.png" alt="YOLO-World 整体架构" loading="lazy">

输入有两条流：

1. **图像** `B×3×640×640` → YOLOv8 Backbone → 三个尺度特征 `C3(80×80)`、`C4(40×40)`、`C5(20×20)`；
2. **文本**（如 capacitor、resistor、chip）→ CLIP Text Encoder → 文本特征 `W: B×C×512`，C 是名词个数。

两条流在 **RepVL-PAN** 里双向融合，输出 `P3/P4/P5`，再分别送进 Box Head（回归框）和 Text Contrastive Head（算匹配分数）。

### 推理时发生了什么

<img src="/images/yolo-world/inference-pipeline.png" alt="从特征到最终检测结果" loading="lazy">

| 分支 | 每尺度输出 | 拼接后 |
| --- | --- | --- |
| Box Head | 4×80×80、4×40×40、4×20×20 | 8400×4 |
| Contrastive Head | 3×80×80、3×40×40、3×20×20 | 8400×3 |

8400 = 80² + 40² + 20²，是三个尺度的空间位置总数。之后做三步后处理：**Score Threshold → Top-K → NMS**。

### prompt-then-detect

每次推理都重新编码文本会很慢。YOLO-World 让用户先给出词表，编码成 **offline vocabulary**，部署时**重参数化**进卷积/线性层权重；推理只跑图像分支。词表固定时它退化成普通检测器，但不损失开放词汇能力。

### 实验结果

- LVIS minival 零样本：35.4 AP，52.0 FPS（V100，无 TensorRT）
- 对比 DetCLIP：35.4 vs 34.4 AP，快约 20 倍
- 小模型 YOLO-World-S（13M 参数）：26.2 AP / 74.1 FPS
- COCO 零样本 44.4 AP，微调后 53.3 AP

### 我的理解

这篇论文真正有意思的不是「把 CLIP 接进检测器」，而是**把文本当作可重参数化的权重**：训练时文本是动态输入，部署时可以固化进网络，开放词汇和实时性不再是二选一。

:::

::: details 二、RepVL-PAN 怎么把文本融进图像

### 它要解决什么

Backbone 给出的 `C3/C4/C5` 只是视觉特征，里面没有「这是什么类别」的信息。RepVL-PAN 的任务是在特征金字塔融合过程中把文本语义注入进去，同时让文本也吸收图像上下文。

### 双向融合

<img src="/images/yolo-world/repvl-pan.png" alt="RepVL-PAN 的双向融合" loading="lazy">

1. **自顶向下**：原始文本 `W` 通过 T-CSP 逐层指导 `C5 → C4 → C3`，得到 `F3/F4/F5`；
2. **图像增强文本**：`F3/F4/F5` 经 Image-Pooling Attention 反向增强文本，得到 `W1`；
3. **自底向上**：用 `W1` 再指导一次，得到 `P3/P4/P5`。

输出形状与输入一致，可以直接替换 YOLOv8 原来的 PAN，不改下游接口。

### T-CSP：文本指导的 CSPLayer

<img src="/images/yolo-world/t-csp.png" alt="T-CSP 单层结构" loading="lazy">

| 步骤 | 输入 | 操作 | 输出 |
| --- | --- | --- | --- |
| 降维 | 1024×40×40 | 1×1 Conv | 512×40×40 |
| 拆分 | 512×40×40 | Split | 2 × 256×40×40 |
| 主干 | 256×40×40 | 3 × Bottleneck | 256×40×40 |
| 文本指导 | 256×40×40 + W | Max-Sigmoid | T: 256×40×40 |
| 汇聚 | A、B₁、B₂、B₃、T | Concat | 1536×40×40 |
| 融合 | 1536×40×40 | 1×1 Conv | 512×40×40 |

保留了全部支路输出再降维（CSP 思想）；文本指导只作用在最后一个 bottleneck 之后，属于轻量插入。

### Max-Sigmoid Attention

```text
X_l = X_l ⊙ σ( max_j (X_l · W_j) )
```

含义：**对每个视觉位置，判断它最像哪个文本，就用那个相似度当门控权重**。

<img src="/images/yolo-world/max-sigmoid.png" alt="Max-Sigmoid 的分头计算" loading="lazy">

1. 256 通道切成 **8 个头，每头 32 维**；
2. 文本 `W: 3×512` 先 Linear 到 256 维，再切 8 个文本分头 `3×32`；
3. 对应头点积：`8 × (40×40×32) · (3×32)` → `8×40×40×3`；
4. 在「词」维度取 **max** → 缩放 → sigmoid → `8×40×40` 权重；
5. 加权拼回 `256×40×40`。

**为什么是 max 不是 softmax？** 文本是一组互相独立的名词，不是互斥类别。一张图可以同时有电容和电阻，softmax 会强行竞争；sigmoid + max 是逐个判断、取最像的。

### Image-Pooling Attention

<img src="/images/yolo-world/i-pooling.png" alt="Image-Pooling Attention" loading="lazy">

1. `F3/F4/C5` 各经 1×1 卷积 + 自适应池化压成 `9×256`，三个尺度拼成 **27 个图像 token**；
2. 文本 `W: 3×512` → `Q: 3×256`，图像 token → `K/V: 27×256`；
3. 8 头注意力：`QKᵀ/√32 → softmax → A·V` → `3×256`；
4. Linear 回 512 得 `ΔW`，`W1 = W + γ·ΔW`。

这样 `W1` 带上了「这张图里实际长什么样」的信息。

### 为什么能重参数化

T-CSP 的指导形式是 `X ⊙ σ(X W)`，词表固定时这部分可以提前算好、折叠进卷积权重——部署时不再需要文本编码器。

### 效果

- 相比原始 YOLOv8 PAN，LVIS 零样本 **+1.1 AP**，稀有类别更明显；
- 加入 GQA 后整体 **+8.4 AP**。

### 我的理解

设计很「工程」：不引入新的注意力参数，把文本当动态卷积核、相似度当门控。代价是融合能力受限于逐位置点积，复杂指代（「左边那个红色的杯子」）处理不了，那部分交给文本编码器。

:::

::: details 三、Text Contrastive Head 怎么算图文匹配

### 从「分类」到「匹配」

闭集检测器的分类头维度固定（COCO 是 80）。开放词汇没有固定类别数，不能再 softmax 分类，只能**匹配**：区域编码成向量，和文本向量算相似度。

### 内部结构

<img src="/images/yolo-world/contrastive-head.png" alt="Text Contrastive Head 内部结构" loading="lazy">

**第一部分 cls_preds**（以 P4 为例）：

| 层 | 输入 → 输出 |
| --- | --- |
| 3×3 Conv + BN + SiLU | 512 → 256 |
| 3×3 Conv + BN + SiLU | 256 → 256 |
| 1×1 Conv | 256 → 512 |

输出 `512×40×40` 的 **object embedding**：每个位置一个 512 维向量。

**第二部分 ContrastiveHead**：L2 Normalize → Dot Product → Logit Scale → Bias，输出 `B×K×40×40`。

### 为什么是这三步

```text
s(k, j) = α · L2(e_k) · L2(w_j)ᵀ + β
```

- **L2 归一化**：去掉向量长度的影响，只看方向；
- **点积**：归一化后等于余弦相似度，计算最便宜；
- **logit scale + bias**：余弦范围只有 `[-1,1]`，乘可学习的 `α` 拉开、加 `β` 平移，让正负样本更好分。

### 训练时词表怎么来

1. 一张 mosaic 图里出现的名词都是**正样本**；
2. 从数据集里随机采没出现的名词当**负样本**；
3. 每个 mosaic 样本词表最多 `M = 80` 个名词。

在这个词表上做 region-text 对比损失。论文验证了 CLIP text encoder 比 BERT 在稀有类别上高 **10.1 AP**。

### 推理时

每个位置的 K 个分数过 **sigmoid**（不是 softmax，名词不互斥），保留超阈值的类别，再按 top-k 截断，和 Box Head 的框按空间位置拼成 `8400×7`。

### 我的理解

这个头本质是「把检测框里的东西投影到 CLIP 文本空间」：用余弦相似度而非分类层，是因为文本向量来自外部；logit scale 是因为余弦动态范围太小；sigmoid 是因为类别可以共存。

一个没想清楚的点：`logit_scale` 和 `bias` 的初始化对零样本影响多大？论文没展开。

:::

::: details 四、Box Head 怎么从特征得到 8400 个框

### 输入从哪来

| 特征 | 形状 | 空间位置数 |
| --- | --- | --- |
| P3 | 256×80×80 | 6400 |
| P4 | 512×40×40 | 1600 |
| P5 | 512×20×20 | 400 |

合计 **8400**：不是模型吐出 8400 个框，而是三个尺度的每个空间位置各预测一个。

### 单个尺度的流程

<img src="/images/yolo-world/box-head.png" alt="Box Head 完整数据流" loading="lazy">

| 步骤 | 输入 | 操作 | 输出 |
| --- | --- | --- | --- |
| 空间融合 | 512×40×40 | 3×3 Conv + BN + SiLU | 64×40×40 |
| 通道融合 | 64×40×40 | 1×1 Conv | 64×40×40 |
| 分组 | 64 | 拆成 4 组 × 16 | 4×16 |
| 距离分布 | 4×16×40×40 | Softmax + 加权期望 | 4×40×40 |
| 解码 | 4×40×40 | 参考点 + stride | 1600×4 |

三个尺度结构相同但**卷积参数不共享**。1×1 卷积这里没改通道数，做的是通道混合；感受野扩大在 3×3 那一步。

### 为什么用「距离分布」

传统做法直接回归 `(l, t, r, b)` 四个实数，这里用 **DFL**：

- 每个方向输出 **16 个 bin 的概率**；
- 训练时把真实距离离散化成分布，用交叉熵监督；
- 推理时 softmax 后按概率加权求期望，得到连续距离。

物体边界本身有模糊性，用分布比硬回归一个点更稳，梯度也更平滑。

### LTRB 怎么变成坐标

```text
x1 = (x_ref - l) × stride
y1 = (y_ref - t) × stride
x2 = (x_ref + r) × stride
y2 = (y_ref + b) × stride
```

`(x_ref, y_ref)` 是特征图上的网格中心，`stride` 是下采样倍数（P3=8、P4=16、P5=32）。

### 和对比头怎么配合

两个头**解耦**：Box Head 只管框在哪（`8400×4`），Contrastive Head 只管框里是什么（`8400×3`），推理时按索引拼起来。换词表只影响对比头，框的回归不受影响。

### 我的理解

Box Head 基本是 YOLOv8 原装头——创新集中在「怎么把文本融进来」，回归范式已经够成熟。复现时只要把 RepVL-PAN 和对比头接对，Box Head 可以照抄。

:::
