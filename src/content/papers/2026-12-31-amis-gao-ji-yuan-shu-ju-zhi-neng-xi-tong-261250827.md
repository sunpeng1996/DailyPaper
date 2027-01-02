---
title: 'AMIS: Advanced Metadata Intelligent System'
title_zh: AMIS：高级元数据智能系统
authors:
- Ala Eddine Laouir
- Fatiha Idmhand
- Sabine Loudcher
- Melanie Bouland
- Andres Echavarria Pelaez
- Ioana Galleron
- Ameni Guizani
- Roxana Patras
- Constantin Rachita
- Simone Rebora
affiliations:
- CNRS, France
- Université de Poitiers, France
- Université Lyon 2, France
- Université Sorbonne Nouvelle, France
- University of Verona, Italy
arxiv_id: '2612.50827'
url: https://arxiv.org/abs/2612.50827
pdf_url: https://arxiv.org/pdf/2612.50827
published: '2026-12-31'
collected: '2027-01-02'
category: LLM
direction: LLM辅助元数据生成 · 本体引导推理
tags:
- LLM
- Ontology Reasoning
- RAG
- Metadata Extraction
- Human-in-the-loop
one_liner: 提出融合本体引导推理、RAG与人在回路的LLM元数据生成系统AMIS，小开源模型准确率达90.4%
practical_value: '- 可复用「本体作为推理结构」的设计思路，将电商商品/内容类目属性、业务规则直接作为LLM推理的调度依据，减少prompt工程调试成本

  - 人在回路+RAG的架构可迁移到电商商品元数据自动补全、广告素材标签标注、内容合规审核场景，大幅降低人工成本

  - 小开源模型结合领域规则即可达到高准确率的结论，可降低业务侧大模型部署的推理成本与数据泄露风险'
score: 6
source: arxiv-cs.IR
depth: abstract
---

### 动机
数字人文领域文献元数据生成长期依赖人工，效率极低；现有自动生成方案默认元数据可从文档内部提取，不适用于缺乏对应信息的文学、历史类文献，无法满足FAIR可检索原则的要求。
### 方法关键点
1. 以CAO_CRM本体作为推理调度核心，根据语义实体的定义、属性、生命周期时序动态决定LLM的查询内容、顺序与上下文输入；
2. 融合多类RAG机制从外部数据源补充元数据，同时保留人在回路机制，所有生成结果由用户最终确认；
3. 轻量化架构支持小参数开源模型部署，降低落地成本。
### 关键结果
仅使用小参数量开源模型即可实现90.4%的元数据生成准确率。
