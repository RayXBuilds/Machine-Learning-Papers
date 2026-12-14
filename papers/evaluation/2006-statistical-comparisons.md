---
id: statistical-comparisons-classifiers
primary_topic: evaluation
catalog_year: 2006
subtopic: "实验设计与数据有效性"
updated: 2026-12-14
tags: [statistical-testing, classifier-comparison, multiple-comparisons]
type: paper
source: https://www.jmlr.org/papers/v7/demsar06a.html
status: summary
added: 2026-12-14
verified: 2026-12-14
---

# Statistical Comparisons of Classifiers over Multiple Data Sets

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者为 Janez Demšar。
- 本文发表于 2006 年 1 月的《Journal of Machine Learning Research》第 7 卷，第 1–30 页。本条按期刊发表年份归档。[期刊书目](https://www.jmlr.org/papers/v7/demsar06a.html)
- 仓库保存 JMLR 发布的 30 页期刊版。[仓库内 PDF](../../pdfs/evaluation/2006-statistical-comparisons.pdf) · [期刊原文](https://www.jmlr.org/papers/volume7/demsar06a/demsar06a.pdf)
- 期刊条目提供论文与书目信息，本次未核实作者发布的配套实验代码。

## 解决的问题

四个分类器跑完同一批数据集，平均排名最好的那个究竟领先了谁？同一个数据集上十折交叉验证的训练样本彼此重叠。若把十折当成十个独立任务，就会夸大支持结论的证据量。论文讨论的是怎样从一组独立数据集上的配对结果判断方法间的差异。

## 主要方法

比较两个分类器时，作者推荐 Wilcoxon 符号秩检验。先在每个数据集上求两个得分之差，再按非零差值的绝对大小排序，分别累加正差和负差的秩。比较多个分类器时，先在每个数据集内排名，并列者取所占名次的平均值。用 Friedman 检验判断整体差异，再按研究问题选择事后检验，例如用 Nemenyi 比较所有方法对，或用 Holm 校正各方法与预设基线的比较。

## 贡献与局限

论文用临界差异图（CD 图）展示平均秩和多重比较结果。图中连在一起的方法在该检验下没有达到显著差异，仍可能存在实际效果差距。编者建议把原始分数放在图旁边，因为同样领先一名，可能只多出极小的 AUC，也可能对应明显改善。若多个数据集来自同一批样本，还要重新审视独立性假设。

## 前置知识与阅读重点

先了解配对观测、零假设与多重比较。翻到第 14 页表 6，作者在 14 个数据集上比较四种 C4.5 配置。在 mushroom 这一行，四种配置的 AUC 都是 1，因此每种配置的秩都是 2.5。再看表底，前两名的平均秩为 1.964 和 2.000。把这两个数标在第 16 页图 1 上，分别读出全体两两比较和只与基线比较能回答哪些问题。

## 收录理由

这篇论文补充了早期实验评估方法。阅读跨数据集排行榜时，可以用它追问三个问题：独立观测有多少，比较对象如何选定，表中的名次差距对应多大的原始分数差距？[图学习排行榜导读](../graph-learning/2026-living-graph-leaderboard.md)

## 相关主题与版本

本条对应 JMLR 期刊记录 demsar06a。表 6 和图 1 的数据及检验结论来自原文，本次核对了算例与书目，未重新训练分类器。
