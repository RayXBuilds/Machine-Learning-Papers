---
id: crosssafe
primary_topic: applications
catalog_year: 2026
subtopic: "机器人与具身控制"
updated: 2026-12-17
tags: [robotics, cross-embodiment, safety-filter, reachability]
type: paper
source: https://arxiv.org/abs/2609.28984v2
status: summary
added: 2026-12-17
verified: 2026-12-17
---

# CrossSafe: Towards Cross-Embodiment Latent Safety Filters

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Ihab Tabbara、Yuxuan Yang、Hussein Sibai。
- 按 2026 年 9 月 24 日首发、9 月 30 日修订的 arXiv 预印本归档。[版本页](https://arxiv.org/abs/2609.28984v2) · [仓库内 PDF，13 页，v2](../../pdfs/applications/2026-crosssafe.pdf)
- [作者项目页](https://trustworthyautonomy.github.io/CrossSafe/) 提供实验视频。核查时页面标注代码待发布，未核实到训练实现。

## 解决的问题

两台机械臂沿相同的轨迹移动夹爪，较长的连杆却可能扫到障碍物。一个过滤器能否根据整条手臂的结构判断何时需要干预，并把这种判断迁移到训练时没见过的机型？

## 主要方法

CrossSafe 分别表示每根连杆的运动学特征和附近的三维场景，再用这些表示估计机器人能否避开碰撞。作者借助 Hamilton–Jacobi 可达性分析训练共享的价值函数与避险策略。过滤器根据估计的风险决定何时接管原控制器的动作。

## 贡献与局限

作者在 RoboTwin 2.0 仿真中选了五种双臂平台和五项任务，每轮用四种平台训练过滤器，在留出的一种上评测，轮换五次。表 I 中，留出平台的平均碰撞率从原控制器的 64.1% 降至 49.8%，任务成功率也从 32.2% 降至 29.4%。

分平台看，留出 Piper 时，平均碰撞率从 51.6% 升至 56.0%，五项任务中仅一项降低。作者明确指出，该方法没有形式化安全保证，仍需真机验证。

## 前置知识与阅读重点

先了解机械臂运动学、策略干预与可达性分析。读表 I 时并排看碰撞率、成功率和干预率，再去附录表 VI 查 Piper 的五项任务。判断过滤器是否有用时，要同时问它避免了多少碰撞、还能否完成操作。

## 收录理由

这篇论文提供了逐个平台留出测试的例子。读者可以用同一张明细表检查总体平均值是否掩盖了某种机型上的退步。

## 相关主题与版本

本文对应 arXiv:2609.28984v2。可与 [INSIDE](2026-inside.md) 对读，区分训练时留出整种机型和只留出某个任务与机型组合。导读核对了实验设计与结果表，未独立复现。
