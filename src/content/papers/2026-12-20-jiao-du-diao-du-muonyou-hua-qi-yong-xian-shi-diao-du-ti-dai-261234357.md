---
title: 'Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule'
title_zh: 角度调度Muon优化器：用显式调度替代隐式步长衰减
authors:
- Chengxiang Huang
- Haopeng Zhang
- Rui Dai
- Kaikui Liu
- Xiangxiang Chu
- Piotr Koniusz
affiliations:
- Amap Alibaba
- University of New South Wales
- CSIRO
arxiv_id: '2612.34357'
url: https://arxiv.org/abs/2612.34357
pdf_url: https://arxiv.org/pdf/2612.34357
published: '2026-12-20'
collected: '2026-12-28'
category: Training
direction: 大模型训练优化 · 优化器改进
tags:
- Optimizer
- Muon
- Training Optimization
- Learning Rate Scheduling
- LLM Training
one_liner: 提出仅增加范数计算的即插即用Muon变体ASM，通过显式角度步长调度解决训练隐式步长衰减问题
practical_value: '- 训练自研LLM/生成式推荐大模型时，可直接用ASM替换原有Muon优化器，仅增加极小计算开销即可稳定提升训练收敛效果

  - 设计学习率调度策略时，可参考本文角度步长思路，基于权重范数动态调整更新步长，避免权重增长导致的实际更新幅度下降问题

  - 做MoE/多Agent模型分布式训练时，ASM的即插即用特性无需修改原有训练流水线，可快速落地验证效果'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
Muon优化器通过动量正交化让更新范数由学习率和矩阵形状固定，但训练过程中权重范数持续增长、更新范数几乎不变，导致固定学习率下实际更新步长相对权重占比持续收缩，产生不受学习率调度控制的隐式步长衰减问题，拉低训练效率。

### 方法关键点
提出角度调度Muon（ASM），保留Muon正交化更新方向的特性，仅新增权重范数计算逻辑，将每次更新的长度设置为当前权重范数的预定义比例，让所有权重矩阵遵循统一的显式角度步长调度；属于Muon的即插即用修改，无需额外正交化或梯度计算。

### 关键结果
在语言建模、图像分类任务上，ASM相比Muon及近期Muon变体实现一致性效果提升，额外计算开销极低
