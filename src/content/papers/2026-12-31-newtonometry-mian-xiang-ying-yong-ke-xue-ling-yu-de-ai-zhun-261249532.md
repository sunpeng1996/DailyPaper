---
title: 'Newtonometry: Benchmarking AI Agents on Applied Science'
title_zh: Newtonometry：面向应用科学领域的AI Agent基准测试集
authors:
- Suhaas Garre
- Sushant Mehta
- Edwin Chen
affiliations:
- Surge AI
arxiv_id: '2612.49532'
url: https://arxiv.org/abs/2612.49532
pdf_url: https://arxiv.org/pdf/2612.49532
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent能力评测 · 专业场景工作流
tags:
- Agent
- Benchmark
- Agent-as-Judge
- Scientific-Agent
- LLM-Evaluation
one_liner: 构建41个含缺陷真实应用科学工作流的Agent基准，评测36种模型配置最优pass@1仅40.7%
practical_value: '- 做业务Agent（如电商运营数据分析Agent、广告投放归因Agent）评测时可复用Agent-as-Judge架构，用具备工具调用能力的大模型作为裁判，自动校验结果正确性、方法合规性，大幅降低人工标注成本

  - 复杂业务Agent的鲁棒性测试可参考该基准的陷阱设计逻辑，主动在输入中加入异常数据、错误前置信息，验证Agent是否能识别并规避错误输入，比如用户行为数据里的刷量作弊数据

  - 长周期业务任务的Agent性能评估可采用「pass@N+达标阈值（如95%符合要求）」的双指标，兼顾容错性和任务完成质量，避免单看局部正确率的偏差

  - 可复用该基准的成本-效果评估思路，对线上业务Agent做Pareto前沿选型，平衡推理成本与任务完成率，比如商品文案生成、搜索query改写Agent选性价比最高的模型配置'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有科学类Agent基准多为封闭式问题、复现已有成果或仅校验结果，缺少真实工作场景下含错误/误导性输入、需要自主决策分析的长周期任务，无法准确衡量Agent在实际专业工作中的表现。

### 方法关键点
- 数据集：41个跨工程、化学、经济、天文等领域的真实应用科学任务，由一线从业者撰写，平均每个任务含30个工作文件，28个任务内置错误/误导性信息且无提示，难度对应人类专家3天全职工作量
- 评测框架：基于OpenHands SDK搭建统一Agent运行沙箱，提供4核16G环境、专业科学工具包，无外网访问，最多支持6小时1000轮交互
- 评分机制：采用Agent-as-Judge架构，用Claude Opus 5.5作为自动裁判，对照任务作者制定的细粒度评分规则（平均每个任务44条），满足95%以上规则才算pass，核心指标为pass@1

### 关键结果
- 评测36种主流模型配置，最优GPT 6.3 Astra pass@1仅40.7%，中位数模型pass@1仅5.3%，10个任务无任何模型通过
- 头部11款模型平均满足84%的评分规则，37%的尝试落在80%-95%区间（接近通过）
- 头部模型在工程领域pass率超40%，化学材料领域仅约16%，对需要证据支撑的规则漏判率最高达29%

### 最值得记住的一句话
即使是当前最强的大模型Agent，在真实专业工作流场景下的任务完成率仍不足五成，且普遍存在「发现错误但仍使用错误数据」「得出正确计算结果但未推导出对应结论」的问题。
