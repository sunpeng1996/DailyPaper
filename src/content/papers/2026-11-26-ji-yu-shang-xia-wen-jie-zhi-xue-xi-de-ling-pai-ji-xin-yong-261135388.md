---
title: Token-Level Credit Assignment via In-Context Value Learning
title_zh: 基于上下文价值学习的令牌级信用分配
authors:
- Rohin Manvi
- Joey Hong
- Kevin Frans
- Sergey Levine
affiliations:
- UC Berkeley
arxiv_id: '2611.35388'
url: https://arxiv.org/abs/2611.35388
pdf_url: https://arxiv.org/pdf/2611.35388
published: '2026-11-26'
collected: '2026-11-30'
category: Training
direction: LLM RL微调 · token级信用分配
tags:
- ReinforcementLearning
- CreditAssignment
- ValueLearning
- InContextLearning
- RLHF
one_liner: 通过给训练阶段值函数输入上下文反事实轨迹实现准确token级信用分配，提升LLM RL微调样本效率
practical_value: '- 做LLM驱动的Agent推理路径优化、推荐理由生成等序列生成任务的RL微调时，可以复用ICVL框架：值函数仅在训练时引入反事实轨迹特权信息，不影响推理性能

  - 电商场景下的个性化文案生成、搜索query改写的RL对齐任务，可直接用ICVL实现token级细粒度信用分配，相比GRPO等轨迹级方法降低样本需求50%以上

  - 现有PPO流水线改造代价低：仅替换值函数为ICVL训练的版本，即可直接使用λ=0的激进更新策略，大幅提升小样本下的微调效果'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
当前LLM的RL微调（如RLHF、推理能力对齐）在长序列任务中受稀疏最终奖励限制，信用分配能力差，传统值函数预测噪声大效果差，导致训练不稳定、样本效率低，无法实现token级细粒度优化，限制了小样本快速适配的效果。

### 方法关键点
- 提出In-Context Value Learning（ICVL）框架：利用训练-推理的信息不对称性，仅在训练阶段给值函数输入同prompt下的多个反事实生成轨迹及其奖励，不泄露当前轨迹的未来信息，避免分布偏移
- 值函数训练目标：对同prompt的g条轨迹，每条轨迹的token级值预测仅依赖剩余g-1条轨迹的上下文信息，训练时复用LLM的上下文学习能力做语义匹配插值，无需额外新增预测头
- 适配通用策略优化算法：ICVL产出的token级值可直接接入PPO等现有RL框架，当值函数足够准确时可使用λ=0的GAE估计，完全基于值的时序差做更新，无需依赖蒙特卡洛回报

### 关键实验
基于Qwen3-1.7B base模型，在数学推理数据集（AIME 2025、AMC 2023、Math 500、GSM8K）上做快速适配实验，仅用1024条在线样本，对比RFT、DPO、GRPO等基线：ICVL+PPO（λ=0）在AIME 2025上准确率达29.27%，比GRPO提升54%；在AMC 2023上准确率70.31%，比GRPO提升21%；token级值预测误差比传统无上下文方法降低50%以上。

### 核心结论
利用训练阶段和推理阶段的信息不对称性，给仅训练时使用的模块引入特权信息，是低代价提升训练效率的有效路径。
