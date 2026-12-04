---
id: kvseal
primary_topic: ml-systems
catalog_year: 2026
subtopic: "推理与硬件效率"
updated: 2026-12-04
tags: [kv-cache, lossless-compression, inference]
type: paper
added: 2026-12-04
verified: 2026-12-04
source: https://arxiv.org/abs/2611.40469v1
status: summary
---

# KVSeal: Serving Long-Context LLMs with Losslessly Compressed KV Caches

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Hangyu Liang、Zeyu Mi
- 年份与版本：按 arXiv v1 提交日 2026 年 11 月 30 日 归档，收录版本为预印本。
- 原始来源：[arXiv 版本页](https://arxiv.org/abs/2611.40469v1)
- 仓库内 PDF：[预印本 v1，14 页](../../pdfs/ml-systems/2026-kvseal.pdf)
- 官方代码：本次核对的论文与版本页中未确认作者发布的实现地址。

## 解决的问题

语言模型生成每个新词元时都要读取先前保存的键和值（KV）。上下文越长，这次读取搬运的数据就越多。如果要求解码后每个 BF16 数值都保留原来的比特，还有哪些字节可以省下来？

## 主要方法

作者观察到许多键和值的浮点指数集中在少数取值。KVSeal 给常见指数分配短的定长编码，把超出范围的值另记在页内。每页携带还原自身所需的信息，注意力算子可以独立读取任何一页。新词元先写入普通页，系统在页填满后处理压缩；解码时可以一起读取普通页和压缩页，边读取边还原。

## 贡献与局限

作者报告常驻 KV 的压缩比约为 1.3 倍，即相同内容占用约为原来的 77%。相对原版 vLLM，端到端解码加速最高为 1.19 倍。无损保证针对缓存内的比特；实际节省多少显存、解码快多少，还取决于指数分布、适合压缩的页占比和解码开销。

## 前置知识与阅读重点

先了解 BF16 的符号、指数和尾数，再读 [PagedAttention](2023-pagedattention.md) 的分页机制。沿着一个请求追踪最后一页：只写了一半时用什么格式，填满后怎样编码，下一次注意力计算如何知道从哪里读例外值？这样可以把页的存储格式和整次推理的耗时分开理解。

## 收录理由

该文展示了怎样在保持缓存精度的条件下减少显存流量。对已有分页推理系统的读者，它补上了“页内如何编码”这一层。

## 相关主题与版本

本条目采用 arXiv:2611.40469v1。同期的 [SealKV](2026-sealkv.md) 采用低比特量化，阅读时应分别核对两文的保真目标、基线和工作负载。本文性能数据取自作者实验，未独立复现。
