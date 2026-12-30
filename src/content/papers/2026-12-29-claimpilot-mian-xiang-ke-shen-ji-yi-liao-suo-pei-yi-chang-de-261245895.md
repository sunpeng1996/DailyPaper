---
title: 'ClaimPilot: An Agentic System for Auditable Healthcare Claims Anomaly Investigation'
title_zh: ClaimPilot：面向可审计医疗索赔异常调查的智能体系统
authors:
- Xiangyu Wen
- Xuchen Li
- Ronald Hagan
- Ning Wang
- Kaixiong Zhou
affiliations:
- North Carolina State University
- KPMG LLP
arxiv_id: '2612.45895'
url: https://arxiv.org/abs/2612.45895
pdf_url: https://arxiv.org/pdf/2612.45895
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: LLM Agent 多工具协同异常检测
tags:
- LLM Agent
- Anomaly Detection
- Heterogeneous Graph
- Explainable AI
- Tool Use
one_liner: 基于LLM Agent协调多工具，实现可解释可溯源的医疗索赔异常全流程审计
practical_value: '- 电商刷单、广告作弊、推荐系统流量作弊等需审计的违规检测场景，可直接复用「图异常检测+LLM Agent协调多解释工具」的架构，替代仅输出分数的黑盒模型，满足业务可解释、可溯源要求

  - 可借鉴跨视图证据校验逻辑，对异常识别结果匹配统计、时序、业务规则三类互补证据交叉验证，大幅降低误判率，适配虚假交易排查、恶意用户识别等场景

  - Agent多轮交互+自动生成带证据报告的设计，可迁移到内容审核、交易风控等需人工复核的业务，减少人工核对零散数据的成本'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
现有基于异构图的医疗索赔欺诈检测仅输出异常分数，缺乏交互式可解释性，无法融合账单统计、时序特征、政策文本等多源信息，也不能挖掘重复欺诈模式，无法满足审计场景可溯源、可复核的要求。
### 方法关键点
1. 基于公开合成医保记录构建异构图，调用AHEAD、GAD-NR两类图异常检测算法识别异常实体；
2. LLM Agent统一调度检测器归因、统计分析、时序分析、政策模式匹配4类本地解释工具，同时生成全局概念规则总结重复欺诈特征，通过跨视图分析交叉验证异常结论合理性；
3. 支持领域专家通过自然语言交互多轮排查、验证替代解释，自动生成带关联证据的审计报告。
### 关键结果
系统实现异常检测全流程可溯源、可解释，有效降低审计人员证据收集成本，支撑多轮交互式异常复核。
