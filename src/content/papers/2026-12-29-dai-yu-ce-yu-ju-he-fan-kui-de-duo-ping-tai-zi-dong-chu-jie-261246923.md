---
title: Trial Complexity of Multi-Platform Autobidding with Predictions and Aggregate
  Feedback
title_zh: 带预测与聚合反馈的多平台自动出价试错复杂度研究
authors:
- Yiyang Huang
- Zhengyang Liu
- Yonglei Yan
- Zihe Wang
affiliations:
- Beijing Institute of Technology
- Renmin University of China
arxiv_id: '2612.46923'
url: https://arxiv.org/abs/2612.46923
pdf_url: https://arxiv.org/pdf/2612.46923
published: '2026-12-29'
collected: '2026-12-30'
category: RecSys
direction: 广告自动出价 · 多平台试错优化
tags:
- Autobidding
- Online Advertising
- Trial Complexity
- Multi-Platform
- Bandit Learning
one_liner: 推导多平台自动出价场景下预测精度、试错规模与试错次数的量化关系，给出最优试错策略
practical_value: '- 多平台广告投放前的小流量测试可参照结论：当预测误差RMSE低于单平台价值损失容忍阈值2倍时，试错次数可从平台数的平方级降至线性级，可直接用于量化评估出价预测模型迭代的投入产出比

  - 若每个广告位支持≥2档出价，直接选择允许的最小试错规模即可达到最优试错效率，无需动态调整试测平台数量，大幅降低工程实现复杂度

  - 若仅支持1档出价（如多数信息流广告固定出价场景），动态调整每次试测的平台数量可较固定规模降低多项式级的试错次数，试错效率提升显著'
score: 10
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
广告主跨多平台投放时，需通过小流量试错确定各平台出价策略，传统方案未量化预测精度、试测规模与试错次数的关联，导致试错成本高、投放落地慢，且聚合反馈下难以拆分单平台贡献，亟需明确可落地的最优试错策略。

### 方法关键点
- 建模带预算、ROI双约束的多平台自动出价场景，定义单平台平均价值损失容忍度u，预测误差RMSE E=ηu，η为误差相对系数
- 严格推导试错次数的上下界，量化η、允许试测的平台数范围、单平台出价档数对试错复杂度的影响
- 提出两阶段鲁棒试错算法：先基于预测结果筛选候选出价策略，验证失败则fallback到无预测的全量试错，兼顾预测收益与鲁棒性

### 关键结果数字
- 当仅允许最多停投1个平台时，η从高于2降到低于2，最优试错次数从Θ(n²/u²)降至Θ(n/u²)，复杂度从平方级降为线性级
- 单平台出价档数≥2时，选择最小允许试测规模即可达到最优试错效率，与动态调整规模的效果仅差常数因子
- 单平台仅1档出价时，动态调整试测规模可比固定规模降低多项式级的试错次数，例如η=2时可降低Θ(n^1/3)的试错量

### 最值得记住的一句话
多平台自动出价的试错成本存在2u的预测误差临界点，低于该点后预测精度提升带来的试错成本下降收益会大幅收窄
