---
title: Context-Triggered Associative Retrieval through Lexical Conditioning
title_zh: 基于词汇条件的上下文触发式关联检索方法
authors:
- Long Wang
arxiv_id: '2611.36936'
url: https://arxiv.org/abs/2611.36936
pdf_url: https://arxiv.org/pdf/2611.36936
published: '2026-11-27'
collected: '2026-11-30'
category: Agent
direction: Agent长时记忆 · 关联检索优化
tags:
- Associative Retrieval
- Agent Memory
- RAG
- Lexical Conditioning
- Dense Retrieval
one_liner: 提出基于词汇分层的关联检索机制，可召回低表面相似但有可迁移价值的关联记忆
practical_value: '- 做Agent长时记忆检索可直接复用硬分层机制：先按BM25切低/高表面相似两层，优先从低相似层按embedding相似度取Top-k，再补高相似层结果，能召回更多跨场景可迁移经验，比如电商客服Agent召回不同品类的同类问题解法

  - 现有RAG效果不佳时可加双通路互补：保留原词汇相似检索通路+关联检索通路，结果去重后共享召回预算，兼顾表面相似和跨场景关联需求，比如电商搜索召回同义词/相关词之外的功能相似商品

  - 软修正校准用2层常数拟合即可：用太细的分箱拟合lexical-similarity基线容易打乱层内有用的embedding排序，2层常数修正既保留层内顺序又有跨层惩罚，工程实现简单性能更稳定'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有RAG与记忆检索依赖全局embedding或词汇相似排序，容易召回表面相似但无迁移价值的内容，漏掉跨场景低表面相似、但存在可复用干预逻辑的关联记忆，无法满足Agent被动关联检索的需求——不需要构造明确查询，仅靠当前上下文就能召回有用的过往经验。
### 方法关键点
- 硬分层检索：以BM25为词汇相似得分，用校准集中位数为阈值切分低/高表面相似两层，给低相似层加固定偏置（大于embedding的[-1,1]范围），保证低层所有样本排序优先级高于高层，层内按frozen embedding的余弦相似度排序，优先取低层Top-k，不足时用高层结果补全
- 软修正检索：拟合词汇得分到embedding得分的基线函数，检索时用embedding得分减去基线值排序，两层常数基线的效果优于细粒度分箱拟合
- 双通路互补：保留原词汇相似检索通路+关联检索通路，结果去重后共享召回预算，兼顾表面相似和跨场景关联需求
### 关键结果
在自建的错峰调度、完成证据恢复两类干预场景的数据集上（共4个上下文、96条历史），硬分层检索在竞争池下召回21/24的相关query-历史对，对比基线中逆BM25仅召回4/24，dense检索、RRF召回为0；共享库场景下硬分层召回13/44低表面相似相关对（BM25召回为0），而BM25召回5/6高表面相似相关对（硬分层召回为0），双通路可覆盖两类需求。
### 核心结论
关联检索的核心不是替代现有相似检索，而是通过调整候选的竞争优先级，把被高表面相似内容挤掉的低相似高价值内容捞回召回池。
