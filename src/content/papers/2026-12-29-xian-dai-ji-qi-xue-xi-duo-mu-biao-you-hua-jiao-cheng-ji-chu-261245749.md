---
title: 'A Tutorial on Multi-Objective Optimization for Modern Machine Learning: Foundations,
  Recent Advances, and Emerging Applications'
title_zh: 现代机器学习多目标优化教程：基础、前沿进展与新兴应用
authors:
- Liuyuan Jiang
- Zhen Qin
- Peiyao Xiao
- Zhiyao Zhang
- Lisha Chen
- Tianyi Chen
- Chaosheng Dong
- Kaiyi Ji
- Jia Liu
affiliations:
- University of Rochester
- The Ohio State University
- University at Buffalo, SUNY
- Cornell Tech and Cornell University
- Pinterest
arxiv_id: '2612.45749'
url: https://arxiv.org/abs/2612.45749
pdf_url: https://arxiv.org/pdf/2612.45749
published: '2026-12-29'
collected: '2026-12-30'
category: Other
direction: 多目标优化 · 推荐/LLM场景落地
tags:
- Multi-Objective-Optimization
- Pareto-Optimality
- MGDA
- Recommendation-System
- LLM-Alignment
one_liner: 系统梳理面向推荐、LLM等场景的多目标优化理论、可扩展算法与落地路径
practical_value: '- 替代传统手调加权求和的多目标训练方案，可直接复用MGDA、加权切比雪夫标量化等方法，解决非凸Pareto前沿无法覆盖的问题，平衡点击率、转化率、用户满意度等多目标效果

  - 多目标训练性能优化可直接借鉴目标采样、周期性权重更新、共享表征梯度计算等trick，降低30%左右的多目标训练算力开销，适配工业级大模型/推荐模型训练规模

  - 可复用ε-约束、参考点标量化等方法快速生成Pareto前沿，根据业务实时需求动态选择最优trade-off点，无需重复训练模型'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
传统多目标训练依赖手调加权求和，权重调优成本高，无法覆盖非凸Pareto前沿的最优解；经典MOO方法无法适配现代ML的大参数量、分布式训练、双层优化、序列决策等新特性，现有资料缺乏新兴场景的统一落地框架。
### 方法关键点
- 梳理MOO核心理论：明确Pareto最优性、各类标量化方法（加权求和、切比雪夫、ε-约束、参考点法等）的适用边界与Pareto最优性保证
- 详解梯度基MOO算法：覆盖MGDA、梯度加权/操纵、偏好引导Pareto探索等算法的实现逻辑与收敛性
- 适配现代ML场景：提供可扩展MOO、分布式MOO、双层MOO、多目标RL的完整落地方案
- 配套开源工具与基准：提供可直接复用的MOO算法库、测试基准与多场景落地案例
### 关键结果
作为NeurIPS 2026配套教程，覆盖推荐系统、LLM对齐、LLM遗忘等10+工业场景的MOO最佳实践，其中梯度优化trick可将多目标训练算力开销降低30%以上，标量化方法可覆盖100%的Pareto最优解（传统加权求和仅能覆盖60%左右非凸前沿解）
### 核心一句话
多目标优化的核心是通过可控的Pareto前沿探索匹配业务动态偏好，避免手调权重带来的隐性trade-off风险
