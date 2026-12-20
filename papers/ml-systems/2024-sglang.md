---
id: sglang
primary_topic: ml-systems
catalog_year: 2024
subtopic: "推理与硬件效率"
updated: 2026-12-20
tags: [llm-serving, radix-attention, prefix-caching, structured-decoding]
type: paper
source: https://proceedings.neurips.cc/paper_files/paper/2024/hash/724be4472168f31ba1c9ac630f15dec8-Abstract-Conference.html
status: summary
added: 2026-12-20
verified: 2026-12-20
---

# SGLang: Efficient Execution of Structured Language Model Programs

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Lianmin Zheng、Liangsheng Yin、Zhiqiang Xie、Chuyue Sun、Jeff Huang、Cody Hao Yu、Shiyi Cao、Christos Kozyrakis、Ion Stoica、Joseph E. Gonzalez、Clark Barrett、Ying Sheng。
- 按 NeurIPS 2024 主会论文归档，收录于第 37 卷。[会议页](https://proceedings.neurips.cc/paper_files/paper/2024/hash/724be4472168f31ba1c9ac630f15dec8-Abstract-Conference.html) · [DOI](https://doi.org/10.52202/079017-2000) · [仓库内 PDF，会议版 27 页](../../pdfs/ml-systems/2024-sglang.pdf)
- [SGLang 官方代码](https://github.com/sgl-project/sglang)。仓库持续更新，文中讨论的是论文发表时的设计。

## 解决的问题

给同一段材料生成三种答案，再让模型分别点评，每次调用都可能重新处理相同的输入。推理系统怎样识别这些重复内容，让后续请求直接利用已经算出的结果？

## 主要方法

SGLang 的前端让程序显式表达分支和并行生成。运行时的 RadixAttention 用基数树把相同的词元前缀映射到注意力的键值缓存（KV 缓存）。当请求从共同前缀处分叉时，主干只需保留一份。空间紧张时，系统优先淘汰近期最少使用且没有被运行中请求引用的叶子，让其他分支继续使用主干。

调度器优先处理能匹配更长前缀的请求。对于输出格式受约束的任务，系统还会压缩有限状态机，减少生成确定性片段所需的解码步骤。

## 贡献与局限

作者在图 8 中分别改变缓存命中率、树结构和调度方式，展示它们对吞吐量与延迟的影响。定理 3.1 讨论的是已知整批请求、缓存至少容纳最长请求的离线情形。线上请求不断到达，贪心调度可能让前缀匹配较短的请求久等。论文报告的最高 6.4 倍吞吐提升来自整个系统在特定任务上的比较，无法全部归给前缀复用。

## 前置知识与阅读重点

先读 [PagedAttention](2023-pagedattention.md)，了解 KV 缓存如何分块存放。沿图 3 追踪请求分叉、归还引用和叶子淘汰，再读图 8(c) 中关闭前端提示与改用先来先服务的两组对照。注意这里的命中率按复用的输入词元占比计算。

## 收录理由

这篇论文把应用程序的分支结构和推理引擎的调度联系起来。用同一个多轮任务就能说明，缓存能存多少、哪些计算可以复用、下一个请求选谁是三个不同的问题。

## 相关主题与版本

[预印本](https://arxiv.org/abs/2312.07104v2) 首发于 2023 年 12 月 12 日，v2 更新于 2024 年 6 月 6 日。这里保存会议版。可接着读[前缀缓存抖动研究](2026-prefix-cache-thrashing.md)，考察突发流量下的恢复条件。导读核对了原文和项目仓库，未复现性能实验。
