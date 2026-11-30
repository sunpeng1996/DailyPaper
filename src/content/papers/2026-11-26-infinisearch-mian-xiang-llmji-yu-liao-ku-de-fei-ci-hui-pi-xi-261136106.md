---
title: 'InfiniSearch: Retrieval from LLM-Scale Corpora Beyond Lexical Matching'
title_zh: InfiniSearch：面向LLM级语料库的非词汇匹配检索系统
authors:
- Mattes Ruckdeschel
- Toine Bogers
- Anna Rogers
affiliations:
- IT University of Copenhagen
arxiv_id: '2611.36106'
url: https://arxiv.org/abs/2611.36106
pdf_url: https://arxiv.org/pdf/2611.36106
published: '2026-11-26'
collected: '2026-11-30'
category: RAG
direction: 万亿级语料检索 · 字节后缀数组优化
tags:
- Retrieval
- Byte Suffix Array
- Query Expansion
- LLM
- RAG
- Large Corpus
one_liner: 基于字节后缀数组+LLM关键词扩展实现万亿token级语料的可扩展非精确匹配检索
practical_value: '- 电商站内长尾query召回可复用「LLM关键词扩展+CNF逻辑查询组合」方案，解决无精确匹配的冷启动商品/内容召回问题，无需改动现有倒排索引架构即可落地

  - 超大规模商品/用户行为语料的合规检查、重复内容识别场景，可复用BSA+轻量语义过滤架构，TB级语料下检索成本仅为全量稠密向量索引的1/3以下

  - 电商Agent的RAG召回模块可借鉴动态查询预算策略，根据关键词热度自动调整AND/OR查询组合，平衡召回率和latency，避免热门词召回过载'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
LLM训练语料规模已达万亿token级，传统检索器要么无法支撑该量级的存储和查询效率，要么仅支持严格词汇匹配，无法满足训练数据溯源、memorization分析、超大规模语料RAG等需求；Byte Suffix Arrays（BSA）虽支持万亿级语料的毫秒级n-gram匹配，但仅支持精确词汇匹配，召回率极低，无法适配自然语言查询的语义多样性。

### 方法关键点
- 关键词扩展层：用LLM从query提取核心实体，生成5个同义词扩展+10个关联术语，兼顾召回率和鲁棒性，Claude-Opus 4.6扩展效果最优，平均召回达85.0%，CVaR（最差10%query的平均召回）达0.454，显著优于其他开源模型。
- CNF查询构造层：优先构造2-term AND逻辑查询，支持大小写兼容、多词实体最大间距10token的模糊匹配，动态设置召回文档预算B=40000，根据术语热度自动调整查询组合，平衡检索特异性和延迟。
- 三级检索pipeline：第一阶段用infini-gram BSA做粗召回，第二阶段用all-MiniLM-L6-v2语义过滤到Top1000，第三阶段用交叉编码器重排，无需GPU即可部署。

### 关键实验
- 基准测试：TREC RAG 2024测试集上NDCG@10达0.54，优于BM25（0.47）和带扩展的BM25（0.52）；BEIR事实检索类任务NDCG@10最高达0.838，超过SPLADE、Contriever等主流检索器。
- 扩展性验证：支撑4.6T token（22.4TB）的OLMo2训练语料检索，较仅支持精确匹配的语料溯源工具OlmoTrace，相关文档排名提升46位以上。

最值得记住的一句话：超大规模语料检索的最优解不是一味依赖稠密向量索引，而是「可扩展的精确匹配索引+轻量LLM语义扩展+低成本后过滤」的组合架构，可在成本可控的前提下兼顾规模、效率和语义匹配能力。
