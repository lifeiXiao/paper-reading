# SADL: On the Demand-Supply Geometry of Representation Collapse

- 中文便称：SADL：表征坍缩的供需几何。
- 作者 / 年份 / 发表处：Junhan Sun 等 10 位作者，2026，arXiv 预印本；本次不作同行评审已通过的认定。
- DOI：[10.48550/arXiv.2611.21596](https://doi.org/10.48550/arXiv.2611.21596)；[实际讨论版本 v2](https://arxiv.org/abs/2611.21596v2)，2026-12-17。
- 主题：人工智能、JEPA、世界模型、表征坍缩、自监督学习、机器人。
- [原文及版本说明](original/source.md)：本机已有核验的 49 页 PDF，公开再分发许可待核，未向公有仓库发布 PDF。

## 为什么读这篇

用户提出第四篇研究最近的“JEPA 事件”，询问相关论文及讨论热度的原因。助手据此选择 SADL 作为主读论文，INTACT 作为关联工作；具体选篇尚未收到用户后续确认。

## 当前认识

截至[首次导读](readings/001-2026-12-25/notes.md)，已区分 JEPA 架构家族、SADL 的训练稳定性问题和 INTACT 的动作控制问题。“彻底解决 JEPA”的社交平台宣称与两篇既有论文的具体实验结论不能等同。

PDF 第 1 页即论文首页，无独立封面；印刷页码为 1。摘要在标题、作者和单位下方，视觉上是一整段，后接第 1 节 Introduction。尚未开始摘要逐段细读；下一轮从摘要第一段开始，必要时按论证分块。

同日用户进一步追问 JEPA 已解决什么、可能解决什么。机制导读区分了图像表征学习、视频预测及带动作条件的规划；以 V-JEPA 2 为关联证据说明有限机器人任务的进展。重点是学习能用于预测与行动的表征，开放环境的可靠泛化仍是目标。该解释尚未收到用户理解反馈。

## 历次研读

| 次序 | 日期 | 关注点 | 笔记 | 问答 |
| --- | --- | --- | --- | --- |
| 001 | 2026-12-25 | 事件核查、首页定位、JEPA 机制与潜力导读 | [笔记](readings/001-2026-12-25/notes.md) | [问答](readings/001-2026-12-25/conversation.md) |

## 尚未解决

- SADL 如何界定表征的供给与需求？具体假设适用于哪些投影器与正则器？
- 防止坍缩与学习到控制所需的物理信息之间，有什么证据链？
- 论文的随机种子、任务、基线与泛化范围能支持多强的结论？
- 12 月新宣称与此前 SADL、INTACT 的技术关系尚待核实，不把它们直接视为同一项成果。

## 关联材料（未另计一篇已读论文）

- [INTACT v2](https://arxiv.org/abs/2607.26056v2)：Isomorphic Intent-to-Action Learning for Search-Free World Models，2026-12-03 修订；从目标到动作，减少部署时搜索。
- [I-JEPA](https://arxiv.org/abs/2301.08243)：Self-Supervised Learning from Images with a Joint-Embedding Predictive Architecture，2023；理解 JEPA 机制的基础背景。
- [INTACT-Zero 项目页](https://roboparty.github.io/INTACT-Zero/)：同日续问核对的新演示。约 18M 参数、纯仿真训练后直接部署真机等是项目方主张；截至本轮未独立复现，也未确认对应的新论文。与既有 SADL、INTACT 论文分开记录。
- [SADL 官方代码](https://github.com/zju3dv/SADL)、[INTACT 官方代码](https://github.com/zju3dv/INTACT-JEPA)：2026-12-25 已核实仓库及实现文件可见；本次未运行复现。
