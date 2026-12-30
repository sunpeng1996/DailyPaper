---
title: Variance Reduction in LLM Evaluation via Unbiased Adaptive Allocation
title_zh: 基于无偏自适应分配的LLM评估方差降低方法
authors:
- Hao Hu
- Xander Xu
- Jin Hao
- Jia Li
affiliations:
- Tsinghua University
- Alibaba Group
arxiv_id: '2612.43785'
url: https://arxiv.org/abs/2612.43785
pdf_url: https://arxiv.org/pdf/2612.43785
published: '2026-12-26'
collected: '2026-12-30'
category: Eval
direction: LLM评估 · 自适应采样优化
tags:
- LLM Evaluation
- Variance Reduction
- Adaptive Sampling
- Unbiased Estimation
- Neyman Allocation
one_liner: 提出基于IRT的三阶段多模型Neyman分配方案MMNA，固定预算下降低LLM评估方差
practical_value: '- 做Agent/LLM4Rec离线效果评估时，可复用MMNA采样策略，在固定API调用预算下降低评估MSE，节省成本

  - 多模型对比场景（如不同LoRA微调的推荐生成模型选型），可借鉴三阶段IRT联合建模方法提升方差估计精度，减少冷热启动场景的评估误差

  - 动态权重调整策略可迁移到A/B测试分流采样场景，在保持无偏性的前提下降低组间指标方差'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
LLM/Agent评估存在响应随机性、重复采样成本高的痛点，固定预算下评估方差控制难度大；传统Neyman分配依赖初始探索采样估计方差，预算紧张时估计误差大，且常规加权方案易出现item内权重不均、无偏性难保障问题。
### 方法关键点
提出多模型Neyman分配（MMNA）三阶段方案：基于IRT联合建模评估item与待评估模型，提升方差估计准确率；搭配动态加权策略，在严格保留无偏性的前提下缓解item内权重失衡问题。
### 关键结果
单item采样预算仅8的严苛条件下，冷热启动场景中MMNA相比最优基线平均降低MSE超10%，相比均匀采样降低MSE约20%
