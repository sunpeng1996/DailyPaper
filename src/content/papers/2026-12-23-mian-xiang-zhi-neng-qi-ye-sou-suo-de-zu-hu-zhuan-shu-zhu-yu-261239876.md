---
title: 'TENANT: Tenant-specific Evolution of Nomenclature for Accurate Network Triggering
  in Agentic Enterprise Search'
title_zh: 面向智能企业搜索的租户专属术语自演化框架TENANT
authors:
- Subhadip Maji
affiliations:
- Microsoft
arxiv_id: '2612.39876'
url: https://arxiv.org/abs/2612.39876
pdf_url: https://arxiv.org/pdf/2612.39876
published: '2026-12-23'
collected: '2026-12-26'
category: Agent
direction: Agent工具路由 · 多租户优化
tags:
- Agentic Search
- Multi-Tenant
- Multi-Armed Bandit
- Feedback Loop
- RAG Routing
one_liner: 通过多样性聚类和DSAT反馈自动学习租户内部术语，结合UCB1优化元数据提升搜索路由准确率
practical_value: '- 多租户场景下无法做跨租户微调时，可复用这套「无人工介入的离线元数据自演化方案」，无需修改LLM主模型，仅优化工具/类目描述元数据即可满足合规性要求，同时提升路由准确率

  - DSAT负反馈驱动的元数据更新逻辑可直接迁移：先通过多样性聚类抽取代表性样本校验负反馈query的归属类目/工具，再生成新描述词，配合LLM安全审核过滤敏感内容，适合电商搜索、工具Agent的别名/类目迭代场景

  - 固定token预算下的UCB1带约束排序策略可复用：同连接器下所有活跃描述词共享点击奖励，按UCB得分排序淘汰低价值描述词直到满足token限制，平衡探索与性能，适配LLM调用的延迟要求

  - 冷启动阶段用多样性聚类抽取代表性样本生成初始元数据，仅需30%数据即可拿到全量数据84%的效果，大幅降低冷启动计算成本，适合电商新类目、新工具的冷启动场景'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
企业级Agentic Search存在「方言缺口」：管理员配置的静态元数据无法匹配租户内部自定义的别名/术语，而隐私约束禁止人工标注或跨租户微调模型，导致工具路由准确率低，用户DSAT率高。
### 方法关键点
- 冷启动：对连接器文档做多样性保留聚类，抽取代表性样本用LLM生成初始别名和类目标签，单连接器元数据严格控制在300token以内，保障LLM调用延迟达标。
- 持续迭代：将无结果/DSAT query作为优化输入，离线匹配对应连接器的代表性文档，生成新的合规元数据，经过LLM安全审核（过滤PII/有害内容）后加入候选池。
- 元数据优化：采用UCB1多臂老虎机算法，每个描述词为一个臂，同连接器下所有活跃描述词共享点击奖励，按UCB得分排序，淘汰低分描述词直到满足300token预算，平衡探索与收益。
### 关键结果
离线实验相比生产静态元数据基线，macro-F1相对提升21.54%；仅用30%的文档数据即可达到全量数据84%的效果。线上A/B测试相比静态LLM抽取元数据基线，CTR提升23.8%，DSAT率降低34.4%；累计相比生产基线CTR提升58.7%，DSAT率降低50.5%，仅带来4.2%的延迟上升，收益远高于成本。
**最值得记住的一句话**：多租户LLM应用场景中，优化元数据的投入产出比远高于微调主模型，负反馈驱动的自演化元数据可在合规前提下大幅提升路由性能
