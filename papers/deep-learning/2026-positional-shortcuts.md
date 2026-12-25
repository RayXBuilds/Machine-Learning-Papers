---
id: positional-shortcuts
primary_topic: deep-learning
catalog_year: 2026
subtopic: "表征与自监督"
updated: 2026-12-25
tags: [masked-image-modeling, dinov2, positional-bias, visual-correspondence]
type: paper
source: https://arxiv.org/abs/2612.39544v1
status: summary
added: 2026-12-25
verified: 2026-12-25
---

# When Where Obscures What: Positional Shortcuts in Masked Image Modeling

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Gabriel Y. Arteaga、Marius Aasan、Athinoulla Konstantinou、Martine Hjelkrem-Tan、Thalles Silva、Michael Kampffmeyer、Adín Ramírez Rivera。
- 按 2026 年 12 月 23 日提交的 [arXiv v1 预印本](https://arxiv.org/abs/2612.39544v1)归档。
- [仓库内 PDF，23 页](../../pdfs/deep-learning/2026-positional-shortcuts.pdf) · 本次未核实到作者公开的 CRISP 训练代码。

## 解决的问题

让模型在两张照片里找出同一只眼睛。如果第二张照片里的狗向右平移，匹配点会跟着眼睛走，还是留在原来的画面位置？

作者把这个问题追溯到预训练。学生知道被遮图块的坐标，如果教师给出的目标也高度依赖坐标，学生就能靠位置猜中部分答案。

## 主要方法

作者在 DINOv2 的训练中加入 CRISP。学生和教师各自用两个可学习的标记估计表示空间里与坐标相关的两个方向。学生用图块在这些方向上的投影预测行列坐标，同时截断这项损失经图块特征直接回传的梯度。

教师给被遮图块生成目标前，先减去特征在这两个方向上的投影。模型仍能使用空间信息，但仅凭绝对坐标预测教师目标的收益降低了。这个操作发生在训练期间，作者还比较了训练结束后才处理特征的方案。

## 贡献与局限

表 2 按视角变化分组。作者报告，在 SPair-71k 视角变化最大的 VP2 组，关键点正确率 PCK@0.10 从 DINOv2 的 36.9% 提高到 CRISP 的 41.8%。在变化最小的 VP0 组，两者分别为 42.2% 和 43.1%。图 9 固定源图、只平移目标图时，CRISP 的匹配准确率下降更少。

训练配置也有变化。作者报告，直接沿用 131,072 个原型会导致 CRISP 训练崩溃，主实验缩减到 8,192 个并保留 KoLeo 正则项。解读结果时需结合附录 G 的原型数量消融。另一个限制见表 3，从找到任意一只眼睛到必须找到同一侧的眼睛，CRISP 仍出现与基线相近的相对降幅。

## 前置知识与阅读重点

先了解 [iBOT](2022-ibot.md) 的图块自蒸馏和向量投影。看图 3 时，分别找出坐标预测的梯度在哪里停止、教师目标在哪里改变。再对照图 8 和图 10，区分画面里的绝对位置与部件在物体上的相对位置。

## 收录理由

论文提供了一个可操作的检查方法。保持目标外观不变，只改变它在画面中的位置，观察模型的匹配是否随目标一起移动。这个对照能帮助解释常规匹配分数背后的误差来源。

## 相关主题与版本

对应 arXiv:2612.39544v1。可结合 [DINO](2021-dino.md) 理解教师更新方式。本文的主要基线为 DINOv2，实验结论需限定在所测模型与数据集内。已核对原文和实验表，未独立复现。
