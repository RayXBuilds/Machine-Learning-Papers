---
id: robomite
primary_topic: applications
catalog_year: 2026
subtopic: "机器人与具身控制"
updated: 2026-12-03
tags: [robot-manipulation, evaluation, memory]
type: paper
added: 2026-12-03
verified: 2026-12-03
source: https://arxiv.org/abs/2611.37041v1
status: summary
---

# RoboMite: Benchmarking Agentic Robots in Multi-Turn Manipulation with Cross-Task Dependencies

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者：Shilin Ma、Mu Lin、Chubin Zhang、Deyi Zhu、Geyi Fan、Jingqi Tian、Changyuan Wang、Xulong Bai、Xuantang Xiong、Yansong Tang
- 年份与版本：按 arXiv v1 提交日 2026 年 11 月 27 日归档，收录版本为预印本。
- 原始来源：[arXiv 版本页](https://arxiv.org/abs/2611.37041v1)
- 仓库内 PDF：[预印本 v1，11 页](../../pdfs/applications/2026-robomite.pdf)
- 官方代码：在论文和版本页中未核实到作者发布的代码地址。

## 解决的问题

设机器人第一轮整理抽屉时看见一把勺子，第二轮抽屉已关上，用户才让它取勺子。即使机器人每次都能完成抓取，单独测试抓取也看不出它是否记得该打开哪个抽屉。RoboMite 把这种跨轮依赖写进任务，使先前的观察或动作成为后续决策所需的线索。

## 主要方法

作者构造了 17 组多轮任务，分别考查四种依赖：追踪自己先前改变的物体状态、回忆当时偶然看到的信息、综合多条证据，以及从多轮交互中归纳偏好。作者利用语言模型生成任务程序，在仿真中执行和修正，再经轨迹回放与人工审核得到 1,700 条示范。评估时既可比较历史信息的保存方式，也可更换执行动作的工具。

## 贡献与局限

在作者报告的对照实验中，用结构化记录保存交互历史，比只保存关键帧的基线提高了 4.9 个百分点的整段任务成功率。这个指标也受物体定位和动作执行影响：若机器人找对了抽屉却抓取失败，整段任务仍会失败。编者建议结合分轮结果和执行工具的对照来解释差异。本文的多轮操作实验也不足以推断机器人在其他平台上的安全性。

## 前置知识与阅读重点

先了解视觉—语言—动作模型如何将指令和图像变成控制动作，可参阅 [OpenVLA](2024-openvla.md)。阅读每类任务时，标出线索首次出现的轮次、需要使用它的轮次，以及后者的相机画面还能否提供答案。这样可以判断一个成功案例究竟给跨轮记忆提供了多少证据。

## 收录理由

机器人操作导读通常关注动作能否执行。RoboMite 增加了一个可单独检查的问题：当前动作相同，但过去观察不同时，机器人是否会作出不同的下一步选择？这为比较记忆、感知和控制造成的失败提供了共同的任务背景。

## 相关主题与版本

arXiv:2611.37041v1，关联机器人操作、智能体记忆与序列评估。上述数据规模和结果来自作者报告，本次未复现实验。
