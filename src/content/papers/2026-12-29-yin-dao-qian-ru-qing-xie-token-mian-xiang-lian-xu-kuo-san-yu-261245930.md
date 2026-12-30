---
title: 'Steering Embeddings, Tilting Tokens: Reinforcement Learning for Continuous
  Diffusion Language Models'
title_zh: 引导嵌入倾斜Token：面向连续扩散语言模型的强化学习方法
authors:
- Zhaoyu Zhu
- Chumeng Liang
- Hangke Sui
- Jiaxuan You
- Ge Liu
affiliations:
- University of Illinois Urbana-Champaign (UIUC)
arxiv_id: '2612.45930'
url: https://arxiv.org/abs/2612.45930
pdf_url: https://arxiv.org/pdf/2612.45930
published: '2026-12-29'
collected: '2026-12-30'
category: Training
direction: 连续扩散语言模型 RL后训练优化
tags:
- CDLM
- Reinforcement Learning
- Diffusion Language Model
- Post-training
- LoRA
one_liner: 提出轻量CDLM RL后训练框架，无需评论家即可大幅提升模型推理性能
practical_value: '- 用CDLM做生成式推荐内容（商品文案、搜索query改写、营销话术）的RL对齐时，可直接复用本文的奖励加权去噪框架，无需计算难处理的序列似然、无需评论家，大幅降低工程实现成本

  - 若生成任务对token精准度要求高（比如商品属性文案、code类生成），优先选择token logit层的加权CE损失，比嵌入层MSE损失对近邻语义token的区分度更高，效果更优

  - 低延迟要求的在线生成场景（比如实时推荐文案、搜索suggestion），用本文方法训练的CDLM可在8步去噪时达到原生64步模型的效果，推理速度提升8倍，完全满足在线latency要求

  - RL训练时必须加组中心化的奖励权重设计，本文无中心化的对照实验精度直接掉40+个百分点，该trick可直接复用保证训练稳定'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
连续扩散语言模型（CDLM）性能已追平离散扩散模型，参数规模突破3B，但CDLM的RL后训练研究近乎空白；传统策略梯度方法无法直接迁移，因为CDLM序列似然需要对所有去噪轨迹积分，计算复杂度极高，如何用RL低成本提升CDLM的生成/推理能力是核心痛点。

### 方法关键点
- 提出奖励加权去噪的前向过程RL方法：对每个prompt采样一组响应，计算相对于组均值的奖励权重，给响应加新鲜噪声后直接训练去噪器，无需评论家、存储轨迹、采样过程反向传播，也无需计算序列似然
- 支持两类训练目标：针对token logits的加权交叉熵（CE）损失、针对平均嵌入的加权均方误差（MSE）损失，非负权重下两类目标的最优去噪场一致，但局部更新几何特性不同
- 扩展DiffusionNFT到CDLM，提出Logit NFT和Embedding NFT目标，适配不同训练场景；训练时采用组中心化奖励、EMA更新、LoRA微调，无需修改原CDLM结构

### 关键结果
在Sigma-3B模型上实验，对比原生基线、监督微调SFT：
1. 四类RL目标均将GSM8K数学精度从84.1%提升至90%~91.4%，HumanEval代码pass@1从55.7%提升至69%~74%
2. 8步去噪时，RL训练后的模型性能超过原生64步基线，推理速度提升8倍
3. 默认归一化下，token logit层加权CE损失比嵌入层MSE损失在代码迁移任务上高2.5个百分点，用等距one-hot目标或自归一化可基本抹平该差距
4. 无组中心化奖励的对照实验直接崩溃，GSM8K精度最低降至21.6%，远低于基线

### 核心结论
CDLM的RL后训练不需要复杂的策略梯度框架，仅用奖励加权的普通去噪损失就能实现大幅性能提升，组中心化奖励是训练稳定的核心前提
