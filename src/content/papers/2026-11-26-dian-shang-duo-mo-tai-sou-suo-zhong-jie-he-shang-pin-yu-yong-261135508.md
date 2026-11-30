---
title: 'From Visual Similarity to Exact Match: Joint Mining of Product and User Interactions
  for VLM Ranking in E-commerce Multimodal Search'
title_zh: 电商多模态搜索中结合商品与用户交互的VLM精确匹配排序方法
authors:
- Qing Liu
- Lianyu Du
- Qiuyu Zhao
- Zenghui Sun
- Xu Chen
- Jinsong Lan
- Xiaoyong Zhu
- Bo Zheng
affiliations:
- Taobao & Tmall Group of Alibaba
arxiv_id: '2611.35508'
url: https://arxiv.org/abs/2611.35508
pdf_url: https://arxiv.org/pdf/2611.35508
published: '2026-11-26'
collected: '2026-11-30'
category: RecSys
direction: 多模态搜索 · 重排优化
tags:
- Multimodal Search
- Reranking
- MLLM
- RAG
- E-commerce
- Attribute Mining
one_liner: 提出REM三阶段框架，结合行为感知属性与分层重排提升电商图搜精确匹配效果
practical_value: '- 可复用特权信息蒸馏范式：离线用搜索/过滤行为+商品内容训练LLM教师，蒸馏出仅依赖商品内容的属性挖掘模型，无需线上依赖行为特征，覆盖冷启商品

  - 可直接落地的MLLM幻觉抑制技巧：query属性预测时用RAG检索同类历史交易query的属性候选集，约束MLLM从候选选值，无需复杂prompt工程即可大幅提升准确率

  - 低overhead重排架构：按意图簇离线预训练排序策略，线上仅查表执行分层融合，无额外模型推理开销，兼容现有搜索pipeline

  - 可复用的属性加权方法：用AVF-IPF给属性匹配分加权，兼顾全局稀有性和局部区分度，比固定权重的属性匹配效果更优'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
电商图搜现有方案仅依赖全局视觉相似性排序，无法区分外观相近但核心属性（容量、材质、型号）存在本质差异的商品，用户需手动筛选导致转化效率低；同时现有属性挖掘方案要么依赖预定义固定属性，要么受行为稀疏问题影响，无法兼顾决策相关性与事实正确性。

### 方法关键点
- 离线属性挖掘：LLM教师融合供给侧（商品/SKU标题、类目属性）与需求侧（搜索/过滤行为）特权信息，输出决策相关的有效属性KV对，蒸馏给仅输入商品内容的学生模型，线上推理无需行为特征，覆盖零行为冷启商品
- Query属性预测：用RAG召回Top10相似历史交易query的属性候选集，约束MLLM从候选中选择query核心属性，避免自由生成幻觉，对齐商品侧属性schema
- 分层重排：按意图簇离线预生成排序策略，用AVF-IPF加权属性匹配分，再按意图调整视觉相似/属性匹配的优先级分层融合，最后用个性化CTR/CVR分做 tie-breaker，线上仅查表无额外模型调用

### 关键实验
在淘宝8000+类目数据集验证，离线属性挖掘Key F1达93.6，零行为商品Pair F1仅比头部商品低2.8pp；query属性预测加RAG后F1从82.11%提升到89.25%；人工评估Top1精确匹配率提升5.54pp；线上A/B测试交易数提升2.16%，GMV提升4.11%。

### 核心结论
交互日志可作为离线特权监督信号而非线上必选特征，统一的可执行属性表示可以打通商品理解、query理解、排序三个环节的语义鸿沟。
