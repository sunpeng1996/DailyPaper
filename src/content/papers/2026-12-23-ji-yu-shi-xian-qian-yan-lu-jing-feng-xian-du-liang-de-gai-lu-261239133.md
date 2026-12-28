---
title: Probabilistic Robust Multi-Objective Bayesian Optimization via Path-wise Risk
  Measures of the Realized Front
title_zh: 基于实现前沿路径风险度量的概率鲁棒多目标贝叶斯优化
authors:
- Alireza Hosseinzadeh
- Mauricio A. Álvarez
- Richard Allmendinger
affiliations:
- The University of Manchester
arxiv_id: '2612.39133'
url: https://arxiv.org/abs/2612.39133
pdf_url: https://arxiv.org/pdf/2612.39133
published: '2026-12-23'
collected: '2026-12-28'
category: Other
direction: 多目标贝叶斯优化 · 鲁棒风险度量
tags:
- Bayesian-Optimization
- Multi-Objective-Optimization
- Risk-Measure
- Robust-Optimization
- Hypervolume
one_liner: 针对多目标贝叶斯优化现有MVaR评分缺陷，提出路径式风险度量方法，兼顾鲁棒性与计算效率
practical_value: '- 推荐系统多目标调优（如兼顾CTR、CVR、客单价、负反馈）场景，可复用路径式风险度量思路，规避MVaR阈值不可达、联合效果不匹配真实业务的问题

  - 用贝叶斯优化做超参搜索、召回排序策略调优时，可替换现有风险规避类采集函数，相同效果下可降低约80%调优耗时

  - 存在流量波动、用户行为噪声的线上推荐场景，可借鉴噪声耦合适配思路，针对独立噪声、共性冲击场景分别定制优化策略'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有概率鲁棒多目标贝叶斯优化采用MVaR集合并超体积作为评分，存在两个核心缺陷：一是MVaR集内点对应不同噪声采样，超体积并非实际实现体积的分位数，集合合并的结果不会实际共同发生；二是当噪声维度低于目标维度时，几乎所有风险等级下的MVaR阈值都不可达，不适用于带噪声的真实黑盒优化场景。
### 方法关键点
提出路径式风险度量，在联合噪声实现下评估所有设计方案，对实际生成的帕累托前沿超体积应用下尾风险函数；配套采集函数为后验采样路径上相对于现有最优解的一维期望提升，几乎处处可微，可适配独立噪声、共性冲击、混合共享因子三类噪声耦合模式。
### 关键结果数字
在45个测试问题上，该方法在最多41种风险规避方法中排名第一；独立噪声场景下，仅用1/5 runtime即可达到参考方法效果，在6类阈值不可达的配置中全部领先；共性冲击、共享因子噪声场景下均优于参考方法。
