---
id: trajectory-transformer
primary_topic: reinforcement-learning
catalog_year: 2021
subtopic: "离线决策与语言推理"
updated: 2026-12-12
tags: [offline-reinforcement-learning, model-based-planning, beam-search]
type: paper
added: 2026-12-12
verified: 2026-12-12
source: https://proceedings.neurips.cc/paper/2021/hash/099fe6b0b444c23836c4a5d07346082b-Abstract.html
status: summary
---

# Offline Reinforcement Learning as One Big Sequence Modeling Problem

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者为 Michael Janner、Qiyang Li 和 Sergey Levine。
- 本文发表于 2021 年 12 月的 NeurIPS，按正式会议年份归档。预印本编号为 arXiv:2106.02039。[会议书目](https://proceedings.neurips.cc/paper/2021/hash/099fe6b0b444c23836c4a5d07346082b-Abstract.html) · [预印本](https://arxiv.org/abs/2106.02039)
- 本库保存 NeurIPS 会议版，共 14 页。[仓库内 PDF](../../pdfs/reinforcement-learning/2021-trajectory-transformer.pdf)
- 作者提供了轨迹预测示例、训练代码和规划程序。[项目页](https://trajectory-transformer.github.io/) · [官方代码](https://github.com/jannerm/trajectory-transformer)

## 解决的问题

假设手里只有过去的控制记录，每一步都记有状态、动作和奖励。要决定下一步怎么走，可以先预测几条可能的未来，再从中挑一条执行。困难在于，单步预测的误差会随规划时间累积，而离线数据未必覆盖规划器想尝试的动作组合。

## 主要方法

Trajectory Transformer 把连续状态和动作的各个维度离散化，将它们与奖励排成一串符号，训练自回归模型根据前文预测下一个符号。规划时用束搜索保留若干候选轨迹。按序列概率排序会偏向数据中常见的行为，按预测回报排序则可以在候选中选择更有希望的行动。规划器执行所选轨迹的首个动作，再用观测到的状态继续规划。

## 贡献与局限

作者在模仿学习、目标条件控制和离线强化学习中演示了同一种轨迹模型如何服务于不同决策目标。阅读结果时需要区分两个量：模型认为某条轨迹有多可能，以及这条轨迹在环境中能带来多少回报。编者判断，搜索加宽可以考察更多候选，但仍依赖模型对候选轨迹的预测质量。高维状态逐维生成也会增加规划所需的计算。

## 前置知识与阅读重点

先熟悉自回归建模、累计回报和束搜索。阅读规划部分时，可取两条候选路线，一条在训练记录中更常见，另一条的预测回报更高。分别沿模仿与奖励规划的评分规则判断哪条会被保留，再看下一次真实观测会怎样改变后续计划。

## 收录理由

库中的 Decision Transformer 根据目标回报和历史预测动作。这篇工作显式生成候选未来，并把搜索纳入决策。两篇一起读，便于区分目标回报如何作为输入，以及预测回报如何用于选择动作。[Decision Transformer 导读](2021-decision-transformer.md)

## 相关主题与版本

会议论文和项目页均对应 Trajectory Transformer。本次核对了会议版、作者项目与代码入口，文中实验表现来自作者报告，未独立复现。
