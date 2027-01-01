---
title: 'To Wait or Not to Wait: When Timely Replies Matter for Interactive Agents'
title_zh: 交互式Agent等待用户回复的决策边界与收益评估
authors:
- Qiang Ma
- Zhiyuan Wang
- Ziyuan Qin
- Lequan Yu
affiliations:
- The University of Hong Kong
- City University of Hong Kong
- Emory University
arxiv_id: '2612.50894'
url: https://arxiv.org/abs/2612.50894
pdf_url: https://arxiv.org/pdf/2612.50894
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 交互式Agent · 等待决策优化
tags:
- Interactive Agent
- Turn-taking
- LLM Agent
- Dialogue System
- Decision Optimization
one_liner: 定义交互式Agent等待用户反馈的三控制门决策边界，可无损削减超50%冗余等待
practical_value: '- 电商客服、导购类对话Agent可直接复用反事实等待剪枝策略：提前枚举所有可能的用户回复，若回复不改变当前决策（如用户不管问啥当前都要先锁库存）则直接执行，可降低50%左右的等待延迟，无性能损失

  - 等待策略要适配业务评价规则：若为填槽类强规则任务（如订单改址、售后登记），槽位全对才达标，适合集中等待；若为开放性商品推荐、咨询类任务，无强制槽位约束，应减少不必要等待，避免效果反降

  - 闭环交互场景可先调研用户修复意愿：若业务用户会主动重复未被响应的需求（如电商咨询用户会反复问同个问题），可放宽等待策略优先快速响应；若用户不会重复（如订票类场景错过需求就无法完成）则必须严格等待关键回复'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM Agent执行多步任务时，用户多为增量输入指令与修正，是否等待用户反馈是核心矛盾：始终等待会提升交互延迟，提前执行则可能出错，但现有研究未明确「提前执行仅延迟处理反馈而非丢弃」场景下的等待收益边界，实际等待的价值被普遍高估。
### 方法关键点
- 提出三类控制门定义等待价值：回复不变性（所有可能的用户回复均不改变当前决策则无需等待）、评分粒度（任务为全对全错还是允许部分得分）、用户修复意愿（用户是否会后续补充遗漏需求）
- 设计反事实等待剪枝策略：枚举所有可能的用户回复，仅当回复会改变当前决策时触发等待，其余场景直接提前执行
- 分别在静态重放、闭环仿真场景下做控制变量测试，对比不同等待策略的收益差异
### 关键结果
测试覆盖GUESSWHAT?!猜物数据集、3个任务导向对话数据集、ConvLab-2闭环仿真环境，验证5个LLM与GRU基线：
- 反事实等待剪枝可对Qwen3-4B无损削减51.4%的等待，对GRU削减41.9%的等待，决策完全不变
- 槽位精确评分场景下，集中等待策略比可部署基线高11.6~15.7pp；无槽位约束场景下，集中等待反而比基线低13.8~17.8pp
- 闭环场景下，用户不会重复遗漏需求时等待收益达19.3pp，用户愿意主动重复时等待收益降至-1.3pp
### 核心结论
交互式Agent的等待收益远比重放实验显示的更窄，仅当等待会改变当前不可修复的决策时才有价值。
