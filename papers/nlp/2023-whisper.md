---
id: whisper
primary_topic: nlp
catalog_year: 2023
subtopic: "序列建模与预训练"
updated: 2026-12-15
tags: [speech-recognition, weak-supervision, multilingual, speech-translation]
type: paper
source: https://proceedings.mlr.press/v202/radford23a.html
status: summary
added: 2026-12-15
verified: 2026-12-15
---

# Robust Speech Recognition via Large-Scale Weak Supervision

[主题目录](README.md) · [年份导航](../../docs/years/README.md)

- 作者为 Alec Radford、Jong Wook Kim、Tao Xu、Greg Brockman、Christine McLeavey、Ilya Sutskever。
- 论文发表于 2023 年 7 月的 ICML，收录于 PMLR 第 202 卷，第 28492–28518 页。按会议版归档。[会议书目](https://proceedings.mlr.press/v202/radford23a.html) · [仓库内 PDF，27 页](../../pdfs/nlp/2023-whisper.pdf)
- 作者提供了推理代码和模型权重。[OpenAI 官方仓库](https://github.com/openai/whisper)

## 解决的问题

一套语音识别系统在朗读录音上表现很好，换成有背景声的访谈，错误率可能大幅上升。如果能从大量已有字幕或转写的音频中学习，模型能在多大程度上直接处理新录音，减少针对每个测试集重新标注和微调的需求？

## 主要方法

作者筛选了约 68 万小时多语言、多任务的音频与文本配对数据。训练时把音频切成 30 秒片段，编码器读取声谱特征，解码器根据语言、任务和时间戳等特殊标记生成输出。给同一段非英语录音指定不同任务，模型可以转写原语言，也可以翻译成英语。

## 贡献与局限

作者报告，Whisper 在多个基准上直接测试时就能与经过专门监督训练的系统竞争。解读这些结果需要核对文本处理规则。例如，同一句话中的数字写成阿拉伯数字或英文单词，会影响词错误率。附录 D 显示，不同文本规范化规则对各模型得分的影响并不均匀。长录音还需要分窗处理，前一段的时间戳错误可能改变下一段从哪里开始。

## 前置知识与阅读重点

先了解编码器与解码器、注意力和词错误率。读数据处理部分时，记录哪些配对样本被过滤。再读附录 D，挑一个测试集比较更换规范化规则前后的错误率。这样能把音频识别错误和转写格式差异分开看。

## 收录理由

这篇论文补充了 2023–2025 年语音识别专题。与早期端到端识别方法对读时，可以沿着输入特征、输出符号和训练语料三个方面比较。[Listen, Attend and Spell 导读](2015-listen-attend-and-spell.md)

## 相关主题与版本

预印本于 2022 年 12 月 6 日首次提交，本条保存 ICML 2023 会议版。以上结果来自作者报告，未独立复现。[预印本](https://arxiv.org/abs/2212.04356) · [使用 Whisper 编码器的话轮结束检测评测](../evaluation/2026-end-of-turn-transfer.md)
