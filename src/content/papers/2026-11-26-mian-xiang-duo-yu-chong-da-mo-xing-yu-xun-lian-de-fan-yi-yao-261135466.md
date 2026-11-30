---
title: Translated Summary Conditioning for Multilingual Large Language Model Pretraining
title_zh: 面向多语种大模型预训练的翻译摘要条件化方法
authors:
- Jiayi Wang
- Adam Vawda
- Xuyang Cao
- Qianying Liu
- Chuang Ma
- Chaoran Liu
- Fei Cheng
- Shuyuan Zheng
- Hirokazu Kiyomaru
- Yao Lu
affiliations:
- University College London
- National Institute of Informatics
- The University of Osaka
- Kyoto University
arxiv_id: '2611.35466'
url: https://arxiv.org/abs/2611.35466
pdf_url: https://arxiv.org/pdf/2611.35466
published: '2026-11-26'
collected: '2026-11-30'
category: LLM
direction: 多语种LLM预训练 · 数据构造
tags:
- Multilingual LLM
- Pretraining Data Construction
- Cross-lingual Alignment
- Low-resource NLP
- Data Augmentation
one_liner: 通过在英文语料前前置目标语言翻译摘要的预训练数据构造方法，低成本提升多语种LLM性能
practical_value: '- 跨境电商/多语种推荐/多语种Agent场景下，无需全量翻译英文语料，仅翻译文档摘要前置，仅增加4.2%-22.4%语料量即可低成本提升小语种理解能力

  - 跨语种语义对齐任务（如多语种商品召回、多语种用户意图识别）可参考「短译文摘要+长英文原文」的配对训练方式，比单独添加独立翻译语料的跨语种对齐效果提升更显著

  - 低资源语言LLM微调/预训练时，可复用该方案用低成本翻译的摘要补充训练数据，降低原生语料的采集门槛'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
多语种LLM的小语种预训练数据普遍稀缺，现有翻译数据方案要么全量翻译成本过高，要么翻译数据与原生数据结合方式混乱，效果不稳定，还容易损失主流语言（如英文）的性能。

### 方法关键点
- 先对每条英文文档用大模型生成单句摘要，再将摘要翻译为目标小语种，前置到原英文文档前，组成配对双语训练样本
- 仅替换原语料中的英文单语样本，保留原生小语种文档，语料总量仅增加4.2%~22.4%
- 训练时将「翻译摘要+英文原文」视为单个完整文档，保证两者始终连续出现在同一条训练序列中

### 关键结果
在法、日、印地、孟加拉、斯瓦希里5种语系、文字、资源量差异极大的语言上，从头训练1.3B参数LLM，与使用相同原生语料的基线对比：所有小语种平均性能均提升，日语提升最高达8.52个百分点，18个小语种理解任务中14个优于基线；英文性能几乎无损失，平均波动仅-0.27个百分点；消融实验证实效果并非来自新增的小语种token，而是来自摘要与原文的配对关系，跨语种概念对齐强度比单独添加翻译摘要高6.7~22.3个百分点。

最值得记住的一句话：仅付出极低的翻译成本构造文档级对齐的双语样本，即可在不损失主流语言性能的前提下显著提升多语种LLM的小语种能力
