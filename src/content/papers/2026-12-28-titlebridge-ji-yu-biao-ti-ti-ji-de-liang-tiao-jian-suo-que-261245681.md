---
title: 'TitleBridge: Recovering Missing Documents for Two-Hop Retrieval with Title
  Mentions'
title_zh: TitleBridge：基于标题提及的两跳检索缺失文档恢复方法
authors:
- Xiao Yue
affiliations:
- Oakland University
arxiv_id: '2612.45681'
url: https://arxiv.org/abs/2612.45681
pdf_url: https://arxiv.org/pdf/2612.45681
published: '2026-12-28'
collected: '2026-12-30'
category: RAG
direction: RAG多跳检索 · 零样本低延迟增强
tags:
- Multi-Hop Retrieval
- RAG
- Zero Training
- Document Reranking
- Low Latency
one_liner: 无需训练无需LLM的确定性两跳检索增强方案，通过标题匹配与预留槽位提升两跳召回效果
practical_value: '- 电商/内容平台有标准化商品/内容标题的场景，可直接复用标题精确匹配逻辑补充召回关联商品/内容，无需额外训练数据或模型，落地成本极低

  - 搜索/推荐排序层可预留1-2个末尾结果槽位给关联补充召回的候选，不扰动头部高置信度排序的同时，提升关联内容的覆盖率，适配用户潜在的多跳需求

  - 基于知识库的Agent/多跳RAG系统，可直接集成该Pipeline处理两跳查询，后处理延迟仅2-3ms，远低于二次检索、图遍历等方案，适合低延迟业务场景

  - 该方案仅对两跳查询有效，三跳及以上复杂查询不建议使用，避免引入无效噪声'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有单轮混合检索（BM25 + 稠密向量）处理两跳查询时，经常漏检仅能通过第一跳结果提及才能关联到的支撑文档；现有多跳检索方案要么需要额外训练模型、依赖NER或生成式能力，要么需要全库图遍历，延迟高难以适配低延迟业务场景。
### 方法关键点
- 固定取混合检索Top3结果作为种子，扫描种子文本精确匹配知识库规范标题，补充召回初始检索漏检的文档，仅保留最多10个新增候选
- 双向提及重排序：种子与候选互相提及标题的候选获得排序提权，λ=20时最高提权20位，不会将30名以后的候选直接提入Top10
- 预留输出末尾2个槽位，优先准入覆盖查询残差IDF更高的关联文档，全程不扰动头部8个排序结果
### 关键结果
在MuSiQue 1199条两跳问答集上，对比基线池内重排序方法，文档完整召回率FH@10从41.95%提升到53.21%，提升11.26个百分点；在HotpotQA held-out集上FH@10从86.38%提升到92.68%；median后处理延迟仅2.63ms，远低于图遍历方案的134.14ms；仅对两跳查询有效，三跳及以上场景几乎无收益，对单跳检索无负向影响。
### 核心结论
对拥有规范标题的知识库，零训练、无LLM的标题精确匹配+预留槽位方案，在两跳检索场景的效果可媲美训练型方案与图遍历方案，延迟却低两个数量级。
