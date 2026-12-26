---
id: lars-ntb
primary_topic: recommender-systems
catalog_year: 2026
subtopic: "序列与语言模型推荐"
updated: 2026-12-26
tags: [semantic-id, sparse-coding, generative-retrieval, sequential-recommendation]
type: paper
source: https://arxiv.org/abs/2612.41137v1
status: summary
added: 2026-12-26
verified: 2026-12-26
---

# Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Fengshi Zhang、Cong Xu、Xiyan Ding、Wei Zhang。
- 按 2026 年 12 月 24 日提交的 [arXiv v1 预印本](https://arxiv.org/abs/2612.41137v1)归档。
- [仓库内 PDF，13 页](../../pdfs/recommender-systems/2026-lars-ntb.pdf) · [作者代码与训练配置](https://github.com/zhangfengshi61-del/data/tree/main/data/LARS-NTB-paper-code-server-20261207)

## 解决的问题

假设许多热门商品的编码都以同样两位开头，生成模型要到最后才能区分它们。能否保留商品内容的表示，同时把这些商品分到不同的前缀下？

## 主要方法

LARS 从共享字典中选取最多三个向量来表示商品。作者用 Lasso 联合估计这些向量的系数，让表示尽量稀疏。每个编号在不同位置都指向同一个向量，连同系数一起换序不会改变加权和，却会改变模型看到的序列。

NTB 固定第一位。只有后两位系数的绝对值足够接近时，才考虑把 (g, a, b) 改成 (g, b, a)。作者给每件商品的权重是它在训练中作为预测目标出现的次数加一。把同一两位前缀下的权重相加，得到该分支的负载。只有各分支负载的平方和下降，才接受交换。

## 贡献与局限

表 5 固定已选向量，只改变顺序。作者报告，在 Beauty 上用 TIGER 逐位生成时，五个随机种子的平均 NDCG@10 从 4.07% 升至 4.15%，相差 0.08 个百分点。换成并行预测的 RPG 时，从 2.90% 升至 3.07%。

这组对照显示排序也会影响并行模型。它不能单独证明所有收益都来自束搜索。文中只对有限长度的编码和三组离线数据做了验证，少于三个向量的商品也不会触发交换。

## 前置知识与阅读重点

先读 [Lasso](../foundations/1996-lasso.md) 和 [TIGER](2023-tiger.md)。对照图 2 与第 4.4 节，手算一次交换前后两条分支的负载。读表 5 时把上半部分的向量选择和下半部分的顺序实验分开。

## 收录理由

这项研究把商品表示和生成顺序分开比较。即使重建商品向量的误差完全相同，下一位编号的预测难度也可能改变。

## 相关主题与版本

对应 arXiv:2612.41137v1。作者为每位用户留出最后两次交互做验证和测试。[GenGR](2026-gengr.md) 按全局时间切分，即便两文都使用 MicroLens，也不宜直接按分数排名。已核对论文和作者仓库说明，未运行训练代码。
