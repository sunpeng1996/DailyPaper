---
title: 'Maco-RL: Scaling Agent Capabilities with Mixed-Task Reinforcement Learning'
title_zh: Maco-RL：基于混合任务强化学习的Agent能力规模化训练方法
authors:
- Jiacheng Zhang
- Qixing Zhou
- Haiyang Wang
- Qipeng Gu
- Shuzhe Wu
- Feiyang Pan
- Lue Fan
- Dandan Tu
- Zhaoxiang Zhang
affiliations:
- Institute of Automation, Chinese Academy of Sciences
- Huawei Technologies Co., Ltd
arxiv_id: '2611.34703'
url: https://arxiv.org/abs/2611.34703
pdf_url: https://arxiv.org/pdf/2611.34703
published: '2026-11-25'
collected: '2026-11-30'
category: Agent
direction: Agent 混合任务RL训练优化
tags:
- Mixed-Task RL
- LLM Agent
- RL Training
- Task Sampling
- Tri-Buffer Sampling
one_liner: 提出混合任务RL框架Maco-RL，通过配额调度与三缓冲采样大幅提升Agent训练效率与能力上限
practical_value: '- 多任务Agent训练可复用梯度混合策略：每个更新batch混合多任务梯度，替代单任务交替更新，能避免任务间政策漂移、降低训练崩溃概率，适合电商导购Agent多场景（客服/下单/售后）联合RL优化

  - 三缓冲采样（TBS）可直接迁移到推荐系统的RL排序训练：按未解决/部分解决/历史任务拆分采样池，固定配额分配算力，平衡探索新场景、巩固已有能力、避免历史效果退化，适合多流量域联合调优

  - 异构任务异步调度方案可复用：给耗时更长的任务分配更多并发rollout槽位，对齐不同任务的轨迹供给速度，减少训练空转，适合包含多模态交互、长路径决策的Agent工程落地'
score: 9
source: huggingface-daily
depth: full_pdf
---

### 动机
当前LLM Agent多采用「单任务RL训练后蒸馏整合能力」的方案，训练效率低、跨任务迁移收益弱；直接混合任务RL（MixRL）存在训练不稳定、算力分配不合理、新增任务易遗忘旧能力等问题，难以规模化扩展Agent通用能力。

### 方法关键点
- 异步混合任务训练框架：rollout生成与策略更新解耦，每个更新batch按固定配额混合多任务梯度，给耗时更长的任务分配更多并发rollout槽位避免训练空转，同时限制轨迹版本滞后阈值缓解off-policy问题
- 三缓冲采样（TBS）：将任务分为三类缓冲池按固定配额采样：20%配额给Frontier Buffer探索未解决任务（连续失败任务设冷却期），60%配额给Reinforcement Buffer优先采样低成功率的部分解决任务巩固能力，20%配额给History Buffer均匀采样历史任务避免能力遗忘

### 关键结果
在SWE-bench、Terminal-Bench、Claw系列、FeatureBench共5个Agent基准测试：Maco-RL将Qwen3.5-27B的整体得分从43.6提升到60.1，超过Qwen3.6-27B；将Qwen3.8-27B的整体得分从61.4提升到67.0，27B参数量即可超越多个更大参数量的前沿模型；相比单任务RL，相同算力下平均Pass@1提升4.14pp，训练效率更高。

### 核心结论
混合任务RL直接联合训练的效果和效率均优于「单任务训练+蒸馏整合」的方案，是规模化提升通用Agent能力的高性价比路径。
