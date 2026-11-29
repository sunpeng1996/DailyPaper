---
title: Deep Reinforcement Learning for Multi-UAV Data Harvesting Under Variable Team
  Sizes and Agent Loss
title_zh: 可变团队规模与Agent损失下多无人机数据采集的深度强化学习
authors:
- Thiago de Souza Lamenza
- Bruno José Olivieri de Souza
- Markus Endler
affiliations:
- Pontifícia Universidade Católica do Rio de Janeiro
arxiv_id: '2611.34818'
url: https://arxiv.org/abs/2611.34818
pdf_url: https://arxiv.org/pdf/2611.34818
published: '2026-11-25'
collected: '2026-11-29'
category: MultiAgent
direction: 多智能体协作 · 故障容错
tags:
- MARL
- MADDPG
- Multi-Agent
- Fault Tolerance
- Reinforcement Learning
one_liner: 提出支持动态团队规模与Agent故障容错的多智能体强化学习框架F-MADDPG
practical_value: '- 多Agent系统动态扩缩容场景可借鉴F-MADDPG的可变规模适配逻辑，避免不同规模下重复训练策略

  - 对Agent宕机容错有要求的业务（如推荐链路多Agent调度），可参考其故障鲁棒性设计思路，无需在训练阶段主动注入故障即可获得容错能力

  - 多Agent训练采样策略可优先选用逆基数采样，相比均匀采样能获得更优的策略收敛效果'
score: 4
source: arxiv-cs.LG
depth: abstract
---

### 动机
传统多智能体强化学习（MARL）针对固定团队规模训练策略，不同规模下重复训练成本极高，且固定规模策略对Agent故障鲁棒性差，无法适配团队规模动态变化的场景。

### 方法关键点
改进MADDPG得到柔性变体F-MADDPG，支持智能体、任务节点数量动态调整，可适配任务过程中Agent永久下线的灾难性故障；同时对比评估不同团队规模采样策略、训练阶段故障注入的实际效果。

### 关键结果
F-MADDPG可跨不同团队规模有效学习，平均任务完成速度较MADDPG基线更快；逆基数团队规模采样效果优于均匀采样；遭遇永久Agent损失后仍可保持有效，训练阶段主动注入故障无明确性能增益。
