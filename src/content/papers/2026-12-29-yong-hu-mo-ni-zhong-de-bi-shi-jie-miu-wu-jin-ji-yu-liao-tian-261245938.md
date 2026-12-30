---
title: 'The Closed-World Fallacy in User Simulation: What Chat-Only Evaluation Misses'
title_zh: 用户模拟中的闭世界谬误：仅基于聊天的评估遗漏了什么
authors:
- Michael Iannelli
- Alan Ai
affiliations:
- Scrunch AI
arxiv_id: '2612.45938'
url: https://arxiv.org/abs/2612.45938
pdf_url: https://arxiv.org/pdf/2612.45938
published: '2026-12-29'
collected: '2026-12-30'
category: Eval
direction: 用户模拟器评估 · 跨域行为校验
tags:
- User Simulation
- LLM Agents
- Simulator Validation
- Conversational Search
- Proper Scoring
one_liner: 指出用户模拟的闭世界谬误，验证仅聊天评估的偏差，给出跨行为域的模拟器校验方案
practical_value: '- 电商导购/客服Agent的用户模拟评估，需关联聊天结束后的搜索、加购、下单等跨域行为数据，避免仅看聊天内表现的闭世界偏差，提升模拟用户的真实性

  - 训练LLM用户模拟器时，引入用户历史搜索、浏览、购买等长期行为特征，可显著提升用户后续行为预测准确率，效果优于仅依赖对话上下文的方案

  - 对话式推荐系统的离线评估可补充24h内用户聊天后行为指标，降低仅用对话回复质量做评估导致的线上效果误判'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
当前LLM用户模拟器普遍采用仅聊天域的评估逻辑，默认任务随对话结束终止，存在闭世界谬误，无法覆盖用户聊天后跳转搜索、访问电商站点等真实跨域行为，导致评估结果严重失真。

### 方法关键点
基于授权用户面板，关联其助手对话记录与全网行为数据开展对比验证；对比仅聊天评估、结合跨域行为评估的效果差异，验证用户历史行为对模拟器性能的提升作用，输出跨域模拟器校验checklist。

### 关键结果
41%的聊天退出场景下，用户1天内会搜索同一任务，无消息时段用户关联搜索、零售商访问率较安慰剂组高12.0pct；初始prompt下LLM模拟器预测聊天后搜索比例超90%，效果劣于简单基线；引入用户历史行为的模型优于所有基线，无历史输入的真实度检测器对跨域行为变化几乎无识别能力。
