# FiLM: Visual Reasoning with a General Conditioning Layer

- 中文便称：FiLM 与视觉推理
- 作者 / 年份 / 发表处：Ethan Perez、Florian Strub、Harm de Vries、Vincent Dumoulin、Aaron Courville，2018，AAAI 32(1)，3942–3951
- DOI / arXiv：[10.1609/aaai.v32i1.11671](https://doi.org/10.1609/aaai.v32i1.11671) · [1709.07871](https://arxiv.org/abs/1709.07871)
- 主题标签：视觉推理、视觉问答、条件调制
- 正式来源：[AAAI 论文页](https://aaai.org/papers/11671-film-visual-reasoning-with-a-general-conditioning-layer/)
- [原文及版本说明](original/source.md)

## 为什么读这篇

用户选读 FiLM 并询问篇次。按首次选读顺序，这是项目第六篇。

## 当前认识

已读摘要与第 1 节引言。作者提出让问题决定图像特征各通道的缩放和偏移。图 1(a) 展示了一个需要筛选和计数的例子。

## 阅读计划

按[每天一小时的读法](../../README.md#每天一小时)试行。作者用什么证据说明，按问题调节视觉特征能支持多步视觉推理？哪些现象还可能有别的解释？

下表按 AAAI 会议版的正文顺序列出预定范围。第一次先用图 1 找回引言的问题，接着从 PDF 第 2 页左栏的 Method 读到第 3 页左栏 Related Work 标题前。前两次结束后，根据实际用时和复述时遇到的困难调整后续分量。

| 次序 | 连续范围 | PDF 页／印刷页 | 当天要弄清的问题 |
| --- | --- | --- | --- |
| 1 | 第 2 节 Method | [2–3](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=2)／3943–3944 | 同一张图换一个问题，哪些量会变？沿图 2、公式 (1)(2) 和图 3 追到答案。 |
| 2 | 第 3 节 Related Work 至 4.1 结束 | [3–5](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=3)／3944–3946 | 摘要说错误率减半。根据表 1 的脚注，应该选哪两行比较，理由是什么？ |
| 3 | 4.2 模型学到了什么 | [5–6](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=5)／3946–3947 | 图 4–6 直接显示了什么？从这些现象推断模型如何推理，还差哪一步？ |
| 4 | 4.3 消融实验 | [6–7](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=6)／3947–3948 | 图 7 和表 2–3 都在改动模型。训练时固定参数、测试时干预参数，分别能回答什么问题？ |
| 5 | 4.4 人类提问与 4.5 组合泛化 | [7–9](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=7)／3948–3950 | 对照表 4 和图 8–10，哪些能力在接触新数据之前就能观察到？哪些需要微调？ |
| 6 | 第 5 节 Conclusion 和全篇回看 | [9](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=9)／3950 | 先独立讲出结论与依据，再逐条对照结论和引言的主张。哪一条最有把握？哪一条还需要新对照？ |

## 历次研读

| 次序 | 日期 | 关注点 | 笔记 | 问答 |
| --- | --- | --- | --- | --- |
| 001 | 2026-12-29 | 摘要导读与图 1(a) | [笔记](readings/001-2026-12-29/notes.md) | [问答](readings/001-2026-12-29/conversation.md) |
| 002 | 2026-12-30 | 摘要与第 1 节引言 | [笔记](readings/002-2026-12-30/notes.md) | [问答](readings/002-2026-12-30/conversation.md) |

## 尚未解决

作者怎样验证模型能完成多步推理？[下次读第 2 节 Method](readings/002-2026-12-30/notes.md)。
