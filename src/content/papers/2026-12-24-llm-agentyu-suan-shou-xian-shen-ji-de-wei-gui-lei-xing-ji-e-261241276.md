---
title: 'Audit Starvation: When Budget-Constrained Oversight of LLM Agents Neglects
  Violation Types, and What Fixes It'
title_zh: LLM Agent预算受限审计的违规类型饥饿问题及修复方案
authors:
- Aymen Fakhreddine
affiliations:
- Independent Researcher, Vienna, Austria
arxiv_id: '2612.41276'
url: https://arxiv.org/abs/2612.41276
pdf_url: https://arxiv.org/pdf/2612.41276
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: LLM Agent安全审计 · 资源分配优化
tags:
- LLM Agent
- AI Safety
- Audit Allocation
- Robust Optimization
- Oversight
one_liner: 发现最大化整体召回的LLM Agent审计策略会忽略部分违规类型，提出鲁棒分配方案平衡召回目标
practical_value: '- 落地LLM Agent合规审计时，不能仅监控整体召回指标，必须新增「最差违规类型召回与随机审计基线对比」指标，避免电商导购/客服Agent的小概率高风险违规（如虚假宣传、违规商品推荐）被完全漏检

  - 多监控器组合审计时，若不同监控器存在互补盲区（如semantic entropy对注入类违规不敏感、LLM judge对模糊要求类违规不敏感），不要直接采用似然比排序策略，易导致盲区对应的违规类型被饥饿

  - 审计预算有限时可按需选择方案：若现有策略的最差类型召回低于随机审计的45%，采用鲁棒LP分配方案；若高于该阈值，使用排序+随机抽样的混合方案即可，工程成本更低

  - 做合规效果评估时，至少保留5%的随机审计样本，既可消除选择偏差，还能准确估计各违规类型的真实召回率'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
LLM Agent落地中普遍采用「廉价自动监控器初筛+有限人工审计」的合规机制，现有基于似然比排序的策略以最大化整体违规召回为目标，未考虑不同违规类型的监控盲区差异与分布差异，容易导致小概率高风险违规被完全漏检，且整体评估指标无法暴露该问题。
### 方法关键点
- 定义审计饥饿：某类违规的召回率低于同预算下随机审计的召回率
- 采用两类互补监控器：semantic entropy（检测生成不确定性）、LLM judge（检测明确规则违反）
- 提出鲁棒LP分配方案：将监控器得分划分为多个strata，通过线性规划最大化最差类型召回，支持调节权重平衡整体召回与最差类型召回
- 对比基线：似然比排序策略、排序与随机审计的混合策略、纯随机审计
### 关键实验
覆盖3个Agent决策场景（酒店预订、餐厅预订、多步跑腿任务）、2个7-8B开源Agent模型，共10800条标注决策数据。10%审计预算下，标准似然比策略对模糊要求类违规的召回仅1.9%~7.5%，远低于随机审计的10%；鲁棒方案可将最差类型召回提升到11.5%~15.2%，仅损失4.8%~5.1%的整体召回；当标准策略的最差类型召回低于随机审计的45%时，鲁棒方案显著优于混合基线，否则混合方案即可满足需求。
### 核心结论
Agent审计不能只看整体召回，必须加入最差违规类型召回与随机审计基线的对比，否则高风险小概率违规会被完全掩盖。
