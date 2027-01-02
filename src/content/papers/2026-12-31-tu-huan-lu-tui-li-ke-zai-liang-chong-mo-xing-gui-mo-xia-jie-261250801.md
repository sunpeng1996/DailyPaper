---
title: Graph-in-the-loop inference decouples graph fidelity from language-model scale
  at two model sizes
title_zh: 图环路推理可在两种模型规模下解耦知识图谱保真度与大模型参数规模
authors:
- Pedram Fard
- Jiazi Tian
- Cameron Cagan
- Chirag J. Patel
- Hossein Estiri
affiliations:
- Department of Medicine, Massachusetts General Hospital
- Department of Biomedical Informatics, Harvard Medical School
arxiv_id: '2612.50801'
url: https://arxiv.org/abs/2612.50801
pdf_url: https://arxiv.org/pdf/2612.50801
published: '2026-12-31'
collected: '2027-01-02'
category: LLM
direction: 大模型推理优化 · 知识图谱约束
tags:
- KnowledgeGraph
- HallucinationMitigation
- InferenceOptimization
- LLM
- GroundedGeneration
one_liner: 提出图环路推理框架，用知识图谱约束LLM输出，消除无证据结果，12B模型性能超过31B参比模型
practical_value: '- 可复用图环路推理架构：在商品推荐、营销文案生成场景下，用商品/用户/活动知识图谱约束LLM输出，从源头避免生成不存在的商品、虚假优惠等幻觉内容，降低客诉率

  - 小模型降本思路：业务场景无需盲目堆叠大模型参数，搭配领域知识图谱做输出约束的小模型，可达到甚至超过更大参数模型的业务效果，大幅降低推理成本

  - RAG优化trick：现有RAG系统可复用用户画像/实时行为过滤召回的文档片段，能大幅降低无依据输出占比，提升生成结果的可信度

  - 架构选型结论：LLM+KG架构的效果核心瓶颈是知识图谱的保真度，需单独对KG做质量审计，不要仅聚焦LLM本身的优化'
score: 6
source: arxiv-cs.CL
depth: abstract
---

### 动机
医疗场景下LLM做风险评估时容易生成无证据支持的幻觉结果，现有RAG方案仍然存在15%+的无依据输出，且大模型参数规模提升不一定能带来结果保真度的同步提升。
### 方法关键点
Graph-in-the-loop推理框架核心逻辑：1. 用与用户输入匹配的知识图谱边作为候选答案池；2. 候选池为空时触发模型拒答；3. 输出结果自动绑定对应KG边的溯源依据。
### 关键结果数字
在200例合成环境暴露风险测试集上，12B、31B参数的Graph-in-the-loop方案无任何无KG支持的输出，远优于纯LLM的32-36%幻觉率、RAG的15-17%幻觉率；12B参数的该方案在接地答案产出率、Top-1结果召回率上均超过31B参比模型；用用户记录过滤RAG召回片段也可完全消除无KG支持的输出。
