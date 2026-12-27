---
title: 'DocLayout-MM-RAG Bench: A Provenance-Linked Benchmark for Document-Structure
  Representation, Supporting-Evidence Retrieval, and Answer Generation'
title_zh: DocLayout-MM-RAG Bench：带溯源的多模态文档RAG评测基准
authors:
- Andrew Brown
- Christopher Baker
- Karen Rafferty
- Barry Devereux
affiliations:
- Queen’s University Belfast
arxiv_id: '2612.38955'
url: https://arxiv.org/abs/2612.38955
pdf_url: https://arxiv.org/pdf/2612.38955
published: '2026-12-23'
collected: '2026-12-27'
category: RAG
direction: 多模态文档RAG · 全链路评测基准
tags:
- RAG
- Multimodal RAG
- Document Understanding
- Benchmark
- Retrieval Evaluation
one_liner: 构建带元素级溯源的多模态文档RAG基准，覆盖结构、检索、生成全链路评测
practical_value: '- 搭建电商商品详情页、活动规则、财报类文档RAG系统时，可复用「元素级溯源+分模块诊断」框架，不用只看最终答案准确率，能直接定位是结构解析、检索还是生成环节出问题

  - 长文档切分可直接参考实验最优参数：2000字符最大长度+400字符重叠的流式单元，比单元素切分的证据覆盖率提升超100%

  - 含大量表格、配图的多模态文档RAG场景（如电商商品手册、品牌财报问答），可优先测试ColQwen2整页图像检索方案，实测表现优于文本结构化分层检索

  - 最终生成效果和进入上下文的证据覆盖率直接正相关，优化检索召回的证据覆盖率比单纯调整生成prompt的收益更高'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有多模态文档RAG评测通常拆分结构解析、检索、生成环节单独评估，没有统一溯源锚点，无法定位错误来源，导致优化方向模糊。

### 方法关键点
- 基准包含80份商业报告（50份年报+30份专业服务报告）、1559条带证据链的QA对，所有文档元素绑定持久化唯一ID作为全链路溯源锚点
- 分三个独立评测赛道：文档结构表示（覆盖定位、分类、阅读顺序、层级深度4个维度）、证据检索（支持任意粒度检索单元，统一投影到参考元素计算覆盖率）、答案生成（控制变量对比不同证据输入的效果）
- 设计SCov@k指标衡量检索到的参考证据占比，SupSCov衡量最终进入生成上下文的证据占比，拆分检索和上下文构造环节的损耗

### 关键结果
- 结构解析：Docling Heron在专业服务报告上BBox-F1@0.5达89.3%，但预测元素下的结构层级恢复准确率仅31.3%，远低于参考元素下的91.2%
- 检索：ColQwen2整页图像检索SCov@10达0.827，优于文本流式检索的0.788和结构化分层检索的0.769
- 生成：无证据时LLM-as-judge准确率仅22.19%，引入检索证据后提升到74.86%~87.24%，参考证据oracle下达92.82%

### 核心结论
多模态文档RAG的结构解析、证据检索、生成效果是相关但非对等的，基于统一元素级溯源的分环节诊断，是定位系统瓶颈的核心手段
