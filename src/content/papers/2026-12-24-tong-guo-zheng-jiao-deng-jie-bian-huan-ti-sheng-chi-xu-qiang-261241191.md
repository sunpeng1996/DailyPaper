---
title: Improving Plasticity in Continual Reinforcement Learning via Orthogonal Equivalence
  Transformation
title_zh: 通过正交等价变换提升持续强化学习的可塑性
authors:
- Guodong Zheng
- Qiyang Zhou
- Enneng Yang
- Sijie Yang
- Yihan Chen
- Yan Sun
- Peng Wang
- Xiaochun Cao
- Li Shen
arxiv_id: '2612.41191'
url: https://arxiv.org/abs/2612.41191
pdf_url: https://arxiv.org/pdf/2612.41191
published: '2026-12-24'
collected: '2026-12-28'
category: Agent
direction: 持续强化学习 · 智能体可塑性优化
tags:
- ContinualRL
- Plasticity
- OrthogonalTransformation
- ReinforcementLearning
- Agent
one_liner: 提出基于正交等价变换的COET框架，缓解持续强化学习场景下智能体的可塑性丢失问题
practical_value: '- 跨多任务的电商流量分配、商家运营类推荐Agent落地时，可借鉴正交等价变换思路，在不增加任务损失正则项的前提下保留模型可塑性，避免学习新任务时旧能力退化

  - 多隐层大模型增量训练可直接复用跨层更新幅度对齐trick，统一各层更新量级，提升持续学习场景下的新任务适配效率

  - 指数映射、凯莱变换、极缩回的低计算量近似实现可迁移到推荐模型在线训练链路，降低正交约束带来的额外计算开销'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
持续强化学习（CRL）场景下，智能体随训练推进会逐渐丧失学习新任务的能力（可塑性丢失），现有正交正则类缓解方案存在权重正交性约束与新任务适配效果的trade-off。

### 方法关键点
1. 提出COET框架：对每个隐层权重矩阵的两侧施加正交等价变换，保留初始奇异值且无需为任务损失额外添加谱正则项，规避正交约束与任务适配的冲突
2. 实现指数映射、凯莱变换、极缩回三类正交变换的高效近似版本，推导同矩阵乘法计算预算下的局部误差边界，降低计算开销
3. 加入跨层更新幅度一致规则，保证各隐层的权重更新量级可比，提升新任务适配效率

### 关键结果
在MetaWorld、DeepMind Control Suite、Procgen三类CRL基准测试集上验证了COET的可塑性保留效果，性能优于现有正交正则类基线方法
