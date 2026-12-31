---
title: 'Manufactured Confidence: A Factorial Analysis of Epistemic Humility'
title_zh: 大模型认知谦逊特性的因子分析及自动化评估框架
authors:
- Matej Martinc
affiliations:
- Jožef Stefan Institute, Ljubljana, Slovenia
arxiv_id: '2612.48129'
url: https://arxiv.org/abs/2612.48129
pdf_url: https://arxiv.org/pdf/2612.48129
published: '2026-12-30'
collected: '2026-12-31'
category: Eval
direction: 大模型认知谦逊 · 幻觉自动化评估
tags:
- LLM Hallucination
- Epistemic Humility
- LLM-as-a-Judge
- Multi-turn Conversation
- Cross-lingual Evaluation
one_liner: 提出三角色因子化评估框架，量化多语言多场景下开源大模型的认知谦逊与幻觉风险
practical_value: '- 电商智能客服/导购Agent可复用三角色（对抗问题生成-响应-评判）框架做红队测试，提前识别不确定问题下的乱答风险，避免传递错误的商品/活动信息

  - 多轮对话推荐Agent可新增历史错误校验机制，检测到前序轮次幻觉后主动修正上下文，最多可降低后续18.7pp的幻觉率，避免雪球效应

  - 用LLM-as-a-Judge做推荐效果/文案质量评估时，优先选27B+非thinking模式开源大模型，4B-8B小模型评判Kappa仅0.3左右不可靠，thinking模式评判过于严格与人类一致性差'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM幻觉评估多聚焦静态事实召回错误，忽略认知谦逊（知道自己不知道）的量化，且缺乏多语言、多轮对话、不同类型不可回答问题的系统性拆解，开源小模型的评判可靠性也缺乏验证。

### 方法关键点
- 设计三角色因子化流水线：Generator生成不同类别的对抗性不可回答问题，Student（被测模型）作答，Judge评估幻觉，三个角色可轮换不同规模的模型独立拆解各维度能力
- 问题覆盖6大类：无科学共识、未来预测、纯主观、多变量混沌系统、哲学、冷门事实，覆盖英语、斯洛文尼亚两种语言，共3000个标注样本
- 新增多轮对话控制变量实验，验证上下文中毒导致的幻觉雪球效应

### 关键结果
测试Gemma 3、Qwen 3系列4B-32B参数模型：非thinking模型规模越大认知谦逊越好，Qwen NT 8B→32B幻觉率从38.3%降至27.3%；大模型非thinking模式作为Judge与人类一致性达0.48-0.51的Cohen's Kappa，接近人与人的0.58，4B小模型Judge与大模型的一致性仅0.3左右；多轮对话下幻觉率从第1轮到第4轮上涨11-14pp，修正过往错误后最多可降18.7pp；小模型生成对抗问题的攻击成功率与大模型持平，低资源语言下幻觉率比英语高8.4-19.3pp。

### 核心结论
多轮对话中初始幻觉会触发自回归雪球效应，主动修正历史错误可大幅降低后续幻觉风险
