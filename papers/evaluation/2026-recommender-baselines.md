---
id: recommender-baselines
primary_topic: evaluation
catalog_year: 2026
subtopic: "实验设计与数据有效性"
updated: 2026-12-16
tags: [recommender-systems, reproducibility, hyperparameter-tuning]
type: paper
source: https://arxiv.org/abs/2612.20728v1
status: summary
added: 2026-12-16
verified: 2026-12-16
---

# Keep Defeating Defaults? An Update to a Worrying Analysis of Reproducibility and Progress in Recommender Systems

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者为 Michael Benigni、Andrea Pisani、Matteo D'Agostino、Paolo Cremonesi、Maurizio Ferrari Dacrema、Dietmar Jannach。末位作者按 arXiv 书目拼写，PDF 首页作 Ditemar Jannach。
- 按 2026 年 12 月 13 日提交的 arXiv v1 预印本归档。[版本页](https://arxiv.org/abs/2612.20728v1) · [仓库内 PDF，72 页](../../pdfs/evaluation/2026-recommender-baselines.pdf)
- 第 6 页脚注 11 列出[匿名实验仓库](https://anonymous.4open.science/r/repro-kdd-24/)。本次访问返回 HTTP 401，未能核对代码内容。

## 解决的问题

假设重跑推荐模型得到了论文中的分数，但把传统方法的参数调好后，后者也能达到这个分数。此时实验结果可以复现，论文声称的优势却没有得到支持。作者把这两个问题分开，重新检查 KDD 2024 的七篇 Top-K 推荐论文。

## 主要方法

作者逐项对照原论文报告的指标、原始代码的运行结果，以及经核对的移植实现多次运行的结果。先用重复运行的相对误差等信息判断数值能否复现，再让新方法与经过调参的传统基线竞争，分别比较平均表现和统计显著性。

## 贡献与局限

以表 2 的 SGFCF 为例，在 16 个指标值中，62.5% 达到作者的复现标准，75% 在重新评测时平均表现最佳。两项比例的分母相同，衡量的问题不同。作者报告，七种方法中只有 SGFCF 在均值比较和显著性检验两种口径下都能在多数测量项上超过所有传统基线。样本只覆盖一届会议中符合筛选条件的七篇论文，不能据此估算整个推荐领域的复现率。

## 前置知识与阅读重点

先熟悉 Top-K 排序、验证集调参和随机种子。读表 1 时，分别标出哪些论文提供了模型代码、数据划分和基线实现。再看表 2，试着判断差距首先出现在哪一步。比较百分比时要看每列的测量项数，同一数据集上的多个指标不能当成多个独立数据集。

## 收录理由

论文把复核工作拆成了可以逐项检查的问题。读到新方法声称有提升时，可以先追问基线如何调参、按什么规则选模型，以及重复运行后优势是否仍在。

## 相关主题与版本

本文对应 arXiv:2612.20728v1。KDD 2024 是被复核论文的出处。可对照[跨数据集的统计比较](2006-statistical-comparisons.md)，区分单项评测与跨数据集比较。导读核对了方法与结果表，未独立复现。
