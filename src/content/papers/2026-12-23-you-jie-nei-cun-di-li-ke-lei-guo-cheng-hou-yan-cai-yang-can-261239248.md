---
title: 'Bounded-Memory Dirichlet Process Posterior Sampling: Logarithmic Regret Where
  Parametric Approximations Stall'
title_zh: 有界内存狄利克雷过程后验采样：参数近似失效场景下的对数后悔
authors:
- Sumit Vashishtha
- Odalric-Ambrym Maillard
affiliations:
- 德国马格德堡认知神经病学与痴呆研究所(IKND)
- 德国神经退行性疾病中心(DZNE)
- 法国国家信息与自动化研究所(Inria)
- 里尔大学
- 法国国家科研中心(CNRS)
arxiv_id: '2612.39248'
url: https://arxiv.org/abs/2612.39248
pdf_url: https://arxiv.org/pdf/2612.39248
published: '2026-12-23'
collected: '2026-12-27'
category: Other
direction: 多臂老虎机 · 非参数汤普森采样优化
tags:
- Multi-Armed Bandit
- Thompson Sampling
- Dirichlet Process
- Regret Optimization
- Online Learning
one_liner: 提出常数时间有界内存DPPS方法，解决非共轭奖励下参数汤普森采样退化问题
practical_value: '- 电商推荐/广告的explore-exploit场景遇到多模态/重尾奖励（如大促爆发转化、低概率高价值订单）时，可替代传统Laplace-TS，避免停留在次优臂

  - 提出的O(1)时间复杂度DPPS近似方法，可直接落地到实时流量分配、动态调价等低延迟要求的在线决策场景，无需全量历史计算

  - 水库采样+stick-breaking截断的参数化技巧，可复用在在线非参数模型的流式更新逻辑中，大幅降低内存开销'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
传统Thompson Sampling(TS)仅在共轭指数族下实现对数后悔，真实业务场景奖励常为多模态、重尾、无已知边界，参数化Laplace近似TS易卡在次优臂；非参数NPTS/全量DPPS每步复杂度O(t)，NPTS还需已知奖励上界，难以落地实时场景。
### 方法关键点
1. 明确Laplace-TS退化根因：次优模态处局部逆海森曲率低估尾部不确定性，导致非凹似然下线性后悔、稀疏逻辑老虎机下指数级停滞
2. 提出常数时间DPPS近似方案，结合Vitter无放回水库采样与有限stick-breaking截断，将水库采样结果按运行均值居中消除子采样偏差
### 关键结果
- 每步时间与内存复杂度均为O(1)，任意截断深度下保留随机乐观性
- 水库容量随时间T对数缩放时，实现对数后悔$	
mathcal{O}(\sum_{a \ne a^\star} \frac{\log T}{\Delta_a})$
- 多模态、jackpot、逻辑老虎机基准测试中完全消除臂饥饿问题
