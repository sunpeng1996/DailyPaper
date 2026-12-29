---
title: What Does Personalization Buy a Small RAG Writer? Topic, Length and Judges
  in Personalized Long-Form Generation
title_zh: 小参数RAG个性化生成增益解析：主题、长度与评估器的影响
authors:
- Ghadir Alselwi
- Basem Suleiman
- Hakim Hacid
- Flora D. Salim
- Imran Razzak
affiliations:
- University of New South Wales
- Technology Innovation Institute
- Mohamed Bin Zayed University of Artificial Intelligence
arxiv_id: '2612.41820'
url: https://arxiv.org/abs/2612.41820
pdf_url: https://arxiv.org/pdf/2612.41820
published: '2026-12-25'
collected: '2026-12-29'
category: RAG
direction: 个性化RAG · 生成效果评估与优化
tags:
- RAG
- Personalized Generation
- Long-form Generation
- LLM Evaluation
- Small LLM
one_liner: 通过三组对照拆解个性化RAG增益来源，纠正评估偏差，验证小模型个性化训练瓶颈
practical_value: '- 做电商个性化文案生成（用户风格评价话术、专属营销文案）时，不要仅依赖METEOR/ROUGE等重叠类指标，需对齐输出长度后再评分，同时引入LUAR这类对比式作者识别模型，区分真实用户风格增益和主题/长度带来的虚假增益，避免A/B实验误判

  - 小参数模型部署个性化RAG时，无需叠加复杂的Agentic步骤（多轮反思、证据规划等），普通BM25检索的基线已经足够强，额外增加的步骤大概率会降低生成质量，可大幅节省研发成本

  - 训练小模型做用户风格对齐时，必须加入copy guard过滤从用户历史中直接复制的内容，避免模型靠抄袭刷高风格指标；小模型学习用户专属风格的能力存在明显瓶颈，业务落地优先考虑大模型推理侧个性化方案

  - 个性化生成的效果验证必须增加「同主题其他用户历史」对照组，不要仅对比无用户历史的基线，才能确认增益确实来自目标用户的个性化信号而非通用主题信息'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前个性化RAG生成的评估体系存在严重混淆，大量研究宣称的个性化增益实际来自主题匹配、输出长度等非用户专属因素，同时小参数模型的各类个性化优化方案（Agent推理步骤、偏好训练等）的真实收益未得到严谨验证，导致业务落地时容易投入大量资源做无效优化。
### 方法关键点
- 设计「目标用户历史/同主题其他用户历史/无用户历史」三组对照实验，将RAG的总生成增益拆解为主题增益和用户专属增益两部分
- 引入长度对齐METEOR、BERTScore、对比式LUAR作者识别模型等多维度指标，规避输出长度对重叠类评估指标的干扰
- 覆盖11款0.5B~72B参数的主流开源模型，在LongLaMP长文本、LaMP短文本两类个性化生成数据集上完成全量验证，同时测试各类Agent推理方案、DPO/GRPO训练范式的真实效果
### 关键结果
- 7B模型长文本生成场景下，未对齐长度的METEOR显示同主题其他用户历史可覆盖56%~98%的表观个性化增益，长度对齐后这一比例降至0，90%以上的真实增益来自用户专属信号
- LLM judge识别用户风格的准确率最高仅为88%，而对比式LUAR作者识别模型的准确率可达84%~98%，更适合作为风格对齐的评估指标
- 1.5B~7B小模型无论采用DPO还是带copy guard的GRPO训练，都无法稳定学习到用户专属写作风格，所有表观增益均来自输出长度增加或直接抄袭用户历史内容

**最值得记住的一句话**：当前个性化生成的大部分表观增益都来自长度、主题等混淆因素，小参数模型很难真正学习到用户的专属写作风格，评估和优化时必须引入严格的对照组和去偏指标。
