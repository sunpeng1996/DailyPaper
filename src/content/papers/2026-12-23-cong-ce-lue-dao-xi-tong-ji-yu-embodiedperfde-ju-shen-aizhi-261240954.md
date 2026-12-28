---
title: 'From Policies to Systems: Characterizing and Optimizing Embodied AI Execution
  with EmbodiedPerf'
title_zh: 从策略到系统：基于EmbodiedPerf的具身AI执行特征分析与优化
authors:
- Yichong Zhang
- Jiayi Qian
- Yanxiang Zhu
- Zizhuo Wang
- Jason Jabbour
- Zishen Wan
affiliations:
- Columbia University
- Georgia Institute of Technology
- Harvard University
arxiv_id: '2612.40954'
url: https://arxiv.org/abs/2612.40954
pdf_url: https://arxiv.org/pdf/2612.40954
published: '2026-12-23'
collected: '2026-12-28'
category: Agent
direction: 具身Agent 性能评测与系统优化
tags:
- Embodied AI
- Benchmark
- GPU Scheduling
- Edge Computing
- Performance Optimization
one_liner: 提出具身AI评测套件EmbodiedPerf及GPU调度运行时，大幅降低端侧延迟提升任务成功率
practical_value: '- 多策略共享GPU的调度思路可直接复用在电商大模型推荐、RAG推理服务场景，降低P99延迟的同时提升系统吞吐

  - 统一推理+任务级指标的评测框架可迁移到端侧导购Agent、线下配送机器人的全链路性能评估环节

  - 算子到任务级的性能建模方法可用于LLM4Rec服务的延迟、能耗预估，指导系统优化迭代'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有具身AI效率评估存在三类缺陷：无统一可对比的度量标准、忽略高层策略与底层控制的并行执行干扰、用推理指标代替任务级效率，导致公开性能数据可比性差，隐藏实际控制延迟与任务开销。

### 方法关键点
1. 推出EmbodiedPerf基准套件，覆盖操作、全身控制等多场景，统一标准化推理/任务级的延迟、能耗、任务结果度量，支持服务器/多类端侧平台，感知并行执行干扰；
2. 基于负载特征构建性能模型，关联算子、推理级开销到任务级效率；
3. 实现Policy Backbone运行时，完成共享GPU上多策略的调度协调。

### 关键结果数字
性能模型对4类优化的任务延迟预测误差≤11.2%，能耗预测误差≤3.1%；对比无协调并行执行，Policy Backbone在Jetson Thor/H100/Jetson Orin上分别将控制P99响应时间降低5.8/3.0/2.8倍，人形机器人闭环模拟着陆成功率从28/50提升至47/50。
