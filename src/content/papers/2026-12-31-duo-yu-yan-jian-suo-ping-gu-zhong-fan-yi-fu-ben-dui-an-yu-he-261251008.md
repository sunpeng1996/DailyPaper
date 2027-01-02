---
title: When Does Merging by Language Help? Translated Copies in Multilingual Retrieval
  Evaluation
title_zh: 多语言检索评估中翻译副本对按语言合并策略的效果影响
authors:
- Ahsanul Karim Raiyan
- Oishee Debnath
- Raiyan Ahmed
- Sayed Ashraful Islam Opin
- Mohammed Rayyanul Haque
- Ibne Farabi Shihab
affiliations:
- North South University
arxiv_id: '2612.51008'
url: https://arxiv.org/abs/2612.51008
pdf_url: https://arxiv.org/pdf/2612.51008
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: 多语言检索 · 偏置校正评估
tags:
- Multilingual-Retrieval
- Language-Bias
- Evaluation-Metric
- Baseline
- nDCG
one_liner: 揭示多语言检索按语言合并策略效果与语料翻译副本量的关联，提出语言偏置研究的评估规范
practical_value: '- 跨境电商多语言搜索/推荐场景下，若语料存在大量多语言翻译副本，可优先采用无参数分语言排序轮询合并策略，落地成本低效果好

  - 评估多语言检索/召回模型的语言偏置校正效果时，必须补充单语言副本、多语言副本两组对照，避免评估结果虚高

  - 多语言召回排序的 baseline 可优先选择基于分数的软合并策略，对翻译副本依赖度低，鲁棒性更优

  - 不要完全依赖全翻译数据集的评估结果，需补充真实场景无翻译副本的语料测试，避免上线后效果落差'
score: 7
source: arxiv-cs.CL
depth: abstract
---

### 动机
现有多语言稠密检索器存在 query 语言偏好偏置，相关校正方法大多在全翻译语料上测试，结果是否依赖翻译副本的存在尚未明确。
### 方法关键点
采用无参数 baseline 作为探针：分语言单独排序后轮询合并结果，对比7种编码器、4类语料（2个全翻译池、2个议会演讲池、删除副本后的全翻译池）的表现。
### 关键结果数字
全翻译语料下该合并策略比余弦排序提升 nDCG@20，14组测试中9组超过最优调优校正方法；删除翻译副本后，14组测试全部落后于最优校正方法，仅2组低于余弦排序；基于分数的软合并策略对翻译副本依赖度显著更低。
