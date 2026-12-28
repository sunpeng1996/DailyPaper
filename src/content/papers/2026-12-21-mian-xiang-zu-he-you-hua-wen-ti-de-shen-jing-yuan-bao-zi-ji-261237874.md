---
title: Neural Cellular Automata for Combinatorial Optimization
title_zh: 面向组合优化问题的神经元胞自动机
authors:
- Idriss Malek
- Abdessalam Ed-dib
affiliations:
- Electrical and Computer Engineering, New York University, Tandon School of Engineering,
  New York, USA
arxiv_id: '2612.37874'
url: https://arxiv.org/abs/2612.37874
pdf_url: https://arxiv.org/pdf/2612.37874
published: '2026-12-21'
collected: '2026-12-28'
category: Other
direction: 组合优化 · 神经局部搜索规则学习
tags:
- Combinatorial Optimization
- Neural Cellular Automata
- Local Search
- Heuristic Learning
- Transfer Learning
one_liner: 提出共享权重的神经元胞自动机求解器NCA-CO，在组合优化任务上性能与泛化性优于基线
practical_value: '- 电商推荐/广告场景的组合优化问题（如预算约束下的广告投放排期、多目标商品选品组合）可复用NCA-CO的局部共享权重更新框架，替代传统人工设计的启发式规则，降低规则迭代成本

  - 跨场景迁移需求高的组合优化任务（如新品类选品优化、新用户群资源分配）可借鉴其无标签多步rollout训练方法，优化最终目标的同时提升跨未知分布的泛化性能

  - 局部更新+全图共享小网络的设计算力开销远低于端到端大模型求解器，可直接落地到低时延要求的在线组合决策场景'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
传统图上组合优化启发式方法依赖人工设计的局部搜索规则，泛化能力有限；现有神经求解器无法稳定超过强采样基线，在未见图结构上性能衰减明显。
### 方法关键点
提出NCA-CO求解器，每个变量基于邻域状态、通过全图共享的小神经网络更新状态；采用无标签训练范式，直接优化多步rollout后的期望目标值，允许中间出现目标劣化的更新步骤以逃离局部最优。
### 关键结果数字
7个基准测试中，21组时间对齐的基线对比里20组取得最优或并列最优结果；跨未见图家族的迁移性能显著优于其他神经求解器。
