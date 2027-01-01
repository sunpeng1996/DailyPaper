---
title: Auditing Human-AI Agreement in E-Commerce Evaluation
title_zh: 电商场景下人类与AI标注一致性的审计方法
authors:
- Chang Xu
- Eunsun Kim
arxiv_id: '2612.50085'
url: https://arxiv.org/abs/2612.50085
pdf_url: https://arxiv.org/pdf/2612.50085
published: '2026-12-31'
collected: '2027-01-01'
category: Eval
direction: 电商LLM标注 · 一致性评估
tags:
- E-commerce
- LLM Evaluation
- Human-AI Alignment
- Annotation Agreement
- Search Relevance
one_liner: 指出电商场景LLM标注与人类对齐的现有评估方法缺陷，给出合理评估方案与报告规范
practical_value: '- 评估LLM做搜索相关性标注、账单分类等任务的对齐效果时，禁止仅对比人类多数投票，需同步报告「模型-单个人类标注匹配率」「人类-人类标注匹配率基线」两个指标，避免高估模型性能

  - 不要使用混合人类+模型标注的Fleiss'' kappa作为模型与人类对齐的度量，该指标无法反映模型与人类标注员的实际一致性，甚至可能掩盖性能偏差

  - 对于已公开标注频率的benchmark，可直接通过公开的kappa值推导模型与人类的直接一致性边界，无需重复做全量人工标注，降低评估成本'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
当前电商场景广泛用LLM完成搜索相关性标注、账单分类等任务，现有评估方法要么混合人类与模型标注计算Fleiss' kappa，要么仅对比人类多数投票，均无法准确衡量模型与单个人类标注员的一致性是否达到人与人之间的一致性水平。
### 方法关键点
1. 理论验证：固定人类标注组新增模型标注时，即便模型与人类的直接匹配率高于/低于人与人一致性，混合后的Fleiss' kappa也可能保持不变，无法作为对齐度量；
2. 提出基于公开kappa值、人类标签频率推导模型-人类直接一致性边界的方法，仅需满足每条样本原有5个人工标注+1个模型标注的实验设置；
3. 建议统一报告同一样本集上的模型-人类匹配率、人类-人类匹配率，以及两者的标签分布。
### 关键结果
产品搜索标注实验中，部分模型配置对比人类多数投票时超过了人与人一致性基线，但对比单个人类标注时未达基线。
