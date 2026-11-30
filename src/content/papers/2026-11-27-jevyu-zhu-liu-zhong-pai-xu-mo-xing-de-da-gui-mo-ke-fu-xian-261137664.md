---
title: A Comparative Reproducibility Study of Jev and Leading Reranking Models
title_zh: Jev与主流重排序模型的大规模可复现性对比研究
authors:
- Sajad Ebrahimi
- Alireza Mirrokni
- Negar Arabzadeh
- Ebrahim Bagheri
affiliations:
- University of Toronto
- University of California, Berkeley
arxiv_id: '2611.37664'
url: https://arxiv.org/abs/2611.37664
pdf_url: https://arxiv.org/pdf/2611.37664
published: '2026-11-27'
collected: '2026-11-30'
category: RecSys
direction: 搜索重排序 · 非生成式LLM性能评估
tags:
- Reranking
- Zero-shot
- Non-generative LLM
- Efficiency
- Benchmark
one_liner: 在14个数据集上对比非生成式决策模型Jev与主流重排器，验证其效果相当且延迟成本大幅降低
practical_value: '- 重排范式选型优先采用pointwise graded模式，避免盲目使用listwise范式：后者在长尾长文本场景下易出现效果暴跌甚至低于BM25的问题，完全不适合电商长尾商品、长描述商品的重排场景

  - 零样本重排生产部署可优先考虑非生成式决策类模型：其效果可匹配GPT-4o-mini，同时最高实现28倍延迟降低、80%成本下降，远优于生成式LLM的性价比

  - 若必须使用listwise重排，上下文超限时优先采用tournament分组选择策略，效果优于直接全局截断；但极端长尾长文本场景仍建议切换为pointwise范式

  - 跨域多场景重排可优先测试非生成式决策模型：其零样本泛化能力优于传统微调的监督重排器，无需针对每个垂直类目单独微调，大幅降低迭代成本'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
生成式LLM是当前零样本文档重排的SOTA，但自回归解码的特性导致其延迟高、调用成本贵，无法满足生产级搜索推荐的低时延要求。非生成式决策模型可直接输出固定空间的校准概率，无需生成文本，理论上可兼顾大模型的推理能力和极低的推理开销，但此前缺乏系统性的公平基准对比验证其实际效果。
### 方法关键点
- 将三种主流重排范式（pointwise二元判定、pointwise分级打分、listwise选择）映射到Jev的原生类型原语Noul、Score、Choice，所有模型使用完全相同的prompt指令，保证对比公平性
- 覆盖14个多维度数据集，包括通用网页搜索TREC DL、跨域检索BEIR、推理密集型检索BRIGHT，覆盖从短文本到长文本、从通用域到垂直域的全场景
- 同时评估效果（nDCG@10）、推理延迟、调用成本三个核心维度，对比基线包括传统监督重排器（MiniLM、monoT5、Qwen3-Reranker等）、前沿生成式LLM（GPT-4o-mini）、开源listwise重排器（RankZephyr）
### 关键结果
- Jev的Score模式在6/14数据集上与最强基线无统计显著差异，效果匹配GPT-4o-mini，同时最高实现28倍延迟降低、80%调用成本下降
- listwise的Choice范式存在固有缺陷：无论Jev还是GPT-4o-mini，在长尾长文本场景下效果均暴跌，多个数据集上甚至低于BM25基线
- 非生成式模型的跨域零样本泛化能力优于传统监督重排器，仅在监督模型训练过的域内略逊
### 核心结论
零样本重排生产落地优先选择pointwise分级打分的非生成式决策模型，listwise范式当前不适合长尾长文本的生产场景
