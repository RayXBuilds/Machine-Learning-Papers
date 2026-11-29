---
id: pac-learning-to-sample
primary_topic: foundations
catalog_year: 2026
subtopic: "正则化、优化与学习理论"
updated: 2026-11-29
tags: [pac-learning, sampling, computational-learning-theory]
type: paper
added: 2026-11-29
verified: 2026-11-29
source: https://arxiv.org/abs/2611.33464v1
status: summary
---

# PAC Learning to Sample: On Computational Aspects of Language Generation

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Alkis Kalavasis、Shuchen Li、Manolis Zampetakis
- 年份与版本：按 arXiv v1 提交日期 2026 年 11 月 24 日归档。PDF 首页另署 11 月 26 日。收录版本为预印本。
- 原始来源：[arXiv 版本页](https://arxiv.org/abs/2611.33464v1)
- 仓库内 PDF：[arXiv 2611.33464v1，50 页](../../pdfs/foundations/2026-pac-learning-to-sample.pdf)
- 官方代码：本次核查的书目与正文均未确认配套代码。

## 解决的问题

设一个未知布尔规则定义了所有合法字符串，训练集只包含从中均匀抽取的正例。如果采样器总是重复某个合法串，它的输出每次都合法，却会漏掉几乎所有其他串。论文问的是，要让整个输出分布也接近均匀，需要什么计算能力？

## 主要方法

作者用总变差距离衡量采样器输出与目标均匀分布的差异。先构造一个概念类，比较在线预测与学习采样的计算难度；再给出一类归约，用离线经验风险最小化替代先前算法要求的在线学习器。归约还调用概念交集上的近似采样、计数以及统计查询学习过程。

## 贡献与局限

作者证明，在论文采用的密码学假设下，存在在线学习计算困难、学习采样却可高效完成的概念类。这个存在性结论说明在线学习能力并非总是必要。新算法的效率仍取决于各个子过程的实现成本，原文研究的是布尔概念上的分布，不提供自然语言模型生成质量的实测结论。

## 前置知识与阅读重点

先读 [Valiant 的可学习性框架](1984-a-theory-of-the-learnable.md)。用只有四个合法串的例子比较两个采样器：一个均匀输出，另一个只输出第一个串。两者生成非法串的概率都是零，但后者与均匀分布的总变差距离是 3/4。再回到论文，区分抽取训练集的随机性与固定训练集之后采样器自身的随机性。

## 收录理由

这篇近期预印本把 PAC 的样本与时间复杂度问题延伸到生成任务。它让读者可以精确比较“生成合法样本”与“按指定分布生成样本”这两个目标。

## 相关主题与版本

本文对应 arXiv:2611.33464v1。导读核对了问题设定、主要结论及所需子过程，未独立验证证明。
