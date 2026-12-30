---
title: 'LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation'
title_zh: LiveOPD：基于优势新鲜度的异步On-Policy蒸馏稳定训练方法
authors:
- Hejian Sang
- Yuanda Xu
- Zhengze Zhou
- Zhichen Zeng
affiliations:
- RadixArk
- Princeton University
- Cornell University
arxiv_id: '2612.42984'
url: https://arxiv.org/abs/2612.42984
pdf_url: https://arxiv.org/pdf/2612.42984
published: '2026-12-25'
collected: '2026-12-30'
category: Training
direction: 大模型训练 · 异步On-Policy蒸馏优化
tags:
- On-Policy Distillation
- Asynchronous Training
- KV Cache
- LLM Training
- Advantage Estimation
- Agent Training
one_liner: 提出优势基线而非KV缓存决定异步OPD稳定性，实现2.2~6.3倍训练提速且无训练崩溃
practical_value: '- 训练多轮对话导购Agent、长序列生成类推荐文案模型时，可复用LiveOPD异步架构，保留KV缓存避免重建开销，仅更新优势计算中的实时学生概率，最高可获6倍训练提速，同时避免训练崩溃

  - 优势计算可直接复用α调优策略：低学习率场景取α=1.25，高学习率场景取α=2.0，既能保证训练稳定性，又可降低off-policy漂移569倍

  - 无需依赖多采样教师缓存、KV重建等复杂操作，仅需每个token存1个教师标量logt(y)，配合截断重要性采样TIS（权重上限2）即可实现与同步训练相当的精度，显存开销更低'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
同步On-Policy蒸馏（OPD）在长序列推理、多轮Agent训练场景下受轨迹生成速度慢、批次同步等待问题拖累，训练效率极低；异步OPD虽然消除了同步等待，但 stale 轨迹会导致反向KL学习不稳定，甚至训练崩溃，之前的方案依赖KV缓存重建、多采样教师缓存等操作，开销高且无法完全解决稳定性问题。

### 方法关键点
- 提出连续优势族$A_α$，通过系数α融合stale采样基线（α=0）和实时训练基线（α=1），梯度分解证明α<1时会引入KL散度上升项推离学生与采样策略，α=1时抵消排斥项，α>1时加入近端锚点稳定训练
- 无需重建rollout阶段的KV缓存，仅需在训练阶段计算一次实时学生概率p，配合截断重要性采样（TIS，权重上限为2），单pass即可完成更新
- 每个采样token仅需存储1个教师标量$\log t(y)$，无额外缓存开销

### 关键结果
- 实验覆盖非思考数学、思考数学、64k上下文多轮Agent（Terminal-Bench 2.1）数据集，对比同步OPD、异步OPD+KV重建、PPO等baseline
- α=1时off-policy漂移降低569倍，训练截断次数从67~454次降至13~20次；8×H200上数学任务训练提速2.19~2.25倍，64k Agent任务提速6.06~6.31倍，精度与同步训练相当
- KV重建方案在α=0时仍无法避免训练崩溃，精度无明显收益

**最值得记住的一句话**：异步on-policy蒸馏中，真正决定稳定性的是优势基线的新鲜度，而非rollout阶段的KV缓存状态。
