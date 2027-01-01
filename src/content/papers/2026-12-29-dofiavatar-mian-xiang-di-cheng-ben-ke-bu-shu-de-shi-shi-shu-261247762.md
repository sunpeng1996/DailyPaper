---
title: 'DofiAvatar: Towards Cost-Efficient and Deployable Real-Time Avatar Generation'
title_zh: DofiAvatar：面向低成本可部署的实时数字人生成框架
authors:
- Xulu Zhang
- Yuanhang Li
- Taiheng Zhang
- Shujie Luo
- Huaxin Zhang
- Yizhen Shao
- Min Chen
- Longtao Wang
- Junze Yu
- Han Zhang
affiliations:
- ByteDance
- Douyin AI Interaction Group
arxiv_id: '2612.47762'
url: https://arxiv.org/abs/2612.47762
pdf_url: https://arxiv.org/pdf/2612.47762
published: '2026-12-29'
collected: '2027-01-01'
category: Multimodal
direction: 多模态数字人 · 低本高效实时生成
tags:
- Avatar Generation
- Multimodal Generation
- Real-time Inference
- Model Distillation
- Hardware Optimization
one_liner: 提出兼顾生成质量与低部署成本的多模态实时数字人生成框架，支持音频/文本驱动多类角色动效
practical_value: '- 实时流生成的Rolling Forcing蒸馏思路可迁移到电商直播数字人、商品展示短视频生成场景，大幅降低推理时延与算力成本

  - 先训练大模型做高质量离线生成、再蒸馏小模型做实时推理的两阶段架构，可复用在所有需要兼顾效果与实时性的生成类业务（比如智能客服数字人、直播话术实时生成配套数字人动效）

  - 针对特定硬件做训练推理联合优化的思路，可降低大模型落地的算力采购与运营成本，适配国产硬件部署需求'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
当前数字人生成的视觉质量与动效控制能力持续提升，但实时部署算力成本过高，难以落地到大规模ToC业务场景。

### 方法关键点
采用双模型架构，14B大模型做4步离线高质量生成，蒸馏得到5B小模型负责实时流生成；训练流程融合精选数据、渐进式微调、偏好优化保证生成保真度，再通过Diffusion Forcing适配+Rolling Forcing蒸馏实现少步生成；针对华为昇腾硬件做专属训练推理优化，进一步降低资源消耗。

### 关键结果数字
单张昇腾910B4上，5B模型可生成832×480分辨率24FPS视频，实时因子0.85，每分钟生成成本仅0.005美元，比同类实时方案成本低6-34倍，自动与人工评估均验证其视觉质量、动效自然度、指令跟随能力领先。
