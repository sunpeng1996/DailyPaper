---
title: Deslopper
title_zh: Deslopper：LLM生成文本的可解释风格偏差修正框架
authors:
- Siva Rajesh Kasa
- Santhosh Kumar Kasa
- Owais Makroo
arxiv_id: '2612.41139'
url: https://arxiv.org/abs/2612.41139
pdf_url: https://arxiv.org/pdf/2612.41139
published: '2026-12-24'
collected: '2026-12-28'
category: LLM
direction: LLM生成优化 · 领域风格对齐
tags:
- LLM
- Slop Detection
- Stylistic Alignment
- Text Revision
- White-box Framework
one_liner: 提出训练-free白盒框架Deslopper，可检测量化并消除LLM生成文本的领域风格偏差
practical_value: '- 电商场景下商品文案、营销话术生成后，可复用该框架的领域参考语料风格对齐思路，让AI生成的文案更贴合平台/品类原生表达习惯，降低用户认知违和感

  - Agent生成的搜索推荐解释文案、对话回复，可借鉴其语义风格解耦+迭代修正的逻辑，在保留核心信息的前提下对齐目标用户的语言习惯

  - 可复用其训练-free、白盒的框架设计思路，不需要额外微调LLM即可实现生成文本的风格适配，降低业务落地的算力和数据成本'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
LLM生成文本常存在与目标领域表达惯例不匹配的问题（业内称slop），易提升用户认知成本；现有商业黑盒slop检测工具可靠性差，且未考虑场景适配性，无法满足特定领域生成文本的风格对齐需求。
### 方法关键点
训练-free白盒框架Deslopper首先从预LLM时代的领域干净参考语料中提取文体特征，从326个候选特征中筛选177个有效措辞特征，其中162个可用于段落级风格打分；将待修正LLM生成文本投影到该风格空间，量化风格偏差后生成针对性prompt迭代修正，同时校验数值、公式、引用等核心信息不丢失。
### 关键结果
经多场景测试，可有效识别系统性风格差异，将AI生成文本改写至与参考语料风格高度接近。
