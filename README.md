# Machine-Learning-Papers

**简体中文** | [English](README.en.md)

**按主题整理的机器学习论文、中文导读与历史资料库。**

[年份导航](docs/years/README.md) · [学习路线](docs/reading-paths.md) · [主题目录](papers/README.md) · [按年份查历史补录](docs/backfill/README.md) · [经典阅读路线](docs/classics.md) · [每日收录](docs/daily/README.md) · [历史 PDF](library/README.md) · [收录规范](CONTRIBUTING.md)

编排方式：按主题内子方向查找，按全库年份回看发展，按学习路线选读。文章主文件和历史资料路径保持稳定。[本次编排说明](docs/organization.md)。

## 从哪里开始

- 找某个方向的文章：进入下方主题目录，每篇导读有独立文件。
- 系统学习：使用[经典阅读路线](docs/classics.md)，按前置知识逐步阅读。
- 看最近新增：使用[每日收录记录](docs/daily/README.md)，记录链接到主题文章。
- 查找旧文件：使用[旧路径对照表](docs/migration.md)或[2018 年历史索引](docs/legacy-index.md)。

## 主题导航

| 主题 | 内容范围 | 导读 | 历史 PDF |
| --- | --- | ---: | ---: |
| [数学、学习理论与概率模型](papers/foundations/README.md) | 学习理论、优化、概率推断、图模型 | 11 | 9 |
| [传统机器学习](papers/classical-ml/README.md) | 分类、回归、集成、聚类、特征选择、主动/在线/迁移学习 | 13 | 34 |
| [深度学习与表征学习](papers/deep-learning/README.md) | 网络训练、初始化、优化、自监督表征与高效结构 | 15 | 3 |
| [计算机视觉](papers/computer-vision/README.md) | 图像分类、检测、跟踪、人体运动、视觉编码器 | 13 | 7 |
| [自然语言处理与大语言模型](papers/nlp/README.md) | 文本、序列、语言模型、检索增强、适配与对齐 | 16 | 15 |
| [生成模型](papers/generative-models/README.md) | 能量模型、VAE、GAN、自回归、扩散、流与世界模型 | 15 | 0 |
| [多模态学习](papers/multimodal/README.md) | 图文对齐、图像描述与跨模态表示 | 6 | 0 |
| [强化学习与决策](papers/reinforcement-learning/README.md) | 策略/价值学习、Bandit、规划 | 14 | 6 |
| [图学习与网络分析](papers/graph-learning/README.md) | 图神经网络、社区发现、链接挖掘 | 8 | 9 |
| [推荐系统](papers/recommender-systems/README.md) | 协同过滤、矩阵分解、ALS、神经推荐 | 10 | 6 |
| [机器学习系统](papers/ml-systems/README.md) | 分布式数据处理、编译、高效训练、推理加速与环境接口 | 15 | 10 |
| [数据挖掘与数据管理](papers/data-mining/README.md) | 异常检测、时序、流数据、模式挖掘与数据管理 | 8 | 25 |
| [领域应用](papers/applications/README.md) | 机器人、生物信息、金融、可持续发展、业务应用 | 8 | 20 |
| [评估与实验方法](papers/evaluation/README.md) | 实验设计、A/B 测试、验证与指标 | 27 | 3 |

截至 2026-12-23：179 篇独立导读、147 份历史 PDF。PDF 包含译文与技术资料，不代表 147 篇独立论文。后续收录同步维护目录和数量。

<!-- pdf-count -->导读配套 PDF：新增文件区 179 份，复用历史文件 0 篇，尚无本地 PDF 的条目 0 篇。[逐篇查看](docs/pdf-index.md)。

## 存放方式

```text
papers/<主题>/<年份>-<英文短名>.md       每篇论文或文章的唯一导读
pdfs/<主题>/<年份>-<英文短名>.pdf       中文导读对应的原文 PDF
library/<主题>/<子主题>/*.pdf           迁移后的历史资料
docs/classics.md                      经典阅读路线（保留原锚点）
docs/daily/YYYY/MM/YYYY-MM-DD.md       每日新增/修订链接
docs/migration.md                     旧文件路径对照
```

每篇文章只存一个主文件；跨主题使用标签或索引链接。日期记录只保留新增摘要和文章入口，完整导读按主题存放。主题名称、归类边界及模板见[收录规范](CONTRIBUTING.md)。

<a id="historical-library"></a>

## 本次目录整理 · 2026-10-26

原来根目录的 36 个分类统一到 14 个主题入口。ALS 并入推荐系统，Ray 等框架资料并入机器学习系统，概率与图模型资料集中到基础理论，策略迭代归入强化学习。147 份历史 PDF 内容不变，26 篇导读拆为独立文件。

旧路径发生变更，完整对照及历史版本入口见[迁移说明](docs/migration.md)。历史索引作为原始资料保留；它不代表已核实的现代书目。

<a id="maintenance"></a>

## 持续维护

四批历史补录已完成，共新增 72 篇导读。各年份篇数与未覆盖的问题见[分年总览](docs/backfill/README.md)。12 月 23 日收录两篇关于重复使用网络模块的论文。Looped ConvNeXt 比较循环卷积与视觉 Transformer，另一篇研究循环深度与验证集选模如何影响回归误差。[当日导读与 PDF](docs/daily/2026/12/2026-12-23.md)

每天北京时间 11:00 由 Codex 自动任务检索、核实并精选最多 5 篇机器学习论文或技术文章。新增内容按主题存放，并登记到[每日收录](docs/daily/README.md)。没有合格新增时不生成空记录。此计划由 Codex 任务执行，仓库本身未配置 GitHub Actions 定时器。

已补齐 SVM、EM 与 Boosting 原始论文导读；后续扩展模型评估、数据泄漏、概率校准与可解释性专题，并逐项核对历史书目与译文来源。导读不等于全文翻译、实验复现或已读记录。

## 资料归属

论文与译文权利归各自权利人。中文导读附原始来源和已核验的仓库内 PDF；无可用文件时在 PDF 对照表注明原因。本库整理不构成对第三方材料的重新授权。欢迎通过 [Issues](https://github.com/RayXBuilds/Machine-Learning-Papers/issues) 推荐文章或纠正信息，并附原始来源。
