---
title: 'EcoVideo++: Characterizing and Exploiting Tri-dimensional Capability Boundaries
  for Collaborative Video Diffusion'
title_zh: EcoVideo++：协作视频扩散的三维能力边界刻画与利用
authors:
- Hengyi Zhang
- Jiayu Chen
- Minyu Li
- Maoliang Li
- Yongyan Liu
- Zihao Zheng
- Guojie Luo
- Xiang Chen
affiliations:
- Peking University
- Beijing Forestry University
- Beijing University of Posts and Telecommunications
arxiv_id: '2612.41193'
url: https://arxiv.org/abs/2612.41193
pdf_url: https://arxiv.org/pdf/2612.41193
published: '2026-12-24'
collected: '2026-12-27'
category: Multimodal
direction: 多模态生成 · 大小模型协作推理加速
tags:
- DiT
- Video Diffusion
- Model Collaboration
- Inference Acceleration
- Training-Free
one_liner: 提出训练无关的大小DiT三维算力调度框架，视频生成推理提速2倍以上质量几乎无损
practical_value: '- 大小模型协作的三维粒度（步长/时空区域）调度思路可复用在电商短视频/海报等生成式素材的推理加速场景，大幅降低部署成本

  - 训练无感知的难例区域选择性refine策略，可迁移至AIGC类推荐物料生成pipeline，几乎不损失质量的前提下提升吞吐

  - 跨时空上下文保留的平滑融合方法，可用于多模型协作生成多模态内容的后处理，避免拼接类artifacts'
score: 7
source: arxiv-cs.CV
depth: abstract
---

### 动机
Diffusion Transformers（DiT）视频生成质量优异，但需重复处理稠密时空Token，推理成本极高；现有大小模型协作方法仅按降噪阶段分配任务，每步对整段视频统一处理，算力浪费严重。观察发现大小DiT的能力差异不仅存在于降噪轨迹维度，在时间片段、空间区域维度也呈现高度非均匀性。
### 方法关键点
提出训练无关的层级算力编排框架EcoVideo++，从步级、时间级、空间级三个维度渐进式分配大模型算力：小模型负责全局预测，大模型仅选择性对难生成区域做精细化优化，优化过程保留时空上下文并做平滑预测融合，避免质量损失。
### 关键结果
在Wan2.1、Wan2.2、CogVideoX三个主流视频扩散模型上验证，相比纯大模型推理，端到端提速2.29~2.93倍，VBench得分仅下降0.0015~0.0027，质量几乎无损。
