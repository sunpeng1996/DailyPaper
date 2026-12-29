---
title: 'FileMem: Remembering Personal Files at the Right Level of Detail'
title_zh: FileMem：支持多粒度存储的个人文件助手记忆系统
authors:
- Hoang-Nhat Nguyen
- Nguyen Bao Anh
- Chen Change Loy
affiliations:
- Nanyang Technological University
- Hanoi University of Science
- Synvo AI
arxiv_id: '2612.42665'
url: https://arxiv.org/abs/2612.42665
pdf_url: https://arxiv.org/pdf/2612.42665
published: '2026-12-26'
collected: '2026-12-29'
category: Agent
direction: Agent 长时记忆 · 多模态多粒度存储
tags:
- Agent Memory
- Multimodal QA
- RAG
- Multi-fidelity Representation
- Cost-aware Reasoning
one_liner: 提出多保真度观测记忆系统解决文件QA粒度差问题，以开源模型追平闭源GPT-5.2回答精度
practical_value: '- 电商多模态商品库RAG可复用R0-R4分级存储架构：R0存商品元数据、R1存结构化参数、R2存图文摘要、R4按需做query关联细粒度解析，平衡精度和算力成本

  - 搜索/推荐的query理解模块可借鉴双阶段校验逻辑：先判断召回内容的粒度是否匹配诉求类型，再校验内容是否支撑具体答案，可大幅降低幻觉率

  - 多模态Agent长时记忆可复用观测复用规则：query无关的粗粒度表征跨请求复用，query关联的细粒度结果仅单次使用，可降低重复感知成本20%以上'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有个人文件QA的RAG/记忆系统通常存储固定粒度表征，粗粒度摘要易缺失细粒度信息导致答案错误，全量存储高保真表征则计算成本极高，存在「粒度差Gap」：召回的相关表征缺少支撑具体诉求的细节，反复重读原始文件又会大幅提升延迟。

### 方法关键点
- 构建R0-R4五级多保真度观测存储：R0存文件系统元数据、R1存原生结构化解析结果、R2存粗粒度无query感知表征、R3存密粒度无query感知表征、R4存query触发的定向细粒度解析结果，仅R0/R1在初始化阶段生成，更高粒度按需生成
- 双阶段声明准入校验：先通过认证表判断当前观测粒度是否匹配声明类型要求，再校验观测内容是否确实支持具体声明，仅双校验通过的内容才会作为答案依据
- 效益成本优先的动态升采样策略：未满足的声明按效益成本比优先选择最合适的文件区域和粒度做定向解析，R2/R3的无query表征可跨请求复用，R4的query相关表征不跨请求复用

### 关键实验
在个人文件QA基准HippoCamp上测试，以Qwen3.8-27B为骨干：FileMem取得65.6 File F1、61.4%回答精度，比最强开源基线ReAct高22.2 File F1、32.7个百分点精度；相比闭源ChatGPT Desktop(GPT-5.2)，File F1接近翻倍（65.6 vs 35.3），精度仅低1.4个百分点，单query耗时仅为GPT-5.2的28%；观测复用可降低媒体密集场景的感知耗时26.7%，无依据声明率从11.7%降到4.9%。

### 核心结论
召回的内容相关不代表它包含回答问题需要的足够细节，存储表征时匹配问题的粒度诉求、按需升采样，比全量高保真存储的性价比高得多。
