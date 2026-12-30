---
title: 'C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend
  Migration'
title_zh: C2A-Kernel-Bench：面向CUDA到昇腾迁移的连续内核演进基准
authors:
- Xianpan Zhou
- Yin Zhang
- Tao Wu
affiliations:
- Zhejiang University
- University of Chinese Academy of Sciences
arxiv_id: '2612.44332'
url: https://arxiv.org/abs/2612.44332
pdf_url: https://arxiv.org/pdf/2612.44332
published: '2026-12-27'
collected: '2026-12-30'
category: Agent
direction: 编码Agent能力评估·跨架构内核迁移
tags:
- Agent Benchmark
- CUDA Migration
- Kernel Optimization
- Ascend NPU
- Autonomous Coding
one_liner: 推出含115个真实任务的CUDA到昇腾内核迁移基准，用于评估编码Agent的反馈优化能力
practical_value: '- 自研业务编码Agent时，可复用「先验证功能正确性、再基于硬件反馈迭代优化性能」的闭环流程，适配大模型推理算子迁移需求

  - 跨硬件（GPU转NPU）部署推荐/大模型服务时，可参考基准覆盖的115个真实场景算子优化经验，降低适配成本

  - 评估自研编码Agent能力时，可引入其多维度评估指标（迁移耗时、通过率、性能加速比），替代单一功能正确性评估'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
跨架构内核迁移需兼顾功能正确性与运行性能，当前缺乏面向CUDA到昇腾场景、可评估编码Agent反馈驱动连续优化能力的基准；传统语法转换式迁移无法适配昇腾达芬奇架构的硬件特性，需深度算法重构。
### 方法关键点
推出C2A-Kernel-Bench，包含115个真实场景任务（覆盖大模型、分布式、视觉、生物计算等领域），要求Agent在固定时间预算内，从CUDA/Triton源码迁移并优化为昇腾910B3上可运行的高性能内核，支持单卡/多卡任务。
### 关键结果数字
测试10个前沿模型，Top4 Agent仅用10%~23%的预算即可得到首个可运行实现，后续迭代可在初始版本基础上获得2.41x~4.05x的几何平均加速比；即使通过率相近（91%~97%）的头部Agent，最终内核性能差异仍较大。
