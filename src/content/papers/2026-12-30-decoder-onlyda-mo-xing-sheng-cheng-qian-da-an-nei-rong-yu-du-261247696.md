---
title: Pre-generation Readout of Retrieved Answer Content in Decoder-Only Language
  Models
title_zh: Decoder-only大模型生成前答案内容预读取方法研究
authors:
- Sean Jude Lyons
- Marcus Hutter
affiliations:
- Australian National University
- Google DeepMind
arxiv_id: '2612.47696'
url: https://arxiv.org/abs/2612.47696
pdf_url: https://arxiv.org/pdf/2612.47696
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: 大模型可解释性 · 预生成内容探测
tags:
- LLM Interpretability
- Linear Probing
- Factual Recall
- Error Prediction
- Activation Steering
one_liner: 通过线性映射PEAR从prompt末尾隐藏态预读取模型即将生成的答案内容并可预测错误
practical_value: '- 可复用线性探测框架在LLM生成前判断回答正确性，应用于电商Agent问答、客服大模型场景，提前拦截错误回答，避免虚假营销/答非所问

  - 激活干预方法可定向引导大模型生成指定类别的内容，比如电商文案生成场景强制输出合规营销话术，降低审核成本

  - 预生成内容排序能力可优化RAG召回结果的提前筛选，不用等LLM全量生成即可判断召回答案是否符合预期，降低推理延迟'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有LLM生成前无法判断输出内容的正确性和倾向，对于需要高可靠性的场景（如电商客服、广告文案生成），生成后再校验会增加延迟与成本；同时过往线性探测的有效性边界不清晰，无法区分预测信号是来自prompt文本本身还是模型内部的推理结果。

### 方法关键点
- 提出PEAR线性映射模块，以Decoder模型prompt末尾位置各层残差流为输入，通过岭回归拟合映射到固定句向量模型all-MiniLM-L6-v2的答案嵌入空间
- 设计四类预测任务：预测正确参考答案嵌入、预测模型实际生成答案嵌入、二分类预测回答是否错误、预测生成答案的离散度
- 设计激活干预实验：通过加减不同prompt的隐藏态向量，验证预生成内容的可操控性，对比事实召回与计算类任务的干预效果差异

### 关键结果
- 测试覆盖TriviaQA、SQuAD、MMLU三类任务，模型包括Pythia系列、Gemma-2系列、Llama-3.1-8B；对比基线为prompt句向量回归、logit lens、tuned lens
- 匹配类型/频率/长度的63个候选答案中，PEAR将排名高于正确答案的候选数从基线的15个降低到3-4个
- 错误预测AUC达0.65-0.77，Gemma-2-9B筛选低风险问题后回答准确率从74%提升到94%
- 事实类任务激活干预后答案切换率最高达97%，计算类任务切换率不足3%

最值得记住的结论：LLM预生成隐藏态已经包含足够的答案信息，线性探测的效果高度依赖候选答案的分布，仅当候选是同类型实体时相比prompt基线有明显优势，同问题下的模型自生成候选则基线效果更好。
