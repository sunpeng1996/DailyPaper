---
title: 'PatentSim: Improving Global Prior-Art Retrieval with Citation-Informed Embeddings'
title_zh: PatentSim：基于引用感知嵌入优化全球现有技术检索
authors:
- Sebastian Erhardt
arxiv_id: '2612.46361'
url: https://arxiv.org/abs/2612.46361
pdf_url: https://arxiv.org/pdf/2612.46361
published: '2026-12-29'
collected: '2026-12-30'
category: RecSys
direction: 领域嵌入优化 · 大规模相似检索
tags:
- LoRA
- Embedding
- Retrieval
- Domain Adaptation
- Large Scale Search
one_liner: 用LoRA微调80亿参数通用嵌入模型，引入专利审查引用信号提升检索精度
practical_value: '- 垂直领域相似召回场景可复用「领域强关联信号+LoRA微调通用大嵌入模型」的方案，大幅降低训练成本的同时提升效果，比如电商同款/相似品召回可引入连带点击、人工同款标注作为监督信号

  - 亿级以上库的大规模检索场景可优先输出1024维紧凑嵌入，平衡精度、向量存储成本与检索 latency

  - 领域微调时优先选官方/人工标注的强关联信号（如专利审查引用、电商平台合规标品关联关系）作为正样本，比无监督自监督信号的效果提升更显著'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
专利现有技术检索依赖关键词匹配易漏召回，现有领域专用嵌入模型精度不足，需适配亿级全球专利库的高效检索需求。
### 方法关键点
基于80亿参数通用双向嵌入模型，采用LoRA仅在专利标题、摘要语料上微调，引入专利审查员标注的X/Y类引用作为强监督正样本，输出1024维紧凑嵌入向量。
### 关键结果数字
在50万专利家族测试集上，90%查询可在前22位命中引用专利，比现有最优专用编码器少需25个候选位；在7420万全球英文专利库中，41.5%查询在前20位命中引用专利，领先PaECTER 9.3pct、领先BM25 21.6pct；在独立DAPFAM基准上排序效果优于所有外部基线。
