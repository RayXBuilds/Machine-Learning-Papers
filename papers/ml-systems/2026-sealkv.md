---
id: sealkv
primary_topic: ml-systems
catalog_year: 2026
subtopic: "推理与硬件效率"
updated: 2026-12-04
tags: [kv-cache, quantization, inference]
type: paper
added: 2026-12-04
verified: 2026-12-04
source: https://arxiv.org/abs/2612.02036v1
status: summary
---

# SealKV: Accurate Low-Bit KV Compression for Faster LLM Inference

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Lijie Yang、Tri Dao、Ravi Netravali、Rajarshi Saha、Muhammed Fatih Balın
- 年份与版本：按 arXiv v1 提交日 2026 年 12 月 1 日 归档，收录版本为预印本。
- 原始来源：[arXiv 版本页](https://arxiv.org/abs/2612.02036v1)
- 仓库内 PDF：[预印本 v1，29 页](../../pdfs/ml-systems/2026-sealkv.pdf)
- 官方代码：本次核对的论文与版本页中未确认作者发布的实现地址。

## 解决的问题

低比特 KV 缓存能减少显存占用，但推理时词元逐个到达。如果每来一个词元都要重新编码，或在注意力计算前把整块缓存解压写回显存，压缩省下的时间可能被抵消。SealKV 研究怎样安排编码时机，并让注意力算子直接使用压缩表示。

## 主要方法

系统等待一块词元到齐，扣除块内多个词元共享的逐通道偏移，再用格形编码量化（trellis-coded quantization）选择低比特表示。块封存后只编码一次。解码阶段把反量化并入注意力算子，在寄存器中恢复计算所需的值，避免把展开后的整块数据写回显存。

## 贡献与局限

作者在 vLLM 中集成该方法，报告在 64K 上下文设置下，2 比特配置的峰值解码吞吐量达到 BF16 基线的 3.44 倍。这里测的是特定负载下单位时间能生成多少词元。评估时还要单独看量化后的任务得分和编码成本，峰值吞吐量无法直接预测低并发请求的响应时间。

## 前置知识与阅读重点

先熟悉注意力中的 KV 缓存和量化误差。阅读消融实验时先比较移除逐通道偏移前后的任务得分，再看注意力内核和完整服务的吞吐量。前一个对照检验数值表示，后两个测量反映不同范围的运行成本。

## 收录理由

这篇工作把三个经常混在一起的问题放在同一套系统中检验：缓存占多少字节、量化是否损害输出质量、服务能否把节省的带宽转化为吞吐量。

## 相关主题与版本

本条目采用 arXiv:2612.02036v1。可与按页无损编码的 [KVSeal](2026-kvseal.md) 对读，比较两种方法在什么环节需要保留原始数值。两篇论文各自的测试数据无法构成直接性能排名，本次未复现实验。
