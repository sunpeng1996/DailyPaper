---
title: 'Overthinking Contagion Collapse: Finite-Budget Thinking-Mode Distillation
  Failure and Zero-Teacher RL Recovery'
title_zh: 有限预算下思考模式蒸馏的过度思考传染崩溃与零教师RL修复
authors:
- Yuanshuo Wang
- Xiaolei Hou
affiliations:
- University of Science and Technology of China
arxiv_id: '2612.49677'
url: https://arxiv.org/abs/2612.49677
pdf_url: https://arxiv.org/pdf/2612.49677
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: 大语言模型 · 思考模式蒸馏优化
tags:
- On-Policy Distillation
- Reinforcement Learning
- Reasoning Model
- Model Compression
- GRPO
one_liner: 诊断大参数思考模型蒸馏到小模型的过度思考传染问题，提出零教师RL方案修复性能
practical_value: '- 做小参数导购/推荐Agent蒸馏时，避免直接用冗余大模型的全思考链蒸馏，优先蒸馏答案区内容，可降低18-22pp的性能损失，避免推理时token浪费

  - 有限token预算的生成式推荐/Agent回复场景，可复用文中长度感知GRPO奖励设计，无教师无标注下提升小模型输出完成率15-24pp

  - 低算力端侧推荐/导购Agent部署时，可直接加FORCED-</think>钩子，无需训练即可提升7.8-10.2pp的有效输出准确率

  - 多轮对话Agent输出管控场景，可参考文中hazard生存分析方法，诊断模型输出不截断的核心原因，定向优化奖励函数'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前业界普遍采用大参数思考模型的On-Policy Distillation（OPD）压缩得到小参数推理模型，适配有限token预算的端侧/低算力场景，但落地中发现小模型常出现思考链无法正常截断的过度思考问题，导致输出无效、性能骤降，现有优化手段均无法解决，亟需明确根因并给出落地方案。

### 方法关键点
- 因果审计定位根因：通过控制变量排除训练时长、LR/KL衰减、损失函数选择、强制截断等10+种潜在因素，定位过度思考核心是教师模型思考链冗余传染给学生，导致关闭</think>的 hazard 下降3.97-4.63倍
- 零教师长度感知RL方案：提出Budget-GRPO，奖励函数同时覆盖输出正确性、思考链长度、是否正常关闭三个维度，无需教师模型参与训练
- 无标注适配：SelfSup-Budget-GRPO用同批次闭环输出的多数投票结果替代标注，完全不需要外部标签或教师模型

### 关键结果
- 实验覆盖GSM8K、MATH-500、IFEval等6个基准，在Qwen3 0.6B/1.7B/4B三个尺度上验证
- 基准OPD蒸馏4B→0.6B时MATH-500@2048下降18-22pp，未闭环率从55%升至77.2%-81.2%
- Budget-GRPO在0.6B上MATH@2048提升15.8pp，1.7B上提升23.9pp，无标注SelfSup版本性能和有标注版几乎一致（49.0% vs 49.2%）

**最值得记住的一句话**：有限预算下小模型思考模式蒸馏时，纯零教师长度感知RL的效果远好于冗余大模型的全思考链蒸馏。
