---
id: safety-gymnasium
primary_topic: reinforcement-learning
catalog_year: 2023
subtopic: "安全约束"
updated: 2026-12-09
tags: [safe-rl, constrained-mdp, robotics, benchmark]
type: paper
added: 2026-12-09
verified: 2026-12-09
source: https://papers.nips.cc/paper_files/paper/2023/hash/3c557a3d6a48cc99444f85e924c66753-Abstract-Datasets_and_Benchmarks.html
status: summary
---

# Safety-Gymnasium: A Unified Safe Reinforcement Learning Benchmark

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者（按 PDF 首页署名）：Jiaming Ji、Borong Zhang、Jiayi Zhou、Xuehai Pan、Weidong Huang、Ruiyang Sun、Yiran Geng、Yifan Zhong、Juntao Dai、Yaodong Yang。会议书目页将第九位作者列为 Josef Dai。
- 年份与版本：按 NeurIPS 2023 Datasets and Benchmarks Track 正式会议版归档。DOI 为 10.52202/075280-0831。
- 原始来源：[会议书目页](https://papers.nips.cc/paper_files/paper/2023/hash/3c557a3d6a48cc99444f85e924c66753-Abstract-Datasets_and_Benchmarks.html)
- 仓库内 PDF：[会议版全文，30 页](../../pdfs/reinforcement-learning/2023-safety-gymnasium.pdf)
- 官方代码：[PKU-Alignment 的评测环境](https://github.com/PKU-Alignment/safety-gymnasium)

## 解决的问题

导航机器人可以抄近路穿过危险区域，也可以绕行。两种策略都可能到达目标，单看成功率会掩盖沿途的违规。若一个实验把进入禁区计为代价，另一个只记录是否完成任务，两者也很难直接比较。

## 主要方法

作者在仿真环境中分别记录任务奖励和违反约束产生的代价。导航任务可以更换机器人形态或观测方式，双手操作任务则可以限制手指关节的活动范围。配套的 SafePO 提供 16 种算法，便于在相同任务和代价定义下对照单智能体与多智能体方法。

## 贡献与局限

这套基准让读者同时检查策略取得多少回报、为此付出多少违规代价。编者判断，解释结果时要看代价的计数单位。例如，按时间步累计的禁区代价同时受进入次数和停留时间影响。仿真中满足给定预算，也不足以推出真实机器人在传感器失准时仍能满足约束。

## 前置知识与阅读重点

先熟悉马尔可夫决策过程、回合回报和约束预算。读第 4 节时挑一个导航任务，写下机器人能看到什么、什么行为给奖励、哪个事件触发代价。再看第 6 节的实验，区分训练期间探索造成的违规和最终策略的代价，这两个量回答不同的部署问题。

## 收录理由

维护清单关注跨平台机器人安全评测。本文补入多种机器人形态和仿真环境中的比较方法，适合与库内关于并行采样如何影响整回合代价估计的论文对读。[并行安全强化学习](2026-massively-parallel-safe-rl.md)

## 相关主题与版本

预印本标识为 arXiv:2310.12567，与本条对应同一工作。本次核对会议原文和环境仓库，未独立运行基准。[预印本](https://arxiv.org/abs/2310.12567)
