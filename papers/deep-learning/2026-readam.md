---
id: readam
primary_topic: deep-learning
catalog_year: 2026
subtopic: "网络训练与优化"
updated: 2026-12-18
tags: [adam, quantization, optimizers, memory-efficiency]
type: paper
source: https://arxiv.org/abs/2612.29311v1
status: summary
added: 2026-12-18
verified: 2026-12-18
---

# ReAdam: Reformulating Adam for Low-bit Quantization

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Darshan Prabhu、Dan Jurafsky、Preethi Jyothi。
- 按 2026 年 12 月 17 日提交的 arXiv v1 预印本归档，首页注明在审。[原文版本](https://arxiv.org/abs/2612.29311v1) · [仓库内 PDF，21 页](../../pdfs/deep-learning/2026-readam.pdf)
- [作者的 bitsandbytes 分支](https://github.com/Darshan7575/bitsandbytes) 提供 ReAdamW4bit 的安装检查与使用示例。

## 解决的问题

Adam 为每个参数保存梯度的一阶矩和二阶矩。两组数值都可能出现极端值，分别压到很少的比特时，量化误差会影响最终更新。能否先改变保存的量，让有限的比特更好地表示每步更新？

## 主要方法

忽略数值稳定项时，把偏差校正后的二阶矩开方得到尺度 S，再用校正后的一阶矩除以 S，得到归一化更新 U。历史梯度整体乘以同一正数，S 随之缩放，U 保持不变。作者推导了在这两个量上直接递推的公式。对矩阵参数，压缩实现用行、列统计近似重建尺度，把 U 限制在 [−1, 1] 内再量化。

## 贡献与局限

论文表 2 的 GPT-2（770M）实验中，4 位 ReAdam、4 位 LPMM 和全精度 AdamW 的优化器状态分别占 375.3、398.3 和 5905.4 MB，单步耗时分别为 197.3、212.0 和 170.8 毫秒。ReAdam 比同表的 LPMM 更省空间且用时更短，全精度 AdamW 仍然更快。这里的空间数字只统计优化器状态，无法据此推算包含激活、梯度和权重的峰值显存。

## 前置知识与阅读重点

先了解 [Adam](2015-adam.md) 的偏差校正与指数移动平均。对照公式（4）和算法 1，找出从变量替换过渡到有损压缩的步骤。再看图 1 中超过量化区间的更新占比，思考换模型后是否还适合同样的截断范围。

## 收录理由

这篇文章给出了一种设计低比特优化器的思路。先看哪些量共同决定参数更新，再选择需要高精度保留的统计信息。读表时也能练习把内存、速度和模型效果分开比较。

## 相关主题与版本

对应 arXiv:2612.29311v1。可与 [ZeRO](../ml-systems/2020-zero.md) 对读，比较压缩每份状态和把状态分配给多张卡两种节省显存的方法。导读核对了公式、实验表和代码说明，未运行训练。
