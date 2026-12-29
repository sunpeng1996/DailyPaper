---
title: 'Millisecond Retrieval, Second-Scale Answers: Measuring and Reducing Latency
  in Hybrid Document-Tabular RAG'
title_zh: 混合文档-表格RAG系统的延迟测量与低延迟优化方法
authors:
- Marawan Yakout
- Tannistha Maiti
affiliations:
- University of London
- Deepkapha AI Lab
arxiv_id: '2612.45247'
url: https://arxiv.org/abs/2612.45247
pdf_url: https://arxiv.org/pdf/2612.45247
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: 混合RAG · 延迟优化
tags:
- RAG
- Latency Optimization
- Query Routing
- Text-to-SQL
- Hybrid Retrieval
one_liner: 通过本地选择性路由与并行LLM调用优化混合RAG延迟，无精度损失
practical_value: '- 优先做全链路耗时占比统计再做优化：RAG系统中检索耗时通常占比不足1%，盲目优化向量检索收益极低，核心瓶颈是串行LLM调用轮次

  - 可复用轻量路由方案：采用通用+业务定制词汇加权打分+拒识机制实现无LLM路由，覆盖60%左右query可省1次LLM调用，降延迟18%且无精度损失，适配电商导购、智能客服等场景的结构化/非结构化query分流

  - 并行/推测执行trick：无依赖的LLM调用（如文档内容处理和SQL生成）并行执行，可降对应分支16%-26%延迟；结构化query占比高的场景可开启SQL推测生成，进一步降低结构化查询延迟'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有RAG优化工作大多聚焦检索侧效率提升，但实际生产中混合文档+结构化表格的RAG系统里，检索耗时占比不足1%，99%以上延迟来自串行LLM调用轮次，缺乏针对全链路的延迟瓶颈定位与优化方案，无法满足对响应速度要求高的ToC场景需求。

### 方法关键点
- 全链路耗时埋点：拆分混合RAG各阶段耗时，定位核心瓶颈为串行LLM调用，每轮调用平均耗时403ms
- 本地选择性路由：采用无LLM调用的词汇加权打分（聚合、统计类词汇归SQL分支，解释、文献类词汇归文档分支）+ schema校验+拒识机制，仅当规则无法判断时才调用LLM路由
- 并行与推测优化：Hybrid校验分支的SQL生成与文档声明提取并行执行；路由分类与SQL生成并行启动，若最终分支不需要SQL则丢弃结果

### 关键实验结果
测试覆盖地学语料、企鹅公开语料共159道域外测试题，对比基线为全LLM路由混合RAG、纯文档RAG：
- 本地路由覆盖48%~61%的query，路由精度86%~100%，平均延迟降低18.2%，无精度损失
- 并行优化使Hybrid分支中位数延迟降低16%~26%，无额外token开销；推测执行使SQL类query中位数延迟降低32.5%，额外token开销16.6%
- 最终优化版混合RAG比同精度LLM路由混合RAG中位数延迟低8.5%，纯文档RAG完全无法回答20道结构化查询，混合RAG全部答对

### 核心结论
翻倍检索速度只能让RAG总延迟降低不足0.5%，而减少一次串行LLM调用就能降低近400ms延迟，优化前先做全链路耗时统计是核心前提
