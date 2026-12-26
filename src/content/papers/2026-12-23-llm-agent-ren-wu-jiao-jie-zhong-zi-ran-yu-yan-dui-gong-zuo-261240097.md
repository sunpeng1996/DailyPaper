---
title: 'State in Plain Words: How Language Reshapes Work Across LLM Agent Handoffs'
title_zh: LLM Agent 任务交接中自然语言对工作状态的重塑机制研究
authors:
- Yiheng Sun
- Huifei Wang
- Yancheng Zhu
- Zhenyu Li
- Zebin Zhao
- Yifan Yuan
affiliations:
- Shenzhen University
arxiv_id: '2612.40097'
url: https://arxiv.org/abs/2612.40097
pdf_url: https://arxiv.org/pdf/2612.40097
published: '2026-12-23'
collected: '2026-12-26'
category: MultiAgent
direction: 多Agent协作 · 任务交接状态优化
tags:
- Multi-Agent
- Task Handoff
- State Drift
- Workflow Reliability
- LLM
one_liner: 量化LLM Agent交接中的状态漂移问题，提出结构化协议提升多Agent链路可靠性
practical_value: '- 电商客服/履约多Agent流转场景，需单独校验核心约束的语义属性，比如用户明确要求的「必须优先发顺丰」不能在交接摘要中弱化为「建议发顺丰」，16.8%的单步交接就会出现此类无依据漂移

  - 长链路Agent任务（如大促活动全流程协同、用户全生命周期运营）可复用JGHP协议，结构化记录每个待办的生效条件、更新触发规则，受限任务下跨证据场景联合决策准确率可提升18.8pp

  - 不要仅用单步决策准确率评估多Agent链路可靠性，32.7%的决策反转发生在所有事实都可召回的场景，需额外测试条件变化时（如用户诉求变更、库存状态更新）的决策一致性

  - Agent记忆压缩/会话摘要模块，除了事实召回率指标，需新增claim状态校验规则，避免事实完整但属性漂移导致的后续错误'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
LLM Agent单Agent跨阶段续跑、多Agent协同都依赖自然语言传递工作状态，现有方案仅关注事实信息的召回率，忽略了诉求的属性（如强制/建议、待办/已完成）漂移，这类漂移会导致下游决策错误，却缺乏系统性的量化分析和优化方案。

### 方法关键点
- 工作状态建模为三要素：事实内容、claim状态（确定性、来源、范围、共识、模态）、更新触发条件，定义无依据的状态变更为state drift
- 设计15组控制变量实验，拆分写者信息传递偏差、读者对相同文本的解读偏差两类影响因素
- 提出Justification-Grounded Handoff Protocol (JGHP)，结构化记录每个claim的依据和更新条件，变更时需匹配对应证据才能更新状态

### 关键结果
基于6个公开语料的360个任务测试：16.8%的单步交接就会发生无依据的claim状态漂移；即使所有查询主题都可完整召回，读者仍会反转32.7%的基于全量原始记录的决策；JGHP在需要等待前置条件的受限任务下，比纯文本交接的跨证据场景联合决策准确率提升18.8个百分点。

> 最值得记住的结论：自然语言交接的可靠性不能只看事实是否完整，对事实的定性属性扭曲同样会导致整个链路失败，正确的当前决策可能掩盖后续条件变更时的响应失效
