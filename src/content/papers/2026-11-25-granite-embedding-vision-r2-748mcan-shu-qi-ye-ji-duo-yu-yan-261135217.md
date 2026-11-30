---
title: Granite Embedding Vision R2
title_zh: Granite Embedding Vision R2：748M参数企业级多语言视觉文档检索模型
authors:
- Parul Awasthy
- Yahan Yang
- Aashka Trivedi
- Ken Barker
- Yushu Yang
- Martin Franz
- Yulong Li
- Bhavani Iyer
- Todd Ward
- Radu Florian
affiliations:
- IBM Research
arxiv_id: '2611.35217'
url: https://arxiv.org/abs/2611.35217
pdf_url: https://arxiv.org/pdf/2611.35217
published: '2026-11-25'
collected: '2026-11-30'
category: RAG
direction: 多模态RAG · 视觉文档检索嵌入
tags:
- Multimodal Embedding
- Visual Document Retrieval
- RAG
- Knowledge Distillation
- LoRA
one_liner: 推出748M参数多语言视觉文档嵌入模型，一次前向输出双向量，达到速度-精度帕累托最优
practical_value: '- 电商/客服场景可直接引入该模型做扫描件、商品手册、票据的免OCR检索，比传统OCR pipeline提速10倍，大幅降低RAG系统的预处理成本

  - 单向量召回+多向量精排的混合架构可直接迁移至多模态商品检索系统，可选择存储/重算多向量灵活平衡存储成本与精度，适配不同业务规模

  - 复用存量文本索引的方案可直接落地：通过LoRA微调+权重插值保留原文本模型的嵌入空间，升级多模态检索不需要全量重打现有文本向量索引

  - 分层池化+Matryoshka训练的trick可复用，支持索引时动态压缩向量维度/数量，仅损失<2%精度即可降低80%的向量数据库存储成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
企业级知识载体（扫描表单、财报、PPT、商品手册等）的信息同时存在于文本、布局、图表中，传统OCR+文本检索pipeline预处理耗时3.5s/页，损失大量视觉结构信息；现有开源视觉文档检索模型多为1.5B以上参数，多向量索引存储是单向量的百倍，小模型多语言检索效果差，难以落地大规模场景。
### 方法关键点
- 架构：748M参数，由SigLIP2视觉塔+窗口Q-Former连接器+冻结的Granite 311M多语言文本编码器组成，一次前向同时输出两种嵌入：支持Matryoshka截断的CLS单向量、128维每token多向量
- 训练分两阶段：模态对齐阶段用MLM+CLS蒸馏损失，通过DoRA微调对齐视觉与文本嵌入空间；蒸馏阶段从4B多模态教师模型蒸馏，加入池化正则化让多向量支持索引时压缩
- 后处理用权重插值将学生文本编码器与原311M文本模型融合，恢复文本检索能力，兼容已有文本索引
### 关键结果
在8个视觉文档检索基准上对比20个开源模型：多向量模式平均nDCG 0.721，单H200每秒编码35.3页，是所有对比模型中最快的，达到速度-精度帕累托最优；同精度下比其他<1B参数模型速度快1倍，索引存储小60%；多语言文本检索效果与原311M单文本模型持平，可直接检索存量文本索引。
### 核心结论
视觉文档检索无需大参数模型，通过双输出头架构+灵活的索引压缩策略，可在企业级场景下低成本落地，无需重构存量文本索引
