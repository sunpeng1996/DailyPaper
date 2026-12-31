---
title: 'When a Second Look Helps Tool-Using Agents: Timing and Information in Pre-Execution
  Checks'
title_zh: 工具调用Agent预执行检查优化：触发时机与反馈信息的效果研究
authors:
- Yiming Liu
- Ziyue Zhang
- Kepeng Zhou
- Xin Yu
- Chongle Pan
- Jie Cao
affiliations:
- University of Oklahoma
- INRIA
arxiv_id: '2612.48948'
url: https://arxiv.org/abs/2612.48948
pdf_url: https://arxiv.org/pdf/2612.48948
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 工具调用Agent · 预执行检查优化
tags:
- Tool-using Agent
- Pre-execution Check
- Tool Call
- Agent Safety
- LLM Agent
one_liner: 通过受控实验明确工具Agent预执行检查的最优时机与反馈，显著提升多基准任务成功率
practical_value: '- 电商客服、订单操作类Agent可优先加入「会话结束前二次检查」，低算力投入即可减少漏处理用户需求、提前结束会话的问题，实测可提10%以上的任务完成率

  - 对参数敏感、有明确错误返回的工具（比如订单修改、优惠券发放接口），可新增dry run预校验环节，将预执行错误返回给Agent修正，避免实际执行报错影响用户体验

  - 针对无报错的静默工具调用错误（如用户要求退单个商品却调用整单取消接口），暂无通用可落地方案，可基于业务场景自定义规则校验+对话历史语义匹配逻辑兜底

  - 若Agent本身已开启Chain-of-Thought推理，无需对所有工具调用加检查，仅对会话结束回复加检查即可，避免不必要的算力消耗'
score: 9
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有工具调用Agent的预执行检查效果波动大，端到端评估无法区分「触发时机」和「反馈信息」两个核心变量的贡献，导致优化没有明确方向，很多场景下加检查反而降低效果或浪费算力。

### 方法关键点
- 设计受控实验范式，固定检查逻辑，单独调整触发时机和反馈信息，分离两者的效果贡献
- 对所有待执行动作打4类标签：正确调用、环境会拒绝的调用、首次潜在错误、首次错误后的调用，随机触发无额外信息的检查测算不同时机的收益
- 针对错误调用，对比多类反馈的效果：oracle级错误提示、可落地的dry run错误、参数来源校验、会话结束校验等
- 基于实验结论搭建可落地的检查策略，跨多基准测试泛化性

### 关键实验结果
- 测试数据集：BFCL工具调用基准、τ-bench零售/电信/航空基准、ToolSandbox基准；测试模型：Qwen3 4B~32B、Gemma-4-12B-it
- 核心数字：首次潜在错误前触发检查可提9.5~13.5个点成功率，首次错误后触发几乎无收益；拒绝类调用给dry run错误可提8.1个点；仅对结束会话的回复加检查可提12.3个点
- 最终策略将Qwen3-8B的BFCL成功率从18.1%提升至39.3%，在ToolSandbox、τ2电信/航空基准上均有显著提升，仅零售领域收益不稳定

### 最值得记住的结论
工具Agent预执行检查的收益核心取决于触发时机（首次错误前）和反馈内容，找到错误后给对修复信息比找到错误本身更重要。
