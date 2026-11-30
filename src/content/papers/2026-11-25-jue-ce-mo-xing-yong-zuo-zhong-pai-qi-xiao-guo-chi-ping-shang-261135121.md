---
title: 'Decision Models as Rerankers: Matching Commercial Rerank APIs at a Fraction
  of the Cost'
title_zh: 决策模型用作重排器：效果持平商用重排API，成本仅为几分之一
authors:
- Jakob Gruber
affiliations:
- Swietelsky AG, Linz, Austria
arxiv_id: '2611.35121'
url: https://arxiv.org/abs/2611.35121
pdf_url: https://arxiv.org/pdf/2611.35121
published: '2026-11-25'
collected: '2026-11-30'
category: RecSys
direction: 搜索重排 · 决策模型成本优化
tags:
- Reranking
- Decision Model
- Cost Optimization
- Information Retrieval
- RAG
one_liner: 测试19款决策模型的22种配置，证明其重排效果达SOTA商用API水平，成本仅为后者20%-45%
practical_value: '- 重排链路降本可直接复用该方案：优先选择Perplexity Decider v1.2/v1.3，推理场景下效果超过专用重排器，成本仅为Cohere/Voyage商用API的20%~45%

  - 两种调用范式选型：短文本、高QPS场景用多选项模式（单query1次请求），成本更低；长文本、排序稳定性要求高的场景用单passage yes/no打分模式，不受候选顺序影响

  - 避坑指南：多选项模式下不要打乱一阶召回的候选顺序，避免部分模型效果下降最多67%；不要盲目信任公开决策模型榜单，需结合自身场景做小流量验证；优先选择拒绝率低的厂商，避免query拦截导致的效果损失'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
RAG、智能Agent的回答质量高度依赖召回结果的排序，现有方案中，商用专用重排API成本高，普通大语言模型做重排存在输出格式不稳定、速度慢、token开销大的问题。2026年新推出的决策模型仅输出结构化判断结果、无生成文本开销，定价仅$0.01~$0.10/百万输入token，天然适配重排场景，但缺乏系统性的效果与成本对比验证。
### 方法关键点
- 测试两种决策模型重排范式：A范式为每个候选passage单独发起yes/no请求，以「相关」的概率作为打分，可并行调用；C范式为单query发起多选项请求，所有候选作为选项，以每个选项的选中概率作为打分，仅需1次API调用
- 覆盖12个厂商的19款决策模型，共22种配置，对比9款主流专用重排器（含Cohere、Voyage等商用API）
- 测试集包含35个公开基准，覆盖通用网页、推理类query、长文档、多语言等6类场景，统一采用nDCG@10作为排序效果评估指标
### 关键结果
- 最优决策模型Perplexity Decider v1.2（A范式）平均nDCG@10达0.540，与Voyage Rerank 3、Cohere Rerank 4 Pro持平，千次查询成本仅为两者的44.7%、25.1%；Perplexity Decider v1.3（C范式）平均nDCG@10达0.538，千次查询成本仅为后者的34.9%、19.6%
- 推理类query场景下，17/22种决策模型配置效果超过最优专用重排器；BEIR通用检索基准下专用重排器仅领先约0.02
- 实践踩坑：C范式下打乱一阶召回的候选顺序会导致部分模型效果下降最多67%；公开决策模型榜单Top的模型在多选项重排场景表现最差；Google Gemini Decision 1有6.8%的query被内容过滤拦截，GPT-6 Luna有2.4%的query被拒绝

**最值得记住的一句话**：决策模型做重排是兼顾效果和成本的可行落地方案，尤其适合推理类搜索、RAG、Agent工具调用排序等场景。
