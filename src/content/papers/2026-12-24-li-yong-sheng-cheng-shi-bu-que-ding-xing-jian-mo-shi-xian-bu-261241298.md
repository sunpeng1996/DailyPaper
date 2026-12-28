---
title: Leveraging Generative Uncertainty Modeling for Distributionally Robust Offline
  Reinforcement Learning
title_zh: 利用生成式不确定性建模实现分布鲁棒离线强化学习
authors:
- Jiaqi Wen
- Xi Chen
- Laixi Shi
- Jianyi Yang
affiliations:
- University of Houston
- Johns Hopkins University
arxiv_id: '2612.41298'
url: https://arxiv.org/abs/2612.41298
pdf_url: https://arxiv.org/pdf/2612.41298
published: '2026-12-24'
collected: '2026-12-28'
category: Training
direction: 离线强化学习 · 分布鲁棒性优化
tags:
- Offline-RL
- Distributional-Robustness
- Flow-Model
- Uncertainty-Modeling
- Generative-Model
one_liner: 基于流模型构建非矩形生成式不确定性集，提升离线RL在分布偏移下的策略鲁棒性
practical_value: '- 推荐/广告系统的离线RL排序策略训练可复用流模型生成偏移轨迹的思路，规避手工设计不确定性集导致的策略过于保守问题

  - 流匹配约束方案可迁移到生成式推荐的OOD样本增强环节，同时满足生成样本多样性与离线历史数据的分布一致性要求

  - 高维场景下替代Wasserstein距离计算的实现思路，可降低鲁棒训练的运算开销，适配电商大流量下的实时训练需求'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
离线RL仅基于固定离线数据集训练，无线上交互，适合线上探索成本高的电商/推荐/Agent场景，但部署时的环境分布偏移易导致策略性能骤降。现有分布鲁棒离线RL方法存在三大缺陷：矩形不确定性集会引入单环境下不可能共存的局部最坏转移，φ-divergence忽略支撑空间几何特性，Wasserstein集在高维连续场景计算复杂度极高。

### 方法
采用流模型构建非矩形生成式不确定性集，生成多样且符合现实逻辑的轨迹，通过共享模型参数捕捉时序耦合的动态偏移；引入可高效求解的流匹配约束，保证不确定性集与离线数据一致的同时自带Wasserstein边界；推出GURO-RL框架，解决流基不确定性与有限离线数据下的价值评估、对抗优化问题。

### 结果
多场景实验验证，GURO-RL在各类分布偏移场景下的策略鲁棒性显著优于现有基线方法，无过度悲观问题
