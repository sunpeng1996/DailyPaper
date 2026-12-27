---
title: Efficient Randomized Sampling for Linear Bandits with Optimal Minimax Regret
title_zh: 达到最优极小极大悔的线性老虎机高效随机采样算法
authors:
- Aditya Gopalan
arxiv_id: '2612.40460'
url: https://arxiv.org/abs/2612.40460
pdf_url: https://arxiv.org/pdf/2612.40460
published: '2026-12-24'
collected: '2026-12-27'
category: RecSys
direction: 推荐系统探索 · 线性老虎机优化
tags:
- Linear Bandit
- Thompson Sampling
- Minimax Regret
- Online Learning
- Exploration
one_liner: 基于汤普森采样改进，首次实现线性老虎机O(d√n)最优悔界且每轮仅需1次线性优化调用
practical_value: '- 电商推荐冷启动、新品探索场景可复用StaGS/RaGS采样策略替代原有线性汤普森采样，不提升计算复杂度的前提下降低探索悔值，提升业务营收

  - 每轮仅需1次线性优化oracle调用的设计可直接嵌入现有召回/粗排链路，无需额外引入高开销计算模块，落地成本极低

  - O(d√n)的最优悔界保证可用于业务SLA预估，量化探索阶段的收益损失上限，支撑探索流量的精准调控'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有带膨胀扰动的线性汤普森采样的频繁主义期望悔界为$	ilde{O}(d^{3/2}\\sqrt{n})$，和线性老虎机的极小极大下界存在长期gap，无计算高效的最优悔界算法落地路径。
### 方法关键点
两类改进的汤普森采样衍生策略：分阶段高斯采样（StaGS）和均值刷新时间随机化采样（RaGS），保留汤普森采样的计算简洁性，每轮仅调用1次线性优化oracle，通过分阶段更新和扰动机制优化消除额外的d因子损耗。
### 关键结果
在d维任意紧致动作集的随机线性老虎机场景下，n轮交互的悔值达到$O(d\\sqrt{n})$，匹配极小极大下界，是首个可高效计算的通用线性老虎机最优悔界算法。
