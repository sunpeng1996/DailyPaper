---
title: 'MiniDots: A Minimalist Harness for Proactive and Personal Agents'
title_zh: MiniDots：面向主动式个性化Agent的极简调度框架
authors:
- Fangzhou Xie
- Ziyang Zhou
- Kun Wang
- Moayad Aloqaily
- Safa Otoum
- Yan Feng
- Hongyan Hao
- Zhigang Zeng
affiliations:
- 华中科技大学
- 南洋理工大学
- 阿联酋大学
- 扎耶德大学
- 美团
arxiv_id: '2612.42491'
url: https://arxiv.org/abs/2612.42491
pdf_url: https://arxiv.org/pdf/2612.42491
published: '2026-12-26'
collected: '2026-12-29'
category: Agent
direction: 主动个性化Agent调度框架
tags:
- Personal Agent
- Proactive Agent
- Agent Orchestration
- LLM Agent
- Multi-Agent
one_liner: 提出1主4专的极简个人Agent调度框架，在三大权威基准上取得领先的主动个性化性能
practical_value: '- 用户记忆模块设计可直接复用：给用户偏好记录附加来源、适用scope标签，区分一次性例外与长期规则，避免电商导购、生活服务类Agent误用历史偏好（如用户单次买高端礼品不代表日常消费偏好）

  - 任务前置只读校验逻辑可落地：新增独立的Invoke角色在执行前检查候选计划是否匹配用户记忆、通用规则，可大幅降低个性化服务错误率，如电商下单前自动校验用户过敏禁忌、配送地址偏好

  - 可复用技能沉淀机制可参考：将成功执行的通用流程（如品类选购、优惠券核销逻辑）沉淀为带适用条件的Skill，无需每次任务重新规划，降低Agent调用成本的同时提升执行一致性

  - 极简多角色架构适合业务落地：无需复杂DAG调度，仅用1个主协调器+4个专用子Agent即可覆盖个性化主动服务全流程，大幅降低个人Agent的工程落地复杂度'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有个人Agent框架普遍堆叠复杂模块，存在两个核心痛点：一是混淆记忆存储与适用场景，易将单次选择误判为长期规则；二是将主动性视为外部触发能力，任务执行过程中仅被动响应字面指令，无法主动挖掘用户未明确的潜在需求，最终结果常偏离用户真实预期。
### 方法关键点
- 采用极简架构：1个主协调器统筹4个轻量专用子Agent，共享统一个人工作区，存储用户记忆、可复用技能、当前任务上下文三类数据
- 子Agent明确分工：Memory模块存储带来源、适用范围的用户记录，区分临时例外与长期偏好；Invoke模块独立只读校验候选计划，挖掘潜在需求、检查约束；Skill模块沉淀带适用条件的可复用执行流程；Working模块执行带约束的子任务，返回带证据的执行结果
- 执行闭环：形成ground-execute-verify-retain的紧凑流程，仅在决策可能依赖用户偏好时触发校验，无额外冗余开销
### 关键结果
以GLM-5.2为统一底座测试：
1. AgentIF-OneDay整体得分87.6%，较最强同底座基线高5.5个百分点，隐式指令推理指标提升11.0个百分点
2. π-Bench主动性、完成度分别达73.5%、71.2%，较最强同底座基线分别高5.8、5.3个百分点
3. VitaBench 2.0整体得分48.6%，较同底座基线高5.4个百分点
4. 所有指标领先的同时处于性能-效率Pareto前沿，无显著成本与延迟上升

> 最值得记住的一句话：个人智能不是单次任务的精准执行，而是跨任务持续学习、推理、适配的连续过程
