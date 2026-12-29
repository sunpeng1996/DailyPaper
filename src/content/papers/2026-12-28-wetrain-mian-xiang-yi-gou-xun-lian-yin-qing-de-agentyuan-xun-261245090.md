---
title: 'WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous
  Execution Engines'
title_zh: 'WeTrain: 面向异构训练引擎的Agent原生训练控制面框架'
authors:
- Xu Lin
affiliations:
- Independent Researcher
arxiv_id: '2612.45090'
url: https://arxiv.org/abs/2612.45090
pdf_url: https://arxiv.org/pdf/2612.45090
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Agent训练控制 · 异构引擎适配
tags:
- Agent
- TrainingControl
- HeterogeneousComputing
- RLHF
- GRPO
one_liner: 提出解耦Agent训练控制与异构执行引擎的WeTrain框架，实现跨框架可靠训练干预执行
practical_value: '- 训练稳定性优化可直接复用预提交门控机制：在推荐/广告大模型分布式训练的optimizer step前，统一校验梯度范数、损失、KL等指标，多worker同步决策是否跳过更新，相比仅回滚权重的方案，可避免AdamW等优化器状态残留错误，故障恢复准确率从31.95%提升至79.61%

  - 跨框架训练系统搭建可借鉴四元原语适配器设计：将观测、预提交校验、动作执行、采样规划四个能力分层抽象，无需为每个训练框架重复实现控制逻辑，适配成本从O(N*M)降至O(N+M)

  - RLHF训练降本可复用课程路由策略：过滤零方差奖励组，推理任务上rollout利用率提升1.25~1.95x，减少采样推理成本

  - 训练异常排查可复用append-only飞行日志+离线重放能力：0.32ms即可重放50步训练决策，快速迭代阈值策略，无需重复跑训练'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
当前大模型、Agent训练框架异构性极强（涵盖PyTorch生态、分布式训练引擎、非PyTorch runtime、RL训练API等19+主流框架），训练控制逻辑（异常检测、学习率调整、故障恢复）需针对每个框架重复实现，且干预逻辑和执行耦合容易导致状态不一致：单worker跳过更新会导致副本发散，仅回滚权重会保留优化器的错误moment，大幅降低训练稳定性和迭代效率。

### 方法关键点
- 架构参考网络数据面/控制面分离思想，分为两层：纯CPU运行的通用控制内核（预提交门控、分布式同步屏障、append-only飞行日志、MCP服务）和可选RLVR领域插件（课程路由、校准门控等），控制逻辑与执行引擎完全解耦
- 设计四元原语适配器协议，覆盖观测、预提交校验、动作执行、可选采样规划四大能力，定义L1~L4四级兼容等级，19种主流训练框架可快速适配
- 核心机制：预提交门控在optimizer step前统一决策，所有worker同步执行跳过/更新操作，完整保留权重+优化器状态；分布式屏障用rank0广播决策，避免多worker决策不一致

### 关键结果
- 适配19种训练框架，注入故障场景下TPR100%、FPR0%；2卡TRL分布式训练中，同步决策机制将最终参数差异从4.61×10⁻⁵降至0，完全避免副本发散
- 故障恢复场景下，预提交门控的准确率达79.61%，远高于仅回滚权重的31.95%
- MATH-500数据集上，课程路由方案比GRPO平均准确率高5.99pp，rollout利用率提升1.25~1.95x
- 控制面总延迟仅1.15ms/step，占30s RL训练步的0.0038%，性能损耗可忽略

训练控制逻辑与执行引擎解耦不仅能大幅降低跨框架适配成本，还能通过统一的预提交同步机制从根源上避免分布式训练的状态不一致问题，为Agent训练稳定落地提供通用基础设施
