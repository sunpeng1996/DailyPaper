---
title: 'Weaving the Web at Scale: A Data Probing Study on Document Relations for Long-Context
  and Beyond'
title_zh: 大规模网页文档关系建模：面向长上下文LLM训练的数据集构建研究
authors:
- Hamed Bonab
- Sanket Lokegaonkar
- Colin Lockard
- Nasser Zalmout
- Besnik Fetahu
- Jianshu Chen
- Binxuan Huang
- Qingyu Yin
- Bing Yin
affiliations:
- Amazon Stores Foundational AI
arxiv_id: '2612.44256'
url: https://arxiv.org/abs/2612.44256
pdf_url: https://arxiv.org/pdf/2612.44256
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: 长上下文LLM训练 · 文档拼接
tags:
- Long-context LLM
- Pretraining Data
- Document Graph
- Hyperlink
- Dense Retrieval
one_liner: 提出融合超链接与检索边的大规模长序列构建框架，显著提升多模型长上下文能力
practical_value: '- 电商垂直长上下文Agent/LLM训练时，可复用双来源边思路：把商品关联推荐、详情页跳转链接作为超链接边，搭配语义检索召回的同类商品文档，训练轻量MLP过滤高冗余对，既降低拼接噪声又提升信息密度

  - 长序列线性化可根据目标窗口长度选型：128K以上长窗口采用DFS路径遍历构建长依赖序列，32K以内中短窗口采用BFS邻域遍历，匹配不同任务的依赖距离需求

  - RAG系统的召回后处理可复用该边缘打分逻辑，过滤与query相关但内容高度重叠的召回文档，减少上下文冗余，降低LLM幻觉概率

  - 垂直领域小模型长上下文扩展无需采集大量原生长文档，采用该短文档拼接方案即可达到可比效果，大幅降低数据采集与标注成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
长上下文LLM预训练需要包含跨文档依赖的高质量长序列，但公开语料以短文档为主，随机拼接的无关序列无法提供有效长距离训练信号；现有单独依赖超链接或稠密检索边的序列构建方案，分别存在噪声大、冗余率高、覆盖不全的缺陷，且未在亿级网页规模下验证可扩展性和效果。

### 方法关键点
- 构建覆盖5.93亿去重网页、87亿条语料内超链接的WebGraph，同步构建同语料的稠密检索近邻图，形成双候选边来源
- 训练轻量MLP边缘打分器，输入两个文档的嵌入、差、乘积特征，区分高互补/高冗余边，将检索对的高重叠占比从36.8%降至13.7%
- 线性化阶段支持两种无重复遍历策略：DFS路径遍历适配长上下文需求，BFS邻域遍历适配中短上下文需求，支持百亿级语料并行处理

### 关键结果
在Mistral-7B、Qwen3-4B、Qwen3-30B MoE三个模型上验证，混合边+DFS方案在128K窗口下，RAG/ICL/RULER三项指标比最优单来源方案高1.2-4.7分，MMLU比未拼接基线高5.5-7.1分，Qwen3-30B的128K RAG指标提升7.2分。

> 最值得记住的一句话：超链接和稠密检索边是高度互补的长序列构建信号，混合二者加轻量冗余过滤就能以极低工程成本获得跨模型的长上下文能力增益。
