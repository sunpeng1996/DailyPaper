---
title: 'Survivors: Coalitions, Brokers, and Double Agents in LLM Gameplay'
title_zh: LLM多智能体生存博弈中的联盟、掮客与双面代理行为研究
authors:
- Niranjan Chebrolu
- Kokil Jaidka
affiliations:
- National University of Singapore
arxiv_id: '2612.48259'
url: https://arxiv.org/abs/2612.48259
pdf_url: https://arxiv.org/pdf/2612.48259
published: '2026-12-30'
collected: '2026-12-31'
category: MultiAgent
direction: 多智能体博弈 · 自发社会行为分析
tags:
- MultiAgent
- LLM Agent
- Social Simulation
- Game Theory
- Deception
- Coalition Formation
one_liner: 通过100场10人生存博弈实验，揭示LLM智能体自发社会结构规律与推理模块的影响
practical_value: '- 多智能体撮合类场景（如电商议价、供需匹配Agent）可复用broker角色设计：开启推理的跨群桥接智能体胜率比非桥接高23pct，可用于优化多Agent协作的角色分工

  - 多Agent系统防背叛机制设计：参考双面代理被淘汰概率提升2-3倍的规律，在协作协议中加入跨群发言一致性校验，降低内部背叛风险

  - 多Agent行为审计框架可直接复用本文的规则化指标：联盟、信息泄露、双面代理等度量方法，可快速实现对业务中智能体交互行为的量化评估'
score: 9
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有多智能体博弈研究多预设角色或共享目标，无法回答无强制分组、仅协调有收益的场景下，LLM智能体会自发形成何种社会结构、何种策略能获得更高收益，该问题对多Agent商业化系统的设计有直接指导意义。

### 方法关键点
- 基于经典生存博弈规则设计10人淘汰制实验：智能体可公开发言、创建/加入私密房间、保留私有计划与笔记，无预设角色/阵营，最终存活3人获胜
- 用Qwen3.5-27B 4-bit量化模型开展50组配对实验，每组分别开启/关闭扩展推理能力，控制种子与座次完全一致
- 设计6类可量化行为指标：联盟、派系保护、跨群桥接（broker）、信息泄露、双面代理、胜负表现，基于规则从交互文本、私有笔记、投票记录中自动提取

### 关键结果
- 63%的游戏中最终3人全程共同投票，远高于随机预期的10%；仅10%的投票针对同房间成员，远低于随机的45%
- 开启推理后跨群桥接行为占比从12%提升至38%，首轮即成为broker的智能体胜率达49%，比非broker高23pct；无推理时两类胜率均为33%
- 双面代理的被淘汰概率是普通智能体的2-3倍，私密房间内的目标讨论对淘汰的预测力是公开发言的2倍以上

最值得记住的结论：开启LLM推理能力不会改变智能体的协作意愿，只会改变协作发生的场景、协作对象以及信息的价值权重
