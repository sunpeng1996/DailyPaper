---
title: Human-Centered Reinforcement Learning
title_zh: 面向可解释与价值对齐的以人为中心的强化学习研究
authors:
- Stephanie Milani
affiliations:
- Carnegie Mellon University
arxiv_id: '2612.43363'
url: https://arxiv.org/abs/2612.43363
pdf_url: https://arxiv.org/pdf/2612.43363
published: '2026-12-26'
collected: '2026-12-30'
category: Agent
direction: RL Agent 可解释性与人类价值对齐
tags:
- Reinforcement Learning
- Human-Centered AI
- Agent Alignment
- Interpretability
- Preference Learning
one_liner: 从行为直观性、可解释性、价值对齐维度构建以人为中心RL体系，破解落地核心障碍
practical_value: '- 可复用RL Agent价值对齐框架：电商导购Agent、搜索推荐策略调优场景可引入人类偏好作为补充奖励信号，替代单一业务指标（如CTR）避免奖励错配导致的用户体验下降

  - 可解释性优化思路：高风险推荐场景（如金融/医疗健康商品推荐）可借鉴多智能体决策透明度优化算法，同时满足合规审计要求与用户信任度提升需求

  - 行为评估方法：借鉴导航图灵测试设计思路，为导购、客服类拟人Agent定制可量化的人智交互评估基准，降低用户认知成本'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
高stakes场景下RL Agent落地存在三大核心障碍：行为不符合人类预期难以建立协作信任；黑箱决策无法满足合规审计要求；代理奖励函数错配/欠定义导致行为偏离人类真实需求。
### 方法关键点
从三个维度构建以人为中心的RL技术体系：1）行为直观性：设计拟人化决策的RL Agent优化路径；2）可解释性：提出两类RL可解释性算法，实现多智能体决策透明化，降低对人工标注的依赖；3）价值对齐：提出决策维度的对齐新框架，引入对齐人类偏好的策略学习算法。
### 关键结果
推出首个通过导航图灵测试的RL Agent，开源面向模糊欠定义任务的RL训练评估基准与配套数据集
