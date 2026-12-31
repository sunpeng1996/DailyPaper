---
title: Risk-Averse Counterfactual Decision-Making under Bandit Feedback
title_zh: 老虎机反馈下的风险厌恶型反事实决策方法
authors:
- Matteo Zecchin
- Osvaldo Simeone
affiliations:
- EURECOM
- Northeastern University London
arxiv_id: '2612.48563'
url: https://arxiv.org/abs/2612.48563
pdf_url: https://arxiv.org/pdf/2612.48563
published: '2026-12-30'
collected: '2026-12-31'
category: Other
direction: 风险厌恶决策 · 老虎机反馈反事实优化
tags:
- Counterfactual Decision
- Bandit Feedback
- Risk-Averse
- Distributional Robustness
- LLM Routing
one_liner: 将预测集风险厌恶决策最优性扩展至仅获事实结果的反事实损失场景，给出带有限样本保障的校准流程
practical_value: '- 推荐/广告多臂老虎机调优场景可复用分布鲁棒优化思路，解决仅能观测落地策略收益的反事实评估偏差问题

  - LLM路由、多模型服务选型场景可直接套用optimize-then-calibrate流程，获得有限样本下的风险概率保障

  - AB实验无法覆盖的候选策略评估可采用合并边际e-value/p-value的预测集优化方法，降低决策风险'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有风险厌恶决策的最优预测集方案仅支持事实损失优化，无法适配仅能观测事实结果（Bandit Feedback）、依赖多潜在结果的反事实损失场景，且潜在结果联合分布存在不可识别问题。
### 方法关键点
采用分布鲁棒形式化决策问题，证明可通过合并边际e-value/p-value得到的潜在结果空间预测集优化等价求解；针对包含多类regret的成对反事实损失给出明确oracle解，设计带有限样本风险保障的optimize-then-calibrate流程。
### 关键结果
在合成数据及真实LLM路由任务上验证有效性，可提供严格的有限样本风险概率保证。
