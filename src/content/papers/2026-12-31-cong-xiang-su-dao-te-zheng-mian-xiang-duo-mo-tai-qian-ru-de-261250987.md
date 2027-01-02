---
title: 'From Pixels to Features: Rethinking Visual Compression for Multimodal Embeddings'
title_zh: 从像素到特征：面向多模态嵌入的视觉压缩范式重思考
authors:
- Hongli Wen
- Zhinan Xie
- Xing Lan
- Qinghao Hu
- Jian Cheng
- Peisong Wang
affiliations:
- Institute of Automation, Chinese Academy of Sciences
- University of Chinese Academy of Sciences
- Northeastern University
arxiv_id: '2612.50987'
url: https://arxiv.org/abs/2612.50987
pdf_url: https://arxiv.org/pdf/2612.50987
published: '2026-12-31'
collected: '2027-01-02'
category: Multimodal
direction: 多模态嵌入 · 训练无关视觉压缩
tags:
- Multimodal Embedding
- Visual Compression
- Token Pruning
- Training-Free
- DuaCE
one_liner: 提出训练无关的双阶段DuaCE视觉压缩方案，兼顾多模态嵌入精度与token压缩效率
practical_value: '- 电商多模态检索、商品理解场景可直接复用DuaCE无训练压缩逻辑，无需微调现有多模态模型即可降低视觉编码算力开销，无显著精度损失

  - 自适应分辨率+特征级互补token选择的两阶段压缩思路可迁移到商品图、短视频等富媒体预处理流程，优化RAG/Agent多模态记忆的存储与检索效率

  - 无需依赖attention map、class token或配对查询的压缩设计，适配绝大多数开源多模态嵌入模型，可快速落地到现有多模态召回链路'
score: 7
source: arxiv-cs.AI
depth: abstract
---

### 动机
多模态嵌入模型长视觉序列编码算力开销高，现有剪枝方法依赖attention map、class token或配对查询，仅适配特定架构/输入配置，普适性差。
### 方法关键点
1. 设计训练无关的DuaCE双阶段视觉压缩方案，全程无需微调模型，不依赖额外输入或模型中间输出
2. 像素阶段：根据图像细节自适应调整分辨率，在上下文编码前提前削减像素级冗余
3. 特征阶段：沿局部主方向加权区域特征，同时保留互补原始token，避免聚合操作丢失细节
### 关键结果
在MMEBv2子集的视觉检索、定位、问答、多模态文档任务上，实现token压缩比例与嵌入精度的更优平衡，性能优于同压缩率的现有剪枝方案
