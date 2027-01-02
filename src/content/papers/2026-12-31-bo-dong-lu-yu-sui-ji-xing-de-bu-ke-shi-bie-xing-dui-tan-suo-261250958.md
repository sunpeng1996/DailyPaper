---
title: 'Non-Identifiability of Volatility and Stochasticity: Implications for Exploration
  and Its Interpretation'
title_zh: 波动率与随机性的不可识别性：对探索策略及其解释的影响
authors:
- Yueyang Liu
affiliations:
- Jones Graduate School of Business, Rice University
arxiv_id: '2612.50958'
url: https://arxiv.org/abs/2612.50958
pdf_url: https://arxiv.org/pdf/2612.50958
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: 多臂老虎机探索策略 · 行为可解释性
tags:
- Bandit
- Thompson Sampling
- UCB
- Exploration
- Restless Bandit
one_liner: 证明非平稳多臂老虎机中波动率与随机性分解不唯一，会改变UCB、汤普森采样的探索行为
practical_value: '- 电商/广告冷启动探索场景选型Thompson Sampling/UCB时，需预先明确回报拆分的volatility/stochasticity假设，避免相同回报分布下探索强度波动

  - 做探索算法的线上AB实验评估时，需固定波动率与噪声的拆分假设，避免错误归因不同算法的效果差异

  - 分析用户端探索行为（如新品试购、内容浏览探索）时，不能仅通过动作+观测回报反推用户决策逻辑，存在不可识别性'
score: 7
source: arxiv-cs.LG
depth: abstract
---

### 动机
经典平稳多臂老虎机中回报可唯一拆分为固定latent mean加零均值噪声，但非平稳restless bandit中该拆分的唯一性、对探索策略的影响尚未明确。

### 方法关键点
针对高斯、伯努利两类restless bandit，分析回报变异性在「latent mean波动（volatility）」和「观测噪声（stochasticity）」之间的多种可行拆分，量化其对后验分布、探索算法行为的影响。

### 关键结果
1. 拆分方式不改变后验均值，但会改变latent mean的变化频率/幅度、后验方差与分布形状；
2. 高斯双臂老虎机中，相同回报过程下拆分调整可使Thompson Sampling探索增加、UCB探索减少；
3. 伯努利老虎机中拆分调整可单独/同时/不影响两类算法的探索行为；
4. 不同拆分下不同探索规则可生成完全一致的动作-回报联合分布，限制人类探索行为的可推断性。
