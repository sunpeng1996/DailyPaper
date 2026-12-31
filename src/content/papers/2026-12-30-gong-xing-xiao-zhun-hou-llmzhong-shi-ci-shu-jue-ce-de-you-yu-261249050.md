---
title: 'How Many Answers Should We Retry: The Limits of Re-optimization after Conformal
  Calibration'
title_zh: 共形校准后LLM重试次数决策的优化边界与风险可控框架
authors:
- Beining Xu
- Qiang Ma
- Jiahao Yuan
- Sichen Wang
- Chengxi Kuang
- Yixin Yang
- Zhiyuan Wang
- Kaidi Xu
affiliations:
- Shenzhen MSU-BIT University
- The University of Hong Kong
- East China Normal University
- City University of Hong Kong
- Hong Kong Institute of AI for Science
arxiv_id: '2612.49050'
url: https://arxiv.org/abs/2612.49050
pdf_url: https://arxiv.org/pdf/2612.49050
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM推理优化 · 共形风险控制
tags:
- Conformal Calibration
- LLM Inference
- Risk Control
- Utility Optimization
- Model Routing
one_liner: 提出共形校准下风险可控的LLM重试决策框架Select，不抬升全局失败率的同时大幅提升净效用
practical_value: '- 可复用Select的约束传播思路到LLM服务路由/重试场景：在电商客服Agent、商品文案生成等对准确率和成本双敏感的业务中，在不突破预设错误率、成本超支率阈值的前提下最大化净收益

  - 共形校准+前缀增益约束的方法可迁移到搜索推荐top-K截断决策：先校准基线排序策略的风险，再通过增益上下界传播拓展可选截断长度集合，在保证效果不低于基线的前提下优化算力成本或商业收益

  - 「仅保留校准cutoff会漏过最优可行决策，保留全部校准记录可将最坏风险从81.14%降至0.71%」的结论可直接用于大模型路由、推荐策略校准的工程实现，减少不必要的性能损失'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM服务常通过调用更大模型重试提升难请求准确率，但重试可能破坏原本正确的答案，同时不同预算、调用成本下的风险保证会随策略选择失效，统一全局校准惩罚又会抑制有利可图的重试，亟需在严格控制风险的前提下优化重试次数的方案。

### 方法关键点
- 分两步框架：先用Surface基线策略在可交换批次上做共形校准，保证任意预算、成本设置下的策略失败概率（收益不抵成本或效果差于仅修复已知错误的fallback）不超过预设阈值α；
- Select框架利用不同重试长度的前缀共享结果的特性，双向传播增益约束，将Surface的校准结果转换为不同长度的合法决策集合，在合法集合内最大化预测净效用，且和Surface的全局失败事件完全一致，不抬升整体风险；
- 推导了重试次数优化的理论边界，证明超出校准后的合法集合做决策会导致最坏风险飙升到95%以上（n=19、α=0.05时）。

### 关键实验
在9个数据集共12937条prompt的Qwen3-0.6B/4B配对重试实验中，对比Surface基线：
- 单调用成本为0.2个正确答案时，Select将平均净效用从1.19提升到2.59，平均调用次数从4.15提升到9.27，全局失败率稳定保持5%；
- 零成本时，Select保留了满预算调用92.8%的增益，同时每个批次平均节省7.4次调用；
- 覆盖16种排序策略的测试中，Select在64种排序-价格组合下净效用全部高于Surface，全局失败率始终不超过预设阈值。

### 核心结论
共形校准后并非只能使用基线策略，通过共享前缀的约束传播可以在完全不提升全局风险的前提下，大幅拓展可行决策空间提升效用。
