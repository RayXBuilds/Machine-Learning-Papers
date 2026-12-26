---
id: tiger
primary_topic: recommender-systems
catalog_year: 2023
subtopic: "序列与语言模型推荐"
updated: 2026-12-26
tags: [generative-retrieval, semantic-id, residual-quantization, sequential-recommendation]
type: paper
source: https://proceedings.neurips.cc/paper_files/paper/2023/hash/20dcab0f14046a5c6b02b61da9f13229-Abstract-Conference.html
status: summary
added: 2026-12-26
verified: 2026-12-26
---

# Recommender Systems with Generative Retrieval

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [学习路线](../../docs/reading-paths.md)

- 作者为 Shashank Rajput、Nikhil Mehta、Anima Singh、Raghunandan Hulikal Keshavan、Trung Vu、Lukasz Heldt、Lichan Hong、Yi Tay、Vinh Tran、Jonah Samost、Maciej Kula、Ed Chi、Maheswaran Sathiamoorthy（按会议页署名）。
- 按 [NeurIPS 2023 会议论文](https://proceedings.neurips.cc/paper_files/paper/2023/hash/20dcab0f14046a5c6b02b61da9f13229-Abstract-Conference.html)归档，DOI 为 10.52202/075280-0452。预印本初稿提交于 2023 年 5 月 8 日。
- [仓库内 PDF，17 页](../../pdfs/recommender-systems/2023-tiger.pdf)采用 2023 年 11 月 3 日更新的 [arXiv v3](https://arxiv.org/abs/2305.05065v3)。本次未核实到原作者发布的 TIGER 代码。

## 解决的问题

一双新跑鞋还没有点击记录，推荐模型怎样借用其他跑鞋的交互数据？TIGER 给每件商品编一串有含义的短码，让相似商品可以共用其中一部分。

## 主要方法

作者先把标题、描述等商品信息转换成向量，再用残差量化自编码器（RQ-VAE）把向量压成离散编号。第一层选出最接近的码本向量，下一层继续表示前一层未能解释的部分。实验中前三个编号表示商品内容，末尾再加一位，区分前三位碰巧相同的商品。

模型读入用户的历史商品编码，逐位生成下一个商品的编码。每一步用束搜索保留若干候选前缀，最后查表得到商品。这样，即使两个商品的完整编码不同，模型仍能从它们的共同前缀学习。

## 贡献与局限

表 2 比较了三种编码。在 Amazon Beauty 上，随机编号、局部敏感哈希和 RQ-VAE 的 Recall@10 分别为 0.0434、0.0533 和 0.0648。这个对照把编码选择对召回的影响单独列了出来。

生成的编号可能查不到商品。图 6 显示，在三个数据集的前十个预测中，无效编号约占 0.1% 到 1.6%。扩大搜索范围再过滤可以补足候选，也会增加解码工作量。

## 前置知识与阅读重点

先了解 [Transformer](../nlp/2017-transformer.md)、向量量化和 Recall@K。读图 3 时跟踪每次量化后还剩什么。再看图 5 的冷启动实验，作者把前三位相同的新商品纳入候选，并限制它们在返回结果中的占比。这一步会影响新商品被召回的机会。

## 收录理由

TIGER 把“下一件商品是什么”拆成几次短码预测。读懂这个过程，就能分别检查码本是否表达了相似性、搜索是否过早舍弃候选、生成结果能否映射到真实商品。

## 相关主题与版本

对应 arXiv:2305.05065v3。接着可读 [LARS-NTB](2026-lars-ntb.md) 和 [GenGR](2026-gengr.md)，分别看商品内部的码字顺序与同层码字之间的关系。已核对会议书目和预印本，未独立复现。
