---
title: 'PaperGlass: Separating Adjudication from Serialization in Agentic Scientific
  Document Reconstruction'
title_zh: PaperGlass：解耦语义裁决与序列化的Agent科学文档重建框架
authors:
- Tangtangfang Fang
affiliations:
- Brown University
arxiv_id: '2612.48894'
url: https://arxiv.org/abs/2612.48894
pdf_url: https://arxiv.org/pdf/2612.48894
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 复杂任务解耦架构设计
tags:
- Agent
- Document Processing
- Multimodal LLM
- Decoupled Architecture
- Scientific Reconstruction
one_liner: 通过解耦语义裁决与确定性序列化，大幅提升本地中小模型科学文档重建的交付率与准确率
practical_value: '- 搭建业务Agent时可直接复用任务解耦思路：将LLM能力聚焦在需要语义理解的决策（如用户意图判断、商品匹配合理性裁决、文案质量审核），确定性的内容拼接、格式校验、接口调用、数值计算全部交给宿主程序执行，大幅降低幻觉出现概率、减少LLM输出token消耗

  - 涉及引用源内容的Agent场景（如商品详情页生成、客服应答、政策解读回复）可复用provenance-scoped handles设计：让LLM仅输出源内容的引用ID而非直接复制内容，避免内容篡改、数字漂移问题，同时可溯源每部分输出的来源，满足合规要求

  - Agent输出校验环节可复用分层原子校验方案：先做结构合法性校验，再做业务规则校验（如电商场景的文案违禁词校验、价格一致性校验、商品链接有效性校验），校验不通过直接返回结构化诊断信息引导LLM修复，无需全量重生成，提升输出达标率'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前多模态大模型驱动的科学文档重建任务，要求模型同时完成语义裁决（判断阅读顺序、表格结构、公式语义、引用关联等）与内容序列化（逐字输出文本、MathML公式、表格内容等），两类任务的错误模式深度耦合，极易出现内容遗漏、数字漂移、格式非法等问题，本地部署的中小模型单pass转换的完整文档交付率几乎为0。

### 方法关键点
- 解耦任务边界：语义裁决完全由多模态LLM负责，确定性的内容拼接、格式编译、一致性校验全部交给可信宿主runtime执行
- 实现provenance-scoped handles机制：LLM仅输出指向源内容的类型化引用句柄（涵盖文本段、表格网格、预编译公式、带版本的引用候选等），无需直接生成重复内容
- 原子状态流转：宿主对LLM输出的句柄做范围、类型、版本合法性校验，通过后原子提交到文档状态，不通过直接返回诊断信息引导修复
- 导出前置校验：最终输出前增加真实浏览器校验环节，确保生成HTML在不同视口下无溢出、链接可正常跳转

### 关键结果
在12篇共62页的科学PDF测试集上，对比单pass基线、MinerU、Docling等方案：
1. 本地部署的Qwen4-35B-A3B、Qwen3.8 Flash Next的完整文档交付率从0%提升至100%
2. 引用F1分别达98.2%、97.9%，跨页段落拼接F1达100%，表格TEDS高于96%，所有测试视口下无水平溢出
3. 公式序列化环节将LaTeX编译托管给宿主，两类模型的输出token量分别降低61.4%、66.1%，latency降低50%以上

> 最值得记住的结论：让LLM只负责其擅长的语义判断环节，所有可确定性执行、可自动化校验的逻辑全部交给传统程序处理，是提升Agent任务可靠性、降低推理成本的核心路径。
