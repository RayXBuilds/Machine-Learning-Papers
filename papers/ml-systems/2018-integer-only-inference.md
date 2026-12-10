---
id: integer-only-inference
primary_topic: ml-systems
catalog_year: 2018
subtopic: "推理与硬件效率"
updated: 2026-12-10
tags: [quantization-aware-training, integer-inference, mobile-inference]
type: paper
added: 2026-12-10
verified: 2026-12-10
source: https://doi.org/10.1109/CVPR.2018.00286
status: summary
---

# Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Benoit Jacob、Skirmantas Kligys、Bo Chen、Menglong Zhu、Matthew Tang、Andrew Howard、Hartwig Adam、Dmitry Kalenichenko
- 年份与版本：按 CVPR 2018 正式会议版归档，会议于 2018 年 6 月 18–23 日举行。预印本标识为 arXiv:1712.05877。
- 原始来源：[会议论文 DOI](https://doi.org/10.1109/CVPR.2018.00286) · [CVF 全文](https://openaccess.thecvf.com/content_cvpr_2018/papers/Jacob_Quantization_and_Training_CVPR_2018_paper.pdf)
- 仓库内 PDF：[CVPR 会议版，10 页](../../pdfs/ml-systems/2018-integer-only-inference.pdf)
- 实现：论文使用的低精度矩阵乘法库说明了从累加值回到输出量化尺度的步骤。[Google gemmlowp 实现说明](https://github.com/google/gemmlowp/blob/master/doc/quantization.md)

## 解决的问题

手机上的卷积网络即使把权重存成 8 位整数，也可能要在每层计算前转回浮点数。要让整数算术贯穿推理过程，需要解决两个问题：不同张量的整数刻度怎样衔接，以及训练好的网络能否承受取整带来的误差。

## 主要方法

每个张量用一个尺度和一个整数零点表示实数。实数零有精确的整数表示，因此卷积边缘补零也有明确含义。卷积使用 8 位权重和激活，乘积累加到 32 位，再用定点乘法和移位换算到输出尺度。训练仍保留浮点权重，在前向计算中模拟截断和取整，让参数更新能适应部署时的误差。

## 贡献与局限

作者在 ImageNet 分类和 COCO 检测上同时考察精度与设备延迟，并报告量化后的 MobileNet 在所测移动 CPU 上改善了两者的权衡。编者判断，比较延迟时需要一起核对处理器、算子实现和模型配置。仅知道权重从 32 位变成 8 位，无法推算整网的加速倍数。

## 前置知识与阅读重点

熟悉矩阵乘法和定点数即可从第 2 节读起。给输入、权重和输出各写一个尺度，沿一次点积追踪 32 位累加值如何还原成输出整数。再读训练计算图，找出哪些位置模拟了部署时的取整，以及为什么仍需要浮点权重来积累小幅更新。

## 收录理由

维护队列列出了 2017–2022 年的量化推理缺口。本文把数值表示、训练过程和端侧计时放在同一个实验中，适合与关注压缩网络执行成本的 [EIE 导读](2016-eie.md) 对读。

## 相关主题与版本

同一工作的早期预印本见 [arXiv](https://arxiv.org/abs/1712.05877)。本条书目和 PDF 对应 CVPR 会议版；设备性能来自作者报告，本次未独立复现。
