---
title: 'Moodist: GPU Collectives as CPU-Driven Compiled Plans'
title_zh: Moodist：CPU驱动编译执行的GPU集合通信库
authors:
- Vegard Mella
- Thu Ngoc Le
- Jacob Kahn
affiliations:
- FAIR at Meta Superintelligence Labs
- Columbia University
arxiv_id: '2612.45769'
url: https://arxiv.org/abs/2612.45769
pdf_url: https://arxiv.org/pdf/2612.45769
published: '2026-12-29'
collected: '2026-12-30'
category: Training
direction: 分布式训练 · GPU集合通信优化
tags:
- Distributed Training
- GPU Communication
- Collective Library
- NCCL
- RDMA
one_liner: CPU驱动零拷贝架构的GPU集合通信库，性能大幅优于NCCL等主流方案
practical_value: '- 若业务涉及大参数LLM/MoE模型分布式训练/RL微调，可直接替换NCCL为Moodist，GB300环境下可获得1.44-1.98x的集合通信加速，降低训练成本

  - 做跨集群模型权重同步（多机房LLM推理服务权重更新、RL训练策略分发），可复用其compile_op机制，671B参数模型传输仅需0.5s，比PyTorch
  DTensor快32倍

  - 自研分布式训练框架的团队，可借鉴其CPU编排+零拷贝RDMA+rail对齐分层通信架构，优化中小消息通信latency，提升多机多卡训练效率'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
大模型预训练、RL微调等分布式工作负载的通信开销占比极高，主流NCCL等通信库存在依赖GPU CTAs、多级缓存拷贝、握手开销大、拓扑适配不灵活等问题，成为大模型训练的核心性能瓶颈。

### 方法关键点
- 架构采用CPU驱动编排，单CPU线程跑协程调度通信，NVLink域内通信走自动生成的内核，避免占用GPU计算资源
- 全路径默认零拷贝，基于单边RDMA直接在用户缓冲区之间传输数据，无中间缓存拷贝，CPU引擎调度避免网络热点
- Rail对齐的分层通信机制，优先走NVLink域内传输，跨域仅传一次聚合后的数据，减少跨网流量
- JIT编译通信计划，根据张量分片、拓扑结构自动生成最优执行闭包，支持任意形状张量的reshard定制

### 关键结果
在GB300 NVL72集群上对比NCCL 2.30.7、PyTorch DTensor等基准：标准集合算子几何平均加速比1.44~1.98x，最高达4.98x；671B参数模型跨集群传输仅需0.5s，比PyTorch DTensor快32倍；FSDP训练场景下比NCCL快1%~8%，通信计算重叠场景仍有收益。

### 核心启示
通信性能的核心瓶颈是传输路径规划而非内核效率，将调度权交给CPU做全局编排+零拷贝传输，可大幅降低分布式训练的通信开销。
