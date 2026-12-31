---
title: 'ATLAS - Actionable Topic Learning At Scale: Distilling LLM Expertise into
  Actionable Insights'
title_zh: ATLAS：大规模可落地主题学习系统，将LLM能力蒸馏为可复用洞察
authors:
- Jay Desai
- Srinivasan H. Sengamedu
affiliations:
- Amazon
arxiv_id: '2612.47363'
url: https://arxiv.org/abs/2612.47363
pdf_url: https://arxiv.org/pdf/2612.47363
published: '2026-12-29'
collected: '2026-12-31'
category: LLM
direction: LLM主题挖掘 · 知识蒸馏
tags:
- TopicModeling
- KnowledgeDistillation
- ActiveLearning
- LLM-as-Judge
- T5
one_liner: 结合无监督聚类与LLM迭代引导，蒸馏出低成本高准确率的可复用开放词汇主题分类模型
practical_value: '- 电商用户评论、客服会话、搜索query的主题挖掘场景可直接复用ATLAS架构，相比全量LLM打标成本降低71~213倍，输出固定模型推理结果完全确定，适合大规模离线分析生产落地

  - 最低置信度采样的主动学习策略可迁移至所有LLM蒸馏小模型场景：每次仅选小模型最不确定的样本送LLM标注，用最少LLM调用量快速提升小模型精度，大幅降低标注成本

  - 多分辨率主题输出设计可复用：单次训练输出细粒度子主题/中粒度/粗粒度三层标签，匹配不同业务需求（如客服问题归因用细粒度，大盘趋势分析用粗粒度），无需重复训练

  - 无标注场景下可复用跨模型LLM-as-Judge评估范式，使用不同家族的LLM做评估减少单模型自增强偏差，降低人工标注成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
传统无监督主题模型（如BERTopic）输出标签泛化、不符合领域语义需求，全量调用LLM给大规模语料打主题标签成本随语料规模线性增长，且输出非确定，无法满足生产环境一致、低成本、可落地的主题分析需求。
### 方法关键点
- 三阶段流水线：第一阶段用BERTopic做初始聚类，LLM基于簇内代表文档生成初始主题标签，自动合并语义重复簇；第二阶段迭代优化：训练T5分类器学习当前标签，用固定LLM Judge在held-out验证集上评估精度，未达阈值则选最低置信度样本送LLM修正标签，重训T5直到精度达标；第三阶段可选LLM合并主题生成三层粒度主题树。
- 采用生成式T5作为分类器，支持开放词汇标签，无需预定义标签体系，新增主题无需修改模型架构。
### 关键实验
在AG News、DBpedia、Sentiment140三个数据集（1K~500K文档规模）验证：迭代优化后LLM判定标签精度比初始无监督基线高+17.7pp，跨模型家族（Llama 4、GLM5）独立验证精度平均提升+10pp；推理成本比全量LLM打标低71~213倍，500K结构化文档处理耗时不到1小时；细粒度主题数量比同类方案TnT-LLM高近10倍，Topic Actionability Score 6.17 vs 5.38（p<0.001）。
### 核心结论
LLM在主题挖掘场景下更适合做训练阶段的"专家引导者"而非推理阶段的"打标工具"，用小模型蒸馏LLM的语义判断能力是兼顾成本、确定性、效果的最优落地路径
