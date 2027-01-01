---
title: 'Arena-OM: Agent Harness for Ontology Matching Evaluation'
title_zh: Arena-OM：面向本体匹配评估的智能体Harness平台
authors:
- Zhangcheng Qiang
affiliations:
- Australian National University
arxiv_id: '2612.50420'
url: https://arxiv.org/abs/2612.50420
pdf_url: https://arxiv.org/pdf/2612.50420
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 本体匹配评估 · LLM Agent框架
tags:
- LLM Agent
- Ontology Matching
- Evaluation Framework
- Function Calling
- Model Context Protocol
one_liner: 基于LLM Agent与harness工程构建自动化统一本体匹配评估平台，效果接近人工评估
practical_value: '- 多模型/多系统统一评估场景可借鉴「function calling调用内部评估基准+MCP对接异构外部系统」的分层架构，大幅降低不同技术栈系统的适配成本，可直接复用在电商召回/排序模型AB测平台、广告投放系统效果对比平台的设计中

  - Agent执行标准化流程类任务时，可采用蒸馏行业SOP的skill引导工作流，替代硬编码规则，既保证流程规范性，又可灵活适配不同场景需求，适合推荐系统自动化效果验收、合规校验等流程的Agent化改造

  - 跨系统对比评估场景可复用SSOT（单一数据源）设计原则，统一数据集、评估指标的唯一入口，避免不同系统自带评估逻辑导致的结果偏差，保障评估公平性和可复现性'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有本体匹配（OM）系统覆盖传统逻辑型、ML驱动型、LLM Agent型三类，开发语言、配置逻辑差异极大，传统评估平台适配成本高、仅支持传统OM系统，无法实现不同类型系统的公平对比，人工评估效率低、可复现性差，亟需自动化、统一的OM评估方案。

### 方法关键点
- 整体采用Agent Harness架构，基于LLM Agent实现自主规划执行评估流程，内置短/长期记忆模块分别存储会话和评估结果
- 分层资源访问设计：内部数据集、评估标准通过function calling调用，遵循SSOT原则保证所有参评系统使用统一基准；异构外部OM系统通过语言无关的MCP协议对接，配套通用适配器最小化参评系统改造成本
- 评估工作流通过蒸馏行业SOP的skill引导，避免LLM知识偏差，保证流程符合OM评估规范
- 采用Docker隔离内部资源与外部参评系统，支持一键部署、多版本管理

### 关键结果
在OAEI 2025评测数据集上验证：解剖学赛道11个不同类型OM系统的评估结果与人工评估的平均绝对误差MAD<0.01，最大偏差CD<0.02；Agent-OM在8个赛道共42个数据集的评估结果与人工评估的Jaccard距离JD<0.05，一致性极高。

### 核心洞见
跨系统统一评估的核心是将内部基准与外部系统解耦，用标准化协议对接异构系统，用Agent实现流程自动化，可在大幅降低人工介入成本的同时保证评估公平性。
