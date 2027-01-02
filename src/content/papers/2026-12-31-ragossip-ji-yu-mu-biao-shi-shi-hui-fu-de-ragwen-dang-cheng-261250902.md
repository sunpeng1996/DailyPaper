---
title: 'RAGossip: Inferring Document Membership in RAG through Target Fact Recovery'
title_zh: RAGossip：基于目标事实恢复的RAG文档成员推断攻击
authors:
- Zixuan Zhang
- Jinxin Zuo
- Yueming Lu
- Fenghua Li
arxiv_id: '2612.50902'
url: https://arxiv.org/abs/2612.50902
pdf_url: https://arxiv.org/pdf/2612.50902
published: '2026-12-31'
collected: '2027-01-02'
category: RAG
direction: RAG隐私安全 · 成员推断攻击
tags:
- RAG
- Membership Inference
- Privacy Audit
- Fact Coverage
- Black-box Attack
one_liner: 提出黑盒RAG文档成员推断攻击RAGossip与配套基准FaMIR，同查询成本下性能显著优于现有方法
practical_value: '- 企业内部RAG服务可复用RAGossip思路做隐私审计，排查未公开业务方向、选品策略、研发计划的泄露风险

  - 电商导购Agent/运营RAG系统可引入该方法做攻防演练，优化返回结果过滤规则，避免竞争对手探知未公开新品、活动方案

  - 事实覆盖率+去问题词lexical overlap的组合指标，可迁移用于RAG召回效果的无监督评估，降低标注成本'
score: 6
source: arxiv-cs.CL
depth: abstract
---

### 动机
RAG服务的检索库文档成员信息泄露会暴露企业未公开的研发方向、业务规划，现有成员推断方法在多源文档支撑同一结论的场景下准确率极低。
### 方法关键点
1. 黑盒攻击RAGossip无需访问模型内部参数，先预设目标文档包含的独有事实集合，查询后从两个维度打分判断成员资格：返回结果的目标事实覆盖率、移除问题自带词汇后的lexical overlap
2. 发布FaMIR基准，覆盖4200份候选文档的30647条标注事实，用于RAG成员推断攻击的效果评测
### 关键结果
- 2304份文档测试集上，单文档仅需2次查询即可达到0.9801的macro-average ROC-AUC，5次查询时提升至0.9911，同查询预算下在3个语料集上均优于其他基于问题的攻击方法
- 共享事实目标设定下，RAGossip与现有两类攻击的性能差距大幅缩小
