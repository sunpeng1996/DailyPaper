---
title: 'VideoGEAR: Do Video Generation and Editing Models Obey the Algebra of Their
  Instructions?'
title_zh: 'VideoGEAR: 视频生成与编辑模型是否遵循指令的代数运算规则？'
authors:
- Tafheem Ul Islam Malik
- Iram Naseer
- Tajamul Ashraf
- Janibul Bashir
affiliations:
- Gaash Research Lab, National Institute of Technology Srinagar, India
- Johns Hopkins University, USA
arxiv_id: '2612.41416'
url: https://arxiv.org/abs/2612.41416
pdf_url: https://arxiv.org/pdf/2612.41416
published: '2026-12-24'
collected: '2026-12-28'
category: Eval
direction: 多模态生成 · 视频模型合规评测
tags:
- VideoGeneration
- VideoEditing
- Evaluation
- AlgebraicRule
- MultimodalLLM
one_liner: 提出覆盖6类任务的视频生成编辑模型指令代数规则合规性评测基准VideoGEAR
practical_value: '- 电商商品视频生成场景可复用6项代数规则校验pipeline，检测重复编辑、操作撤销、顺序变更等场景的输出正确性，避免非预期bug

  - 多步骤视频生成任务可引入两阶段中立问题判断机制，替代直接提问式评测，对齐准确率Cohen''s κ可从0.29提升至0.65

  - 电商视频生产流程可优先校验Identity定律，确保核心商品特征在无变更指令下不发生非预期改动'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有视频生成/编辑模型评测多孤立判断单步输出，未覆盖多步指令间的运算关系合规性，重复编辑、撤销、操作顺序等场景的正确性校验缺失

### 方法关键点
1. 构建VideoGEAR评测集，覆盖6类视频生成编辑任务、6项代数规则（Identity/Idempotence/Inverse/Commutativity/Non-commutativity/Last-write-wins），含1080条人工标注样本、360组仅操作顺序不同的对照样本
2. 采用两阶段评测框架：先对单个视频输出做中立问题判断，再基于规则自动判定合规性

### 关键结果
10个开源模型的27组模型-任务对中，仅Identity规则通过率超过6.4%，人类加权样本通过率仅10.8%；模型视觉质量得分0.713但操作准确率仅0.252，94%的两步操作路径在首步就出错；闭源Gemini Omni 1.2 Flash表现最优，72条子集通过率为44%
