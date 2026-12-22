---
id: flow-matching
primary_topic: generative-models
catalog_year: 2023
subtopic: "扩散、流与世界模型"
updated: 2026-12-22
tags: [flow-matching, continuous-normalizing-flows, optimal-transport, diffusion]
type: paper
source: https://arxiv.org/abs/2210.02747v2
status: summary
added: 2026-12-22
verified: 2026-12-22
---

# Flow Matching for Generative Modeling

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Yaron Lipman、Ricky T. Q. Chen、Heli Ben-Hamu、Maximilian Nickel、Matt Le。
- 按 [ICLR 2023 会议论文](https://openreview.net/forum?id=PqvMRDCJT9t)归档。预印本首发于 2022 年 10 月 6 日，仓库保存 2023 年 2 月 8 日修订的 [arXiv v2](https://arxiv.org/abs/2210.02747v2)。[仓库内 PDF，28 页](../../pdfs/generative-models/2023-flow-matching.pdf)
- [Meta 官方 PyTorch 库](https://github.com/facebookresearch/flow_matching)配套的是作者团队后续发布的[流匹配指南](https://ai.meta.com/research/publications/flow-matching-guide-and-code)，提供训练示例。本次未核实到原论文全部实验的独立代码。

## 解决的问题

要把一团高斯噪声逐渐变成图像，模型需要知道每个时刻、每个位置该往哪里移动。能否在训练时只抽取轨迹中间的一个点，就教会模型预测那里的速度？

## 主要方法

训练时抽取一张真实图像、一个噪声样本和一个时刻。给定图像后，可以构造从噪声走向它的条件路径，直接算出中间位置和速度。网络只看到位置与时刻，用平方误差学习预测速度。

不同路径可能经过同一位置，给出不同的速度。平方误差回归会把这些方向按条件概率平均。第 3.2 节证明，在文中条件下，这种可采样的训练目标与直接拟合整体速度场的目标有相同的参数梯度。生成时仍需用常微分方程求解器，沿学到的速度场推进样本。

## 贡献与局限

同一训练框架可以替换不同的概率路径。表 1 中，在 ImageNet 64×64 无条件生成实验里，采用扩散路径时 FID 为 16.88，求解器平均调用速度网络 187 次。改用基于最优传输的条件插值后，两项指标分别为 14.45 和 138。调用次数取决于求解器及误差容限，不能直接换算为推理耗时。单条条件路径沿直线移动，也不能保证平均后的速度场产生直线轨迹。

## 前置知识与阅读重点

先了解条件期望、平方误差回归和常微分方程。读公式（9）与（14）时，分别列出构造训练标签需要的量和网络实际接收的量。再看图 6，比较从同一份噪声出发时，图像结构在什么阶段出现。

## 收录理由

这篇论文把路径的选择和速度的学习分开，适合接在 [DDPM](2020-ddpm.md) 之后阅读。再读 [MeanFlow](2025-meanflow.md) 时，可以进一步区分某个时刻的瞬时速度与一段时间内的平均速度。

## 相关主题与版本

本文对应 arXiv:2210.02747v2。对不同路径的比较还涉及评估目标，详见[扩散模型与流匹配的偏差和方差](2026-flow-matching-risk.md)。导读核对了推导、实验表和后续代码库，未独立复现。
