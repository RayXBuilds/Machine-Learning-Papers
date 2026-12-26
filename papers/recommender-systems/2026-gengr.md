---
id: gengr
primary_topic: recommender-systems
catalog_year: 2026
subtopic: "序列与语言模型推荐"
updated: 2026-12-26
tags: [semantic-id, generative-retrieval, beam-search, sequential-recommendation]
type: paper
source: https://arxiv.org/abs/2612.40566v1
status: summary
added: 2026-12-26
verified: 2026-12-26
---

# Generalizable Generative Recommendation with Relationship-Aware Code Indices

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Jujia Zhao、Xinyu Lin、Suzan Verberne、Zhaochun Ren。
- 按 2026 年 12 月 24 日提交的 [arXiv v1 预印本](https://arxiv.org/abs/2612.40566v1)归档。
- [仓库内 PDF，11 页](../../pdfs/recommender-systems/2026-gengr.pdf) · 本次未核实到作者公开的 GenGR 实现。

## 解决的问题

模型预测下一位商品编码时，编号 42 和 43 可能代表很不相似的向量。怎样让相近的编号确实指向相关内容，进而让一次点击为其他候选提供学习信号？

## 主要方法

GenGR 在每一层码本内重新编号。作者从多个起点尝试依次访问最近的未访问向量，选择较短的路径，再用 2-opt 调整路径。沿路径给码字编号，同时更新商品编码和码本的对应关系，商品原有的量化向量保持不变。

训练时，正确编号获得最大的目标权重，附近编号也分到少量权重，距离越远分得越少。解码时，模型在扩大候选前缀集合前，先把部分概率分给相邻编号。当前预测越不确定，调整越强。

## 贡献与局限

表 3 单独考察一种难例。训练时商品 A 和 B 都出现过，但没有出现过从 A 紧接着转向 B 的记录。在 Games 数据集的这类测试样本上，作者报告 GenGR 的 NDCG@10 为 0.01010，对照中的 LETTER 为 0.00867，TIGER 为 0.00693。

这个结果衡量已知商品之间的新转移，无法直接回答全新商品的冷启动问题。把高维向量排成一条线也会分开一些近邻，编号间距只适合作为局部相似度的近似。

## 前置知识与阅读重点

先了解 [TIGER](2023-tiger.md)、交叉熵和束搜索。图 1 展示训练和解码怎样共用同一套编号。读公式 10、11 时把邻域半径设为 1，检查为什么这时只有正确编号得到权重。再看表 4，固定训练好的模型后比较不同解码方法。

## 收录理由

这篇文章给出一种检验推荐模型泛化能力的办法。先按训练中是否出现过某次商品转移划分测试样本，再看模型对新组合的表现，避免总体指标掩盖差异。

## 相关主题与版本

对应 arXiv:2612.40566v1。作者按全局时间以 8∶1∶1 划分数据，滚动预测测试目标并按用户汇总。[LARS-NTB](2026-lars-ntb.md) 则在单个商品内部调整码字顺序，使用另一种数据划分。已核对原文和实验表，未独立复现。
