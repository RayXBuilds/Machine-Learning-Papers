---
id: double-reinforcement-learning
primary_topic: reinforcement-learning
catalog_year: 2020
subtopic: "离线决策与语言推理"
updated: 2026-12-01
tags: [off-policy-evaluation, double-robustness, cross-fitting]
type: paper
added: 2026-12-01
verified: 2026-12-01
source: https://proceedings.mlr.press/v119/kallus20b.html
status: summary
---

# Double Reinforcement Learning for Efficient and Robust Off-Policy Evaluation

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Nathan Kallus、Masatoshi Uehara
- 年份与版本：按 ICML 2020 正式会议版归档。会议日期为 2020 年 7 月 13–18 日，载于 PMLR 第 119 卷，5078–5088 页。
- 原始来源：[PMLR 论文页](https://proceedings.mlr.press/v119/kallus20b.html)
- 仓库内 PDF：[ICML 会议版，11 页](../../pdfs/reinforcement-learning/2020-double-reinforcement-learning.pdf)
- 官方代码：在会议论文页与正文中未核实到作者提供的配套代码。

## 解决的问题

手里只有旧策略产生的交互日志，怎样估计换用新策略后的期望回报？如果用整段历史上的动作概率比给轨迹加权，少数轨迹可能得到很大的权重，使估计不稳定。作者问：若当前状态已包含预测下一步所需的历史信息，评估时能省去哪些与历史有关的权重波动？

## 主要方法

作者估计两组量。一组是目标策略的动作价值，预测从某个状态采取某个动作后的回报；另一组是同一时刻、同一状态和动作在目标策略与日志策略下的边际密度比。估计器用后者加权修正价值预测的残差。交叉拟合按轨迹分折，在一部分轨迹上学习这两组量，再到另一部分计算回报估计，轮换后取平均。

## 贡献与局限

在论文的正则性与覆盖条件下，两组估计误差的乘积衰减足够快时，该方法可达到马尔可夫模型下的渐近效率界。双重稳健性则意味着，在相应条件下，两组量中有一组估计一致，仍可得到一致的策略价值估计。两种保证强度不同。如果日志策略从未在某个状态尝试目标策略需要的动作，交叉拟合也无法补出那部分证据。

## 前置知识与阅读重点

先读[序列决策中的双重稳健评估](2016-doubly-robust-off-policy-evaluation.md)。设两条轨迹经过不同路径，在同一时刻到达同一状态并采取相同动作。累计重要性权重仍可能不同，边际密度比却相同。带着这个例子读估计式，找出哪一项修正策略访问分布的差异，哪一项衡量价值预测误差。

## 收录理由

库中 2016 年的导读解释了如何把模型预测与重要性加权结合。这篇接着回答：当状态满足马尔可夫性质时，只看当前状态和动作的访问频率，能给估计精度带来什么变化？

## 相关主题与版本

会议条目标识为 pmlr-v119-kallus20b。两位作者另有题为 *Double Reinforcement Learning for Efficient Off-Policy Evaluation in Markov Decision Processes* 的[期刊论文](https://jmlr.org/papers/v21/19-827.html)。本导读与 PDF 均对应 ICML 会议版，未复现实验。
