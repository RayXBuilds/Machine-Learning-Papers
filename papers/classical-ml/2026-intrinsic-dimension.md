---
id: intrinsic-dimension
primary_topic: classical-ml
catalog_year: 2026
subtopic: "聚类与降维"
updated: 2026-12-24
tags: [dimensionality-reduction, intrinsic-dimension, visualization, evaluation]
type: paper
source: https://arxiv.org/abs/2612.32285v1
status: summary
added: 2026-12-24
verified: 2026-12-24
---

# An empirical analysis of what dimensionality reduction preserves as the intrinsic dimension increases

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Fuyin Lai、Jefrey Lijffijt。
- 按 2026 年 12 月 19 日提交的 [arXiv v1 预印本](https://arxiv.org/abs/2612.32285v1)归档。
- [仓库内 PDF，30 页](../../pdfs/classical-ml/2026-intrinsic-dimension.pdf) · [作者实验代码](https://github.com/Laughing1999/dr-intrinsic-dimension)

## 解决的问题

两组数据投影到平面上都像圆盘，原始形状就相似吗？作者考察内在维度的影响。比如球面上的点有三个空间坐标，沿球面移动却只有两个自由度。这里关心的是后一个数字。

## 主要方法

作者用六类合成数据，分别设置从 2 到 128 的 13 档内在维度。主实验每组取 5,000 个点，用 t-SNE、UMAP、PaCMAP 和 PCA 投影到二维。

对每个点，先检查原来的 30 个最近邻有多少仍在投影后的前 30 名，再看这些邻居的名次变动。一个点从第 30 名跌到第 31 名或第 3,000 名，在第一项里都算丢失，第二项能区分两者。全局指标则比较投影前后所有点对距离的皮尔逊相关系数。

## 贡献与局限

在这组实验里，内在维度升高时，四种方法保留的局部和全局信息都减少了。附录表 2 把六类数据的平均近邻重合率降至各方法自身二维基准值四分之一的位置做了插值估计。每组 5,000 个点时，UMAP 在内在维度约 9.0 时降到这一水平，t-SNE 约为 13.6。改用 100,000 个点后，这两个数变为 3.6 和 11.9。

这些数值依赖采样规模和参数设置。实验数据无噪声、没有分簇，各处内在维度相同，局部指标只取 30 个邻居。不能据此给真实数据划定通用的降维失效阈值。

## 前置知识与阅读重点

先熟悉近邻排序、PCA 和相关系数。看图 2 时区分近邻重合率与排名变化。再看图 4 中的仿射子空间实验。作者保留每个点到圆心的距离，随机打乱角度，发现高内在维度下 t-SNE 和 PaCMAP 仍保留大部分原有距离相关性。圆盘上从中心到边缘的排列就能解释不少相关性，点的相对方位还需要单独验证。

## 收录理由

比较两个模型的特征图时，可以先固定样本数和评估邻居数，报告各自投影前后的近邻重合率，再讨论哪张图的分组更清晰。这样能把投影损失和模型差异分开检查。

## 相关主题与版本

对应 arXiv:2612.32285v1。可先读 [t-SNE](2008-tsne.md) 和 [UMAP](2018-umap.md)。注意主实验中 UMAP 建图使用 15 个邻居，评估用 30 个。已核对原文、附录和代码说明，未独立复现。
