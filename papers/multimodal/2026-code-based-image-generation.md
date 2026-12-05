---
id: code-based-image-generation
primary_topic: multimodal
catalog_year: 2026
subtopic: "图文建模与生成描述"
updated: 2026-12-05
tags: [image-generation, multimodal-reward, program-synthesis]
type: paper
added: 2026-12-05
verified: 2026-12-05
source: https://arxiv.org/abs/2612.02434v1
status: summary
---

# Code-based Image Generation: Benchmarking, Baselines, and Improved Rewards

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Nicole Wang、Zhanhao Liang、Xingjian Leng、Liang Zheng
- 年份与版本：按 arXiv v1 提交日 2026 年 12 月 1 日归档，收录版本为预印本。
- 原始来源：[arXiv 版本页](https://arxiv.org/abs/2612.02434v1) · [作者项目页](https://codeimagegen.github.io/)
- 仓库内 PDF：[预印本 v1，21 页](../../pdfs/multimodal/2026-code-based-image-generation.pdf)
- 官方代码与模型：已核实 [Pictor-27B 模型卡与权重](https://huggingface.co/CodeImageGen/Pictor-27B)。核查时模型卡将代码标为待发布。

## 解决的问题

设提示词要求“红球在桌上”。绘图程序可能确实画了红球，随后却用一个不透明矩形将它完全盖住；反过来，成图中的粗略圆形也可能让评审难以识别对象。语言模型先写程序、再由渲染器出图时，训练用的评审应该看到哪些信息？

## 主要方法

作者先用多个教师模型产生的程序做监督微调，再用 GRPO 进行强化学习。三组训练分别让评审看到渲染图、绘图程序或两者，以评审得分作为奖励。三组都生成程序并渲染出图，因此比较的是提供给评审的证据如何影响训练结果。

## 贡献与局限

作者报告，Pictor-27B 在 GenEval2 的 GM 指标上，相对基础模型的提升分别为 14.3 分（只看图）、15.5 分（只看程序）和 18.0 分（图与程序同看）。18.0 是相对基础模型的增量；与只看图的训练相比，增量相差 3.7 分。编者判断，程序能帮助评审解释形状，但对象名称和注释本身不能证明可见性；这组基准分数也不足以衡量所有风格的图像质量。

## 前置知识与阅读重点

先理解渲染顺序、监督微调，以及训练时奖励与测试指标的区别。阅读时挑选一组提示词、程序和成图，分别核对程序中出现的对象、最终可见的对象，以及数量和空间关系，再看三种奖励各能发现哪些错误。

## 收录理由

文生图评估通常只留下最终图像。这篇工作保留了可检查的绘图程序，并用对照实验考察它对奖励设计的作用，适合与只看图文匹配程度的评估方法对读。

## 相关主题与版本

本文对应 arXiv:2612.02434v1。可参阅 [CLIP 导读](2021-clip.md)，比较图文相似度与针对具体指令的评审奖励。以上实验数字来自作者报告，本次未独立复现。
