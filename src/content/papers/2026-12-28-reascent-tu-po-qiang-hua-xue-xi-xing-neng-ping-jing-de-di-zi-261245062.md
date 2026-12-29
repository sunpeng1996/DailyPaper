---
title: 'ReAscent: Recursive Self-Improvement Beyond Reinforcement Learning Plateaus'
title_zh: ReAscent：突破强化学习性能瓶颈的递归自改进方法
authors:
- Guanyu Wang
- Xu Chu
affiliations:
- Peking University
arxiv_id: '2612.45062'
url: https://arxiv.org/abs/2612.45062
pdf_url: https://arxiv.org/pdf/2612.45062
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: LLM训练 · 递归自改进
tags:
- RSI
- OPD
- GRPO
- RLHF
- Catastrophic Forgetting
one_liner: 交替on-policy蒸馏与GRPO训练，无需额外数据即可突破LLM RL训练的性能瓶颈
practical_value: '- 电商/广告场景下LLM生成文案、排序策略的RL精调遇到性能瓶颈时，可采用「OPD蒸馏回原始基座→再RL训练」的流程，避免遗忘抵消增益，无需新增标注数据即可持续涨点

  - 自研导购、客服类Agent的自迭代优化时，可复用该框架，仅靠验证器反馈即可完成多轮自进化，无需额外引入人类标注或外部强教师信号

  - RL训练阶段可新增监控acquisition rate、forgetting rate两个指标，当两者差值接近0时即可判定进入瓶颈，此时启动蒸馏重置的收益远高于继续RL训练'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
当前基于RL的LLM递归自改进（RSI）方法普遍存在跨任务梯度干扰问题：训练后期模型遗忘率超过新能力获取率，性能进入瓶颈甚至下降，现有方案仅关注新能力获取，忽略遗忘的负面影响，无法实现持续迭代增益。

### 方法关键点
- 先将原始基座做GRPO训练到收敛得到初始教师，每轮迭代从原始基座重新初始化学生模型
- 学生通过On-Policy Distillation（OPD）继承上一代教师的全部策略，同时重置优化状态，降低后续RL的梯度干扰
- 蒸馏完成后学生独立做GRPO训练探索新策略，取本轮最优checkpoint作为下一代教师，全程固定模型大小、训练集、验证规则，无需额外数据

### 关键结果
在数学推理、代码生成、问答共6个数据集上，ReAscent比单轮GRPO基线平均提升3.2个百分点，其中MedXpertQA涨4.79个点、TACO代码数据集涨4.27个点，性能优于Satori、RLoop、RISE等现有RSI方法，可连续迭代多轮持续涨点。

### 核心结论
RL训练到性能瓶颈时，硬训只会导致遗忘超过收益，用OPD将已有策略蒸馏回原始基座重置优化状态，可重新获得正向学习增益。
