---
title: 'Recalibrated Routing for LLM Judges: Optimizing Classification Metrics On
  A Budget'
title_zh: 预算约束下优化分类指标的LLM评审员重校准路由方法
authors:
- Viet Vu
- Lihua Lei
- Zhenyu Zhao
- Xiaoman Luo
- Sui Huang
affiliations:
- Stanford University
- Google DeepMind
- Roblox
- Databricks
arxiv_id: '2612.49041'
url: https://arxiv.org/abs/2612.49041
pdf_url: https://arxiv.org/pdf/2612.49041
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM评审路由 · 预算约束优化
tags:
- LLM-as-Judge
- Routing
- F1-Optimization
- Budget-Constrained
- Calibration
- MILP
one_liner: 提出ReCal-Route框架，预算约束下直接优化LLM评审场景的Fβ等分类指标
practical_value: '- 电商内容审核、广告违规识别、评论垃圾过滤等场景可直接复用ReCal-Route逻辑，在大模型API调用预算约束下最大化F1/精准率/召回率等核心业务指标

  - 可复用「预路由+后调用重校准」两阶段架构，仅用LLM返回的标签、置信度和预调用上下文训练轻量模型修正结果，无额外调用成本即可提效

  - 多模型选型场景可先构建AND/OR级联的候选计划池，无需额外标注即可扩展路由策略空间，在相同预算下获得更优的效果成本比

  - 对不同错误代价不一致的场景（如漏判违规损失远高于误判），可直接调整β值定制优化Fβ目标，无需修改整体路由架构，适配性强'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
LLM-as-Judge已广泛应用于内容审核、违规识别等分类场景，但现有路由方法大多优化平均查询质量、0-1损失等proxy目标，和业务实际核心的F1、精准率、召回率等非线性分类指标不匹配，还会浪费LLM返回的置信度、上下文等有效信息，无法在有限推理预算下达到最优业务效果。

### 方法关键点
- 候选计划池：除单LLM评审员外，额外引入AND/OR级联多LLM的评审计划，级联支持早停，可大幅降低平均调用成本，且无需额外标注即可从现有单模型结果计算级联结果
- 两阶段优化：先通过交叉拟合估计每个计划的条件标签概率，再将路由问题转化为混合整数线性规划（MILP）求解，直接优化Fβ目标，可适配任意权重的精准率/召回率平衡需求
- 后调用重校准：新增轻量后处理层，用预调用上下文、LLM返回的标签和置信度训练线性模型/浅层NN，无需额外调用LLM即可修正原始标签，理论上保证效果不低于原始路由结果

### 关键实验
在科技公司的VLM安全审核数据集（3788条AI生成3D内容，人工标注违规标签）上测试，预算为5.5单位/千条时，ReCal-Route比最优基线的F1提升5.5~22.76个百分点；给所有基线加上重校准层后，ReCal-Route仍在多数场景下取得最优F1，且成本比性能相近的基线低5.7%。

### 核心结论
对LLM-as-Judge的分类场景，直接优化业务实际使用的分类指标远比对齐平均损失重要，且无额外成本的后调用重校准可成为所有路由策略的标配提效手段。
