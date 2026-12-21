---
id: one-class-dynamics
primary_topic: data-mining
catalog_year: 2026
subtopic: "异常检测"
updated: 2026-12-21
tags: [anomaly-detection, one-class-classification, training-dynamics, gradient-descent]
type: paper
source: https://arxiv.org/abs/2612.29385v1
status: summary
added: 2026-12-21
verified: 2026-12-21
---

# Understanding Deep One-Class Classification: A Training-Dynamics Viewpoint

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Puyu Wang、Marcio Monteiro、Dennis Wagner、Junyu Zhou、Boris Ndjia Njike、Sophie Fellenz、Marius Kloft。
- 按 2026 年 12 月 17 日提交的 arXiv v1 预印本归档。[版本页](https://arxiv.org/abs/2612.29385v1) · [仓库内 PDF，40 页](../../pdfs/data-mining/2026-one-class-dynamics.pdf)
- 本次未核实到作者公开的配套代码。

## 解决的问题

只用正常样本训练，为什么有些异常样本也会被拉到正常区域？两个最终得分相同的漏检样本，可能一个在训练开始前就靠近中心，另一个却是在训练中逐渐移过去的。

## 主要方法

网络对不同输入使用同一套参数。每次把正常训练样本拉向中心，参数更新也会改变未见样本的表示。作者通过一阶近似，把未见样本的最终位置分解成初始位置和训练期间累积的位移。两个输入的表示对参数变化如何共同响应，决定了训练更新能传递多少，论文称之为梯度耦合。

作者还分析了加入少量带标签异常样本的情形。在 Deep SAD 的目标下，这些样本可以给未见异常带来朝外的位移，部分抵消只用正常数据训练时的向内移动。

## 贡献与局限

作者在 MNIST 上轮流把一个数字设为正常类。在控制初始距离的对照中，留出的正常样本通常比异常样本更受训练数据影响，向中心移动得更多。这说明两组样本即使都向内移动，也可能逐渐拉开差距。

论文分析的是有限步梯度下降。实验用实际训练过程中记录的残差计算近似轨迹，不能只看初始化就预知最终分数。当网络学到的特征变化很大时，一阶近似可能失效。小批量训练与自适应优化器也超出了本文的理论分析范围。

## 前置知识与阅读重点

先读 [Deep SVDD](2018-deep-svdd.md) 的单类目标，再复习一阶泰勒展开。图 5 以数字 3 为正常类，横轴是初始距离，纵轴是训练后的距离。先找出落在检测阈值以内的异常点，再沿横轴区分初始就近的 A2 和从远处移入的 A3。最后对照最下一排，看加入异常监督后哪些点移出了边界。

## 收录理由

只记录最终异常分数，很难判断漏检发生在哪一步。本文给出了可检查的线索，帮助读者区分初始表示缺乏区分度和训练中向内移动过多这两类问题。

## 相关主题与版本

对应 arXiv:2612.29385v1。它分析了以固定中心为目标的训练过程，与 2018 年提出 Deep SVDD 的论文是两项独立工作。导读核对了正文、图表及理论适用范围，未独立复现实验或逐一验证附录证明。
