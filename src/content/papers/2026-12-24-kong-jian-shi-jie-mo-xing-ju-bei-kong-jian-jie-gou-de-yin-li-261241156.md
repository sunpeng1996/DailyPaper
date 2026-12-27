---
title: 'Spatial World Model: Spatially Structured Latent Dynamics and Planning'
title_zh: 空间世界模型：具备空间结构的隐变量动力学与规划框架
authors:
- Chi-Yao Huang
- Xiangrui Liu
- Sangmin Jung
- Aayush Atul Verma
- Shlok Mohanty
- Duo Lu
- Yezhou Yang
affiliations:
- Arizona State University
- Rider University
- Amazon
arxiv_id: '2612.41156'
url: https://arxiv.org/abs/2612.41156
pdf_url: https://arxiv.org/pdf/2612.41156
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: Agent 世界模型 · 长序列规划优化
tags:
- World Model
- Latent Dynamics
- Planning
- Spatial Representation
- JEPA
one_liner: 通过正交约束和方向排序构造空间结构化隐空间，大幅提升长序列决策规划成功率
practical_value: '- 隐空间结构化优化：可借鉴「正交约束+带符号秩对比损失」的方案，给电商推荐/搜索的用户行为隐空间加入可解释的属性维度（如价格、类目偏好方向），提升召回结果的可解释性与可控性。

  - 大候选集检索优化：电商导购Agent、履约路径规划等场景，可复用「粗粒度投影空间kNN检索+细粒度全隐空间匹配」的两级匹配方案，实测可降低大候选集检索延迟5~10倍，同时不损失匹配精度。

  - 长路径决策优化：多步推荐场景（如用户浏览路径引导、加购转化路径规划），可基于语义结构化隐空间构造目标导向启发函数，引导A*风格的路径搜索，大幅提升长序列引导的成功率。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有隐变量世界模型的动力学隐空间通常纠缠且无几何结构，无法为下游长horizon规划提供清晰的方向引导，导致规划成功率随路径长度增加骤降，难以支撑长序列决策场景。

### 方法关键点
- 基于JEPA风格的动作条件隐变量世界模型，新增两类几何约束构造空间结构化隐空间：一是正交约束，为每个空间状态转移分量学习相互正交的隐空间方向；二是方向排序约束，通过带符号Rank-N-Contrast损失，保证隐转移在对应方向上的投影与真实空间转移分量的顺序严格一致。
- 提出Spatial-Aware Latent Planning（SLP）框架：基于离线数据构造隐变量路标图，通过「投影空间kNN粗筛+全隐空间精匹配」的两级方案关联预测转移与离线路标；基于结构化隐空间构造目标导向启发函数，引导A*风格的路标图搜索，结合末端CEM局部优化生成长序列规划。

### 关键实验
在OGBench PointMaze的Medium/Large/Giant三个环境下，对比DINO-WM、LeWM等7种基线方案：短路径（目标偏移150）下平均成功率96.1%，比最优基线高33.6~55.2个百分点；超长期规划（目标偏移1000，执行步数3000）下成功率仍保持88.4%~97.2%，比同模型CEM方案高25.4~34.4个百分点；投影空间kNN检索比全隐空间检索提速5.3~10.6倍，同时成功率提升1.6~6.8个百分点。

### 核心结论
给隐空间施加与业务语义对齐的结构化几何约束，不仅能提升可解释性，还能大幅降低长序列决策的检索与规划成本。
