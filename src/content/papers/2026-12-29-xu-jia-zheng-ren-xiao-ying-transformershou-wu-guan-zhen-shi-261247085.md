---
title: 'False Witnesses: When Irrelevant Facts Change Transformer Answers'
title_zh: 虚假证人效应：Transformer受无关真实事实误导的机制研究
authors:
- Xianquan Yan
- Kehan Liu
- Hakan Akgün
- Kenji Kawaguchi
- Ching Hua Lee
affiliations:
- National University of Singapore
arxiv_id: '2612.47085'
url: https://arxiv.org/abs/2612.47085
pdf_url: https://arxiv.org/pdf/2612.47085
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: LLM 上下文推理失效机制
tags:
- Transformer
- Attention Mechanism
- Context Reasoning
- Model Robustness
- Activation Patching
one_liner: 识别Transformer受匹配错误提示的无关真实事实误导的失效模式，揭示注意力机制成因与优化路径
practical_value: '- RAG 系统召回结果排序优化：无关匹配结果即使内容真实也可能误导LLM生成，召回阶段需对query关联度低但匹配用户/上下文提示的结果做降权，避免虚假证人效应导致生成错误答案

  - Agent 工具调用结果校验：工具返回的多条实体相关记录中，需增加实体归属校验环节，避免匹配错误提示的无关实体记录被LLM优先选中，提升多跳推理准确率

  - 电商导购LLM微调优化：可构造虚假证人效应的对比样本（同问题、同正确答案，仅增加无关匹配事实）加入LoRA微调数据，仅需25轮左右更新即可大幅提升模型抗误导能力

  - 推荐理由生成校验：生成商品推荐理由时，需校验引用的商品属性是否属于当前推荐商品，避免LLM引用其他相似商品的真实属性生成错误推荐文案'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有研究多关注模型事实准确性，忽略了「真实但无关的事实」对推理结果的干扰——即使模型掌握正确知识，也可能因为无关事实匹配了错误提示，导致回答错误，这类失效在RAG、多跳推理场景广泛存在，但缺乏量化研究和机制解释。

### 方法关键点
- 设计受控双步推理任务：通过两个随机映射函数f（实体→中间值）、g（中间值→答案）明确定义事实相关性，避免自然语言的歧义性
- 提出equal-function测试框架：构造仅存在「虚假证人」（匹配错误提示的无关实体真实关系）的配对输入，保证所有实体的正确答案完全一致，隔离虚假证人的干扰效应
- 结合activation patching做因果干预，定位注意力层Q/K/V三个组件的具体作用
- 覆盖16个从0训练的2层Transformer和12个预训练LLM（1.5B-14B参数）做验证

### 关键实验
- 从0训练的2层Transformer：无提示时准确率99.8%，加入虚假证人后，错误提示跟随率从20.1%翻倍到41.3%
- 预训练LLM：Qwen3-14B无提示时准确率99.5%，加入虚假证人后错误提示跟随率从57.1%升至91.3%，12个测试LLM全部出现该效应
- 优化方案：允许第一层注意力访问完整映射表，错误提示场景下准确率从38.3%升至98.9%；仅需25轮LoRA微调即可消除Qwen3-4B的虚假证人效应

### 核心结论
仅验证检索到的事实是否真实无法识别虚假证人，还必须校验该事实的所属实体是否与查询匹配
