---
id: kernel-pca
primary_topic: classical-ml
catalog_year: 1998
subtopic: "聚类与降维"
updated: 2026-12-13
tags: [kernel-methods, dimensionality-reduction, unsupervised-learning]
type: paper
source: https://doi.org/10.1162/089976698300017467
status: summary
added: 2026-12-13
verified: 2026-12-13
---

# Nonlinear Component Analysis as a Kernel Eigenvalue Problem

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者为 Bernhard Schölkopf、Alexander Smola 和 Klaus-Robert Müller。
- 本文发表于 1998 年 7 月 1 日的《Neural Computation》第 10 卷第 5 期，页码为 1299–1319。本条按期刊版归档。[期刊论文 DOI](https://doi.org/10.1162/089976698300017467)
- 本库保存作者公开的 21 页期刊版。[仓库内 PDF](../../pdfs/classical-ml/1998-kernel-pca.pdf) · [作者提供的原文](https://alex.smola.org/papers/1998/SchSmoMul98.pdf)
- 本次未核实与期刊版实验对应的作者代码。

## 解决的问题

对一张手写数字图像做线性 PCA，每个主成分都是像素值的加权和。如果希望描述几个像素同时出现的结构，可以把像素的乘积也列为特征，但组合数会随阶数迅速增加。能否在这些非线性特征中寻找方差最大的方向，同时避免逐个生成像素组合？

## 主要方法

作者把特征空间的主方向写成训练样本映射后的线性组合。选定核函数后，两两样本的核值就给出了这些映射之间的内积。对训练集的核矩阵做中心化并求特征向量，即可得到主方向的系数。投影新图像时，计算它与训练图像的核值，沿用训练集的均值做中心化，再按归一化后的系数组合。

## 贡献与局限

论文将计算问题从“有多少个非线性特征”转移到“有多少个训练样本”，并用模式识别实验考察多项式核提取的特征。标准稠密实现中，样本量翻倍，核矩阵的元素数会变为四倍。另一个阅读边界是方差的含义：算法最大化的是所选特征空间中的投影方差，分类是否受益仍要用标签独立检验。

## 前置知识与阅读重点

先熟悉协方差矩阵、特征向量与内积。手算时可从三个二维点开始，先用线性核核对投影与普通 PCA 是否一致，再改用二次多项式核，观察哪一步发生变化。阅读附录的中心化公式时，尤其留意新样本的坐标为什么必须以训练集的特征均值为原点。

## 收录理由

早期方法补录清单把核主成分分析列为缺口。与库内的支持向量网络对读，可以看到同一种用核计算内积的技巧，怎样分别服务于无监督降维和有监督分类。[支持向量网络导读](1995-support-vector-networks.md)

## 相关主题与版本

1996 年已有同题技术报告，本条保存并引用 1998 年的期刊版本。核查范围包括书目、方法推导及原文文件，未独立复现实验。
