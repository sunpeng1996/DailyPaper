---
title: 'AXEL: Axial Attention with Centered Linear Compensation for Efficient Video
  Diffusion'
title_zh: AXEL：带中心线性补偿的轴向注意力实现高效视频扩散
authors:
- Junbo Niu
- Zhongyue Shi
- Pengyiang Liu
- Yifei Xia
- Jiepeng Zhou
- Bohan Zeng
- Jinhao Zhang
- Penghao Zhao
- Yuanbo Peng
- Key Zhang
affiliations:
- Peking University
- Hunyuan Team, Tencent
- The Hong Kong University of Science and Technology
arxiv_id: '2612.41284'
url: https://arxiv.org/abs/2612.41284
pdf_url: https://arxiv.org/pdf/2612.41284
published: '2026-12-24'
collected: '2026-12-28'
category: Multimodal
direction: 多模态生成 · 注意力与推理效率优化
tags:
- Diffusion Model
- Attention Optimization
- Inference Acceleration
- Knowledge Distillation
- Video Generation
one_liner: 提出双分支注意力与短滚动蒸馏，实现视频扩散92倍端到端加速且保留生成质量
practical_value: '- 双分支稀疏注意力设计可迁移至多模态生成式推荐场景，如商品短视频、营销文案生成的推理加速，在保留生成质量的前提下降低算力成本

  - Short-Rollout Distillation（SRD）方法可复用至多步生成类任务的少步蒸馏，解决直接蒸馏导致的生成质量下降问题，适配低延迟业务需求

  - 轴向因子分解注意力的思路可优化长序列用户行为建模的计算复杂度，缓解大序列长度下二次开销的性能瓶颈'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有视频扩散的稀疏注意力方案难以在实用序列长度下实现高稀疏度，计算仍为二次复杂度；局部窗口注意力易产生网格伪影，分辨率外推能力差；直接在SFT后应用DMD获得的少步模型生成质量不足。
### 方法关键点
1. 轻量双分支AXEL注意力：WHT分支将3D自注意力分解为宽、高、时间轴的顺序1D softmax注意力实现全局信息传播，并行中心线性分支提供低秩全局交互，补偿轴向因子分解的表达能力限制，实现近线性计算复杂度。
2. Short-Rollout Distillation（SRD）：对齐学生短推理路径上的去噪预测与教师输出，为DMD提供更强初始化，提升少步生成质量。
### 关键结果
端到端去噪速度较50步稠密注意力基线最高提升92×，单H800 GPU上可在5s内完成Wan 2.1-14B-480p视频的去噪，同时保留生成质量与分辨率外推能力。
