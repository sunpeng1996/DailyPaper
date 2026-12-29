---
title: 'Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time
  Dual-Brain Voice Agents'
title_zh: Chronicle：实时双脑语音Agent的统一数据、后训练与评估框架
authors:
- Yangzhuo Li
- Yifu Chen
- Shengpeng Ji
- Shangyue Jia
- Hongchen Pan
- Changhao Pan
- Jingyu Lu
- Tianle Liang
- Haorong Ying
- Wenrui Liu
affiliations:
- Xiamen University
- Zhejiang University
- Nanjing University
arxiv_id: '2612.41890'
url: https://arxiv.org/abs/2612.41890
pdf_url: https://arxiv.org/pdf/2612.41890
published: '2026-12-24'
collected: '2026-12-29'
category: Agent
direction: 语音Agent · 双脑架构统一开发框架
tags:
- VoiceAgent
- DualBrainArchitecture
- AgentBenchmark
- RealtimeInteraction
- PostTraining
one_liner: 提出实时双脑语音Agent统一开发框架与WavAgentBench基准，覆盖数据合成、后训练与全链路评测
practical_value: '- 双脑分层架构可直接复用在电商语音导购/客服场景：简单请求（查库存、改地址）由前端轻量模型实时响应，复杂需求（定制穿搭方案、售后纠纷处理）异步委托给后端大模型，平衡响应速度与推理深度，降低大模型调用成本

  - Agentic User Simulator设计可迁移到推荐/广告系统的模拟交互数据生成：先离线定义用户行为规范（人设、决策边界、触发节点），再在线生成符合真实交互逻辑的对话/行为轨迹，解决训练数据稀缺问题，覆盖率远高于纯静态脚本

  - Predicate Graph + Sibling Branching的RL优化方法可复用在长链路Agent任务（全链路导购、多轮广告投放优化）的训练中，解决长周期任务奖励稀疏、错误难归因的问题，大幅降低RL训练的样本成本

  - WavAgentBench的解耦评测思路可用于业务系统的模块迭代：固定harness单独评测前端路由/交互能力，固定前端模型评测不同harness的调度效率，无需全链路改造即可完成模块级AB测，降低迭代成本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有双脑语音Agent落地存在三大瓶颈：缺乏统一公平的跨系统评测基准，不同架构的harness设计差异导致前端能力无法直接对比；训练数据多为静态生成脚本，脱离实时执行环境，缺失异步交互、异常反馈等真实场景信号；训练仅覆盖SFT阶段，长链路任务奖励稀疏、错误归因困难，路由边界学习不充分。

### 方法关键点
- 开源WavAgentBench基准：包含1007个live sandbox实例（749单轮快照、258端到端任务），harness无关设计支持三层解耦评测，覆盖直接聊天、本地工具调用、异步委托三类核心路由场景
- 闭环数据生成pipeline：离线定义结构化用户行为规范（人设、知识边界、依赖节点），在线Agentic用户模拟器结合环境感知、异步时序决策生成实时交互轨迹，搭配模拟后端实现73.85×的rollout速度提升，适配低资源训练场景
- 三阶段后训练范式：基础全双工SFT→混合SFT学习路由边界→在线RL优化，通过Predicate Graph过程奖励拆解节点权重，搭配Sibling Branching反事实回放定位致命错误，解决长链路信用分配问题

### 关键结果
WavAgentBench单任务端到端评测（200例）中，Chronicle训练的Gander（RL版）成功率达54.7%，优于GPT-Realtime-2.1（54.3%）、Qwen3.8-Omni-Flash-Realtime（53.7%），匹配前沿闭源实时语音模型水平，同时保留原生全双工交互能力。

### 核心结论
双脑架构将实时交互与异步推理解耦是平衡Agent响应速度与推理深度的核心路径，统一解耦的评测、仿真数据生成、结构化RL优化是落地的关键支撑
