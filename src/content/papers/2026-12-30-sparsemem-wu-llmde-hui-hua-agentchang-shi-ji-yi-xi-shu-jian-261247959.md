---
title: 'SparseMem: LLM-Free Sparse Retrieval for Long-Term Conversational Agent Memory'
title_zh: SparseMem：无LLM的会话Agent长时记忆稀疏检索方案
authors:
- Zhizhuo Yin
- Yuyang Wang
- Pan Hui
affiliations:
- The Hong Kong University of Science and Technology (Guangzhou)
arxiv_id: '2612.47959'
url: https://arxiv.org/abs/2612.47959
pdf_url: https://arxiv.org/pdf/2612.47959
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent长时记忆 · 稀疏检索
tags:
- AgentMemory
- SparseRetrieval
- ConversationalAgent
- LLMFree
- LongContext
one_liner: 基于学习稀疏表示实现无LLM的长时会话记忆检索，效果超SOTA且构建速度提升上百倍
practical_value: '- 电商客服Agent、用户偏好记忆类对话Agent可直接复用这套无LLM记忆架构，避免大模型构建记忆的高额成本，同时提升多跳关联信息的召回率

  - 学习稀疏表示挖掘长程关联（同语义单元的行为/会话序列）、局部关联（相邻行为/会话的互补信息）的逻辑，可迁移到用户长短期行为序列建模、跨会话推荐场景

  - 召回结果优先输出高相关性片段，再按会话/行为时序分组排列的上下文组织方式，可直接复用在给LLM喂上下文的场景，提升生成答案的准确率

  - 增量更新稀疏邻接矩阵的方案（仅更新新会话的链接，不修改历史链接），可降低长时记忆系统的实时运维成本，适合长期在线的Agent落地'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有会话Agent长时记忆检索存在明显权衡问题：依赖LLM提取结构信息的方案成本极高，BEAM 100K场景下甚至需要数百小时LLM调用时间；而基于稠密语义匹配、关键词匹配的低成本方案会遗漏大量和query语义不直接关联的间接证据（比如多跳关联信息、相邻会话的互补信息），LoCoMo和BEAM数据集中分别有28%和62%的证据轮次不包含query的Top5重要术语，召回效果差。
### 方法关键点
- 用学习稀疏编码器（如SparseUp）将每个会话轮次编码为稀疏加权语义单元向量，组成语义记忆矩阵；基于语义单元共现过滤得到带频带限制的稀疏邻接矩阵，结合会话时序组成结构记忆，全程无LLM调用
- 检索分两步：关联检索从query语义匹配的Top种子轮次出发，沿长程关联、局部时序关联拓展候选集，加权倒数秩融合排序；局部上下文匹配将每个轮次得分融合自身和相邻轮次匹配分，补充召回无query语义单元的间接证据
- 召回结果先输出Top高相关性轮次，再按会话分组按时序排列，适配LLM上下文输入习惯
### 关键结果
在LoCoMo、BEAM 100K基准上，相比SOTA记忆方案，证据召回率平均相对提升9.4%，答案质量平均相对提升5.3%；LongMemEval上效果与SOTA持平；记忆构建速度比LLM-based方案快150~3600倍，单query检索仅十几毫秒，10M token超长历史场景下召回率仍领先所有无LLM基线。

最值得记住的一句话：学习稀疏表示天然暴露的语义单元共现、时序互补关系，足以支撑低成本的结构信息挖掘，可完全替代LLM完成长时记忆的结构构建。
