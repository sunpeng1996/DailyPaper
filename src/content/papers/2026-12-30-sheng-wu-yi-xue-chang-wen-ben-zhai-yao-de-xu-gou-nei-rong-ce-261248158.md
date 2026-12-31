---
title: Detecting and Mitigating Confabulation in Long-Form Biomedical Summaries
title_zh: 生物医学长文本摘要的虚构内容检测与缓解方法
authors:
- Adi Simhi
- Tal Haklay
- Vineet Verma
- Dakota Robarts
- Karin Noy
- Mayur Khanna
- Pei-Yun Sabrina Hsueh
- Yonatan Belinkov
- Hendrik Luuk
affiliations:
- Technion - Israel Institute of Technology
- Pfizer
- Goodfire
arxiv_id: '2612.48158'
url: https://arxiv.org/abs/2612.48158
pdf_url: https://arxiv.org/pdf/2612.48158
published: '2026-12-30'
collected: '2026-12-31'
category: RAG
direction: RAG长文本生成幻觉检测与缓解
tags:
- RAG
- Hallucination
- Prompt Engineering
- Faithfulness
- Long-form Generation
one_liner: 提出RAG幻觉分亚型分类体系与针对性优化方案，降低生物医学长摘要虚构率
practical_value: '- 搭建业务RAG系统（如电商商品导购、内容知识库问答）时，可将幻觉拆分为「上下文外实体注入」「上下文内实体关系重组」两类，分别设计检测规则和缓解prompt，效果优于通用保真提示

  - 幻觉缓解提示词要简洁，冗长带示例的提示会拉长生成内容长度，反而提升整体幻觉数量，单条语句的保真率也没有额外增益

  - 生成内容的幻觉检测可复用「语句拆分→高相似度召回top5候选片段初筛→大模型终审」的流水线架构，用小模型做初筛降本，大模型做终审提准

  - 不要尝试通过单点attention head ablation修复幻觉，单点扰动大概率会引入更多幻觉，模型的内容保真能力分布在多个注意力头'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
RAG系统已被广泛用于生物医学文献合成以支撑药物研发、临床决策，但生成内容常出现不符合检索上下文的虚构表述（confabulation，即幻觉），现有幻觉分类体系不适配RAG长摘要场景，难以针对性缓解，且人工校验长文本幻觉成本极高，亟需可扩展的自动化检测与缓解方案。

### 方法关键点
- 构建互斥的幻觉分类体系：核心分为「上下文外实体注入」「上下文内实体重组」两大类，后者再细分为同片段重组、跨片段重组两个子类型
- 设计自动化检测流水线：将生成内容拆分为独立可校验语句→用轻量模型基于top5相似度检索片段初筛无支持语句→用前沿大模型基于全量检索片段终审保真度并分配幻觉亚型
- 验证两类缓解方案：对比分亚型针对性提示词、单注意力头均值消融的效果，在Llama 3.1-8B、Qwen3-8B两款开源模型上开展实验

### 关键结果
基于1403条基因功能相关查询的生物医学RAG数据集验证：自动化保真度判断与人类标注一致率达83.6%，幻觉亚型分配与专家标注一致率达81.0%；通用保真提示叠加分亚型针对性提示的组合方案，比仅用通用提示额外降低33%（Llama 3.1）、19%（Qwen3）的幻觉率；冗长带示例的提示无额外保真增益，反而因回复长度增加提升总幻觉数；单注意力头消融更容易引入幻觉而非修复，模型保真能力分布在多个注意力头。

### 核心结论
针对幻觉分亚型设计简洁的定制化提示，是比通用提示、冗长提示投入产出比更高的RAG保真优化手段。
