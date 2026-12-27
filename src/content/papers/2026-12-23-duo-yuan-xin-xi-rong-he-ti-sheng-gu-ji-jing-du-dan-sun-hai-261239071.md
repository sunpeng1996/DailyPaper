---
title: When Combining Sources Improves Estimation but Hurts Retrieval
title_zh: 多源信息融合提升估计精度但损害检索性能的机制研究
authors:
- Anuar Aimoldin
- Ayana Mussabayeva
- Yankai Chen
- Nurdaulet Akhanov
- Xue Liu
affiliations:
- Mohamed bin Zayed University of Artificial Intelligence (MBZUAI)
arxiv_id: '2612.39071'
url: https://arxiv.org/abs/2612.39071
pdf_url: https://arxiv.org/pdf/2612.39071
published: '2026-12-23'
collected: '2026-12-27'
category: RAG
direction: 检索性能优化 · 多源信息融合
tags:
- Few-shot Retrieval
- Multi-source Fusion
- Precision Optimization
- Retrieval Threshold
- High-dimensional Retrieval
one_liner: 揭示多源信息融合的双阈值效应，解释估计增益与检索精度反向变化的规律
practical_value: '- 多召回源融合场景不要直接用估计最优加权系数，需根据召回池大小、返回topK长度动态调整权重，避免短topK精度下降

  - 电商/推荐冷启动少样本召回场景，top50以内短序列召回可降低补充源权重，长topN场景再调高权重获取增益

  - 召回源冲突时优先移除竞争类别item，比单纯删减背景样本精度提升更显著，可复用在多模态召回负样本优化'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
多源信息融合通常被认为能提升检索效果，但实际场景中常出现估计精度提升但检索精度下降的矛盾现象，缺乏量化机制解释与落地指导。
### 方法关键点
基于高维高斯模型研究少样本检索的多源融合规律，推导得到检索精度随源权重变化的双阈值效应：低于第一阈值时仅用样例精度最优，高于第二阈值时估计最优权重生效，中间区间需采用更小权重获得最优精度，且精度最优的源权重随返回列表长度增加单调不降。
### 关键结果
- EEG图像检索实验中，补充源加入后top5平均精度下降6.8个百分点，top50平均精度上升5.0个百分点，完全匹配理论推导的反向变化规律
- 移除竞争类别样本可完全抵消精度损失，同等数量的背景样本移除无明显效果
