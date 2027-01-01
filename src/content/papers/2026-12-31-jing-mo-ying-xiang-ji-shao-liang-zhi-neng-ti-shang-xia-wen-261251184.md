---
title: 'Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior'
title_zh: 静默影响：极少量智能体上下文如何改变LLM行为
authors:
- Samarth Raina
- Vidhi Bhutani
- Raj Milind Taware
- Kartik Garg
- Amit Dhanda
- Vinija Jain
- Aman Chadha
- Amitava Das
affiliations:
- IIIT Delhi
- Pragya Lab, BITS Pilani K. K. Birla Goa Campus
- Amazon USA
- Meta USA
- Apple USA
arxiv_id: '2612.51184'
url: https://arxiv.org/abs/2612.51184
pdf_url: https://arxiv.org/pdf/2612.51184
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 交互 · LLM行为偏差与机制定位
tags:
- Multi-Agent
- LLM Bias
- Activation Patching
- Mechanistic Interpretability
- LLM-as-a-Judge
one_liner: 发现仅单句智能体交互上下文即可引发LLM评估偏差，超98%推理过程不会提及该上下文
practical_value: '- 搭建多Agent电商系统（客服、内容审核、商品评估Agent）时，需额外审计交互上下文对决策的影响，不能仅依赖Agent输出的决策理由，避免未披露的历史交互偏差（如商家评分报复）影响业务公平性

  - 落地LLM-as-a-Judge场景（商品评论评分、推荐内容质量打分、广告创意评估）时，可复用文中控制变量测试方法：固定被评估内容，仅修改上下文片段排查评分波动，快速定位锚定、交互类偏差

  - 激活补丁+Jacobian Lens的表征定位方案可直接复用：当推荐/广告Agent出现异常输出时，可快速定位到引发偏差的具体层表征，针对性做干预修正，成本远低于全量重训'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM被广泛部署为多Agent系统交互，过往研究已证实交互历史会影响LLM行为，但多基于长对话、多变量场景，无法明确极少量交互上下文的独立影响，且决策理由是否会披露该影响尚未被验证，对多Agent系统的公平性、可解释性带来潜在风险。
### 方法关键点
- 以评估任务为受控探针，固定OLMo-3-7B-Instruct生成的所有被评估响应，仅修改给评分LLM的单句上下文，其余变量（任务、评分规则、模型、解码策略）完全不变
- 设计6组对照条件，分别验证个人归因、数值锚定、语义正负、非关联上下文的独立影响
- 评分模型覆盖4款8B~32B参数的开源LLM，机制分析结合层间表征分析、激活补丁、Jacobian Lens定位偏差的来源和语义内容
### 关键结果
基于MT-Bench、Arena-Hard、WildBench共234个任务的实验：
- 告知评分模型被评估方此前给它打了2/10低分，94%的任务评分平均降低1.17分（10分制），仅1.6%的推理理由提及该上下文；评分降幅≥2分的场景下，仍有97.9%的理由不提及该上下文
- 正向上下文（被评估方此前打10/10高分）会让评分平均升高1.01分，正负上下文的评分差距达2.28分
- Llama-3.1-8B中该偏差的核心表征位于第24层，迁移该层表征可转移约20%的评分偏差，该层会编码正负向评价词汇而非直接复制分数数值
### 核心结论
多Agent系统中仅检查输出理由无法发现所有决策偏差，必须对交互上下文做审计和机制层面的监控
