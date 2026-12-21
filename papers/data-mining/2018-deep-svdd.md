---
id: deep-svdd
primary_topic: data-mining
catalog_year: 2018
subtopic: "异常检测"
updated: 2026-12-21
tags: [anomaly-detection, one-class-classification, representation-learning]
type: paper
source: https://proceedings.mlr.press/v80/ruff18a.html
status: summary
added: 2026-12-21
verified: 2026-12-21
---

# Deep One-Class Classification

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Lukas Ruff、Robert A. Vandermeulen、Nico Görnitz、Lucas Deecke、Shoaib A. Siddiqui、Alexander Binder、Emmanuel Müller、Marius Kloft。
- 按 ICML 2018 会议论文归档。[PMLR 第 80 卷](https://proceedings.mlr.press/v80/) 于 2018 年 7 月 3 日出版，本文见第 4393–4402 页。[论文页](https://proceedings.mlr.press/v80/ruff18a.html) · [仓库内 PDF，会议版 10 页](../../pdfs/data-mining/2018-deep-svdd.pdf)
- [作者原始代码](https://github.com/lukasruff/Deep-SVDD) · [作者后续提供的 PyTorch 实现](https://github.com/lukasruff/Deep-SVDD-PyTorch)

## 解决的问题

假设训练时只有手写数字 3，测试时要识别混进来的其他数字。没有异常样本作对照，能否学到一种表示，让新的 3 集中在同一区域，其他数字落在外面？

## 主要方法

Deep SVDD 用神经网络把输入映射到特征空间，在那里选定一个中心。单类版本最小化训练样本到中心的平均平方距离，测试时距离越大，异常分数越高。软边界版本还要学习一个球的半径，在缩小球体与惩罚落在球外的样本之间权衡。

训练时有个陷阱。如果中心能跟着网络一起移动，网络可以把所有输入映射成同一个常量，再把中心移到那里，损失就能降到零。作者分析了这种退化解，提出固定中心、移除网络中的偏置项等设计。

## 贡献与局限

论文把异常检测目标直接用于学习特征。表 1 中，以 MNIST 数字 3 为正常类时，单类 Deep SVDD 的平均 AUC 为 91.9%，孤立森林为 89.9%。换到 CIFAR-10、以鹿为正常类时，单类 Deep SVDD 为 60.9%，核密度估计为 66.2%。这两组结果提醒读者，卷积特征能否保留区分类别所需的信息，会影响方法的相对表现。

## 前置知识与阅读重点

先了解欧氏距离、神经网络和 ROC 曲线。对照公式（3）和（4），想象训练集中混入一个远离中心的样本，看看两种目标如何处理它。再读第 3.3 节，检查哪些网络结构允许模型忽略输入。

## 收录理由

与 [Isolation Forest](2008-isolation-forest.md) 放在一起读，可以比较两种异常分数的含义。孤立森林看样本经过多少次随机切分就能被隔离，Deep SVDD 看学到的表示离中心有多远。

## 相关主题与版本

本文保存 ICML 会议版。训练样本聚拢之后，未见样本会移向哪里，可继续读[深度单类分类的训练动态](2026-one-class-dynamics.md)。导读核对了原文、结果表和代码仓库，未独立复现。
