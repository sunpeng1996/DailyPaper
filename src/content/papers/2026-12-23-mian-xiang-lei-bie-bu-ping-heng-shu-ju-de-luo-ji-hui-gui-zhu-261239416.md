---
title: Active Estimation and Inference for Logistic Regression with Imbalanced Data
title_zh: 面向类别不平衡数据的逻辑回归主动估计与推断方法
authors:
- Lehao Fu
- Yang Ning
affiliations:
- Department of Statistics and Data Science, Cornell University
arxiv_id: '2612.39416'
url: https://arxiv.org/abs/2612.39416
pdf_url: https://arxiv.org/pdf/2612.39416
published: '2026-12-23'
collected: '2026-12-28'
category: Training
direction: 不平衡数据分类 · 主动采样训练优化
tags:
- Active Sampling
- Imbalanced Data
- Logistic Regression
- Minimax Optimality
- Convergence Rate
one_liner: 针对极不平衡数据提出两阶段主动采样及预算自适应逻辑回归估计方法，达最优收敛速率
practical_value: '- 电商风控、小众商品/内容召回、罕见用户行为预测等极不平衡分类场景，可直接复用两阶段主动采样逻辑，优先标注决策边界附近样本，大幅降低标注成本

  - 当未标注样本池规模有限、高信息样本稀缺时，采用论文提出的预算自适应采样策略，避免主动采样效果劣于随机采样的问题

  - 不平衡分类任务的标注预算分配可参考论文给出的误差收敛速率公式，结合业务少数类占比δ、样本池规模、参数维度d核算最优标注量'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
风控、小众商品召回等极不平衡分类场景下，随机采样训练的逻辑回归估计误差受少数类占比δ制约，标注成本随δ减小指数级上升，现有主动采样方法未适配不同未标注池规模的场景。
### 方法关键点
1. 两阶段主动采样：先通过随机小样本得到初始pilot估计器，再优先采样贝叶斯决策边界附近的高信息样本，缓解费雪信息退化问题；
2. 预算自适应采样策略：兼容大/小未标注样本池场景，保证收敛速率始终不低于随机采样。
### 关键结果
大未标注池场景下估计L2误差收敛速率达$O_p(\sqrt{d/n})$，相比随机采样的$O_p(\sqrt{d/(nδ)})$提升数倍至数十倍；自适应算法达到局部minimax下界，实现最优收敛性，可构造回归参数的渐近有效置信区间。
