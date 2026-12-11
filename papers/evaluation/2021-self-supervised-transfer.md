---
id: self-supervised-transfer
primary_topic: evaluation
catalog_year: 2021
subtopic: "实验设计与数据有效性"
updated: 2026-12-11
tags: [self-supervised-learning, transfer-learning, visual-representation, linear-probing]
type: paper
added: 2026-12-11
verified: 2026-12-11
source: https://doi.org/10.1109/CVPR46437.2021.00537
status: summary
---

# How Well Do Self-Supervised Models Transfer?

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者为 Linus Ericsson、Henry Gouk 和 Timothy M. Hospedales。
- 论文发表于 2021 年 6 月的 CVPR，按正式会议年份归档。公开预印本始于 2020 年。[会议论文 DOI](https://doi.org/10.1109/CVPR46437.2021.00537) · [预印本](https://arxiv.org/abs/2011.13377)
- 本库保存 CVF 提供的 10 页会议版，页码为 5414–5423。[仓库内 PDF](../../pdfs/evaluation/2021-self-supervised-transfer.pdf) · [CVF 原文](https://openaccess.thecvf.com/content/CVPR2021/papers/Ericsson_How_Well_Do_Self-Supervised_Models_Transfer_CVPR_2021_paper.pdf)
- 官方代码包含下游任务评测程序与预训练权重入口。[作者代码库](https://github.com/linusericsson/ssl-transfer)

## 解决的问题

如果要为语义分割选择一个预训练模型，能否直接挑 ImageNet 分类得分最高的那个？分类模型只需识别图里有什么，而分割模型还要为每个像素定位类别。两项任务需要保留的图像信息不同，用分类准确率选模型的依据需要单独检验。

## 主要方法

作者选取 13 个自监督预训练模型，以相同的 ResNet-50 主干比较表示，并加入有监督预训练基线。40 项下游任务涵盖多样本与少样本识别、目标检测和密集预测。对同一项识别任务，冻结主干后只训练线性分类器，可以观察已有特征有多容易被利用；允许端到端微调，则可以观察给定标注后模型能适应到什么程度。

## 贡献与局限

图 1 给出了直接对照。在作者测试的模型中，ImageNet 分类表现与多样本线性识别表现的相关系数为 0.93，与语义分割表现的相关系数为 0.19。对读者而言，前者能为相近识别任务的模型选择提供依据，后者说明像素级任务仍需针对目标任务验证。作者使用已有权重，各方法的预训练时长和数据增强有所不同，仅凭这些排名难以分离训练目标本身的作用。

## 前置知识与阅读重点

先了解线性探测、微调和目标检测中的平均精度（AP）。读表 4 时可以只跟踪 MoCo-v2 和 BYOL 两行：在论文标作 Frozen 的设置中，MoCo-v2 的 AP 较高；放开全部层微调后，BYOL 的 AP 较高。回看方法说明会发现，检测实验的 Frozen 设置仍训练最后一个残差块。比较不同论文的“冻结”结果时，这个细节值得核对。

## 收录理由

库中已有 MoCo 和 SimCLR 的方法导读。这篇评测给出了选择预训练模型时可以照着做的对照：先确定目标任务、标注量和哪些参数可训练，再判断某个排行榜与实际用途有多接近。[MoCo](../deep-learning/2020-moco.md) · [SimCLR](../deep-learning/2020-simclr.md)

## 相关主题与版本

arXiv:2011.13377 与本条会议论文为同一工作。上述数据取自会议版图 1 和表 4，本次核对了论文与评测代码入口，未独立复现实验。
