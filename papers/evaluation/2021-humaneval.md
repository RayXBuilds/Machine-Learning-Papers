---
id: humaneval
primary_topic: evaluation
catalog_year: 2021
subtopic: "模型评审与评估预算"
updated: 2026-12-19
tags: [code-generation, functional-correctness, humaneval, pass-at-k]
type: paper
source: https://arxiv.org/abs/2107.03374v2
status: summary
added: 2026-12-19
verified: 2026-12-19
---

# Evaluating Large Language Models Trained on Code

[主题目录](README.md) · [年份导航](../../docs/years/README.md) · [首页](../../README.md)

- 作者为 Mark Chen、Jerry Tworek、Heewoo Jun 等 58 人，前五位作者共同贡献。
- 按 2021 年 7 月 7 日首次提交的 arXiv 预印本归档。仓库保存 7 月 14 日修订的 v2。[版本页](https://arxiv.org/abs/2107.03374v2) · [仓库内 PDF，35 页](../../pdfs/evaluation/2021-humaneval.pdf)
- [OpenAI 官方 HumanEval 仓库](https://github.com/openai/human-eval) 提供题集与功能正确性评测代码。

<details>
<summary>完整作者名单（按 arXiv v2 顺序）</summary>

Mark Chen、Jerry Tworek、Heewoo Jun、Qiming Yuan、Henrique Ponde de Oliveira Pinto、Jared Kaplan、Harri Edwards、Yuri Burda、Nicholas Joseph、Greg Brockman、Alex Ray、Raul Puri、Gretchen Krueger、Michael Petrov、Heidy Khlaaf、Girish Sastry、Pamela Mishkin、Brooke Chan、Scott Gray、Nick Ryder、Mikhail Pavlov、Alethea Power、Lukasz Kaiser、Mohammad Bavarian、Clemens Winter、Philippe Tillet、Felipe Petroski Such、Dave Cummings、Matthias Plappert、Fotios Chantzis、Elizabeth Barnes、Ariel Herbert-Voss、William Hebgen Guss、Alex Nichol、Alex Paino、Nikolas Tezak、Jie Tang、Igor Babuschkin、Suchir Balaji、Shantanu Jain、William Saunders、Christopher Hesse、Andrew N. Carr、Jan Leike、Josh Achiam、Vedant Misra、Evan Morikawa、Alec Radford、Matthew Knight、Miles Brundage、Mira Murati、Katie Mayer、Peter Welinder、Bob McGrew、Dario Amodei、Sam McCandlish、Ilya Sutskever、Wojciech Zaremba。

</details>

## 解决的问题

同一道编程题可以有多种正确写法。给模型多次生成机会时，怎样评估其中至少有一份程序通过全部测试的概率？

## 主要方法

作者为 HumanEval 手写了 164 道 Python 编程题，给出函数签名、说明和单元测试。模型根据提示补全函数，测试结果决定每份候选答案是否成功。论文每题生成 200 份样本，估计最多 100 次尝试时的 pass@k。

用一个小例子看公式（1）。假设某题的 5 份答案中有 2 份通过测试。从中任取 2 份共有 10 种组合，两份都失败的只有 3 种，所以这道题的 pass@2 估计为 70%。按这个方法逐题计算，再对题目取平均，就能利用所有样本，无须只看前两份答案。

## 贡献与局限

作者报告，早期 Codex 在 HumanEval 上的 pass@1 为 28.8%，pass@100 为 70.2%。后一个分数允许从 100 份候选中找到一份通过测试的程序。若用户只能拿到一份答案，还要考虑系统如何选出它。测试未覆盖的边界条件也可能让有缺陷的程序过关。

## 前置知识与阅读重点

了解组合数、独立采样与单元测试即可。先对照第 2.1 节和附录 A，算一下直接把样本通过率 2/5 代入独立重复试验公式为什么得到 64%。再看图 5，检查尝试次数改变时，表现最好的采样温度是否也发生变化。

## 收录理由

这篇论文把代码生成评测中容易混淆的两个环节分开了。一个是判定单份程序是否通过测试，另一个是估计给定次数内至少成功一次的概率。读懂这两步，才容易比较不同采样预算的榜单。

## 相关主题与版本

对应 arXiv:2107.03374v2。比较两个模型时可接着读 [pass@k 分差的置信区间](2026-pass-at-k-inference.md)，从函数补全转向真实仓库问题可读 [SWE-bench](2024-swe-bench.md)。导读核对了原文和评测仓库，未重新运行模型。
