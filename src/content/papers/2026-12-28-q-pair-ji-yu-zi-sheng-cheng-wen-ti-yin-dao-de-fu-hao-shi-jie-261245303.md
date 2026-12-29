---
title: 'Q-PAIR: Questions as Predictions for Acquiring and Integrating Relational
  Evidence in Symbolic World Models'
title_zh: Q-PAIR：基于自生成问题引导的符号世界模型构建与多跳问答框架
authors:
- Aniruddha Chattopadhyay
- Ashraf Abdul-Muumin
- Kaushik Roy
affiliations:
- PVX Partners
- The University of Alabama
arxiv_id: '2612.45303'
url: https://arxiv.org/abs/2612.45303
pdf_url: https://arxiv.org/pdf/2612.45303
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Agent 符号世界模型 · 多跳问答证据整合
tags:
- World Model
- Knowledge Graph
- Multi-hop QA
- Question Generation
- RAG
one_liner: 提出Q-PAIR框架，通过自生成问题引导符号世界模型构建与跨文档证据整合，提升多跳问答效果
practical_value: '- 可借鉴自生成缺失信息问题的思路，在电商用户/商品冷启动场景下，自动生成待补全的属性问题，引导后续行为数据定向采集，提升表征质量

  - 知识图谱检索的「按可回答问题索引事实」trick可直接复用，给电商知识库三元组绑定生成的潜在用户query，多跳场景可提2.7~2.9个点准确率

  - 跨视图实体关联检索可迁移到多模态商品召回，将商品属性、评价、销量分为独立视图，通过共享ID跨视图跳转，连通查询可提3.6~4.6个点准确率'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
多跳问答场景下Agent需要跨文档整合事实回答用户问题，现有知识图谱构建方法缺乏对缺失信息的预判，容易漏采相关证据、跨文档关联效率低，且传统检索方式难以匹配用户隐式关联的查询需求，亟需更高效的符号世界模型构建与证据整合范式。

### 方法关键点
- 构建符号世界模型时，LLM每处理完一批文档就生成最多3个关于实体缺失属性的开放问题，作为对后续文档将出现相关信息的预测，引导后续证据采集
- 每个事实按其可回答的问题建立索引，用户查询时同时匹配事实向量和问题索引，扩大召回范围
- 按关系语义相似度将知识图谱分为12个独立视图，检索时支持跨视图的共享实体关联跳转，实现跨片段证据整合
- 设计对照实验区分「预测准确率提升」和「选择性证据采集带来的提升」，避免评估偏差

### 关键实验
在609篇时序新闻、MuSiQue、2WikiMultiHopQA数据集上测试，对比无问题引导的知识图谱构建、稠密文本检索、直接三元组提取等基线：问题引导下自生成问题的后续事实匹配率比对照组高7.9个点；按问题索引事实的方式在MuSiQue和2Wiki上分别提升2.9、2.7个点准确率；跨视图关联检索对证据连通的查询分别提升4.6、3.6个点准确率。

**最值得记住的一句话**：让Agent主动预判需要的信息并定向采集，比被动接收所有信息后再检索的效率和效果都更好。
