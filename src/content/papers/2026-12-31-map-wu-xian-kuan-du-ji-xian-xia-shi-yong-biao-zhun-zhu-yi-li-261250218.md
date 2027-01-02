---
title: '$μ$AP: Feature Learning with Standard Attention in the Infinite-Width Limit'
title_zh: μAP：无限宽度极限下使用标准注意力的特征学习
authors:
- Tansheng Zhu
- Jian Li
affiliations:
- IIIS, Tsinghua University
arxiv_id: '2612.50218'
url: https://arxiv.org/abs/2612.50218
pdf_url: https://arxiv.org/pdf/2612.50218
published: '2026-12-31'
collected: '2027-01-02'
category: Training
direction: 大模型训练 · Transformer参数优化
tags:
- Transformer
- μP
- hyperparameter transfer
- parameterization
- feature learning
one_liner: 提出兼容标准1/√n注意力缩放的μAP参数化，实现小模型超参到宽Transformer的迁移
practical_value: '- 训练电商/广告场景大尺寸Transformer排序/召回模型时，可采用μAP参数化，无需改动标准1/√n注意力逻辑，即可复用小模型调优的超参数，大幅降低大模型调参成本

  - 优化宽Transformer的用户/物品特征学习时，可参考μAP的query/key缩放策略，避免头维度增大时特征更新消失，提升表征学习的稳定性

  - 业务中使用大参数量MoE推荐模型时，可参考广义μ原则的缩放条件，控制训练过程中信号传播稳定性，降低大模型训练崩溃概率'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有μP参数化可实现小模型超参向宽神经网络迁移，但适配Transformer时需将标准1/√n注意力缩放改为1/n，无法兼容原生Transformer结构；若保留标准缩放，头维度增大时输入表征更新会消失，无法有效学习特征。
### 方法关键点
提出广义最大特征学习原则，放松query/key缩放、权重更新对注意力logits贡献的约束；基于此推出μAP参数化，覆盖0≤γ≤1的所有$n^{-γ}$注意力缩放系数，γ=1时等价原始μP，γ=1/2时通过缩小query/key的缩放系数，在保留标准1/√n注意力的同时实现最大化特征学习。
### 关键结果
合成实验完全验证理论结论，标准注意力下的宽Transformer可实现与μP一致的超参迁移能力，头维度增大时表征更新不会出现消失问题。
