---
title: 'Densely Annealed Importance Sampling: Asymptotic Normality, Adaptive Schedules
  and Parallel-in-Time Implementation'
title_zh: 稠密退火重要性采样：渐近正态性、自适应调度与时序并行实现
authors:
- Arqam Rizwan Patel
- Trevor Campbell
- Alexandre Bouchard-Côté
arxiv_id: '2612.40430'
url: https://arxiv.org/abs/2612.40430
pdf_url: https://arxiv.org/pdf/2612.40430
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 归一化常数估计 · 采样算法优化
tags:
- Importance Sampling
- Annealed Sampling
- Normalizing Constant Estimation
- Parallel Computing
- Bayesian Inference
one_liner: 提出仅缩放退火步数的DAIS采样方法，性能超SOTA AIS最高两个数量级，支持自适应调度与时序并行
practical_value: '- 贝叶斯推荐系统的用户兴趣建模、模型选择阶段，可替换原有AIS采样器做归一化常数估计，在相同粒子数下降低估计MSE，提升建模精度

  - RAG/搜索相关性的稀有query-Item匹配概率估算场景，复用DAIS的单粒子自适应调度方法，减少采样所需算力开销

  - 生成式推荐的不确定性评估任务，可直接复用DAIS的时序并行实现逻辑，充分利用GPU多核心算力，缩短采样耗时'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有退火重要性采样(AIS)的收敛性与实现优化均聚焦于粒子数缩放，未充分挖掘退火步数T的效率潜力，难以适配高难度归一化常数估计任务。

### 方法关键点
1. 提出稠密退火重要性采样(DAIS)，仅通过缩放退火步数T实现效率提升，在无需假设完美转移的条件下证明单粒子对数归一化常数估计量具备一致性与渐近正态性，MSE衰减速率为1/T；
2. 提出仅需1个粒子即可完成的自适应退火调度调优方法，兼容核非完美混合场景；
3. 设计时序并行DAIS变体，多核心可同时模拟退火路径的连续片段。

### 关键结果
在多类高难度积分任务上，DAIS性能超出现有SOTA AIS方案最高达两个数量级。
