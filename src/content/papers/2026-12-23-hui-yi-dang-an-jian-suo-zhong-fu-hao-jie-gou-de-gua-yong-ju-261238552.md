---
title: When Does Symbolic Structure Help Retrieval from Meeting Archives? Comparing
  Evidence Gathering and Precedent Search
title_zh: 会议档案检索中符号结构的适用场景：证据收集与判例搜索对比
authors:
- Takumi Yamaguchi
- Kazuki Takasan
- Daisuke Hashimoto
affiliations:
- Woven by Toyota, Inc.
arxiv_id: '2612.38552'
url: https://arxiv.org/abs/2612.38552
pdf_url: https://arxiv.org/pdf/2612.38552
published: '2026-12-23'
collected: '2026-12-27'
category: RAG
direction: RAG记忆结构化 · 多任务检索适配
tags:
- RAG
- Neuro-symbolic
- Dense Retrieval
- Memory Structure
- Meeting Retrieval
one_liner: 提出STAR固定schema结构化记忆框架，明确两类会议检索任务的最优检索架构选择规则
practical_value: '- 针对业务检索场景选型：大范围多维度召回（如用户全生命周期行为证据挖掘、商品全域关联信息聚合）优先选择无结构摘要，高预算下召回上限更高；特定类型匹配需求（如售后问题匹配历史解决方案、Agent相似场景决策判例、同款商品投诉溯源）优先使用固定schema拆分的结构化记忆+对应字段标签，精准度提升更显著

  - 标签设计可复用trick：每个检索标签需搭配1句业务场景相关的描述+原文/原特征的来源校验，不要仅用短标签名，实验显示加描述可让纯标签检索的Recall@1提升34pp以上，效果远优于裸名标签

  - 多通道分数融合选平均余弦：多字段/多模态检索结果融合优先用平均余弦相似度，对比RRF召回率最高可提升10.7pp，MRR也显著更高，实现简单且效果更优

  - 按算力预算动态调优：低token检索预算（<4k）下结构化记忆+标签效果优于无结构文本，高预算（>24k）下无结构文本的密集检索效果更好，可根据业务算力成本灵活切换架构'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
企业级档案RAG存在两类典型检索需求：一是跨文档的大范围证据收集，二是仅基于当前场景和任务的历史判例匹配；现有无结构摘要容易混淆场景、动作、结果语义，开放schema知识图谱抽取成本高且无固定类型边界，两类需求的最优检索架构缺乏明确的量化对比依据。
### 方法关键点
- 提出固定schema、内容开放的神经符号记忆框架STAR，将每个片段拆分为Situation（场景）、Task（任务）、Action（动作）、Result（结果）4个字段，写入时单独为S、T字段抽取带1句描述+原文引用校验的概念标签
- 对比17种检索配置，覆盖纯文本、纯标签、文本+标签三类，匹配方式分直接文本匹配、标签MaxSim匹配、标签到标签T2T匹配三类
- 对比平均余弦融合与RRF两种融合策略，检索预算覆盖4k、12k、24k token三个档位
### 关键实验结果
- 数据集：ICSI 55场公开会议共1145个片段，搭建两类任务benchmark：证据收集（33个query）、判例检索（28个query）
- 证据收集任务（24k token高预算）：无结构摘要的密集检索获得最高召回40.13%，比STAR结构化方案高6.09pp；BM25/混合检索下两类方案差异<1pp
- 判例检索任务：STAR S/T标签+T2T匹配+文本融合方案获得最高Recall@1 88.10%，比纯无结构文本高25pp，比无类型标签高14.29pp；交换S/T字段匹配会导致Recall@1下降21~24pp
### 核心结论
符号结构的收益高度依赖任务类型与检索预算，没有通用最优架构，特定字段匹配需求用结构化schema，大范围泛召回用无结构文本
