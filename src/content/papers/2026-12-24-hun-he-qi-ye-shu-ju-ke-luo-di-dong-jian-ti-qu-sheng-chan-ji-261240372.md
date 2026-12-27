---
title: 'Deriving Actionable Insights from Hybrid Enterprise Data: An LLM-Augmented
  Analytics Framework at Production Scale'
title_zh: 混合企业数据可落地洞见提取：生产级LLM增强分析框架
authors:
- Anantharaman Janakiraman
affiliations:
- Expedia Group
arxiv_id: '2612.40372'
url: https://arxiv.org/abs/2612.40372
pdf_url: https://arxiv.org/pdf/2612.40372
published: '2026-12-24'
collected: '2026-12-27'
category: LLM
direction: LLM企业级应用 · 混合数据分析
tags:
- LLM
- Production Framework
- Hybrid Data
- Offline Extraction
- Semantic Retrieval
one_liner: 提出离线结构化提取+查询时路由计算的生产级LLM增强框架，支持混合企业数据问答
practical_value: '- 混合多源数据（如电商用户客服对话+订单结构化数据）分析可复用「离线LLM结构化提取+落库+查询时精确计算」的架构，避免RAG全量检索的算力浪费和统计误差

  - 大模型生成回答的数值可信度优化可复用「先由数据引擎输出精确统计值、再让LLM仅做自然语言转述」的逻辑，大幅降低幻觉率

  - 生产级LLM应用可增加query路由层，将不同类型的用户问题分发到SQL生成、语义检索等不同模块，适配多场景需求'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
企业会话数据为结构化元数据+非结构化文本的混合形态，现有Text-to-SQL无法处理非结构化信息，RAG仅能基于少量召回片段回答，无法支持全量匹配数据的精确统计类查询需求。

### 方法关键点
1. 离线批处理管道用Schema约束的LLM分析全量会话，输出转为结构化列存入版本化合规数据集；
2. 查询时先由LLM分类器将自由问题映射到对应分析逻辑与过滤条件，数据引擎完成精确统计计算，最终LLM仅基于计算结果做自然语言转述；
3. 框架支持问题路由到企业数仓受限SQL生成、层级邮件分析模块，同时包含自适应语义检索层。

### 关键结果
在159万条业务会话的生产部署中，99个真实用户问题的分类器准确率达93.9%；生成回答中3595个数值声明的可追溯率达99.2%，远高于对比方案的40.7%；中位响应时间为56秒。
