---
title: 'ColdCast: Building and Operating a Generative Audience Index for Cold-Start
  Commerce Videos'
title_zh: ColdCast：面向冷启动电商短视频的生成式受众索引构建与运营
authors:
- Ling Li
- Liu Chenxu
- Chi Zhang
- Yusi Zhang
affiliations:
- ByteDance
arxiv_id: '2612.46318'
url: https://arxiv.org/abs/2612.46318
pdf_url: https://arxiv.org/pdf/2612.46318
published: '2026-12-29'
collected: '2026-12-30'
category: GenRec
direction: 生成式推荐 · 电商短视频冷启动
tags:
- Cold-Start
- Generative Retrieval
- Semantic ID
- E-commerce Recommendation
- LLM4Rec
one_liner: 基于生成式受众语义ID构建冷启动电商短视频索引，7天动销视频占比提升2.4%
practical_value: '- 冷启动场景可复用「用户行为embedding残差量化为三级Semantic ID（USID）→ LLM生成内容对应USID
  → 反向建索引实时查询」的架构，绕开冷启动物品无交互特征的痛点

  - 多行为目标生成可采用共享上下文+独立分支的训练方式，同一内容输入同时生成点击/加购/下单对应的受众ID，节省3/4的上下文编码成本

  - 生成式索引上线需考虑同受众下的物品竞争效应，收紧索引长度限制时，增益会被竞争物品的损失抵消31%-71%，可配套保活策略（如每个视频至少保留1条索引记录）降低损耗

  - 算力有限时可做路由调度：优先给有交互历史的视频用生成式模型提整体召回，优先给零反馈冷启动视频用生成式模型提冷启动动销率，根据业务目标选择路由策略'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
短视频电商场景下，新上线的商品短视频没有历史交互数据，传统双塔模型无法精准匹配潜在受众，导致大量新视频冷启动失败，74%的新视频上线时无任何反馈，亟需不依赖交互的冷启动召回方案。

### 方法关键点
- 受众表示：将用户行为embedding经三级残差k-means量化为3-token的用户语义ID（USID），共26万+受众分群，codebook全局固定
- 模型训练：基于Qwen3-VL-2B做两阶段微调，第一阶段用用户行为文本学习USID token表示，第二阶段用多分支共享上下文的方式，同时训练点击/加购/下单三类行为的受众ID生成任务，不同分支掩码隔离互不干扰
- 索引架构：每小时异步生成新视频对应各行为的USID列表，按行为+USID建立反向倒排索引，用户请求时直接查自身USID对应的视频列表，无需实时跑模型

### 关键结果
- 离线实验：7235条零反馈冷启动视频的受众点击匹配率从双塔的0.51%提升到0.78%；等存储条件下点击召回比双塔高0.443pp，匹配每小时每受众的索引长度后仍高0.210pp
- 线上20天双盲实验：冷启动阶段人均GMV提升6.25%，7天内有成交的短视频占比提升2.40%，全量推荐场景人均GMV微降0.57%
- 竞争损耗：同受众索引限5条时，增益的71%被竞争视频的损失抵消，限70条时抵消比例降至31%

**最值得记住的一句话**：生成式冷启动推荐不能只看单视频召回效果，还要考虑同受众池的物品竞争效应，提升长尾动销率和大盘GMV往往存在trade-off
