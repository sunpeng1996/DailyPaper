---
title: 'SingVL-S1: Unified Multimodal Decision Models with Efficient Shared-Prefix
  Parallel Inference'
title_zh: SingVL-S1：支持共享前缀并行推理的统一多模态决策模型
authors:
- SingVL Team
affiliations:
- Ant Group
arxiv_id: '2612.47735'
url: https://arxiv.org/abs/2612.47735
pdf_url: https://arxiv.org/pdf/2612.47735
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 多模态决策 · 共享前缀并行推理优化
tags:
- Multimodal Decision Model
- RI-Mask
- Shared Prefix Inference
- Single Token Prediction
- Model Merging
one_liner: 开源4B/27B参数多模态决策模型，RI-Mask实现共享前缀多问题并行推理，较prefix缓存批处理提速2.31倍
practical_value: '- 电商内容审核、商品多模态打分、广告合规校验等单轮决策场景可复用Single-Token预测范式，无需多token生成，大幅降低
  latency 同时避免输出解析错误

  - 同一段上下文（如商品详情页、用户对话历史）需多个独立决策的场景，可复用RI-Mask+块双向注意力机制，一次前向完成多任务推理，长上下文下提速超2倍

  - 多模态模型训练可借鉴sample-train-merge范式，分别训练文本、视觉专家再合并，避免跨模态任务冲突，无额外推理开销

  - 决策类模型无需新增独立分类头，直接复用原生LM头预测选项编码（如AA/AB），减少参数开销同时效果优于独立线性头'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有大模型处理结构化决策（如分类、合规校验、结果打分）依赖自回归生成多token输出，延迟高、输出解析脆弱；共享上下文下多问题推理时，因果注意力会损失决策精度，全双向注意力无法复用前缀特征导致算力浪费，跨模态统一决策模型还面临文本推理与视觉理解能力的权衡难题。
### 方法关键点
- 数据层：构建9.2M文本、5.5M多模态决策样本，引入递归数据优化流程迭代提升数据质量，统一为Choice（分类）、Noul（二分类校验）、Score（打分）三类单token预测任务格式
- 架构层：采用Full Attention+GDN混合骨干，复用原生LM头预测AA/AB类选项编码，无需新增独立分类头；设计块双向注意力机制，共享前缀独立编码、问题块可访问前缀，兼顾精度与前缀复用能力
- 训练层：两阶段训练，第一阶段全双向注意力SFT，第二阶段用全双向教师模型蒸馏块双向学生模型，缩小精度损失；采用sample-train-merge范式合并文本、多模态专家，无需额外推理开销
- 推理层：RI-Mask机制将共享前缀+多个独立问题打包单次前向，配合逻辑位置对齐、分支状态隔离，实现多问题并行推理
### 关键结果
- 4B版本在Decision Index上Text Full得分59.35、Vision Full得分71.18，超同规模视觉基线3.3个点，5个公开基准集平均得分78.47排名第一
- 10000token上下文、10个并行问题场景下，RI-Mask中位延迟1061.1ms，较prefix缓存批处理提速2.31倍，较串行推理提速9.13倍
- 消融实验验证原生LM头效果优于独立线性头，块双向注意力可保留全双向注意力97%以上的精度收益
> 值得记住：结构化决策场景下，单token预测+共享前缀并行推理范式可在几乎无损精度的前提下实现数倍延迟降低，适配高吞吐低延迟的生产级场景
