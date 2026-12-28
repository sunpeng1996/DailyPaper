---
title: 'RGBX-SR: RGB-Guided Intrinsic Super-Resolution'
title_zh: RGB引导的固有属性超分辨率框架RGBX-SR
authors:
- George Z. Wei
- Michael Fischer
- Krishna Kumar Singh
- Jae Shin Yoon
affiliations:
- Carnegie Mellon University
- Adobe
arxiv_id: '2612.41449'
url: https://arxiv.org/abs/2612.41449
pdf_url: https://arxiv.org/pdf/2612.41449
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 计算机视觉 · 多模态引导图像超分辨率
tags:
- Super-Resolution
- Multi-Modal
- Flow Matching
- Boundary Supervision
- Image Prior
one_liner: 提出跨模态统一超分框架，通过RGB引导高保真重建低分辨率视觉固有属性图
practical_value: '- 主要是学术贡献，面向搜推广/Agent核心业务的可借鉴点有限

  - 若涉及商品图像/3D属性增强类跨模态生成场景，可引入模态专属边界监督过滤引导模态的无关高频信息

  - 基于预训练流先验的两阶段训练范式，可平衡生成质量与推理速度，省去推理阶段迭代采样开销'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有视觉固有属性（深度、表面法线、反照率、辐照度）预测模型普遍输出低分辨率结果，直接用高分辨率RGB引导超分存在边界不匹配问题：RGB边缘不一定对应固有属性的边缘，无法选择性迁移高频细节。

### 方法关键点
1. 提出跨多模态训练的统一超分框架RGBX-SR，复用共享场景信息的同时适配不同固有属性与RGB引导的关联差异
2. 引入多任务边界监督，区分不同固有属性的专属不连续点，优化结构重建效果
3. 基于预训练流图像先验采用两阶段训练：第一阶段通过条件流匹配适配固有属性重建任务，第二阶段适配单步确定性推理，消除推理时的迭代采样开销

### 关键结果
在高分辨率基准数据集上，细结构恢复精度和固有属性预测效果均优于现有基线方法，推理仅需单步执行
