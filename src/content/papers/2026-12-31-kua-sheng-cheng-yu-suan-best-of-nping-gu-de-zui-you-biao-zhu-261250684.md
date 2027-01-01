---
title: Which Response Should We Label? Evaluating Best-of-$N$ Across Generation Budgets
title_zh: 跨生成预算Best-of-N评估的最优标注样本选择方法
authors:
- Kang Liu
- Jianchen Hu
- Yang Liu
- Biao Yuan
- Suyan Li
- Siqi Xiong
- Wei Peng
- Changwen Huang
- Yonglan Yang
- Bohao Qu
affiliations:
- Xi'an Jiaotong University
- University of New South Wales
- National University of Singapore
- The Hong Kong Polytechnic University
- A*STAR Center for Frontier AI Research
arxiv_id: '2612.50684'
url: https://arxiv.org/abs/2612.50684
pdf_url: https://arxiv.org/pdf/2612.50684
published: '2026-12-31'
collected: '2027-01-01'
category: Eval
direction: 大模型推理评估 · Best-of-N标注效率优化
tags:
- Best-of-N
- Active Evaluation
- Label Efficiency
- Unbiased Estimation
- Inference Alignment
one_liner: 提出主动验证策略将Best-of-N评估所需标注量从随候选池线性增长降至对数级
practical_value: '- 生成式推荐/Agent生成回复的Best-of-N效果评测可直接复用对数级采样策略，相同标注量下评估RMSE降低80%+，标注成本从随候选数线性增长降至对数级

  - 逆概率加权+残差校正的无偏估计框架可迁移至多预算生成效果对比场景，如推荐系统不同召回/生成规模的效果评估，复用同一批标注即可得到全预算曲线，无需单独标注

  - Dyadic子集采样仅采样2的幂次的子集大小，工程实现简单且精度损失可忽略（<0.011%），适合业务侧快速落地，无需复杂凸优化求解'
score: 8
source: arxiv-stat.ML
depth: full_pdf
---

### 动机
Best-of-N是LLM推理对齐、生成式推荐等场景的常用最优选择策略，但评估不同生成预算N的准确率曲线需要大量人工标注，现有均匀采样标注方法效率极低，标注成本随候选池大小线性增长，难以支撑大候选池下的多预算效果评估。
### 方法关键点
- 基于各排名响应在不同预算下的获胜概率预计算固定验证采样概率，通过逆概率加权复用同一份标注得到所有预算的无偏准确率估计，可结合残差校正进一步降低估计方差
- 理论证明最优采样策略下，固定最坏估计方差所需标注量随候选池大小从线性增长降至对数级，给出了匹配的最优下界
- 提出工程易实现的dyadic子集采样方案，仅采样log₂(L)个2的幂次的子集大小，和最优全秩策略相比方差系数上升不到0.011%，精度几乎无损失
### 关键实验
在MATH数学推理、SummEval新闻摘要数据集上验证，和均匀采样基线比，相同标注成本下最大RMSE降低约83%；当候选池大小从8增长到128时，均匀采样的最大RMSE从3.97pp涨到16.4pp，而本文方法仅从1.85pp涨到2.31pp，性能波动极小。
### 核心结论
Best-of-N不同预算的获胜排名分布高度重叠，单条标注可覆盖多预算评估，合理利用分布重叠可实现指数级的标注效率提升。
