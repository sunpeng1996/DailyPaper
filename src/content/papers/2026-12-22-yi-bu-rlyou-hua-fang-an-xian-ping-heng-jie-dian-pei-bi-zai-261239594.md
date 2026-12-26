---
title: 'Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness'
title_zh: 异步RL优化方案：先平衡节点配比再约束权重陈旧度
authors:
- Kazuki Fujii
- Hayate Iso
- Yueying Li
- Pavani Majety
- Pantea Zardoshti
- Zichao Yue
- Shreya Gupta
- Rahul Raman
- Akash Mehra
- Parth Mannan
affiliations:
- NVIDIA
arxiv_id: '2612.39594'
url: https://arxiv.org/abs/2612.39594
pdf_url: https://arxiv.org/pdf/2612.39594
published: '2026-12-22'
collected: '2026-12-26'
category: Training
direction: 大模型后训练 · 异步RL训练优化
tags:
- AsyncRL
- LLM Post-training
- Training Stability
- Throughput Optimization
- Staleness Monitoring
one_liner: 提出异步RL先调训练/rollout节点配比再约束陈旧度的方案，吞吐提1.8-2.15倍同时稳定训练
practical_value: '- 做推荐/Agent大模型RLHF/GRPO训练时，先固定训练、rollout侧的并行优化（vLLM、FP8、MoE并行等），再通过小批量压测确定训练/rollout节点配比平衡点，不要上来就调Wmax，可直接获得1.5倍以上训练速度提升

  - 训练稳定性监控不要只看训练reward，用「当前train-rollout log概率差 / 训练前30步均值」作为预警指标，阈值设2×即可提前16-25步检测到训练崩溃，比reward信号早20步以上

  - RL训练损失聚合优先选sample-level，比token-level对陈旧数据的容忍度高50%以上，可避免高陈旧度下的训练崩溃

  - 多轮Agent RL训练不要盲目加rollout并发，并发数/batch size的比值直接决定空缓冲区下的陈旧度，需平衡吞吐和陈旧度的关系'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
LLM后训练阶段的拆分式异步RL将rollout生成和梯度更新分配到独立GPU节点，可大幅降低GPU idle时间，但训练数据的权重陈旧度对训练稳定性的影响长期缺乏系统性分析，过往方案仅通过设置最大陈旧度Wmax限制漂移，忽略了训练/rollout节点配比才是决定实际陈旧度和吞吐的核心变量，调参极易出现浪费rollout算力、训练卡顿甚至崩溃的问题。

### 方法关键点
- 基于排队论推导训练绑定、rollout绑定两种瓶颈场景下，节点配比、Wmax、并发数对单步训练时间、实际训练数据陈旧度的定量关系
- 对比sample-level和token-level损失聚合对陈旧数据的容忍度差异
- 提出归一化train-rollout log概率差指标，作为训练崩溃的早期预警信号

### 关键实验
在Qwen3-4B/30B数学推理RL任务、Nemotron-3.5-30B多轮SWE Agent RL任务上完成59组对照实验：平衡节点配比后，推理RL稳态更新吞吐提升1.80~2.15×，300步wall-clock时间降低1.70~2.11×，AIME达标时间加速1.47~2.24×，同时陈旧度稳定在2~3；训练数据陈旧度超过15时，8/15的任务出现崩溃，低于15时无崩溃；归一化log概率差预警AUROC达0.98，远优于单独看陈旧度、Wmax或训练reward。

### 核心结论
异步RL配置优先级为：先完成训练/rollout侧性能优化，再平衡节点配比，最后调整Wmax，节点配比调对的收益远高于盲目调整Wmax。
