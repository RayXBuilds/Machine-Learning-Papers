---
id: local-conformal-forecasting
primary_topic: evaluation
catalog_year: 2026
subtopic: "校准、不确定性与性能估计"
updated: 2026-12-02
tags: [conformal-prediction, time-series, local-calibration]
type: paper
added: 2026-12-02
verified: 2026-12-02
source: https://arxiv.org/abs/2611.37953v1
status: summary
---

# Local Matters: Calibration Requirements in Online Conformal Forecasting

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Manush Sanchela、Pritam Anand
- 年份与版本：按 arXiv v1 提交日 2026 年 11 月 27 日归档，收录版本为预印本。
- 原始来源：[arXiv 版本记录](https://arxiv.org/abs/2611.37953v1)
- 仓库内 PDF：[预印本 v1 全文，34 页](../../pdfs/evaluation/2026-local-conformal-forecasting.pdf)
- 官方代码：[论文给出的实验代码与数据仓库](https://github.com/Manush-2005/TLMR_Local_Gitub)

## 解决的问题

设连续 100 次用电量预测中，实际值有 90 次落在预测区间内。如果其余 10 次恰好集中在负荷突变的同一天，总覆盖率仍是 90%，但那天连续多个时段都低估了不确定性。这个示例说明，问“整段测试期覆盖了多少”与问“运行中哪些时段覆盖不足”，需要在不同时间尺度上计数。

## 主要方法

作者用滑动窗口统计近期观测落在区间内的比例，与目标覆盖率比较，检查局部失准出现的频率和程度。标准自适应保形推断（ACI）在每个真实值到达后更新下一步的误覆盖水平。作者提出的 LACI 在更新时用局部覆盖误差为历史误差信号加权，使得在论文分析的突变条件下，算法能作出更强的纠偏。

## 贡献与局限

作者在九个能源数据集上报告了局部校准改善，并用一个调度案例考察决策成本。阅读理论结果时要注意，关于下一步局部校准改善的命题对历史误差轨迹设有条件。实验解读也应同时检查区间宽度：单靠扩大区间就能减少漏报，但过宽的区间对调度可能用处有限。

## 前置知识与阅读重点

先区分点预测误差、区间覆盖率与平均区间宽度。读实验时可从作者使用的 24 个观测值的滚动窗口入手：对小时数据，它对应一天。先沿时间轴标出每次漏报，再分别计算全期和每个窗口的覆盖率。比较两个模型时，使用相同的窗口长度与目标覆盖率。

## 收录理由

这篇论文让时序回测多回答一个具体问题：即使全期指标相同，漏报是否集中在最需要可靠区间的那几段时间？可与[分布变化下的回测](../data-mining/2026-falsifiable-compositional-forecasting.md)对读，分别检查预测区间的可靠性与回测条件。

## 相关主题与版本

本文对应 arXiv:2611.37953v1。导读核对了校准定义、实验窗口和代码入口。能源数据集上的效果来自作者报告，本次未运行实验。
