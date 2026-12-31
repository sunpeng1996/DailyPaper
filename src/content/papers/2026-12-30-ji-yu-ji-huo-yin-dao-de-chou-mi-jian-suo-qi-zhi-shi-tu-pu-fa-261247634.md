---
title: Query Expansion with Knowledge Graphs via Activation Steering in Dense Retrievers
title_zh: 基于激活引导的稠密检索器知识图谱查询扩展方法
authors:
- Seungwon Ha
- Mujeen Sung
- Donghee Choi
affiliations:
- Pusan National University
- Kyung Hee University
arxiv_id: '2612.47634'
url: https://arxiv.org/abs/2612.47634
pdf_url: https://arxiv.org/pdf/2612.47634
published: '2026-12-30'
collected: '2026-12-31'
category: QueryRec
direction: 查询扩展 · 激活引导+知识图谱
tags:
- QueryExpansion
- KnowledgeGraph
- ActivationSteering
- DenseRetrieval
- QueryDrift
one_liner: 无需训练的KG查询扩展方法，通过激活引导注入知识降低查询漂移
practical_value: '- 做电商搜索查询扩展时，可复用知识单元打分+加权激活引导的范式，替代直接拼接扩展文本，降低查询漂移，提升召回鲁棒性

  - 若使用开源稠密检索模型，可直接复用该方法的 steering vector 构造逻辑，无需重新训练检索模型，仅需少量开发即可上线

  - 多跳召回场景（如用户问「华为Mate70适用的无线耳机价格」），可借鉴KG单跳遍历+知识单元聚合的逻辑，补充查询未提及的关联实体知识

  - 对召回效果稳定性要求高的场景，可复用其鲁棒性优化思路：低分值知识单元直接过滤，无有效知识时不做扩展，保留原始查询结果'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有基于KG的查询扩展方法普遍将知识拼接为文本追加到查询后，或直接插值嵌入，易稀释原始查询意图导致查询漂移，效果不稳定，大量查询性能反而下降；现有激活引导方法需训练稀疏自编码器，且无法注入查询专属的KG知识，适配性差。

### 方法关键点
- 全程无需训练：检索器和LLM全程冻结，无需修改现有文档索引，仅在查询侧做推理优化
- 知识处理流：先召回与查询相似的25条KG三元组，做单跳遍历补充关联实体知识，再将关联三元组聚合为不超过3条的知识单元，用LLM对每个单元做1-5分的有用性打分，低分单元直接过滤
- 激活引导逻辑：每个知识单元通过对比正负样本构造专属 steering vector，按LLM打分加权求和后，加到检索器指定层的查询隐状态上，不修改原始查询文本

### 关键结果
在4个基准数据集、4个稠密检索器（BGE-large、Qwen3-Embedding 0.6B/4B/8B）上验证，对比11个基线方法，KG-Steer在12/16的设置下取得最优检索指标，12/16的设置下取得最优鲁棒性指数，相比同知识直接拼接的方案，平均Recall@5提升7%以上，鲁棒性提升110%以上。

最值得记住的结论：查询扩展的效果不仅取决于加入的知识内容，更取决于知识与原始查询的融合方式。
