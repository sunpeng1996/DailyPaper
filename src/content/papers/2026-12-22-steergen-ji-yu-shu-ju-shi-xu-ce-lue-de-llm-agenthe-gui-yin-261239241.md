---
title: 'Don''t Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM
  agents with data-temporal policies'
title_zh: SteerGen：基于数据时序策略的LLM Agent合规引导框架
authors:
- Debangshu Banerjee
- Hrishi Sunder
- Changming Xu
- Gagandeep Singh
affiliations:
- University of Illinois Urbana-Champaign
arxiv_id: '2612.39241'
url: https://arxiv.org/abs/2612.39241
pdf_url: https://arxiv.org/pdf/2612.39241
published: '2026-12-22'
collected: '2026-12-28'
category: Agent
direction: LLM Agent 运行时合规管控
tags:
- LLM Agents
- Runtime Verification
- Temporal Logic
- Policy Enforcement
- Tool Calling
one_liner: 提出写一次时序数据逻辑，给Agent错误提供可执行反馈提升合规性与任务完成率
practical_value: '- 电商客服/售后Agent的业务规则管控可复用WO-TDL逻辑，将「先核身再查订单」「退款金额不超过实付」这类跨步骤带数据依赖的规则统一用声明式语言定义，避免硬编码if-else的维护灾难

  - Agent工具调用拦截后的反馈机制可直接复用：不要仅返回「操作不允许」，而是返回合法参数、前置步骤、禁止原因三类反馈，可大幅降低中小模型重复犯错概率，无需靠增大模型规模提合规性

  - 离线预编译策略到查询表、线上无SMT调用的架构适合高并发电商Agent场景，线上延迟仅与公式长度线性相关，满足生产性能要求'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有LLM Agent运行时护栏仅支持单步规则校验，无法感知跨步骤的时序+数据依赖（如先核身再退款、退款金额不能超过订单实付），违规后仅返回拒绝结果无修正指引，导致Agent反复犯错或直接放弃任务，中小模型在电商客服、订单处理这类高频场景下的合规性和任务完成率极低。

### 方法关键点
- 提出WO-TDL（写一次时序数据逻辑）声明式策略语言，基于交易场景核心数据（用户ID、订单金额、核身状态）写入后不变的特性，时序规则用LTLf表达、数据依赖用写一次寄存器存储，兼顾规则表达能力与可判定性
- 离线阶段将WO-TDL策略编译为符号DFA，预计算所有状态的可延伸性、反馈查询表，通过量词消去实现线上校验无需调用SMT求解器，性能满足实时要求
- 违规后自动生成三类可执行反馈：当前操作的合法参数列表、操作完全不可行的判定与原因、操作可行所需的最短前置步骤序列，直接引导Agent修正动作

### 关键实验
在τ2-bench、MANTRA两个Agent基准数据集上，对比现有最强护栏基线，搭配GPT系列模型与开源模型时，任务完成准确率最高提升18.4个百分点。

### 核心洞见
给Agent的错误反馈不能只说不行，要说怎么才行，其收益远高于单纯靠增大模型规模提升规则遵循能力。
