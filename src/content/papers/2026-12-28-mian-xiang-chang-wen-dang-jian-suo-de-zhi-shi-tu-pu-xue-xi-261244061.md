---
title: Learning to Walk Knowledge Graphs for Long-Document Retrieval
title_zh: 面向长文档检索的知识图谱学习遍历优化方法
authors:
- Rahul Rampure
- Anindya Das
- Adil Ashique
- Rishabh Jain
- Sameeksha Bhatia
affiliations:
- University of Massachusetts Amherst
arxiv_id: '2612.44061'
url: https://arxiv.org/abs/2612.44061
pdf_url: https://arxiv.org/pdf/2612.44061
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: Graph RAG · 知识图谱遍历优化
tags:
- GraphRAG
- Long-Document Retrieval
- Knowledge Graph Traversal
- Cross-Encoder
- Recall Optimization
one_liner: 设计轻量学习式知识图谱遍历策略，大幅提升长文档多关联证据检索召回
practical_value: '- 电商长文本（商品详情、用户评价、售后工单）检索场景，可复用「语义相似度+BM25+遍历路径概率」的RRF融合排序策略，提升多片段关联证据召回率

  - 落地GraphRAG时，可替换固定跳数的盲目扩展为「轻量学习式遍历+动态停止」方案，成本远低于LLM逐跳决策，召回显著高于固定扩展

  - 知识图谱路径查找类任务（如商品搭配推荐、关联售后问题定位），可复用「分级距离监督信号」训练遍历模型，无需标注完整路径，降低训练成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
长文档RAG的传统密集检索独立对每个chunk打分，无法建模条件相关性（即某chunk本身与query相似度低，但与其他已检索证据结合后才具备相关性）；现有GraphRAG多采用固定跳数的盲目结构扩展，易引入大量无关chunk挤占topk位置，多跳证据召回率低，而LLM逐跳决策推理成本过高，亟需低成本的查询感知图谱遍历方案。
### 方法关键点
- 构建长文档知识图谱，节点为语义实体，边为自由文本语义关系，保留实体/关系到原始chunk的映射表π
- 遍历模型采用RNN+cross-encoder架构：RNN编码已走路径的上下文状态，cross-encoder对query+候选跳文本联合编码，打分候选跳选择概率，内置停止节点，无可用证据时自动终止遍历
- 训练采用分级距离监督信号：每个候选跳标签为到未覆盖黄金证据的最短距离的比值，既奖励直接命中证据的跳，也奖励朝证据前进的中间跳，避免二元标签信息损失
- 最终chunk排序融合语义相似度、BM25、遍历路径概率分配三类得分，用RRF融合得到最终排序
### 关键实验
在包含200+长文档、2000+多跳问题的公开GraphRAG基准上，对比LightRAG、密集检索两个基线，recall@3分别提升35.9%、31.5%，recall@5分别提升31.3%、28.3%，在75%的测试文档上性能优于基线。
### 核心结论
基于盲目结构扩展的GraphRAG对召回提升有限，只有查询感知、路径感知的学习式遍历才能真正发挥知识图谱在多证据关联检索中的价值。
