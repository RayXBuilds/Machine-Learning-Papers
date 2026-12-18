---
id: hartigan-em
primary_topic: foundations
catalog_year: 2026
subtopic: "概率推断与图模型"
updated: 2026-12-18
tags: [expectation-maximization, gaussian-mixtures, clustering, latent-variables]
type: paper
source: https://arxiv.org/abs/2612.28302v1
status: summary
added: 2026-12-18
verified: 2026-12-18
---

# Hartigan-EM: One-Sample Profiled Updates for Expectation-Maximization

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Amnon Balanov、Tamir Bendory、Roy R. Lederman、Gilles Mordant。
- 按 2026 年 12 月 17 日提交的 arXiv v1 预印本归档。稿件首页另印有 12 月 18 日，提交时间以 arXiv 记录为准。[原文版本](https://arxiv.org/abs/2612.28302v1) · [仓库内 PDF，30 页](../../pdfs/foundations/2026-hartigan-em.pdf)
- 论文第 17 页给出[作者参考实现](https://github.com/Lederman-Group/Hartigan-EM)，仓库中有 Hartigan_EM_demo.ipynb 演示笔记本。

## 解决的问题

高斯混合模型中，EM 已经收敛，按当前均值重新分配样本不会再有变化。如果让一个样本先改变对各个簇的归属概率，同时允许簇中心跟着移动，还能找到更好的解吗？

## 主要方法

固定其他样本的归属概率，只为一个样本尝试新的概率向量。每个候选方案都先重新拟合共享参数，再比较证据下界（ELBO）。接受改动后，算法刷新所有样本的归属概率。这个过程让单个样本有机会带动整体参数变化。作者证明，满足接受条件的更新不会降低观测数据的对数似然。实际使用的局部搜索可能错过有利的改动。

## 贡献与局限

表 1 比较 EM 收敛后两种使用额外 CPU 时间的方式，即运行 H-EM 或随机重启 EM。作者模拟了两个高斯分量混合的情形，每个数据集含 30 个 400 维样本。对每种均值间距，作者分别生成 30 个数据集。无论间距为 8 还是 3，H-EM 在各组的 30 次比较中都取得了更高的训练对数似然。

但当均值间距从 8 缩小到 3，H-EM 相对重启法的留出集平均对数似然差从每个样本 +2.95 变为 −0.97。训练目标提高并不保证对新样本预测更准。实验固定了相等的混合权重和单位协方差，只拟合均值。

## 前置知识与阅读重点

先读 [EM 原始论文](1977-em-algorithm.md)，了解后验归属概率与似然下界。再对照 [Lloyd 算法](../classical-ml/1982-lloyd-quantization.md)，在纸上移动一个样本，分别计算固定中心和重算中心时的代价。最后回到表 1，分开看训练似然、标签完全恢复次数和留出集表现。

## 收录理由

这组对照让读者能在相同计算预算下判断，继续改进当前解和换起点重试各有什么收益，还能检查这种收益是否延伸到新数据。

## 相关主题与版本

对应 arXiv:2612.28302v1。导读核对了更新条件、仿真实验和作者仓库文件列表，未运行笔记本或复现实验。
