---
title: 'Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient
  Training'
title_zh: Basil 1B：资源高效训练的推理型扩散语言模型
authors:
- Andrea Miele
- Riccardo Tripodi
- Robin Faro
- Kimon Protopapas
- Aurelien Lucchi
- Ilija Bogunovic
affiliations:
- Rhine AI Lab
- University of Basel
arxiv_id: '2612.37545'
url: https://arxiv.org/abs/2612.37545
pdf_url: https://arxiv.org/pdf/2612.37545
published: '2026-12-21'
collected: '2026-12-28'
category: LLM
direction: 扩散语言模型 · 低资源训练与推理加速
tags:
- Diffusion LLM
- Efficient Training
- Reasoning LLM
- Small LLM
- Fast Inference
one_liner: 仅用1900 H200 GPU时训练的1B参数扩散模型，推理追平1.7B-8B同类模型，最高速度1419 token/s
practical_value: '- 多领域专家SVD合并+张量级归一化约束的方案，可直接迁移到推荐系统多目标精排模型、多场景召回模型的权重融合，避免直接加和导致的效果崩塌

  - 微调阶段优先使用短验证样本、丢弃长低质量蒸馏轨迹的筛选策略，可复用在电商客服Agent、商品文案生成等垂直小模型训练中，大幅减少模型重复生成、无法输出有效结果的问题

  - 循环层动态训练技巧，支持推理时通过调整循环次数灵活权衡速度与精度，适合广告/推荐系统在不同流量峰值下的弹性调度，高峰降延迟、低峰提效果

  - 自投机解码+时序自蒸馏(TSD)的推理加速方案，可迁移到生成式推荐场景的低延迟部署，比如个性化文案、商品标题生成，单H200可实现近千token/s的生成速度'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
小参数推理模型多为自回归架构，需数万亿Tokens预训练+大模型蒸馏，训练成本高；现有扩散语言模型虽支持并行解码，但同样依赖大规模训练数据，小预算下难以达到可用推理性能。

### 方法关键点
- 架构：1B参数块扩散Transformer，14层拆分为2层前缀、5层循环核心、7层后缀，训练时随机采样1-4次循环，推理可动态调整循环次数权衡速度精度；采用32 Token块级扩散，块内双向注意力、块间因果注意力，结合latent自条件提升去噪效果。
- 训练：仅用89B Tokens完成预训练+SFT，SFT衰减阶段用短验证样本替换长蒸馏轨迹，避免重复生成；用适配扩散的Clipped GDSD RL算法训练数学、代码、STEM三个领域专家，通过SVD极坐标合并+归一化约束整合权重，避免直接加和崩溃；最后通过TSD时序自蒸馏提升多Token单次解码准确率。
- 推理：自研4种无草稿模型的自投机解码器，单次前向可提交多个Token，配合专属引擎实现超高吞吐。

### 关键结果
在GSM8K、MATH-500、MBPP、HumanEval四个推理基准上平均准确率50.9%，追平训练算力为其55-185倍的1.7B-8B扩散模型，优于同尺寸自回归模型；单H200上最佳精度下速度903 token/s，FP8精度下最高达1419 token/s；调整循环次数可实现GSM8K准确率50.3%~72.7%的动态调整。

### 核心结论
小参数扩散模型的性能瓶颈不是参数规模或训练算力，而是训练数据质量（短验证样本远优于长蒸馏轨迹）和后训练流程的设计。
