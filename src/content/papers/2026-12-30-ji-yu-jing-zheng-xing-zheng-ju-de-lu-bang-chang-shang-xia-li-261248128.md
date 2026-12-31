---
title: Learning Robust Long-Context Reasoning from Competitive Evidence
title_zh: 基于竞争性证据的鲁棒长上下文推理学习
authors:
- Peijun Qing
- Youbo Lei
- Dong Yang
- Soroush Vosoughi
affiliations:
- Dartmouth College
- City University of Hong Kong
arxiv_id: '2612.48128'
url: https://arxiv.org/abs/2612.48128
pdf_url: https://arxiv.org/pdf/2612.48128
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: LLM训练 · 长上下文推理鲁棒性优化
tags:
- Long-Context Reasoning
- Training Data Augmentation
- Robustness
- Distractor Design
- SFT
one_liner: 通过引入竞争性证据训练数据显著提升LLM长上下文推理的抗干扰鲁棒性
practical_value: '- 电商导购Agent、商品问答等RAG场景可构造竞争性干扰样本（如相似商品参数、相近活动规则）加入SFT训练，提升模型从召回文档中筛选正确信息的能力，避免被相似误导内容干扰

  - 长上下文Agent任务（如用户全周期行为分析、多轮会话记忆推理）的训练，同等预算下优先增加同目标下的竞争性干扰环境样本，收益高于混合简单样本

  - 负样本构造升级：放弃仅用语义相似硬负例，改用「支持局部合理推理路径、仅违反任务核心约束」的竞争性负例，鲁棒性提升效果更显著'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM标称上下文窗口已达百万token，但实际可可靠利用的上下文长度远低于标称值，现有长上下文优化方法主要聚焦拉长训练序列、增加QA实例数，忽略了问题周围非黄金证据的干扰：大量看似合理、支持错误推理路径的竞争性证据会大幅降低模型准确率，是RAG、Agent推理等落地场景的核心痛点。
### 方法关键点
- 定义三类非黄金证据环境：无关（无任务重叠）、相关（共享主题/实体但无合理错误推理路径）、竞争性（支持局部合理推理路径，仅违反任务核心约束，保留原答案唯一性）
- 构造配对测试集：固定问题、答案、黄金证据位置、总上下文长度，仅替换干扰块，隔离证据竞争的独立影响
- 训练对比方案：固定模型结构、优化器、训练预算，仅替换训练样本的非黄金证据环境，对比不同数据构成的效果差异
### 关键结果
- 8K~64K上下文测试下，3类主流开源模型（Qwen3-4B、Llama-3.1-8B等）将相关干扰替换为竞争性干扰后，准确率下降6.4~17.3个百分点，近42%~47%的错误来自固定问题下的证据环境变化
- 用竞争性环境样本训练后，12组模型-长度组合的竞争场景准确率提升3.3~10.4个百分点，同时不损失简单场景性能，效果可迁移到独立生成的未见过的干扰样本
- 固定训练预算下，全量用竞争性样本训练的效果优于混合简单环境样本，同问题下增加多组竞争性环境的收益随实例数增加递减但始终为正
### 核心结论
长上下文的难度不止由长度决定，训练数据不仅要关注序列长度和实例数量，更要关注让模型学会拒绝哪些看似合理的噪声。
