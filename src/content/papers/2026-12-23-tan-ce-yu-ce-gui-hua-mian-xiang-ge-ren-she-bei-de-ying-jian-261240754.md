---
title: 'Probe, Predict, Plan: Hardware-Aware Test-Time Scaling on Personal Devices'
title_zh: 探测-预测-规划：面向个人设备的硬件感知LLM推理时算力分配方法
authors:
- Sneha Deshmukh
affiliations:
- Datta Meghe College of Engineering, India
arxiv_id: '2612.40754'
url: https://arxiv.org/abs/2612.40754
pdf_url: https://arxiv.org/pdf/2612.40754
published: '2026-12-23'
collected: '2026-12-30'
category: LLM
direction: 端侧LLM · 推理时算力优化
tags:
- test-time-scaling
- edge-LLM
- latency-prediction
- hardware-aware-inference
- on-device-ai
one_liner: 提出2分钟硬件探针+三阶段框架，实现个人设备LLM推理时算力分配时延预测误差7.5-18.8%
practical_value: '- 端侧Agent/本地推荐场景可复用2分钟轻量探针逻辑，无需全量压测即可快速适配不同消费级硬件的推理时延约束，避免超支

  - 端侧LLM推理算力分配可直接复用优先级结论：优先分配算力给更长推理链/更大模型，并行采样仅搭配校验器使用，不要用无校验的多数投票，同等时间下精度高8-12pp

  - 消费级设备端侧LLM选型可参考：4-8B参数模型性价比最高，14B以上模型很难进入等时精度前沿，无需强行上大参数'
score: 9
source: huggingface-daily
depth: full_pdf
---

### 动机
现有推理时算力分配方案（如Kinetics）均面向服务器大batch场景设计，假设权重读取成本可忽略，而个人设备单batch场景下权重读取占推理总耗时的53%-77%，直接迁移服务器方案会出现40%以上的时延超支，端侧Agent、本地推荐等场景急需适配消费级硬件的算力分配策略。

### 方法关键点
- 三阶段框架：2分钟轻量硬件探针测量目标设备的内存带宽、4bit矩阵乘速度等核心指标，迁移预训练的三参数推理成本模型，根据用户指定的时延约束选择最优的模型大小、推理链长度、并行采样数组合
- 成本模型新增单batch下权重读取的固定开销项，修正了服务器模型忽略该部分成本的核心误差

### 关键实验
在5款Apple Silicon设备上测试MATH-500、GPQA-Diamond等推理基准，对比Kinetics式服务器成本模型、带宽屋顶线模型等baseline：
- 探针预测解码速度的平均误差仅7.5%-18.8%，精度比带宽屋顶线模型高2-4倍
- 预注册测试中，该方案在8GB M2设备上100%满足60s、120s时延约束，Kinetics式方案时延超支43.9%-48.5%
- 相同推理时间下，大模型+长推理链的精度比小模型多数投票高8-12个百分点

### 核心结论
端侧推理时算力分配优先级为：更长推理链>更大模型>带校验器的并行采样>无校验的多数投票
