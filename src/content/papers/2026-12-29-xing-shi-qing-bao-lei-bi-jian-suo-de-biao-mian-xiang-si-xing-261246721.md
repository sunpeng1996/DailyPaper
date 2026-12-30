---
title: 'The Surface-Similarity Bias in Mind and Machine: A Two-Stage Test of Analogical
  Retrieval in Criminal Intelligence Reports'
title_zh: 刑事情报类比检索的表面相似性偏差验证及两阶段优化方案
authors:
- Fabiano C. Rocha
affiliations:
- Georgia Institute of Technology
arxiv_id: '2612.46721'
url: https://arxiv.org/abs/2612.46721
pdf_url: https://arxiv.org/pdf/2612.46721
published: '2026-12-29'
collected: '2026-12-30'
category: RAG
direction: RAG检索优化 · 结构匹配重排
tags:
- Surface Similarity Bias
- Analogical Retrieval
- RAG
- LLM Re-ranking
- Embedding Search
one_liner: 验证embedding检索存在类人表面相似性偏差，提出两阶段LLM重排方案提升结构匹配案例召回率
practical_value: '- 电商场景下的同类案例检索（如商家违规判罚、售后工单处理、刷单模式识别）可复用该两阶段架构：第一阶段embedding召回Top20保证宽召回，第二阶段提取无实体的流程特征做匹配，避免仅召回表面相似的无效案例

  - 召回阶段优先采用文档最高段落相似度而非平均相似度排序，本文实验显示该方案可将结构匹配案例的召回率从50%（平均得分）提升到80%（最高段落得分）

  - 涉及敏感数据的RAG系统可参考本地部署方案：用开源轻量embedding模型+本地量化大模型重排，既满足数据保密要求，又能保证检索效果'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
刑事情报分析需召回作案手法（MO）高度相似的历史案件辅助判断，但人类天然存在表面相似性偏差，优先召回名称、地点等表面特征匹配的案例，忽略结构层面的作案模式匹配；现有基于embedding的检索系统（包括RAG）也存在同类偏差，核心结构相似案例易被漏召，直接影响分析结论准确性。
### 方法关键点
- 参考认知科学MAC/FAC模型设计两阶段检索管道：第一阶段用snowflake-arctic-embed做embedding召回，取Top20候选保证召回率；第二阶段用本地量化的Qwen3.8 27B做结构重排，先提取每个报告的无实体MO步骤，再匹配目标与候选的步骤重合度排序，最终输出Top7结果。
- 构造100篇合成刑事情报报告语料，每个目标案件预埋3类标注匹配案例：字面相似（LS，表面+结构匹配）、真类比（TA，仅结构匹配）、仅表面相似（MA，仅表面匹配），可直接验证检索排序的准确性。
### 关键实验结果
对比embedding直接输出Top7的baseline，两阶段方案将TA类结构匹配案例的Top7召回率从30%提升到70%；第一阶段embedding召回中100%的MA案例排序高于TA案例，20%的TA案例直接在召回阶段被漏召，无法被后续阶段修复；第二阶段87.5%进入重排的TA案例被排到Top3。
### 核心结论
类比案例一旦在召回阶段丢失，后续任何重排方案都无法将其找回，RAG系统不能完全依赖embedding单路召回。
