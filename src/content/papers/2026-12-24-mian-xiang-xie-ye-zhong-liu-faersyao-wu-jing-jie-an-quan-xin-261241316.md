---
title: Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance
  Safety Signals in Hematologic Cancers
title_zh: 面向血液肿瘤FAERS药物警戒安全信号的可扩展确定性Agent调研框架
authors:
- Hossein Sholehrasa
- Xuan Xu
- Shahzad Raza
- Doina Caragea
- Muhammad Talha Shaukat
- Faiz Anwer
- Majid Jaberi-Douraki
affiliations:
- Kansas State University
- Cleveland Clinic Lerner College of Medicine
- Case Western Reserve University
arxiv_id: '2612.41316'
url: https://arxiv.org/abs/2612.41316
pdf_url: https://arxiv.org/pdf/2612.41316
published: '2026-12-24'
collected: '2026-12-28'
category: Agent
direction: Agent 跨源证据整合与自动化校验
tags:
- LLM Agent
- Multi-source Evidence Integration
- Automated Validation
- Signal Detection
- Large-scale Data Processing
one_liner: 结合统计信号检测、多维度证据画像与双协同LLM Agent实现大规模药物安全信号自动化调研
practical_value: '- 多阶段Pipeline可直接迁移：规则粗筛→多维度结构化打标→Agent整合跨源信息的架构，适配电商违规商品识别、广告合规审核、虚假评论检测等需核验的业务场景

  - 采用Parquet+DuckDB处理超大规模结构化数据的方案，存储成本低、查询性能高，可复用到推荐系统用户行为日志、商品特征的离线分析流程

  - Agent输出后叠加确定性校验+定向自修正的机制，可大幅提升LLM输出准确率与可用率，适合对合规性要求高的业务场景'
score: 7
source: arxiv-cs.AI
depth: abstract
---

### 动机
FDA FAERS药物不良事件上报系统常规统计检测会生成数千条药物-事件关联候选，需人工逐一核查验证，效率极低无法规模化落地。
### 方法
1. 采用Parquet-DuckDB架构处理2070万条FAERS上报报告，通过ROR、PRR、EBGM三个统计指标粗筛候选关联；
2. 从时间上报趋势、治疗类别一致性、疾病背景、合并用药、患者严重程度、FDA标签6个维度生成结构化证据画像；
3. 部署双协同LLM Agent，整合内部特征与PubMed、ClinicalTrials.gov外部证据，叠加确定性校验与定向自修正模块生成最终结论。
### 关键结果
- 覆盖三类血液肿瘤共调研5223个候选信号，99.9%完成调研并通过自动校验；
- 41.3~43.5%的核心药物-事件关联得到外部科学证据支持，42.4~46.2%的信号至少有1个上下文组件得到支持；
- 外部证据支持度与统计显著性关联极弱，纯统计筛检存在明显信息盲区。
