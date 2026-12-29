---
title: 'When to Use the Solution: Preserving Exploration in On-Policy Self-Distillation
  for Reasoning Models'
title_zh: 分支感知在策略自蒸馏：保留推理模型探索性的训练方法
authors:
- Tairen Zhang
- Xueyi Zhang
- Siqi Cai
- Haizhou Li
affiliations:
- The Chinese University of Hong Kong, Shenzhen
- National University of Singapore
- Harbin Institute of Technology, Shenzhen
arxiv_id: '2612.42611'
url: https://arxiv.org/abs/2612.42611
pdf_url: https://arxiv.org/pdf/2612.42611
published: '2026-12-26'
collected: '2026-12-29'
category: Training
direction: 大模型推理训练 · 在策略自蒸馏优化
tags:
- On-Policy Self-Distillation
- Reasoning LLM
- Exploration Preservation
- LLM Training
- Knowledge Distillation
one_liner: 提出分支敏感型在策略自蒸馏FS-OPSD，解决传统OPSD抑制推理模型探索的性能下降问题
practical_value: '- 做LLM驱动的电商导购/客服Agent推理训练时，可复用分状态监督逻辑：高熵分叉状态保留无参考解监督避免抑制探索，低熵锁定状态引入参考解提升正确性，平衡探索能力与收敛效率

  - 训练生成式推荐的推理模块（如多步商品选品、优惠组合计算、复杂需求理解）时，可复用top-3熵的状态划分方法，快速区分决策岔路口和确定步骤，针对性施加监督信号避免推理坍塌

  - 做Agent/生成式推荐模型蒸馏优化时，可借鉴目标重塑技巧：高熵状态升高温度软化分布保留多候选可能性，低熵状态保留分布尖锐度加速收敛，同时用top-k截断控制长尾噪声'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
传统On-Policy Self-Distillation（OPSD）在所有推理步骤统一引入带参考解的特权监督，会强制修改模型在高熵分叉状态的原生候选排序，抑制推理过程必需的探索、验证、自校正行为，最终导致推理性能不升反降。现有OPSD改进方法未解决「何时引入特权监督」的核心问题，无法有效平衡探索性和收敛效率。
### 方法关键点
- 状态划分：基于无参考解自教师分布q0的top-3熵（仅统计最高概率3个token的归一化熵，屏蔽长尾噪声）将推理状态分为三类：熵≥0.75为分叉态（多候选竞争）、0.22<熵<0.75为中性态、熵≤0.22为锁定态（单候选占优），阈值经理论推导+实验变点校准得到
- 源选择：分叉/中性态采用无参考解的q0作为监督源，避免替换模型原生候选路径抑制探索；锁定态采用带参考解的qz作为监督源，利用特权信息加速收敛
- 目标重塑：分叉态用1.5温度软化分布平衡多候选权重，所有状态做top-20截断重归一化减少长尾噪声，采用JSD作为蒸馏损失函数
### 关键实验
在5款主流推理模型（Qwen3-4B/8B、DeepSeek-R1-Distill、GLM-Z1-9B等）、3个数学推理基准（AIME2024/2025、HMMT2025）、1个科学推理数据集上测试，对比Base模型、vanilla OPSD：FS-OPSD平均avg@16比vanilla OPSD最高提升8.26%，比Base模型最高提升2.36%，在所有15组模型-基准对中均稳定优于基线，训练过程无性能衰减。
### 核心结论
对于依赖探索推理的模型，知道什么时候 withheld 特权信息，和知道什么时候使用特权信息同样重要
