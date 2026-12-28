---
title: 'Beyond Exchangeability: A Comprehensive Benchmark of Conformal Prediction
  Under Covariate Shifts'
title_zh: 协变量偏移场景下共形预测方法的系统性基准评测
authors:
- Yimin Zhao
- Rui Wang
- Jiuyao Lu
- Kevin Z. Lin
- Michael C. Wu
affiliations:
- Department of Biostatistics, University of Washington
- Department of Statistics and Data Science, University of Pennsylvania
- Public Health Sciences Division, Fred Hutchinson Cancer Center
arxiv_id: '2612.40461'
url: https://arxiv.org/abs/2612.40461
pdf_url: https://arxiv.org/pdf/2612.40461
published: '2026-12-24'
collected: '2026-12-28'
category: Eval
direction: 共形预测 · 分布偏移下评测基准
tags:
- Conformal Prediction
- Covariate Shift
- Uncertainty Quantification
- Benchmark
- Distribution Shift
one_liner: 系统评测4类协变量偏移下的共形预测方法，开源覆盖所有算法的统一Python工具包
practical_value: '- 推荐/广告系统线上分布偏移场景下做不确定性量化时，可优先在低维特征场景采用熵平衡、WCP加权共形预测方案，保障覆盖度同时控制预测区间宽度

  - 高维特征（如用户/商品Embedding）场景下目前无最优共形预测方案，需权衡覆盖度要求与预测区间可用性

  - 可直接复用论文开源的Python工具包快速落地不同类型共形预测方案，省去多方法重复开发成本'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
共形预测仅在数据可交换假设下提供无分布不确定性量化，实际场景中普遍存在的协变量偏移会打破该假设，现有适配方法缺乏系统性横向对比，从业者无法快速选型。
### 方法关键点
以标准split conformal prediction(SCP)为基线，对比权重类、估计方程校准类、条件偏移保证类、分布鲁棒类共4大类7种协变量偏移适配共形预测方法，在4个低维、3个高维模拟场景+1个真实数据集上从目标覆盖度、预测效率、计算成本三个维度评测，同时验证propensity score模型选择、分布鲁棒半径选择的敏感性。
### 关键结果
低维场景下propensity score模型正确指定的熵平衡、WCP方法覆盖度接近标称值，且全程输出有限预测区间；高维+真实数据场景下无方法能同时实现近标称覆盖度与有效窄区间，高维、分布重叠度差的场景仍存在显著瓶颈。
