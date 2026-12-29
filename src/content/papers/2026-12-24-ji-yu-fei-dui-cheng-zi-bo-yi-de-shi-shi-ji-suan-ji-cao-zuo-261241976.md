---
title: Real-Time Computer Use Agents with Asymmetric Self-Play
title_zh: 基于非对称自博弈的实时计算机操作Agent
authors:
- Rongjie Huang
- Ao Qu
- Kaichen Zhou
- Paul Pu Liang
affiliations:
- Massachusetts Institute of Technology
arxiv_id: '2612.41976'
url: https://arxiv.org/abs/2612.41976
pdf_url: https://arxiv.org/pdf/2612.41976
published: '2026-12-24'
collected: '2026-12-29'
category: Agent
direction: Agent 大小模型异步协作优化
tags:
- Computer-Use Agent
- Asymmetric Self-Play
- Reinforcement Learning
- Multi-Model Collaboration
- Real-Time Agent
one_liner: 提出大小模型非对称异步协作框架与协同自博弈RL方法，打造兼顾性能与速度的实时计算机操作Agent
practical_value: '- 大小模型分层架构可直接复用在电商实时导购Agent、广告投放操作Agent场景：小模型负责低延迟高频操作（如实时响应用户点击、弹窗交互），大模型异步做路径规划、错误修正，既保响应速度又不损失任务成功率

  - 非对称自博弈RL训练范式可迁移到多角色推荐系统Agent训练：固定一个角色更新另一个，避免协作策略漂移，同时加入步数奖励可直接优化端到端任务耗时，适合电商客服工单处理、商品上架自动化等耗时敏感场景

  - 异步非阻塞调度机制可落地在实时交互推荐场景：避免大模型推理延迟阻塞用户交互，用户操作过程中后台大模型异步生成后续推荐策略，无感知更新引导路径，提升交互流畅度'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有计算机操作Agent（CUA）存在明显的速度-性能权衡：小模型推理快但规划、错误恢复能力弱，大模型能力强但延迟高，常规大小模型编排依赖阻塞式调度，会丢失小模型的速度优势，无法适配票券抢购、实时交互游戏、直播助手等时间敏感场景，亟需同时兼顾任务成功率和执行速度的CUA方案。

### 方法关键点
- 非对称Executor-Supervisor架构：4B小模型作为Executor负责GUI、编码等高频低延迟操作，27B大模型作为Supervisor异步提供规划、纠错、任务验收能力，遇到困难任务可直接接管执行，全程Executor无需等待Supervisor推理，避免阻塞
- 非对称协同自博弈RL训练：每轮RL先固定Executor参数更新Supervisor，再固定更新后的Supervisor参数更新Executor，共享融合任务成功率+步数奖励的reward函数，同时优化任务完成度和执行速度，让两个模型自适应适配对方的能力边界
- 分角色SFT预热：基于6k公开GUI交互轨迹加角色专属合成轨迹做SFT，让两个模型先掌握各自的角色职责

### 关键实验
在OSWorld-Verified数据集上，SpeedCUA达到65.6%的任务得分，单任务耗时146.2s，比27B单模型基线快2.14倍，得分还高3个百分点；在OSWorld 2.0上比27B单模型快1.67倍；在实时任务基准Realtime-Bench上零-shot成功率达35%，远超所有同量级开源基线，能完成其他基线无法处理的时间敏感网页、游戏任务。

### 核心认知
大小模型协作的核心不是靠prompt编排走阻塞式调度，而是通过异步协作和协同训练让两个模型各自发挥能力优势，才能同时拿到速度和性能的收益。
