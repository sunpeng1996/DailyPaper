---
title: 'Splice: Vision-Language Models Share Perception, Not Reasoning'
title_zh: SPLICE：视觉语言模型共享感知能力而非推理计算
authors:
- Qiang Zhou
- Heng Zhang
- Jingtong Hu
affiliations:
- University of Pittsburgh
- Carnegie Mellon University
arxiv_id: '2612.50862'
url: https://arxiv.org/abs/2612.50862
pdf_url: https://arxiv.org/pdf/2612.50862
published: '2026-12-31'
collected: '2027-01-02'
category: Multimodal
direction: 多模态大模型 · 跨架构特征拼接
tags:
- VLM
- Model Stitching
- Multimodal Perception
- Cross-Model Transfer
- Efficiency Optimization
one_liner: 提出跨VLM家族的SPLICE拼接方案，用小模型做感知、大模型推理，降低多模态部署成本
practical_value: '- 多模态电商推荐/商品理解场景可复用架构：用小VLM跑前1/3感知层统一处理商品图/短视频，下游多VLM分别做文案生成、合规审核、选品推理等任务，避免重复计算感知部分，大幅降低算力成本

  - 跨模型特征映射仅需闭式线性变换，无需微调目标VLM，可快速接入不同家族开源多模态模型，适配业务快速迭代需求

  - 直播/短视频内容理解、多模态Agent场景，该方案相比传统逐层KV缓存迁移的方案性能保留率最高提升45pct，兼顾效率与效果'
score: 7
source: arxiv-cs.CV
depth: abstract
---

### 动机
开源VLM家族多、架构差异大，多任务部署时重复计算输入感知侧算力浪费严重，现有逐层KV cache跨模型迁移方案性能保留率低，无法跨家族通用。

### 方法关键点
1. 验证VLM前1/3层为通用感知层，输出隐状态经闭式线性映射即可适配任意家族VLM，后2/3层为模型私有推理层需独立计算；
2. SPLICE方案：源小VLM仅跑前1/3层输出感知隐状态，经线性映射注入目标大VLM对应层，目标仅跑剩余推理层完成任务，无需微调任何模型。

### 关键结果
VSI-Bench、RoboMME基准上，8B目标VLM用SPLICE可保留自身全量推理79~97%的性能，远超传统逐层KV缓存方案的34~72%；单个2B源VLM可支撑3个家族最高32B的4个目标VLM，其中3个性能与自身全量推理持平，甚至可正确回答源VLM答错的问题。
