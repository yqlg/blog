---
title: YOLO-World 精读（三）：Text Contrastive Head 怎么算图文匹配
date: 2026-12-07
tags: [论文笔记, YOLO-World, 对比学习]
description: 把「分类头」换成「匹配头」：L2 归一化 + 点积 + logit scale，以及训练时词表是怎么造出来的。
series: YOLO-World
order: 3
---

::: tip 这个系列
1. [（一）整体框架与推理流程](./2026-12-07-yolo-world-01-overview)
2. [（二）RepVL-PAN](./2026-12-07-yolo-world-02-repvl-pan)
3. **（三）Text Contrastive Head**（本篇）
4. [（四）Box Head](./2026-12-07-yolo-world-04-box-head)
:::

## 从「分类」到「匹配」

闭集检测器的分类头输出维度是固定的：COCO 就是 80。开放词汇检测没有固定类别数，所以不能再做 softmax 分类，只能做**匹配**——把每个区域编码成一个向量，和每个文本向量算相似度。

这就是 Text Contrastive Head 的全部工作。

## 内部结构

<PostFigure src="/images/yolo-world/contrastive-head.png" alt="Text Contrastive Head 内部结构" />

以 `P4` 单个尺度为例，输入是 `512×40×40` 的视觉特征和 `K×512` 的文本特征（K 是名词个数，图里是 capacitor / resistor / chip 三个）。

**第一部分：cls_preds**

| 层 | 输入 → 输出 |
| --- | --- |
| 3×3 Conv + BN + SiLU | 512 → 256 |
| 3×3 Conv + BN + SiLU | 256 → 256 |
| 1×1 Conv | 256 → 512 |

输出是 `512×40×40` 的 **object embedding**：每个空间位置一个 512 维向量，表示「这个位置上的东西长什么样」。

**第二部分：ContrastiveHead**

1. **L2 Normalize**：视觉向量和文本向量分别归一化；
2. **Dot Product**：归一化后点积 = 余弦相似度；
3. **Logit Scale**：乘上 `exp(logit_scale)`，一个可学习的温度系数；
4. **Bias**：加上可学习的偏置。

输出 `B×K×40×40`：1600 个位置，每个位置一组 K 个匹配分数。

## 为什么是这三步

对应论文里的公式：

```text
s(k, j) = α · L2(e_k) · L2(w_j)ᵀ + β
```

- **L2 归一化**：把向量长度的影响去掉，只保留方向。否则某个位置的特征范数大一点，相似度就虚高；
- **点积**：归一化之后，点积数值上等于余弦相似度，计算最便宜；
- **logit scale + bias**：余弦相似度的范围是 `[-1, 1]`，直接送进损失函数梯度太小。乘一个可学习的 `α` 把范围拉开，`β` 负责平移，让正负样本更容易分开。

这三件事都是 CLIP 里的标准做法，YOLO-World 把它搬到了区域级别。

## 训练时词表怎么来

这是我觉得最容易被忽略、但很关键的一步。开放词汇检测没有「固定的类」，训练时的负样本必须现场构造：

1. 一张 mosaic 图（4 张图拼成）里，所有出现过的名词都是**正样本**；
2. 从对应数据集里随机采一些没出现过的名词当**负样本**；
3. 每个 mosaic 样本的词表最多 `M = 80` 个名词，和 YOLO 的输入尺寸对齐。

然后在这个词表上做 region-text 对比损失：匹配的区域-文本对拉近，不匹配的推远。

> 这也是为什么它的文本编码器用 CLIP 而不是 BERT：CLIP 的文本空间本来就和图像空间对齐过，迁移过来更省事。论文里也验证了，CLIP text encoder 比 BERT 在稀有类别上高 10.1 AP。

## 推理时

- 每个位置的 K 个分数经过 **sigmoid** 得到置信度（不是 softmax，因为名词之间不互斥）；
- 保留超过阈值的类别，再按 top-k 截断；
- 和 Box Head 的框按空间位置一一对应，组成 `8400×7`。

## 我的理解

这个头本质上就是「把检测框里的东西投影到 CLIP 的文本空间」。理解了这一点，很多设计就顺了：

- 为什么用余弦相似度而不是分类层——因为文本向量是外部输入的，不在训练集里；
- 为什么要有 logit scale——余弦相似度的动态范围太小；
- 为什么 sigmoid 而不是 softmax——「电容」和「电阻」可以同时出现在一个位置附近，不该互相排斥。

一个我还没想清楚的点：`logit_scale` 和 `bias` 的初始化对零样本性能影响有多大？论文里没有展开，后面如果有时间想做个小实验。

## 系列导航

1. [（一）整体框架与推理流程](./2026-12-07-yolo-world-01-overview)
2. [（二）RepVL-PAN](./2026-12-07-yolo-world-02-repvl-pan)
3. **（三）Text Contrastive Head**（本篇）
4. [（四）Box Head](./2026-12-07-yolo-world-04-box-head)
