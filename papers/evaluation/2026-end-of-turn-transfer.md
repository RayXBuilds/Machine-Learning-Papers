---
id: end-of-turn-transfer
primary_topic: evaluation
catalog_year: 2026
subtopic: "实验设计与数据有效性"
updated: 2026-12-15
tags: [speech-processing, end-of-turn-detection, domain-shift, evaluation]
type: paper
source: https://arxiv.org/abs/2612.17185v1
status: summary
added: 2026-12-15
verified: 2026-12-15
---

# Benchmark Gains in End-of-Turn Detection Only Partly Transfer: Seven Training Sources Tested on Independent Calls

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者为 Amro Eid。
- 本条按 2026 年 12 月 10 日提交的 arXiv v1 预印本归档。[版本页](https://arxiv.org/abs/2612.17185v1) · [仓库内 PDF，16 页](../../pdfs/evaluation/2026-end-of-turn-transfer.pdf)
- 作者在第 12 页说明，研究代码和权重未公开，可向作者索取分析脚本等材料。公开的 eot-bench 提供评测工具。[基准仓库](https://github.com/livekit/eot-bench)

## 解决的问题

来电者说“我想把预约改到……周五”，中间的停顿很容易让语音助手抢话。多等片刻能减少打断，却会让对话变慢。在相同的误打断率限制下，某个检测器在公开基准上节省的等待时间，换一批独立录制的电话还能省下来吗？

## 主要方法

作者把微调后的 Whisper-tiny 编码器与 Smart Turn v3.2 的分数结合，分别使用七种来源的训练数据。评测时固定允许的误打断率，再比较平均响应延迟。除了 eot-bench，作者还用 AppTek 模拟客服通话中的 4,303 个客户话轮做独立测试。最值得跟踪的一对模型分别用基准同来源的其他语言通话和 SpokenWOZ 任务型对话训练。

## 贡献与局限

按作者报告，误打断率预算为 5% 时，同来源模型在 eot-bench 英语测试上比 SpokenWOZ 模型快 388 毫秒。换到 AppTek，反而是 SpokenWOZ 的延迟点估计低 48 毫秒，差值的 95% 置信区间为 −192 至 13 毫秒，无法据此确定谁更快。预算放宽到 10% 后，同来源模型在 AppTek 上快 47 毫秒。训练来源还伴随标注方式、通道和对话类型的变化，实验难以单独识别每个因素的影响。

## 前置知识与阅读重点

先了解分类阈值、误报率和置信区间。读第 4 节时，把差值统一写成“SpokenWOZ 延迟减去同来源模型延迟”。先固定 5% 预算换测试集，再固定 AppTek 换预算，分别看差值的方向和区间。文中的 AppTek 是角色扮演通话，实际客服系统还需结合自身的语音通道与使用场景评估。

## 收录理由

把误打断率固定下来，才容易看清等待时间的收益。本文又给出了独立语料上的对照，适合用来检查基准排名能否迁移到目标场景。

## 相关主题与版本

本文对应 arXiv:2612.17185v1。导读核对了论文的实验设计与结果表，未独立复现。识别语音内容与判定说话人何时结束一个话轮是两项任务，本文选用的音频编码器可追溯到 [Whisper 原始论文](../nlp/2023-whisper.md)。
