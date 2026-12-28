---
title: 'Event-ReHead: Event-Aware Head Retrieval and Memory-Augmented Streaming Video
  Understanding'
title_zh: Event-ReHead：事件感知头检索与记忆增强的流式视频理解
authors:
- Jinhu Fu
- Jiachen Lei
- Yan Bai
- Fufangchen Zhao
- Yihang Lou
- Jiahong Wu
- Xiangxiang Chu
affiliations:
- AMAP, Alibaba Group
- Peking University
arxiv_id: '2612.38729'
url: https://arxiv.org/abs/2612.38729
pdf_url: https://arxiv.org/pdf/2612.38729
published: '2026-12-23'
collected: '2026-12-28'
category: Multimodal
direction: 多模态理解 · KV-cache检索优化
tags:
- VLM
- KV-cache
- Video Understanding
- Retrieval
- Memory Augmentation
one_liner: 提出免训练Event-ReHead框架，将事件语义引入KV-cache检索提升流式视频理解性能
practical_value: '- 免训练的KV-cache语义重组思路可直接迁移到流式直播/短视频内容理解场景，无需微调大模型即可降低时延提升长视频检索精度

  - 事件骨架的紧凑时序表征方法可用于电商直播内容的实时事件打标，为直播间商品推荐、用户兴趣建模提供低开销的时序特征

  - 查询感知的注意力头选择策略可复用在多模态RAG系统中，提升query与跨模态候选内容的对齐精度，减少无关结果召回

  - 轻量交互记忆的选择性复用机制可用于embodied Agent场景的流式感知处理，降低连续决策的历史上下文噪声'
score: 6
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有基于KV-cache的流式视频问答方法将视频内存组织为独立视觉token，忽略底层时序语义导致检索碎片化，无法捕获连续证据，且受严格内存、时延约束难以适配长视频/实时流场景。

### 方法关键点
- 免训练框架，将事件语义引入KV-cache检索，保留帧级检索效率的同时，将召回证据重组为捕获时序结构的紧凑事件骨架
- 设计查询感知的注意力头选择策略，构建高区分度检索表征，精准对齐query相关视觉信号
- 新增轻量交互记忆模块，选择性复用历史问答上下文，避免引入噪声的同时提供时序先验

### 关键结果
在4个流式、3个离线基准上验证，适配多种VLM backbone；流式场景下最高提升4.1%，离线场景平均提升2~3%
