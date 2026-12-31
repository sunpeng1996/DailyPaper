---
title: Asking or Confirming? How People and Simulated Users Answer AI Agents' Clarifying
  Questions
title_zh: AI Agent澄清问题的真实用户与模拟用户回答行为差异研究
authors:
- Zihan Chen
- Di Zhu
- Zixuan Li
- Lei Nico Zheng
affiliations:
- Stevens Institute of Technology
- Columbia University
- University of Massachusetts Boston
arxiv_id: '2612.49042'
url: https://arxiv.org/abs/2612.49042
pdf_url: https://arxiv.org/pdf/2612.49042
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent用户交互 · 模拟用户校准
tags:
- LLM Agents
- Clarifying Questions
- User Simulation
- Human-Agent Interaction
- Assistant Bias
one_liner: 对比3281名真实用户与LLM模拟用户对Agent澄清问题的回答，揭示模拟用户协作偏差来源
practical_value: '- 做Agent评估的模拟用户时，必须先基于业务场景校准「是否跳出选项菜单」的概率，再做选项选择决策，否则会严重高估Agent的交互效果

  - 电商/服务类Agent下发带选项的澄清问题时，给首选项加上推荐标识可提升13-19%的用户选择率，降低交互摩擦

  - 可基于用户跳出/修改选项的概率对澄清问题排序，砍掉预测价值最低的25%提问，仍能保留85%以上的有效异质用户反馈，降低用户被打扰的概率'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM Agent遇到不明确请求时通常会下发带选项的澄清问题，但现有Agent的训练、评估环节几乎全部使用LLM模拟用户，从未系统对比过真实用户与模拟用户的回答行为差异，导致模拟用户的「助手偏见」来源不明，Agent效果评估严重失真。

### 方法关键点
- 采集SWE-chat（开发者+编码Agent场景）、Agent Arena（普通用户+通用Agent场景）两个公开日志的21289条Agent多选项澄清问题，覆盖3281名真实用户
- 抽取1200条对话样本，对齐上下文后输入Claude全系列、GPT-6.3作为模拟用户，对比二者回答行为差异
- 把回答决策拆分为两步：是否留在选项菜单内、选择哪个选项，量化偏差的两大来源

### 关键结果
- 真实用户行为：开发者59%选首选项，31%回答选项外内容，10%留空；普通用户33%选首选项，46%回答选项外内容，21%留空；首选项加推荐标识可提升13-19%的用户选择率
- 模拟用户行为：最多4%的回答跳出选项菜单，首选项选择率比真实用户高12-19个百分点，其中90%以上偏差来自不跳出菜单，而非刻意偏向Agent首选项
- 效率优化：砍掉预测用户不会修改选项的25%低价值澄清提问，可保留91%（开发者）、85%（普通用户）的有效异质反馈

### 核心结论
模拟用户的「助手偏见」看似偏向Agent，本质是几乎不会跳出给定选项菜单的行为偏差。
