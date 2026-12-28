---
title: Post-hoc Pareto selection of trees for fairness-aware random forests
title_zh: 面向公平感知随机森林的事后帕累托树选择方法
authors:
- Guilherme Dean Pelegrina
- Edward Abel
- Sajid Siraj
affiliations:
- Mackenzie Presbyterian University
- University of Southern Denmark
- University of Leeds
arxiv_id: '2612.41119'
url: https://arxiv.org/abs/2612.41119
pdf_url: https://arxiv.org/pdf/2612.41119
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 公平感知树模型 · 帕累托多目标优化
tags:
- Random Forest
- Fairness
- Pareto Optimization
- Post-hoc Processing
- Ensemble Model
one_liner: FairFront方法通过事后帕累托筛选随机森林的树，一次训练即可获得多组精度-公平权衡的子森林
practical_value: '- 风控/信贷/广告定向等对公平性有要求的场景，可复用该事后剪枝思路，无需重新训练模型即可快速获得满足不同公平约束的子模型，大幅降低迭代成本

  - 多目标优化的树集成剪枝思路可迁移到召回/粗排的树模型优化，在精度损失可控的前提下缩小模型体积，提升推理速度

  - 上线前可预先验证单棵树的公平性/精度指标的泛化性，泛化性越好的场景该方案收益越高，避免无效尝试'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
当前公平感知模型大多需预先指定公平指标与精度权衡阈值，每调整一次需求就要重新训练模型，落地灵活性差、成本高，无法满足事后动态调整公平约束的需求。

### 方法关键点
FairFront框架将训练完成的随机森林中的每棵树作为候选单元，基于决策者指定的任意群体公平指标与精度指标分别打分，通过帕累托前沿排序筛选top级别的树构造子森林，仅需一次原始模型训练即可生成多组不同权衡的候选子森林，无需预测时使用敏感属性，也无需重新训练。

### 关键结果数字
额外计算开销仅为1%~7%；在35组数据集-公平指标组合中，32组的子森林公平性优于同规模随机树子集；在Adult、LSAC数据集上，第一帕累托前沿子森林可降低10%~33%的公平性违规，仅损失0.2~0.6个精度点，且无任何子森林的目标公平指标显著差于全量森林。
