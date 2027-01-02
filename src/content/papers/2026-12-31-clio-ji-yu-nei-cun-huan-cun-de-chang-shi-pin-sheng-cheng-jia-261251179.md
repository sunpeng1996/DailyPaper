---
title: 'Clio: Long Video Generation with Memory Caching'
title_zh: Clio：基于内存缓存的长视频生成框架
authors:
- Arshia Izadyari
- Alireza Mirrokni
- Sadegh Mohammadian
- Ali Najar
- Ali Behrouz
affiliations:
- Independent Researcher
- Cornell University
arxiv_id: '2612.51179'
url: https://arxiv.org/abs/2612.51179
pdf_url: https://arxiv.org/pdf/2612.51179
published: '2026-12-31'
collected: '2027-01-02'
category: Multimodal
direction: 多模态生成 · 长视频缓存机制优化
tags:
- Video Generation
- Memory Caching
- Diffusion Transformer
- Long Context
- Temporal Consistency
one_liner: 通过分段上下文缓存结合局部注意力，实现高效且长时一致性的长视频生成
practical_value: '- 长序列生成场景可借鉴分段缓存+局部注意力架构：适配电商长文案、连贯直播间内容生成等场景，无需全量注意力即可维持长时一致性，大幅降低推理开销

  - 跨段上下文复用思路可迁移到长会话推荐/Agent记忆系统：将历史交互紧凑表征按会话段缓存，按需检索复用，避免长序列建模的算力浪费

  - 缓存与在线状态融合机制可优化大模型KV cache效率：推荐系统推理时可对高频用户历史特征预缓存，降低单次请求的序列处理长度'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
长视频生成需要跨多场景维持视觉保真度、时序连贯性与语义一致性，现有基于Diffusion Transformer的方案全量历史注意力成本极高，神经记忆类优化方案无法有效留存早期片段信息，长时生成一致性退化严重。
### 方法关键点
1. 提出Clio长视频生成框架，在视频分段边界缓存上下文的紧凑表征，生成分段时检索相关缓存记忆，与在线记忆状态融合，无需对所有历史token做注意力即可复用长程信息
2. 采用双路设计：局部自注意力负责捕捉短程视觉细节，缓存神经记忆负责保障长程时序、语义一致性
### 关键结果
相较现有神经记忆长视频生成方案，长时跨场景时序、语义一致性表现显著更优，推理算力开销远低于全注意力基线方案
