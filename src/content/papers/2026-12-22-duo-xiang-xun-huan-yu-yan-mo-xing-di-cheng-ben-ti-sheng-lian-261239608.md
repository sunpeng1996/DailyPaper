---
title: Polyphase Looped Language Models
title_zh: 多相循环语言模型：低成本提升LLM训练与推理效率
authors:
- Zekun Wang
- Shijie Geng
- Huiyuan Chen
- Chuanneng Sun
- Zekai Wang
- Yingqiang Ge
affiliations:
- Georgia Institute of Technology
- Rutgers University
- Case Western Reserve University
- Massachusetts Institute of Technology
arxiv_id: '2612.39608'
url: https://arxiv.org/abs/2612.39608
pdf_url: https://arxiv.org/pdf/2612.39608
published: '2026-12-22'
collected: '2026-12-26'
category: LLM
direction: LLM架构优化 · 循环模型改进
tags:
- Looped LM
- Latent State Estimation
- Sinusoidal Embedding
- Reasoning Optimization
- Efficient LLM Training
one_liner: 在循环语言模型基础上用相位正弦嵌入构造隐状态邻域，单次前向生成K个状态平均预测，效果优于同参Parcae
practical_value: '- 做RAG/Agent推理优化时，可借鉴相位正弦嵌入思路，单前向传播生成多个隐状态做结果集成，无需多次前向，在几乎不增加延迟的前提下提升输出稳定性

  - 训练电商垂直领域小参数LLM（如文案生成、用户意图理解模型）时，可复用多相循环架构，无需额外稳定训练技巧，仅用82%~93%的训练token就能达到同参基线效果，降低训练成本

  - 实时性要求高的场景（如推荐系统Query理解、广告文案实时生成），可借鉴多相模型K状态并行计算设计，推理延迟比传统循环模型低23%~27%'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
传统循环语言模型通过迭代更新隐状态提升推理能力，但最终收敛到单点隐状态，无法建模人类认知中的隐状态分布特性；直接采样多个隐状态需要多次运行循环，计算成本过高，同时传统循环模型训练需要复杂的稳定技术，落地门槛高。

### 方法关键点
- 循环跑完R轮得到隐状态h(R)后，用相位的正弦嵌入构造偏移量d(φ)，将h(R)偏移后再跑1轮循环得到对应相位的隐状态，参数化h(R)的邻域分布
- 取K个均匀间隔的相位，单次前向并行计算K个隐状态，将K个状态的下一词分布平均作为最终预测
- 训练直接优化平均分布的负对数似然，无需随机采样轮数、截断反向传播等传统循环模型的稳定训练技巧

### 关键实验
在140M~1.3B参数范围，对比同参同训练token的Parcae基线，验证损失低0.037~0.058，LAMBADA准确率高4.2~4.4个点，CORE得分高1.1~2.7个点，仅需82%~93%的训练token就能达到Parcae的最终损失，推理延迟低23%~27%；预训练后直接在ARC、HellaSwag等推理任务上全面领先，数学微调后GSM8K准确率在1.3B参数时达42.8%，比Parcae高3.4个点。

### 最值得记住的一句话
通过单前向并行生成多个隐状态做分布集成，既能提升模型效果和推理速度，还能简化循环模型的训练流程，是小参数模型提升推理能力的高性价比方案。
