---
title: 'EviCompose: Budget-Constrained Evidence Composition for Weak-Signal Risk Discovery
  over Long-Span, Cross-Session Histories'
title_zh: EviCompose：长跨度跨会话历史下预算受限的弱信号风险发现方法
authors:
- Xin Chen
- Zhongliang Zhou
- Weipeng Zhang
- Jiaxian Chen
- Sheng Wang
- Jun Xu
- Donghui Wen
- Zhifan Hong
- Lu Chen
- Kecheng Huang
affiliations:
- 北京理工大学珠海校区
- 深圳大学
- 广东智能科学与技术研究院
- 珠海数据创新应用实验室
arxiv_id: '2612.38643'
url: https://arxiv.org/abs/2612.38643
pdf_url: https://arxiv.org/pdf/2612.38643
published: '2026-12-23'
collected: '2026-12-27'
category: LLM
direction: 长上下文处理 · 弱信号风险挖掘
tags:
- Long-Context Processing
- Weak-Signal Detection
- Evidence Composition
- Token Budget Optimization
- Cross-Session Mining
one_liner: 提出可学习证据查询驱动的EviCompose框架，在有限token预算下从跨会话长历史中识别弱风险信号
practical_value: '- 电商用户长周期跨会话行为/咨询历史的弱信号（如投诉、负面意图、高价值需求）挖掘场景，可复用「可学习隐式证据查询+跨片段联合打分」架构，替代现有单片段独立打分的召回策略，解决分散弱信号漏召问题

  - LLM应用的有限token预算下长上下文输入构造，可借鉴「单位token信息价值贪心分配+覆盖度提前停止」策略，无需强制填满上下文窗口，在降低推理成本的同时提升下游任务效果

  - 电商风险巡检、用户流失预警等标签极度稀疏的场景，可复用「全局用户级标签+少量正例证据标注」的弱监督训练范式，大幅降低标注成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
政务服务、电商客服等场景累积了大量长跨度跨会话的用户交互历史，其中高价值弱信号极度稀疏（本次实验中仅0.27%的片段为有效风险证据），同时受限于数据安全要求多采用本地部署，算力和token预算有限。现有长上下文选择/压缩方法要么仅单片段打分丢失证据所需的局部上下文，要么生成摘要损失原文可追溯性，无法兼顾下游任务精度和预算约束。

### 方法关键点
- 将长历史上下文构造建模为预算受限的证据组合问题，联合决策「保留哪些片段作为证据锚点」和「每个锚点保留多少局部上下文」两个耦合任务；
- 用可学习的、基于最新会话条件化的证据查询，将跨会话的相关片段聚合为隐式证据组件，在组件层面联合打分评估信息价值，再映射回原文片段优先级，全程保留原文可追溯性；
- 基于单位token信息价值对「新增锚点」和「扩展锚点上下文」两类操作统一排序，贪心分配预算，达到预设信息覆盖度就提前停止，不强制耗尽token预算。

### 关键实验
在包含23697名用户、74万+片段的真实政务服务数据集上，对比CogLTX、SAGE、LLMLingua等SOTA基线，在512/1K/2K/4K四个token预算下AUPRC均为最优，比最强基线高3.7~5.93个百分点，同时token用量少22.5%~55.2%；在1K预算下，跨会话多交互用户的AUPRC比近期截断法高12.44个百分点。

最值得记住的一句话：有限token预算下的长上下文处理，核心不是尽可能填充更多内容，而是最大化单位token的有效信息密度，集中分散的弱信号反而能显著提升下游任务表现。
