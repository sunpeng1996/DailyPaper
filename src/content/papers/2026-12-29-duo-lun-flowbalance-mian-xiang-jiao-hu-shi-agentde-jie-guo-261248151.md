---
title: 'Multi-Turn FlowBalance: Outcome-Grounded Self-Improvement for Interactive
  Agents'
title_zh: 多轮FlowBalance：面向交互式Agent的结果导向自优化方法
authors:
- Kishan Panaganti
- Zixun Huang
- Haitao Mi
- Leowei Liang
affiliations:
- Tencent Hunyuan
- University of Pennsylvania
arxiv_id: '2612.48151'
url: https://arxiv.org/abs/2612.48151
pdf_url: https://arxiv.org/pdf/2612.48151
published: '2026-12-29'
collected: '2026-12-31'
category: Agent
direction: 交互式Agent · 结果导向自训练
tags:
- Interactive Agent
- Self-Improvement
- Multi-Turn Reasoning
- Reinforcement Learning
- GRPO
one_liner: 提出两种多轮交互式Agent结果导向自训练方法，效果优于GRPO等基线且训练稳定性更强
practical_value: '- 可复用Action-only打分机制：训练时仅对Agent生成的动作Token计算损失，环境观测、用户输入等Token仅作条件输入，降低训练噪音，适合电商导购Agent、多轮会话推荐等场景的模型训练

  - 长交互序列拆分训练trick：将长多轮交互拆分为多个训练子段时，保留完整episode的最终结果标签与任务组偏移量，按动作Token占比分配损失权重，解决长序列训练内存占用高、梯度不准的问题，可直接迁移至多轮用户转化、客服Agent训练流程

  - 结果导向训练范式降本：仅用任务最终成功信号作为核心优化目标，无需中间步骤人工标注，大幅降低电商多轮转化、Agent任务完成类场景的标注成本，在基线训练崩溃的场景下仍能保持稳定收敛'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有多轮交互Agent自训练存在两个核心痛点：一是无法区分策略生成动作与环境返回观测，易引入无效更新；二是长交互序列拆分训练时丢失整轮任务最终反馈，优化目标偏离，GRPO等基线存在训练不稳定、易崩溃问题，亟需锚定最终任务结果的稳定自训练范式。

### 方法关键点
- 两类自训练范式：FlowRL仅用任务最终结果信号优化，FlowBalance额外加入训练时固定的引导信号，推理侧无额外负担
- 仅对动作Token计算策略与冻结参考模型的log概率比，观测Token仅作上下文不参与损失计算，降低训练噪音
- 长序列拆分为训练子段时，保留完整episode的最终结果与任务组偏移量，按子段动作Token占比分配损失权重，确保整轮任务优化目标一致

### 关键结果
在ALFWorld、AppWorld共8个模型-环境设置下与GRPO、OPSD、RLSD、SDPO基线对比：
- FlowRL较GRPO在ALFWorld最高提升4.69pp任务成功率，AppWorld最高提升5.91pp
- FlowBalance在OPSD训练崩溃至0%成功率的AppWorld/Qwen3.5-4B场景下，仍达到57.79%的成功率
- 动作Token平均归一化可减少约5%的状态重复访问，单成功任务交互轮次降低11.9%

多轮交互Agent优化必须锚定最终任务结果，拆分长序列训练时需保留整轮episode的目标对齐，避免局部动作优化偏离整体任务目标
