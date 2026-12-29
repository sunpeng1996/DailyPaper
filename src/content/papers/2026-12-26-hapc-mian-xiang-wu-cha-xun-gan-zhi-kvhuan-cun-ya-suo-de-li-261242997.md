---
title: 'HAPC: History-Aware Probe Correction for Query-Agnostic KV Cache Compression'
title_zh: HAPC：面向无查询感知KV缓存压缩的历史感知探针校正方法
authors:
- Shesadree Priyadarshani
- Jessica Sena
- Parisa Rashidi
- Andrea Ramirez Salgado
affiliations:
- University of Florida
arxiv_id: '2612.42997'
url: https://arxiv.org/abs/2612.42997
pdf_url: https://arxiv.org/pdf/2612.42997
published: '2026-12-26'
collected: '2026-12-29'
category: LLM
direction: LLM长上下文推理 · KV缓存压缩
tags:
- KV Cache
- Compression
- Long Context
- Inference Optimization
- Query-Agnostic
one_liner: 通过5个通用探针校正无查询感知KV缓存压缩策略，同内存开销下显著提升问答准确率
practical_value: '- 电商/推荐RAG场景可直接复用思路：预构建长商品文档、评论库、知识库的KV缓存时，可替换为业务定制通用探针（如“商品核心卖点是什么”），仅增加10%左右一次性开销，即可在20%内存预算下提升近9个点的问答准确率，大幅降低GPU成本

  - 可直接落地两个无训练优化trick：给每个attention头设置12.5%的最小预算兜底，避免KVzip等方法过度集中预算到少数检索头；将探针注意力与基方法的token得分按5:5混合重排序，适配真实问答的注意力分布

  - Agent多轮对话场景可复用逻辑：同一份对话历史KV缓存服务后续多轮查询时，用通用对话探针预校正缓存，降低长对话的内存开销，提升推理速度'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM长上下文推理中KV缓存随上下文长度线性增长，单128K上下文的Llama-3.1-8B就需要16GB显存；对于同一份长文档（知识库、报告、对话历史）服务多查询的场景，无查询感知KV缓存压缩可一次压缩多次复用，但现有方法（如KVzip）以文本重建为目标，预算过度集中在少数复制类attention头，忽略问答任务实际注意力分布，长文档场景准确率极低。

### 方法关键点
- 无需训练，在预填充KV缓存后、压缩前，运行5个固定通用探针，仅统计探针的注意力分布，不生成答案
- 两个校正策略：将12.5%的头预算向探针访问的头倾斜，兜底每个头的最小预算；将探针注意力和基方法的token得分按5:5混合，重新排序每个头保留的token
- 总内存开销与原压缩方法完全一致，探针开销仅为预填充+KVzip得分计算的6-10%，一次性摊销到所有后续查询

### 关键结果
在5款3B-12B参数模型（Llama、Mistral、Gemma）、4个基准（NQ、SQuAD、RULER 4K/16K）上测试，基于KVzip优化后，20%原始KV内存下的平均准确率从80.4%提升到89.2%，长文档场景增益最大，60组测试中37组显著提升，仅2组显著下降。

### 最值得记住的一句话
无查询感知KV压缩的核心缺陷是过度偏向文本重建目标，仅用几个通用探针获取真实问答的注意力分布，无需训练就能以极低开销大幅提升压缩效果。
