---
title: Evaluation Targets, Source Composition, and Candidate Limits in FEVER Retrieval
title_zh: FEVER检索中的评估目标、来源构成与候选限制
authors:
- Takahiro Tsuchiya
affiliations:
- Kyoto University of Foreign Studies
arxiv_id: '2612.46836'
url: https://arxiv.org/abs/2612.46836
pdf_url: https://arxiv.org/pdf/2612.46836
published: '2026-12-29'
collected: '2026-12-30'
category: Eval
direction: 检索系统评估 · 事实验证场景
tags:
- FEVER
- BM25
- MiniLM
- Rank Fusion
- Evidence Retrieval
- Cross-encoder
one_liner: 量化FEVER证据检索场景下召回排序融合策略的效果上限与误差来源
practical_value: '- RAG多召回源融合可采用reciprocal rank fusion结合BM25与语义召回结果，大幅提升命中效率，同时需调整权重降低原有召回结果的损失

  - 多源召回后取Top50候选用cross-encoder重排，可在控制算力成本的前提下最大化准确率，适配电商商品检索、Agent工具结果排序场景

  - 重排后未命中的badcase优先恢复被丢弃的融合候选，比盲目优化排序模型ROI更高，可复用在搜索召回、query改写的优化流程'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
事实验证、RAG等场景中，不同检索召回排序策略的效果上限、误差来源缺乏清晰量化，难以指导业务选型与优化
### 方法关键点
在FEVER数据集上，评估BM25、MiniLM两种召回策略，以及reciprocal rank fusion、cross-encoder重排的组合效果，以Top5文本窗口覆盖至少一组完整标注证据为成功判定标准
### 关键结果数字
1. 109810条训练样本中，MiniLM比BM25多命中2478条，优势完全来自共享页面/重复文本的样本组；
2. 融合两者Top50结果新增9418条命中，但比单独BM25损失3478条，其中1972条损失不可避免；
3. 13332条验证样本中，融合候选经cross-encoder重排后命中从5705提升至7924，剩余失败中仅718条可通过优化现有候选排序解决，547条可通过恢复丢弃候选解决，剩余4143条为召回源覆盖不足导致
