---
title: 'GraphRAG Without a Graph Database: Dual-Index Triplet Retrieval on a Standard
  Search Engine'
title_zh: 无需图数据库的GraphRAG：基于标准搜索引擎的双索引三元组检索
authors:
- Yeongji Noh
- Mintae Kim
- Youngsub Han
- Byoung-Ki Jeon
- Sangyeob Lee
affiliations:
- LG Uplus, South Korea
arxiv_id: '2612.40121'
url: https://arxiv.org/abs/2612.40121
pdf_url: https://arxiv.org/pdf/2612.40121
published: '2026-12-24'
collected: '2026-12-26'
category: RAG
direction: RAG检索优化 · 无图数据库GraphRAG
tags:
- GraphRAG
- Dual-index Retrieval
- Knowledge Triplet
- RAG Optimization
- OpenSearch
one_liner: 复用现有文本搜索引擎的双索引架构实现无图数据库的GraphRAG，性能优于部分图遍历SOTA
practical_value: '- 现有已落地Elasticsearch/OpenSearch的RAG系统无需新增图数据库，仅需新增1个三元组索引即可实现类GraphRAG能力，仅增加0.3-0.9%的检索
  latency，落地成本极低

  - 三元组不要内联到原文本chunk，也不要和原文本混在同一个索引，必须单独建索引并分配独立召回配额，才能拿到正向收益，混建方案反而会低于纯文本基线

  - 电商客服、商品属性咨询类Agent场景可优先复用该方案，三元组对多跳属性对比类query的准确率提升最明显，可搭配简单query路由（如短查询走纯文本）规避效果损耗

  - 预算有限的场景可先用细粒度句子索引替代三元组索引，能拿到约60%的双索引收益，省去LLM抽取三元组的成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
已落地成熟文本搜索引擎的业务团队，为了获得GraphRAG的多跳检索收益额外部署图数据库、适配图遍历算法的改造和运维成本过高，亟需低侵入的落地方案。
### 方法关键点
- 离线通过LLM从源文档抽取(S,R,O)三元组，verbalize为短文本后独立构建索引，与原有文本索引部署在同一套标准搜索引擎（如OpenSearch/Elasticsearch）集群，无额外基础设施
- 在线query并行分发到两个索引，均复用现有混合检索链路（BM25 + dense embedding + reranker），召回结果去重合并后送入回答LLM，无图检索相关特殊算子
- 采用不对称召回配额：文本索引召回10条，三元组索引召回30条（单三元组平均仅49token，总context占比不到10%）
### 关键结果
在5个测试数据集上开展实验，对比基线为纯文本RAG、图遍历SOTA HippoRAG2：自研26K条韩语客服知识库上，recall@10较纯文本基线提升9.1pp，回答准确率平均提升4.6pp，检索 latency仅增加0.3-0.9%；MultiHop-RAG数据集上，端到端准确率较同配置HippoRAG2高1.82pp（Qwen3.5）/4.83pp（Llama-3.1-8B）；5个数据集中4个取得正向收益，仅电商ESCI数据集掉点0.69pp。
### 核心结论
决定三元组收益的核心变量不是三元组质量，而是其存储检索形式——单独建索引并分配独立召回配额才能拿到全部收益，内联到原文本或与文本混建索引甚至会带来负向效果。
