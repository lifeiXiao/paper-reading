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

[重读引言与图 4](readings/003-2026-12-30/notes.md)时，我们追问设计者是否必须预先写入推理步骤。图 4 上排中，问题的方向词变化，送入分类器的视觉特征最大值的来源位置也随之变化。单看这对题，还难以区分模型是否用蓝球作参照。

[12 月 31 日补记](readings/003-2026-12-30/notes.md#vqa)追问视觉问答进展。标准 CLEVR 的最好成绩已接近满分。固定问题、改变关键视觉证据的配对测试，进一步检验答案能否随画面可靠地改变。

## 阅读计划

按[每天一小时的读法](../../README.md#每天一小时)围绕一个疑问展开。作者用什么证据说明，按问题调节视觉特征能支持多步推理？结合当时的疑问选择原文入口，下表供查找依据。

| 想判断的事 | 为什么看这里 | 会议版 PDF 页／印刷页 |
| --- | --- | --- |
| 问题如何影响图像处理？ | 把引言里的设想与图 2、图 3 和公式 (1)(2) 对起来，跟踪一张图换了问题后哪些量会变。 | [1–3](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=1)／3942–3944 |
| 「错误率减半」跟谁比？ | 结合相关工作、表 1 的脚注和 4.1 的比较条件，检查几个模型在训练中分别获得了哪些信息。 | [3–5](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=3)／3944–3946 |
| 什么证据能支持对模型行为的解释？ | 4.2 的图 4–6 展示模型内部的现象。对照 4.3 的图 7 与表 2–3，看改变一个条件后，结果能否区分不同解释。 | [5–7](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=5)／3946–3948 |
| 结论可以推广到哪里？ | 把 4.4、4.5 的表 4 和图 8–10 与结论对照，分清换提问方式、换属性组合和微调各自带来的影响。 | [7–9](https://ojs.aaai.org/index.php/AAAI/article/download/11671/11530#page=7)／3948–3950 |

## 历次研读

| 次序 | 日期 | 关注点 | 笔记 | 问答 |
| --- | --- | --- | --- | --- |
| 001 | 2026-12-29 | 摘要导读与图 1(a) | [笔记](readings/001-2026-12-29/notes.md) | [问答](readings/001-2026-12-29/conversation.md) |
| 002 | 2026-12-30 | 摘要与第 1 节引言 | [笔记](readings/002-2026-12-30/notes.md) | [问答](readings/002-2026-12-30/conversation.md) |
| 003 | 2026-12-30 | 视觉推理是否需要专门的结构？引言与图 4 | [笔记](readings/003-2026-12-30/notes.md) | [问答](readings/003-2026-12-30/conversation.md) |

## 尚未解决

怎样设计一个对照，让使用蓝球作参照与只看红色物体的策略给出不同答案？
