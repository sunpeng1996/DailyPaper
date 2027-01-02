---
title: Evolving Physics Simulators via Next-Frame Prediction with Agent Swarms
title_zh: 基于智能体群与下一帧预测的物理模拟器演化方法
authors:
- Lunjun Zhang
- Jimmy Ba
affiliations:
- University of Toronto
arxiv_id: '2612.51061'
url: https://arxiv.org/abs/2612.51061
pdf_url: https://arxiv.org/pdf/2612.51061
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: 多智能体协作 · 世界模型演化
tags:
- Agent Swarm
- World Model
- Physics Simulator
- Next Frame Prediction
- Code Generation
one_liner: 用智能体群替代梯度下降，通过下一帧预测自动演化性能超大模型与传统引擎的可解释物理模拟器
practical_value: '- 可复用智能体群替代梯度下降的无梯度迭代优化思路，用于推荐系统规则类策略（流量调控、规则召回）的自动迭代，直接产出可解释的规则代码

  - 下一帧预测的闭环反馈机制可迁移到生成式推荐效果优化，基于用户后续行为自动迭代生成式推荐的prompt模板、召回规则代码

  - 多智能体分工（感知重建、推演决策、代码改写）的架构可复用在电商大促规则自动配置、广告投放策略调优等复杂业务Agent系统设计'
score: 6
source: arxiv-cs.AI
depth: abstract
---

### 动机
现有视频世界模型的知识存储在权重中不可解释，传统物理模拟器的规则固定，无法基于真实数据自动迭代优化，缺少可验证、可解释的世界模型自动演化方案。
### 方法关键点
用智能体群替代梯度下降，通过最小化真实机器人视频的下一帧预测误差迭代演化物理模拟器：智能体分工完成历史帧3D世界重建、机器人下一动作推演、模拟器源代码（含物理规则）重写的全流程优化。
### 关键结果
1. 经过近10000 agent小时迭代，演化模拟器在验证集PSNR、AI法官偏好上显著优于64B参数的Cosmos 3 Super
2. 生成的物理求解器效果超越MuJoCo、Newton传统引擎，在20个公开实验室实验中赢下16个
3. 在40个机器人控制任务中，前沿LLM在演化模拟器上的控制效果超越VLA、WAM模型，基于模型的控制增益更高
