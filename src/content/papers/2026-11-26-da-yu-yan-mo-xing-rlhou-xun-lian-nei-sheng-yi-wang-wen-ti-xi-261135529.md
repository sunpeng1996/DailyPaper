---
title: Endogenous Forgetting in RL Post-Training
title_zh: 大语言模型RL后训练内生遗忘问题分析与成功轨迹回放缓解方案
authors:
- Jingyan Shen
- Stephanie Milani
- Akshay Krishnamurthy
- Jordan T. Ash
affiliations:
- New York University
- Microsoft Research NYC
arxiv_id: '2611.35529'
url: https://arxiv.org/abs/2611.35529
pdf_url: https://arxiv.org/pdf/2611.35529
published: '2026-11-26'
collected: '2026-11-30'
category: Training
direction: LLM RL后训练 · 遗忘缓解
tags:
- RL Post-training
- Endogenous Forgetting
- Experience Replay
- GRPO
- LLM Reasoning
one_liner: 揭示LLM RL后训练内生遗忘现象，提出成功轨迹回放方法缓解遗忘并提升训练效率
practical_value: '- 做电商导购/推荐Agent的RL对齐时，可直接复用成功轨迹回放trick：在GRPO等on-policy RL训练中加入历史成功交互轨迹的SFT损失，λ取0.1即可，既降低已习得技能的遗忘，还能支持更大学习率加速训练收敛

  - 做生成式推荐/Query推荐的RL优化时，可复用`attained gain`和`unrecovered loss`指标，拆分模型的真实学习增益与遗忘损失，避免仅看Top1准确率导致的长尾候选/Query的覆盖度下降

  - 多技能Agent训练（如同时支持推荐、答疑、售后的电商客服Agent）可复用回放采样策略：对低通过率的长尾query/技能优先回放，搭配冷却机制避免采样冗余，有效降低小众技能的遗忘概率'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
RL是LLM后训练提升推理能力的核心方案，但现有on-policy RL（如GRPO）存在训练不稳定、已习得能力遗忘、大k pass@k覆盖度下降等问题。传统灾难性遗忘由外生任务序列导致，而RL场景下即使固定训练数据集，也会因为策略演化导致有效训练分布偏移，产生更隐蔽的内生遗忘，这一问题此前未被系统研究与量化。
### 方法关键点
- 提出`attained gain`（累计习得能力增益）和`unrecovered loss`（未恢复遗忘损失）两个指标，拆分pass@1净增益，实现遗忘的可量化追踪
- 在标准RL目标之外加入成功轨迹回放损失：将历史正确生成样本存入回放池，训练时额外计算这些样本的SFT损失，权重λ控制回放强度
- 回放采样采用低通过率prompt优先级+冷却机制，优先回放易遗忘的低熟练度样本，同时避免重复采样冗余
### 关键结果
在逻辑推理、数学、编程3类任务、5种模型上对比标准GRPO基线：
1. 7个场景下`unrecovered loss`显著降低，最大降幅13pp
2. pass@1最高提升26.8pp（Cryptarithm任务），所有场景pass@64均优于基线，最大提升15.1pp
3. 支持2~10倍更大学习率，KK任务上训练速度提升1.7~3.2倍
### 核心结论
RL后训练的净收益等于新习得能力减去遗忘的旧能力，仅优化pass@1会掩盖能力覆盖度下降的问题，保留已习得能力是长期训练持续收益的核心前提
