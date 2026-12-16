---
id: neighborhood-bandits
primary_topic: recommender-systems
catalog_year: 2026
subtopic: "协同过滤与交互建模"
updated: 2026-12-16
tags: [collaborative-filtering, contextual-bandits, cold-start]
type: paper
source: https://arxiv.org/abs/2612.22584v1
status: summary
added: 2026-12-16
verified: 2026-12-16
---

# Neighborhood-Based Collaborative Filtering Bandits

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者为 Noah Daniëls、Bart Goethals。
- 按 2026 年出版的《Challenges and Algorithms for Knowledge Discovery from Data》章节归档，Springer，LNCS 第 16067 卷，第 145–160 页。[出版物 DOI](https://doi.org/10.1007/978-3-032-03028-3_9)
- 仓库保存作者于 2026 年 12 月 14 日提交至 arXiv 的录用稿。[版本页](https://arxiv.org/abs/2612.22584v1) · [仓库内 PDF，17 页](../../pdfs/recommender-systems/2026-neighborhood-bandits.pdf)
- 本次未核实到作者公开的配套代码。

## 解决的问题

推荐一首歌时，相似听众的反馈很有用。可如果把他们的每次点击和曝光都按两倍计入，算法可能误以为自己已经做过更多次试验，从而过早停止探索。怎样既能借用邻居的经验，又能保留对不确定性的合理估计？

## 主要方法

NUCB 给每位用户的历史点击和曝光赋予相同形式的权重，即 1 加上相似度乘以系数 β。常数 1 保留全局信息，新用户还找不到邻居时也能获得推荐。随后，算法把候选物品的加权曝光总数缩放回原来的总数，点击数也按相同比例缩放。每件物品的加权点击率因此保持不变，但计算探索奖励时使用的曝光量得到校正。物品有特征向量时，作者还给出线性模型 NLinUCB。

## 贡献与局限

作者用 Yahoo! 新闻的随机推荐日志做回放，并在 LastFM 和 Delicious 上模拟推荐。在带物品特征的两组模拟中，作者报告 NLinUCB 优于所比较的基线。模拟每轮提供 1 个有历史交互的物品和 24 个无交互的物品。用户也许只是从未见过某件物品，把无交互统一算作零奖励会影响比较，结果无法直接预测线上点击率。

## 前置知识与阅读重点

了解基于用户的协同过滤和置信上界（UCB）即可。读第 3 节公式（1）至（3）时，先令 β 为零，检查算法如何退回全局统计。再假设所有人的权重都变成 2，分别算一下归一化前后的点击率和探索奖励。最后对照第 4 节，区分日志中实际观测到的点击与模拟给出的奖励。

## 收录理由

这个例子把相似度加权对推荐排序和探索行为的影响分开了。读者可以直接用点击和曝光计数验证，为什么预测点击率相同的两个算法仍可能推荐不同物品。

## 相关主题与版本

仓库内文件为 arXiv:2612.22584v1 录用稿，页码与出版社排版不同。评估基线选择可参考[推荐系统复现研究](../evaluation/2026-recommender-baselines.md)。导读核对了算法和实验设置，未独立复现。
