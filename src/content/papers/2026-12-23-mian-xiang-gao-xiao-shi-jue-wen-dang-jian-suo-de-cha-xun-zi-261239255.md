---
title: From Static Compression to Query-Adaptive Representation for Efficient Visual
  Document Retrieval
title_zh: 面向高效视觉文档检索的查询自适应多向量压缩框架QCR
authors:
- Ao Zhou
- Zechen Sun
- Zhiwei Jiang
- Zifeng Cheng
- Haoru Chen
- Qing Gu
affiliations:
- Nanjing University
- Soochow University
- Independent Researcher
arxiv_id: '2612.39255'
url: https://arxiv.org/abs/2612.39255
pdf_url: https://arxiv.org/pdf/2612.39255
published: '2026-12-23'
collected: '2026-12-27'
category: RecSys
direction: 多向量检索 · 索引压缩 · 查询自适应
tags:
- Multi-vector Retrieval
- Index Compression
- Query Adaptive
- Visual Document Retrieval
- Training-free
one_liner: 提出训练无关的查询条件重构QCR框架，大幅提升高压缩率下视觉文档检索的精度保留率
practical_value: '- 电商多模态商品检索、RAG知识库检索等高压缩率场景，可复用QCR的低秩residual存储+查询时激活重构思路，仅增加少量查询时延即可大幅提升压缩后检索精度

  - 预算MaxSim-coverage选向量策略可直接复用在多向量召回的向量剪枝场景，避免高相似度向量冗余，提升不同query语义的覆盖度

  - 训练无关的设计无需重新训练现有检索编码器，可直接叠加在现有聚类、剪枝类压缩方案之上，落地成本极低'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有多向量视觉文档检索的压缩方案均为离线生成固定表示，与查询依赖的检索需求天然不匹配，高压缩率下会丢失大量查询相关的细粒度语义，导致检索精度大幅下降，同时多向量索引的高存储成本是大规模落地的核心瓶颈。

### 方法关键点
- 离线索引阶段构建紧凑residual内存：对分组压缩后的向量，额外存储组内变异的低秩基、组级二阶统计量与信任半径，无任何训练依赖
- 查询时自适应重构：基于残差感知激活分数筛选高相关性分组，通过闭式解生成查询专属的重构向量，无需访问原始全量多向量
- 预算MaxSim覆盖选择：贪心选择最多M个互补向量，最大化所有query token的匹配覆盖度，避免冗余同时匹配静态压缩的交互预算

### 关键结果
在ViDoRe v1/v2、MMLongBench-Doc等基准上对比SAP、AnchorFold、Sculpting等主流压缩方案，0.05倍存储率下，Recall@5平均领先最强基线3.6~3.7个百分点，NDCG@5保留率达94.6%，查询时延仅增加27.5%，相比全量索引快4.4倍；下游组合推理类QA精度领先最强基线2.7个百分点。

### 核心结论
将部分表示决策延迟到查询时执行，用可控的在线计算开销换取高压缩率下的检索精度保留，是解决静态压缩与查询依赖 mismatch 的有效路径。
