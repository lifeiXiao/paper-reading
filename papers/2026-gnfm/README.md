# GNFM: Generalizable NeRF with View-Aware Feature Modulation for Reflective Surgical Instrument Rendering toward Robot-assisted Surgery

- 中文便称为 GNFM，针对反光手术器械的新视角合成。
- Lifei Xiao、Zhenjie Zhao，[CVM 2026 会议日程 P7](https://iccvm.org/2026/program.htm)。[会议版 PDF](https://iccvm.org/2026/files/papers/132.pdf) · [版本与获取记录](original/source.md)
- DOI 和 arXiv 编号尚未核实，按规范化标题与年份收录。
- 主题为三维视觉、新视角合成、条件调制和神经渲染。

## 为什么读这篇

读[视觉推理中的 FiLM](../2018-film-visual-reasoning/README.md)时，用户联想到 GNFM，想知道调制机制在三维视觉中解决什么问题，结果有多可信，方法本身是否值得推荐为 Spotlight。

## 当前认识

[专题导读](readings/001-2026-12-31/notes.md)对照了离散的方向分箱与连续的视角调制。实拍留出器械的整图质量有所提升。连续调制能否改善跨方向分界的高光变化，仍需针对性实验。以上为助手判断，读者进度待确认。

[复核会议版的证据](readings/001-2026-12-31/notes.md#evidence)时，进一步区分了实拍物体上的跨器械泛化、合成到实拍的迁移和机器人任务表现。

## 历次研读

| 次序 | 日期 | 关注点 | 笔记 | 问答 |
| --- | --- | --- | --- | --- |
| 001 | 2026-12-31 | 机制、跨器械泛化和方法评审 | [笔记](readings/001-2026-12-31/notes.md) | [问答](readings/001-2026-12-31/conversation.md) |

## 尚未解决

[图 1、图 3 与表 7](readings/001-2026-12-31/notes.md)能否区分方向调制的贡献和增加可学习参数的贡献？如何直接量化高光的跨视角稳定性？
