---
id: a-theory-of-the-learnable
primary_topic: foundations
catalog_year: 1984
subtopic: "正则化、优化与学习理论"
updated: 2026-11-29
tags: [pac-learning, computational-learning-theory, boolean-functions]
type: paper
added: 2026-11-29
verified: 2026-11-29
source: https://doi.org/10.1145/1968.1972
status: summary
---

# A Theory of the Learnable

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：L. G. Valiant
- 年份与版本：按 1984 年 11 月期刊版归档，载于 Communications of the ACM 27(11)，1134–1142 页。
- 原始来源：[期刊 DOI](https://doi.org/10.1145/1968.1972) · [作者书目](https://people.seas.harvard.edu/~valiant/lv-articles05.html) · [伊利诺伊大学课程存档的期刊原文](https://courses.grainger.illinois.edu/ece544na/fa2014/valiant84.pdf)
- 仓库内 PDF：[CACM 期刊版，9 页](../../pdfs/foundations/1984-a-theory-of-the-learnable.pdf)
- 官方代码：本次核查的书目与正文均未确认配套代码。

## 解决的问题

如果一个布尔规则有太多可能的输入，学习者来不及逐一核实。怎样规定它能看到哪些样本、可以问哪些问题，以及怎样才算在有限时间内学会了规则？

## 主要方法

Valiant 分别定义抽取随机正例和询问指定输入是否满足概念的操作，再按概念类分析需要哪些操作。以每个子句最多含 k 个文字的合取范式为例，先列出候选子句，再用正例删除与之矛盾的子句。目标公式里的子句始终会留下。固定 k 后，候选数随变量数以多项式增长。

## 贡献与局限

原文把成功概率、近似误差和计算时间放在同一项保证里。上述算法给出的规则可能过严，漏掉部分真正例。若某个候选子句经常排除真正例，独立抽取正例就很容易发现并删除它。这个论证依赖采样协议和固定的子句宽度，不能把结论直接推广到任意布尔公式或带噪标签。

## 前置知识与阅读重点

先熟悉布尔合取与析取。读第 2、3 节时，区分抽取训练样本造成的随机性与最终规则在新样本上的错误概率。读定理 A 时，可以手列两个变量的候选子句，用一个正例删掉不成立的子句，再看剩下的公式会接受哪些输入。

## 收录理由

它补上了库中 PAC 学习的原始文献，也给后续论文提供了一组具体问题：样本从哪里来，算法要输出什么，成功概率和运行时间分别如何衡量？

## 相关主题与版本

期刊版首页注明早期版本发表于 STOC 1984。可与[从正例学习采样](2026-pac-learning-to-sample.md)对读，比较输出一个判定规则和输出一个采样器所需的保证。
