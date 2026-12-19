---
id: pass-at-k-inference
primary_topic: evaluation
catalog_year: 2026
subtopic: "校准、不确定性与性能估计"
updated: 2026-12-19
tags: [pass-at-k, confidence-intervals, language-models, benchmark-evaluation]
type: paper
source: https://arxiv.org/abs/2612.28138v1
status: summary
added: 2026-12-19
verified: 2026-12-19
---

# Finite-Sample Inference for Pass@k Differences on Fixed Language Model Benchmarks

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Yen-hsuan Tseng。
- 按 2026 年 12 月 17 日提交的 arXiv v1 预印本归档。首页标注 12 月 16 日的工作稿 1.4.1。[版本页](https://arxiv.org/abs/2612.28138v1) · [仓库内 PDF，18 页](../../pdfs/evaluation/2026-pass-at-k-inference.pdf)
- [作者随 v1 提交的源码包](https://arxiv.org/src/2612.28138v1) 中，`anc/` 含 Python 实现、检查脚本和两组逐题成功次数。

## 解决的问题

同一套题上，模型 B 单次作答领先，允许多次尝试后却被模型 A 反超。把题目固定，只重新抽取模型答案，这个排名变化有多可靠？

## 主要方法

每个模型每题生成 R 次答案。作者利用所有大小为 k 的子集估计两个模型的 pass@k 之差，并为分差构造有限样本置信区间。当 2k 大于 R，无法从同一题的样本里挑出两组互不重叠的 k 次尝试。作者利用恰好成功一次的题目数量来约束重叠带来的影响。

计算区间时还要知道两个模型如何采样。独立运行时，逐题成功次数就够用。如果两边逐次配对采样，保留每题两边同时失败的次数可以利用配对信息。两份结果都带题号，只能说明题目可以对齐，不能证明生成过程相互独立。

## 贡献与局限

第 6.4 节比较 DeepScaleR-1.5B-Preview 与 DeepSeek-R1-Distill-Qwen-1.5B，在 1,060 道数学题上每题各生成 128 次。按前者减后者计算，单次作答领先约 7.60 个百分点，分差估计在 k = 22 时首次转负。

作者对全部 128 个预算同时构造 95% 置信带。假设两个模型独立运行时，k 从 1 到 10 的下界为正。允许模型之间任意相关时，这一范围缩至 1 到 8。两种情况下均没有哪个预算的上界低于零，因此尚不足以确认排名反转。公开计数没有说明两次运行是否独立，且两种分析仍要求每个模型内部独立采样、同一题的成功概率保持稳定。

## 前置知识与阅读重点

先读 [HumanEval 的 pass@k 估计](2021-humaneval.md)。再对照表 1 与图 2，观察 k = 9 时，改变模型间独立性假设如何影响下界。还要区分预先指定一个 k 和看完整条曲线后再挑 k，两种做法需要不同的区间。

## 收录理由

这篇文章能帮助评测者在运行模型前决定保留哪些记录，也提醒读者分清两种不确定性。文中的区间针对同一批题重新生成答案时的波动，换一批题会发生什么仍需另外评估。

## 相关主题与版本

对应 arXiv:2612.28138v1。编者用随文计数独立复算了单次分差、首次转负的位置和 128 次尝试时的分差，未重新生成模型答案或复算置信带。
