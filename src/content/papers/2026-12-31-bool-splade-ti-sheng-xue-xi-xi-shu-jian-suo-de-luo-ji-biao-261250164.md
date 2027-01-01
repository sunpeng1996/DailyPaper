---
title: 'Bool-SPLADE: Expanding the Logical Expressivity of Learned Sparse Retrieval'
title_zh: Bool-SPLADE：提升学习稀疏检索的逻辑表达能力
authors:
- Hua Chen
- Ruoxuan Li
affiliations:
- Ant Group
- East China Normal University
arxiv_id: '2612.50164'
url: https://arxiv.org/abs/2612.50164
pdf_url: https://arxiv.org/pdf/2612.50164
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 稀疏检索 · 布尔逻辑表达增强
tags:
- Learned Sparse Retrieval
- Boolean Retrieval
- Frozen Index
- Query Parsing
- SPLADE
one_liner: 无需重索引的单前向传递布尔逻辑稀疏检索方案，9款开源LSR骨架全量涨点
practical_value: '- 电商搜索/垂类推荐场景中，针对带逻辑条件的用户query（如「带泳池且不靠马路的民宿」「除苹果外的手机」），可直接复用Bool-SPLADE的两阶段打分逻辑，无需修改现有稀疏索引，低侵入式提升召回准确率

  - 无需额外调用LLM做query改写，单前向pass的轻量PointerHead解析器仅增加4ms左右p50延迟，高并发场景友好，可直接嵌入现有query处理链路

  - 可复用Competitive Routing和DiffNeg的零参数trick，解决多条件query中的term泄露、否定词误杀共享语义的问题，降低否定条件下的误召回率

  - 训练损失中对否定边加权、平衡漏识别/误识别否定词的策略，可迁移到所有带逻辑条件的query理解任务中，提升逻辑边界识别准确率'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有学习稀疏检索（LSR）仅靠单点积打分，无法表达query中的与或非逻辑：当用户需要同时满足k个条件时，仅满足单个条件的item得分必然高于或等于同时满足所有条件的item，导致召回结果不符合用户真实需求；现有支持逻辑检索的方案要么需要重训编码器、重构建索引，要么调用独立LLM做query解析延迟极高，无法适配高流量电商/搜索业务场景。
### 方法关键点
- 完全保留冻结的文档索引与LSR骨架，仅在query侧新增1.27M-1.91M参数的轻量PointerHead解析器，与LSR编码器共享一次前向传递，直接从编码器隐藏态解析query的布尔逻辑树（DNF范式）
- 零参数Competitive Routing解决多条件间的term泄露问题，DiffNeg机制仅减去否定条件独有的term，避免误杀共享语义
- 两阶段打分：阶段1每个逻辑分支执行一次带符号点积召回Top1000候选；阶段2用Soft-AND对多条件分支做惩罚，缺失任一条件大幅降分，多分支取最高分排序
- 训练时对否定边加权、平衡漏识别/误识别否定词的损失，避免低频否定条件被忽略
### 关键结果
覆盖9款开源LSR骨架（66M-8B），在LIMIT+数据集上nDCG@10从0.434提升至0.475，Top1否定违规率从6.0%降至1.0%，极性对Hit@1提升6.5pp；4领域X-BENCH数据集（1.17M文档）上，纯神经解析比正则规则高7.92pp，比BIO序列标注高1.75pp，SciFact假阳性仅0.19%；端到端延迟仅比原生LSR高4.3-4.5ms p50，batch=32时单query额外延迟仅0.07ms，比vLLM调用LLM解析快7.5-25倍。
**核心结论**：冻结稀疏索引的表达能力远高于单点积打分上限，仅在query侧做轻量逻辑解析和多分支打分即可获得显著涨点，无需重训索引
