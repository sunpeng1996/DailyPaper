---
title: 'Beyond Missing Content: Content-Context Co-Reconstruction for Incomplete Multimodal
  Sentiment Analysis'
title_zh: 面向不完备多模态情感分析的内容-上下文联合重构方法
authors:
- Yan Zhuang
- Minhao Liu
- Yanru Zhang
- Li Ma
- Weilong Chen
- Xingyu Wu
- Jiawen Deng
- Fuji Ren
affiliations:
- University of Electronic Science and Technology of China
- The Hong Kong Polytechnic University
arxiv_id: '2612.41176'
url: https://arxiv.org/abs/2612.41176
pdf_url: https://arxiv.org/pdf/2612.41176
published: '2026-12-24'
collected: '2026-12-28'
category: Multimodal
direction: 多模态情感分析 · 缺失信息重构
tags:
- Multimodal Sentiment Analysis
- Missing Data Reconstruction
- Cross-modal Fusion
- Incomplete Modality Processing
one_liner: C3R联合重构框架同时补全缺失内容与受损上下文，提升不完备多模态情感分析效果
practical_value: '- 处理多模态缺失数据时，无需仅聚焦缺失位内容补全，可同步修复观察位的受损上下文，提升下游分类/预测效果

  - 多模态补全任务可复用内容与上下文的依赖关系+跨模态互补信息双向优化补全精度，无需独立做单模态补全

  - 电商评价情感分析、直播内容情感识别等存在模态缺失的场景，可直接套用C3R双重构架构降低数据缺失的负面影响'
score: 6
source: arxiv-cs.MM
depth: abstract
---

### 动机
不完备多模态情感分析场景下，现有重构类方法仅补全缺失位内容，未考虑模态内信息丢失会连带损坏观察位的上下文表征，导致补全和下游任务效果下降。

### 方法关键点
1. C3R内容-上下文联合重构框架利用二者天然依赖关系与跨模态互补性，同时重构缺失内容与受损上下文
2. 设计内容-上下文共重构机制，建模内容变化对上下文的影响，用重构后上下文优化内容补全效果
3. 新增多模态共重构模块，融合跨模态已观测、已重构信息，双向提升两类目标的重构精度

### 关键结果
在4个数据集的不同缺失率场景下均取得效果提升，CMU-MOSI、CH-SIMS数据集平均F1分别提升2.90、2.08个百分点
