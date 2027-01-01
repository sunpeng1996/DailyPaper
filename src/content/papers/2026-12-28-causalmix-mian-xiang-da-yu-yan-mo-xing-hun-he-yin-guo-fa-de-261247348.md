---
title: 'CausalMix: Benchmarking Hybrid Causal Discovery with Language Models'
title_zh: CausalMix：面向大语言模型混合因果发现的基准测试套件
authors:
- Yuen Chen
- Hari Sundaram
- Han Zhao
affiliations:
- University of Illinois Urbana-Champaign
arxiv_id: '2612.47348'
url: https://arxiv.org/abs/2612.47348
pdf_url: https://arxiv.org/pdf/2612.47348
published: '2026-12-28'
collected: '2027-01-01'
category: Eval
direction: 混合因果发现 · LLM能力评测基准
tags:
- Causal Discovery
- LLM Benchmark
- Hybrid Reasoning
- Causal Graph
- Evaluation Suite
one_liner: 提出可独立控制语义与数值证据的混合因果发现评测套件CausalMix，系统性测试7款LLM的因果发现能力
practical_value: '- 电商用户转化归因、推荐策略效果分析场景，可借鉴CausalMix的变量控制方法，独立校验业务先验规则和真实行为数据的一致性，避免先验偏见掩盖新的因果规律

  - 构建业务分析Agent的因果推理模块时，可采用「经典统计算法输出初始因果图+LLM结合业务语义修正」的混合架构，比纯LLM或纯统计算法的结果更稳定

  - 当LLM处理结构化行为数据受上下文窗口限制时，可参考论文的紧凑表格编码方案，平衡token占用和信息保留度，提升中小规模结构化数据的推理准确率'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有混合因果发现方法无法区分模型输出是依赖预训练语义先验还是数值证据，当两者结论一致时无法拆解不同来源的贡献，且缺乏能模拟「语义先验与数据冲突」场景的标准评测套件，导致LLM在因果发现任务的能力边界不清晰，难以落地到实际业务。
### 方法关键点
- 提出CausalMix评测套件，支持独立控制语义信息（变量名、标签）、数值证据（观测/干预样本）、因果结构三个变量，可构造语义与数据冲突的测试场景
- 设计4类对照实验：变量标签匿名化、增减样本量、调整干预样本比例、固定标签修改因果结构，分别评估不同证据源的贡献
- 新增新边召回率、旧边保留率指标，单独衡量模型对因果关系变化的适配能力，避免全图准确率掩盖局部因果发现失败的问题
### 关键结果
实验覆盖7款LLM、4种纯数据因果发现方法，在31张5-1041变量的因果图上测试：
1. 加入数值样本后GPT-6-Astra的平均有向边F1从53.32%提升到62.63%，超过纯数据最优方法GIES的59.48%
2. 小图（<20变量）上GPT-6-Astra F1达89.3%领先，中图（20-99变量）与GIES的71.6%基本持平，大图（≥100变量）因上下文窗口限制骤降至36.46%
3. 当语义先验与数据冲突时，GPT-6-Astra仅能召回52.13%的新因果边，GPT-6-Luna仅召回2.48%

最值得记住的结论：LLM的因果推理能力高度依赖预训练语义先验，探索未知因果关系时匿名化变量标签可提升新边召回率，但会增加伪边风险。
