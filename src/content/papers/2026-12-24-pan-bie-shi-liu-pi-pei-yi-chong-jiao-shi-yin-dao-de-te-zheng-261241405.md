---
title: 'Discriminative Flow Matching: A Teacher-Guided Feature Regularize'
title_zh: 判别式流匹配：一种教师引导的特征正则化方法
authors:
- Om Govind Jha
- Manoj Bamniya
- Ayon Borthakur
affiliations:
- Indian Institute of Science, Bengaluru
- Indian Institute of Technology Guwahati
arxiv_id: '2612.41405'
url: https://arxiv.org/abs/2612.41405
pdf_url: https://arxiv.org/pdf/2612.41405
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 视觉表征学习 · 特征正则优化
tags:
- Flow Matching
- Representation Learning
- Regularization
- Knowledge Distillation
- Model Compression
- Image Retrieval
one_liner: 提出教师引导的判别式流匹配特征正则，提升表征泛化性与压缩场景检索性能
practical_value: '- 电商多模态商品检索场景可复用DFM正则训练表征，大幅降低模型量化/剪枝后重排检索库的成本

  - 多模态表征蒸馏场景可借鉴「EMA教师+强弱增广配对+流匹配插值」范式，降低表征校准误差

  - 多正则策略融合可采用独立训练后概率集成的方式，避免联合训练的性能干扰问题'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有判别式视觉表征正则方法泛化性不足，模型压缩、剪枝后表征偏移严重，检索场景下全库重索引成本极高。
### 方法关键点
提出判别式流匹配（DFM）框架，以弱增广EMA教师表征为对齐目标，沿强增广学生表征与教师表征的线性插值路径训练条件向量场，新增样本级门控缩放预测残差、端点约束对齐教师目标；推理阶段可直接移除EMA教师与辅助模块，精度损失极小。
### 关键结果
1. 多个细粒度分类基准优于基线，ECE显著降低；零样本结构化剪枝下性能衰减远慢于Mixup-CutMix、标签平滑等常规正则。
2. 量化/剪枝后无需重索引检索库，50/50混合库un-reindexed top-1检索精度达55.67%，4bit权重+8bit激活下达67.00%，余弦对齐度0.82，跨模型偏差低至34.54%。
3. DFM与Mixup-CutMix独立训练后概率集成，性能优于单模型与联合训练方案。
