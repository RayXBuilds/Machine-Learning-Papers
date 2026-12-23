---
id: looped-convnext
primary_topic: computer-vision
catalog_year: 2026
subtopic: "分类与视觉表征"
updated: 2026-12-23
tags: [convnext, weight-sharing, vision-transformer, image-classification]
type: paper
source: https://arxiv.org/abs/2612.37755v1
status: summary
added: 2026-12-23
verified: 2026-12-23
---

# ConvNets Beat Transformers in Parameter-Matched Looped Vision Models

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Chaohao Yang、Jin Hong Moon、Anand Bhattad。
- 按 2026 年 12 月 22 日提交的 arXiv v1 预印本归档。[版本页](https://arxiv.org/abs/2612.37755v1) · [仓库内 PDF，30 页](../../pdfs/computer-vision/2026-looped-convnext.pdf)
- [作者项目页](https://looped-convnext.github.io/) · [官方代码](https://github.com/LouisCroix/looped-convnext)

## 解决的问题

卷积一次只能看到局部区域。重复使用同一组卷积模块，让远处的信息逐步传过来，能否在参数量有限时与使用全局自注意力的视觉模型竞争？

## 主要方法

作者把 ConvNeXt V2 每个阶段的两个选择分开了。一是学习多少个不同的模块，二是把这组模块连续执行几遍。例如，原来的第三阶段有九个模块，可以改成学习三个模块，再按原顺序执行三遍。执行次数不变，每遍都能接着处理上一遍的输出，感受野随之扩大。

图 1(a) 中的配置用十个不同模块完成十八次调用。参数量从 2,860 万降到 1,190 万，每张图片的计算量仍为 4.46 GFLOPs。这个例子说明了共享权重节省的是参数存储，实际计算还得逐次执行。

## 贡献与局限

作者在 ImageNet-1K 上比较了一组分别训练的模型。按相近的推理计算量对齐，卷积模型每个阶段执行四遍，消耗 9.75 GFLOPs，Top-1 准确率为 81.53%。ViT-5 的中间四个模块执行六遍，消耗 10.11 GFLOPs，准确率为 79.50%。

这组结果支持在论文测试的参数规模与任务下考虑循环卷积。它没有证明卷积对所有视觉模型都更好，也没有证明给同一个训练好的模型临时多跑几遍就能得到相同增益。

## 前置知识与阅读重点

先熟悉感受野、残差连接和 [ViT](2021-vit.md)。对照图 3 的两个横轴，先固定循环次数，再固定推理计算量。每多执行一遍，卷积模型要额外调用十个模块，只循环中间层的 ViT-5 则多调用四个。再看附录第 18 页的模型配置，检查哪些阶段真正共享了权重。

## 收录理由

这篇文章提供了一个可直接核算的例子，能把独立参数数目、模块调用次数和每张图的运算量分开。读者可以据此判断一项改动能否解决自己的存储或计算限制。

## 相关主题与版本

对应 arXiv:2612.37755v1。另见[循环深度与预测风险](../foundations/2026-adaptive-loop-depth.md)，从回归任务理解共享参数可能带来的拟合代价。导读核对了论文、项目页和代码说明，未复现训练。
