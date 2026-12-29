---
title: Does Reasoning Improve Multilingual Factual Accuracy in LLMs? Evidence from
  Indic Languages
title_zh: 推理能否提升LLM多语言事实准确性？基于印度语言的实证研究
authors:
- Raviraj Joshi
affiliations:
- NVIDIA
arxiv_id: '2612.45210'
url: https://arxiv.org/abs/2612.45210
pdf_url: https://arxiv.org/pdf/2612.45210
published: '2026-12-28'
collected: '2026-12-29'
category: LLM
direction: LLM多语言事实性 · 推理效果评估
tags:
- Multilingual LLM
- Factual Accuracy
- Chain-of-Thought
- Reasoning
- Evaluation
- Indic Languages
one_liner: 基于19种印度语言平行基准，验证推理可大幅缩小LLM非英语与英语的事实准确率差距
practical_value: '- 面向南亚/东南亚小语种市场的电商推荐/Agent业务，开启推理模式可大幅提升小语种用户query理解、事实类问答准确率，低资源小语种增益更显著

  - 多语言LLM效果评估需区分推理/非推理模式，避免仅用英语指标高估小语种表现，导致线上业务效果不及预期

  - 小语种业务可做成本收益测算：若推理带来的准确率增益覆盖额外计算成本，可优先为低资源语言流量开启推理功能，平衡效果与成本'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
当前LLM事实性评估多以英语为核心，非英语尤其是低资源语言的事实准确率普遍偏低，且推理对缩小跨语言事实准确率差距的效果缺乏系统性实证，无法为多语言LLM部署提供可落地的参考。

### 方法关键点
- 采用IndicQuest-v2平行基准，覆盖3471条事实问题，对应英语+19种印度语言共69420个问答样本
- 评估18款闭源/开源LLM，对14款同时支持推理/非推理模式的模型做同模型对照，除2款模型外均控制采样参数一致
- 用Gemma 4 31B做自动评判，仅语义等价且语言匹配的答案判定为正确，拒绝/答错均记为错误

### 关键结果
- 闭源模型中Gemini 3.8 Flash印度语言准确率最高达85.0%，开源模型中NemoChonk Flash最高达75.9%
- 开启推理后，印度语言平均准确率提升15.7个百分点，远高于英语的6.4个百分点，英语与印度语言的准确率差距从18.7个百分点降至9.4个百分点
- 低准确率 tier 的小语种推理增益最高，平均达16.7个百分点

### 核心结论
多语言场景下，为非英语语言开启推理是性价比极高的效果优化手段，但需要承担对应的推理计算成本
