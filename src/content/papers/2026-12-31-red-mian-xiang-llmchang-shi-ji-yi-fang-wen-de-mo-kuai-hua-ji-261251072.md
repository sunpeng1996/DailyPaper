---
title: 'Retrieve, Expand, Decide: A Modular Design Framework for Long-Term Memory
  Access'
title_zh: RED：面向LLM长时记忆访问的模块化设计框架
authors:
- Achira Lin
- Chao Zhang
affiliations:
- Tsinghua University
arxiv_id: '2612.51072'
url: https://arxiv.org/abs/2612.51072
pdf_url: https://arxiv.org/pdf/2612.51072
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 长时记忆模块化设计
tags:
- Long-Term Memory
- Modular Design
- LLM Agent
- RAG
- Cost Optimization
one_liner: 将LLM长时记忆访问拆为R/E/D三模块，性能提升10pp+、API成本降低超92%
practical_value: '- 现有RAG/Agent记忆系统可直接套用RED三模块拆分逻辑定位瓶颈：将纯query驱动的初始召回（R）、线索驱动的扩展召回（E）、最终内容截断（D）解耦，单独迭代各模块，避免全链路反复调试

  - Decide阶段放弃固定top-k截断，改用轻量决策模型做动态选择：电商推荐/搜索的RAG链路中，按query需求动态返回上下文条数，实测可在保证效果不变的前提下降低30%+
  token成本

  - 评估环节新增阶段式指标：在端到端QA之外补充候选池完备率、最终送达完备率，可快速定位错误来自召回/扩展/截断哪个环节，避免将下游大模型推理错误归因到检索模块

  - 多跳query占比高的场景优先加E模块：电商复杂搜索、多轮导购等场景，不用盲目加深初始召回深度，从初始候选中提取属性/实体线索做扩展召回，比直接多召回一倍内容的覆盖率高20%左右，成本更低'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有LLM Agent长时记忆系统均为单体验构，仅检索器可复用，不同系统的优势机制无法互通；仅靠端到端QA指标评估会混淆各阶段错误，极易归因错误、误导优化方向，例如SimpleMem原研究曾将大模型的阅读辅助效果错当成记忆生成的检索收益，浪费了大量成本在非必要的预处理环节。
### 方法关键点
- 按输入输出边界将长时记忆访问拆为三个独立可复用模块：R（Retrieve，仅用query从记忆库获取初始候选）、E（Expand，用初始候选中的线索召回未被捞取的记忆）、D（Decide，从候选池中选择合适内容送下游，还可触发E轮询扩展）
- 新增两个阶段式评估指标：候选池完备率（所有支撑证据是否进入候选池）、最终送达完备率（所有支撑证据是否送入大模型上下文），配合端到端QA可精准定位错误归属
- 基于场景给出两种默认组合：RED-Direct（R→D，适合单跳query多的场景）、RED-Compose（R→E→D，适合多跳query多的场景）
### 关键实验结果
在469个带证据标注的测试集（覆盖FactConsolidation、LoCoMo、LongMemEval-S）及扩展的997条LoCoMo测试集上，对比HippoRAG 2、SimpleMem、ReFind三个原生系统：1. 替换HippoRAG 2的D模块，QA准确率提升10.2pp，API成本降低95.9%；2. 去掉SimpleMem非必要的记忆生成环节，QA准确率提升4.1pp，API成本降低92.8%；3. RED-Compose在多跳query上领先所有baseline 5.7~8.2pp，整体成本比SimpleMem低56%；4. 18组跨系统组合测试中，R/E/D三个模块的主效应解释了88.8%的最终效果方差，模块耦合度极低。
> 最值得记住的一句话：长时记忆系统的核心设计思路已经不需要从零搭建全链路，而是转向R/E/D三个独立模块的选型、优化和组装。
