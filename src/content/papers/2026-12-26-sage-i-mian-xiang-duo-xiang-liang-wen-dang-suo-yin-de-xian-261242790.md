---
title: 'SAGE-I: Salience-Aware, Geometry-Free Compression of Multi-Vector Document
  Indexes'
title_zh: SAGE-I：面向多向量文档索引的显著性感知无几何约束压缩框架
authors:
- Souhil Ouchene
- Bilal Faye
- Mustapha Lebbah
- Hanane Azzag
- Selma Khebbache
affiliations:
- DAVID, UVSQ, France
- LIPN, Université Sorbonne Paris Nord, France
- Safran Aircraft Engines, France
arxiv_id: '2612.42790'
url: https://arxiv.org/abs/2612.42790
pdf_url: https://arxiv.org/pdf/2612.42790
published: '2026-12-26'
collected: '2026-12-29'
category: RAG
direction: 多模态RAG · 多向量索引压缩
tags:
- Multimodal Retrieval
- Index Compression
- ColPali
- MAXSIM
- RAG
one_liner: 冻结VLM backbone，用MAXSIM蒸馏显著性头+模块化压缩算子，实现17.9x索引压缩仅损失3.4%nDCG@5
practical_value: '- 电商多模态商品检索、商家文档检索等晚交互多向量召回场景，可直接复用SAGE框架：无需微调已上线的冻结检索backbone，仅需训轻量显著性头+加权聚类压缩，落地成本极低

  - 压缩算子选型可直接复用结论：通用检索场景优先用无几何约束的SAGE算子，若为海报、宣传单页等强布局相关的检索场景，再测试带空间约束的算子，无需盲目引入几何特征

  - 向量裁剪/压缩的显著性信号可复用软MAXSIM归因方案，比直接用注意力权重更贴合检索目标，低压缩预算下能保留更多召回效果，适合向量召回的轻量化优化'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
晚交互多模态检索（如ColPali）依靠数百个patch级向量实现高精度检索，但单页索引体积达4575KB，存储、查询延迟成为规模化落地瓶颈；现有压缩方法要么需要微调backbone，无法兼容已上线的冻结模型索引，要么用注意力作为显著性代理，与实际检索目标对齐度差，低压缩预算下效果损失严重。
### 方法关键点
- 全模块化架构：3块完全解耦，冻结VLM encoder、轻量显著性MLP头、可替换压缩算子，切换算子无需重训前序模块
- 显著性信号与检索目标直接对齐：用多相关查询的软MAXSIM归因作为标签训练显著性头，同时优化回归损失与排序损失，保障patch重要性排序与实际检索贡献一致
- 提供5类覆盖不同几何约束程度的压缩算子，从强空间约束的S-GROUP到无几何约束的SAGE（加权k-means聚类），可按需适配场景
### 关键结果
在ViDoRe v2（域内）、JinaVDR（跨域多语言）数据集上对比AGC、SAP等SOTA方法：
- 单页压缩到64向量时，SAGE算子保留96.6%的原索引nDCG@5，优于AGC的95%，且无需微调backbone
- 索引体积压缩17.9倍（从4575KB降至256KB），查询打分速度提升12.5倍，单页GPU索引 overhead仅68ms
- 5%极低压缩预算下，SAGE比SAP等剪枝方法的nDCG保留率高12.6~14.7个点，跨域场景优势更显著
### 核心结论
多向量索引压缩的核心是让显著性信号对齐实际检索目标，而非盲目引入几何等先验约束，模块化算子设计可低成本适配不同业务场景。
