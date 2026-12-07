---
title: YOLO-World 精读（一）：整体框架与推理流程
date: 2026-12-07
tags: [论文笔记, YOLO-World, 开放词汇检测]
description: 从两条输入流到 8400 个候选框：YOLO-World 怎么把文本塞进 YOLO，又怎么在推理时把框筛出来。
series: YOLO-World
order: 1
---

::: tip 这个系列
YOLO-World 论文精读，共四篇：整体框架（本篇）→ RepVL-PAN → Text Contrastive Head → Box Head。
:::

## 一句话概括

YOLO-World 把「文本编码器 + 跨模态特征融合 + 对比匹配头」接到 YOLOv8 上，让一个轻量检测器可以用任意文本当类别，在 V100 上跑到 52 FPS。

## 论文信息

| 项目 | 内容 |
| --- | --- |
| 标题 | YOLO-World: Real-Time Open-Vocabulary Object Detection |
| 作者 | Tianheng Cheng, Lin Song, Yixiao Ge, Wenyu Liu, Xinggang Wang, Ying Shan |
| 单位 | 腾讯 AI Lab / ARC Lab / 华中科技大学 |
| 会议 | CVPR 2024 |
| arXiv | [2401.17270](https://arxiv.org/abs/2401.17270) |

## 它要解决什么问题

传统检测器是**闭集**的：训练时定义了多少类，部署时就只能检测多少类。COCO 的 80 类、LVIS 的 1203 类，一旦遇到训练集里没有的物体，只能重训。

已有的开放词汇检测器（GLIP、Grounding DINO 这一类）能力够，但代价是模型大、推理慢——它们每次都要把图像和文本一起送进一个很重的融合网络。YOLO-World 的思路正好相反：**保持 YOLO 的轻量结构，只加一个足够便宜的双向融合模块**。

## 整体结构

<PostFigure src="/images/yolo-world/overview.png" alt="YOLO-World 整体架构" />

输入有两条流：

1. **图像** `B×3×640×640` → YOLOv8 Backbone → 三个尺度特征 `C3(80×80)`、`C4(40×40)`、`C5(20×20)`；
2. **文本**（如 capacitor、resistor、chip）→ CLIP Text Encoder → 文本特征 `W: B×C×512`，C 是名词个数。

两条流在 **RepVL-PAN** 里做双向融合，输出 `P3/P4/P5`，再分别送进两个头：

- **Box Head**：预测每个位置的边界框；
- **Text Contrastive Head**：计算每个位置与每个文本的匹配分数。

## 推理时发生了什么

<PostFigure src="/images/yolo-world/inference-pipeline.png" alt="从特征到最终检测结果" />

三个尺度的特征分别经两个头，得到：

| 分支 | 每尺度输出 | 拼接后 |
| --- | --- | --- |
| Box Head | 4×80×80、4×40×40、4×20×20 | 8400×4 |
| Contrastive Head | 3×80×80、3×40×40、3×20×20 | 8400×3 |

8400 = 80² + 40² + 20²，正好是三个尺度的空间位置总数。每个位置对应一个预测框和一组「属于各个文本的分数」。

之后是三步后处理：

1. **Score Threshold**：分数低于阈值的框直接丢掉；
2. **Top-K**：只保留置信度最高的 K 个候选，控制进入 NMS 的数量；
3. **NMS**：去掉重复框，输出最终结果。

> 顺带说明：`8400×7` 只是逻辑上的拼接，源码里坐标和分类分数是两个张量，分开维护。

## 一个关键设计：prompt-then-detect

如果每次推理都把用户输入的类别重新过一遍文本编码器，速度会被拖慢。YOLO-World 的做法是：

1. 用户先给出词表（prompt），编码成 **offline vocabulary**；
2. 这些文本嵌入在部署时**重参数化**进卷积/线性层的权重里；
3. 推理时只跑图像分支，不再编码文本。

这就是它能做到实时的一个重要原因。词表固定时，它退化成一个普通的闭集检测器，但没有损失开放词汇的能力。

## 实验结果

- LVIS minival 零样本：**35.4 AP，52.0 FPS**（V100，无 TensorRT）
- 对比 DetCLIP：35.4 vs 34.4 AP，速度快约 20 倍
- 小模型 YOLO-World-S（13M 参数）也有 26.2 AP / 74.1 FPS
- COCO 零样本 44.4 AP（O365+GoldG），微调后 53.3 AP，和同规模 YOLOv8-L 持平

## 我的理解

这篇论文真正有意思的地方不是「把 CLIP 接进检测器」，而是**把文本当作可重参数化的权重**：训练时文本是动态输入，部署时可以固化进网络，于是开放词汇和实时性不再是二选一。

接下来的三篇分别拆开三个模块：RepVL-PAN 怎么融合、对比头怎么算相似度、Box Head 怎么回归框。

## 系列导航

1. **（一）整体框架与推理流程**（本篇）
2. [（二）RepVL-PAN：文本怎么融进图像](./2026-12-07-yolo-world-02-repvl-pan)
3. [（三）Text Contrastive Head：区域与文本怎么匹配](./2026-12-07-yolo-world-03-contrastive-head)
4. [（四）Box Head：从特征到 8400 个框](./2026-12-07-yolo-world-04-box-head)
