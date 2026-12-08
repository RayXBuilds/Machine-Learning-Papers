---
id: grasp-graph-ssl
primary_topic: graph-learning
catalog_year: 2026
subtopic: "图学习评估"
updated: 2026-12-08
tags: [graph-self-supervised-learning, node-representation, linear-probing]
type: paper
added: 2026-12-08
verified: 2026-12-08
source: https://arxiv.org/abs/2612.02140v1
status: summary
---

# Benchmarking Graph Self-Supervised Learning for Node-Level Tasks: Insights and a Strong Baseline

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Dmitry Eremeev、Gleb Bazhenov、Oleg Platonov、Artem Babenko、Liudmila Prokhorenkova
- 年份与版本：作者注明论文获 NeurIPS 2026 Evaluations and Datasets Track 接收，按 2026 年归档。本库保存 2026 年 12 月 1 日提交的 arXiv v1。
- 原始来源：[arXiv 版本页](https://arxiv.org/abs/2612.02140v1) · [NeurIPS 2026 会议目录](https://neurips.cc/Downloads/2026)
- 仓库内 PDF：[arXiv v1 全文，20 页](../../pdfs/graph-learning/2026-grasp.pdf)
- 官方代码：[Yandex Research 的 GrASP 仓库](https://github.com/yandex-research/grasp)

## 解决的问题

在引文图里，一篇论文的主题可能体现在它自己的词汇中，也可能体现在它引用了谁。一个自监督模型能补出缺失的词汇，并不必然意味着它也学到了引文关系。怎样判断预训练留下了哪些有助于节点预测的信息？如果给监督基线同样充分的调参机会，自监督方法的优势还剩多少？

## 主要方法

作者在 12 个数据集上统一比较四种图自监督方法和监督基线，任务包括节点分类和回归。在线性探测实验中，先固定预训练得到的节点表示，再用标注数据训练线性预测器。作者还用合成图控制结构与特征各自携带的信号，并提出 GrASP，让同一个编码器产生的表示同时用于重建节点特征和图中的连接。

## 贡献与局限

作者报告，在这套线性探测评测中，单独重建结构或特征的 MaskGAE、GraphMAE 经常未能超过调优后的监督基线。兼顾两类重建目标的 GrASP 在整体比较中表现最好。合成实验支持“保留两类信息有益”这一解释。线性探测衡量固定表示中可被线性预测器利用的信息；要判断端到端微调或图级预测的效果，还需要相应的实验。

## 前置知识与阅读重点

先熟悉图神经网络如何聚合邻居信息，可读 [GCN 导读](2017-gcn.md)。阅读实验表时，先确认标签用于训练编码器还是只用于训练最后的预测器。再看合成实验：当标签主要取决于邻接关系、节点特征或两者时，哪种重建目标保留了相应信号？这个对照比单看某个真实数据集上的最高分更能检验作者的解释。

## 收录理由

这篇论文既给出可运行的基线，也展示了怎样重新审视基线：把监督方法的调参、编码器选择和预测器训练协议写清楚，再比较自监督目标。它补充了库内已有的图学习排行榜导读。[相关导读](2026-living-graph-leaderboard.md)

## 相关主题与版本

本文对应 arXiv:2612.02140v1。上述实验结论来自作者报告，本次核查了书目、评测协议和代码入口，未独立复现。
