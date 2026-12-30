---
title: 'Context-Slot Priors in AI Source Selection for AEO and GEO: Controlled Measurements
  on One Model'
title_zh: AEO/GEO场景下AI源选择的上下文槽位先验效应受控度量
authors:
- Soroush Mehri
- Mehrdad Mehrbod
- Mojtaba Ebadi
- Maziar Gomrokchi
affiliations:
- Elementera AI
arxiv_id: '2612.45621'
url: https://arxiv.org/abs/2612.45621
pdf_url: https://arxiv.org/pdf/2612.45621
published: '2026-12-28'
collected: '2026-12-30'
category: RAG
direction: RAG系统 · 上下文位置偏差度量
tags:
- position_bias
- RAG
- AEO
- GEO
- source_selection
one_liner: 受控实验下度量GPT-5.5的RAG上下文槽位对源引用率的影响，首槽引用率比末槽高39pp
practical_value: '- 电商导购Agent的RAG场景下，将高转化/高价值商品对应的召回源放在上下文首槽，可直接提升其被推荐的概率，实测首槽引用率是末槽的5倍左右

  - 做品牌AEO内容优化时，不能仅对标传统搜索排名规则，需针对性优化内容特征以匹配AI回答引擎的靠前槽位分配逻辑，放大内容曝光

  - 做LLM-as-judge的推荐效果评估、生成式推荐候选项排序实验时，必须对所有候选项做位置轮换消偏，避免槽位先验干扰结果可信度'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
AI回答引擎生成回答时的源引用率，会同时受内容质量、搜索排名、上下文槽位三个因素影响，但槽位因素常与搜索排名混淆，AEO/GEO场景下外部观测者无法区分内容本身价值和槽位带来的引用差异，亟需受控实验剥离槽位的独立影响，为AI搜索可见性优化提供量化依据。
### 方法关键点
- 受控实验设计：构造24个合成实体的6个无质量差异、无排名标签的候选源，将完全相同的目标源轮换放入6个上下文槽位，彻底排除内容、质量、标签等干扰因素
- 实验配置：基于Azure部署的gpt-5-5模型，temperature=0.7、推理难度设为低，单槽位生成1008条回答，共6048条，统计不同槽位下目标源的被引用率
- 补充实验：额外测试单源内列表位置效应，度量实体在单篇源的10项推荐列表中的打印位置对被优先推荐概率的影响
### 关键实验结果
- 上下文槽位实验：首槽引用率达48.81%，第4槽最低仅6.25%，末槽为9.82%，首槽比末槽引用率高39.0pp（95%置信区间35.9~42.1pp），引用率曲线非单调，存在弱近因效应
- 单源内列表实验：列表第1位的实体被优先推荐概率达100%，第4位为45.12%，第7位为25%，第1位比第7位高75pp以上
### 核心结论
AI回答引擎的上下文槽位是独立于搜索排名的核心影响因素，外部观测到的源引用差异可能有相当部分来自槽位分配而非内容质量。
