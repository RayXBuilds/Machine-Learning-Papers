---
id: inside
primary_topic: applications
catalog_year: 2026
subtopic: "机器人与具身控制"
updated: 2026-12-17
tags: [robotics, cross-embodiment, system-identification, imitation-learning]
type: paper
source: https://arxiv.org/abs/2612.24804v1
status: summary
added: 2026-12-17
verified: 2026-12-17
---

# Identifying Embodiment Gaps as Context for Cross-Embodiment Robotic Policy Learning

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Zhaolong Shen、Chenyu Su、Xiaopeng Lin、Shijie Lian、Bin Yu、Haipeng Cao、Zishen Zhuang、Cong Huang、Kai Hu、Zhirui Zhang、Kai Chen、Quan Quan。
- 按 2026 年 12 月 15 日提交的 arXiv v1 预印本归档。[版本页](https://arxiv.org/abs/2612.24804v1) · [仓库内 PDF，27 页](../../pdfs/applications/2026-inside.pdf)
- 本次未核实到作者公开的配套代码。

## 解决的问题

同样让夹爪前移一小段，换台机械臂，执行延迟可能变了。换个相机角度，画面里的位移也会变。把多台机器的演示放在一起训练时，策略怎样区分这两类差异？

## 主要方法

INSIDE 用实测的末端运动连接指令和图像。一个分支对照指令与实际响应，学习控制器如何执行动作。另一个分支把实际运动与图像变化对应起来，学习相机如何呈现这段运动。训练时从同一配置的另一段演示中提取这两组信息，再交给共享策略生成动作。这样可以检验策略能否从别的轨迹中学到当前机器的特点。

## 贡献与局限

作者在三种双臂真机上测试装零食、收紧抽绳和叠杯。图 4(a) 中，每个任务用相同的 150 段演示训练，每个任务与平台组合测试 30 次。直接混合训练的平均成功率为 42.6%，INSIDE 为 60.7%。

图 4(b) 提出了更难的问题。训练时拿掉九种组合中的三种，每台机器仍做过另外两项任务。留出组合上，两种方法的平均成功率分别为 12.2% 和 22.2%。这里仍能从目标机器的其他任务取得记录，不能据此推断完全陌生的机器也能直接使用该策略。

## 前置知识与阅读重点

了解模仿学习、末端位姿和系统辨识。先沿图 2 找出两条分支共用的测量量，再读上下文替换实验。比较“同配置换任务”和“同任务换配置”，看哪种替换对成功率影响更大。

## 收录理由

把图 4 的两组实验放在一起读，能分清多台机器人共享演示带来的收益，以及把已学技能转到新任务与平台组合的难度。

## 相关主题与版本

本文对应 arXiv:2612.24804v1。可先读 [OpenVLA](2024-openvla.md) 了解多机器人演示训练，再读 [CrossSafe](2026-crosssafe.md) 看换平台后的碰撞风险。导读核对了方法与实验，未独立复现。
