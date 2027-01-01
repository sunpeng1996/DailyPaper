---
title: 'Qualified to audit: A multi-aspect human--agent framework for trustworthy
  artificial intelligence in engineering systems'
title_zh: 面向工程系统可信AI的多维度人机Agent审计框架
authors:
- Phuc Truong Loc Nguyen
- Truong Thanh Hung Nguyen
- Nguyen Truong Toan To
- Hung Cao
affiliations:
- Friedrich-Alexander-Universität Erlangen-Nürnberg
- University of New Brunswick
arxiv_id: '2612.49412'
url: https://arxiv.org/abs/2612.49412
pdf_url: https://arxiv.org/pdf/2612.49412
published: '2026-12-30'
collected: '2027-01-01'
category: Agent
direction: 可信AI审计 · 人机Agent协作
tags:
- Agentic_AI
- Trustworthy_AI
- Human_AI_Collaboration
- AI_Auditing
- LLM
one_liner: 提出资质驱动的人机Agent AI审计框架，覆盖6个可信维度，故障检出率从68%升至87%
practical_value: '- 对抗式双Agent架构可复用：搜索Agent+异源质疑Agent的角色分离设计，可直接迁移到推荐系统规则校验、广告合规审计、RAG输出校验等场景，降低单Agent幻觉和漏判概率

  - 资质认定机制可用于业务Agent权限管理：先通过预埋故障的盲测量化Agent的能力边界，仅在达标场景下放自动决策权限，大幅降低大模型落地的业务风险

  - 多维度不可代偿评估逻辑可复用：推荐/广告系统上线校验可拆分数据、模型、运营、合规等独立维度，单一维度不达标直接拦截，避免全局平均指标掩盖局部风险

  - 证据绑定规则可优化输出可信度：所有Agent结论必须绑定可溯源的原始数据/规则依据，无证据的输出直接标记为待人工确认，减少错误结论被采信的概率'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
工程场景高风险AI系统迭代频繁，欧盟AI Act等监管要求明确的可追溯性与人机权责划分，现有LLM审计Agent存在漏检、幻觉问题，报告可信度无量化依据，无法支撑高频迭代后的快速审计需求。

### 方法关键点
- 定义6个不可代偿的可信评估维度（数据、模型、可解释性、运行、人工 oversight、Agent行为），配套33项可量化检查项、21条工程规则、5条判定规则，所有结论必须绑定可溯源证据
- 采用4角色分离的审计流程：程序执行量化检测、首Agent搜索故障、异源LLM作为次Agent做交叉校验、人类工程师最终决策，避免单角色自审核的错误传导
- 设计资质认定机制：通过预埋故障的盲测试计算Agent故障检出率的置信下限，仅在达标场景允许Agent独立输出结论，无规则覆盖的安全确认项强制人工审核

### 关键实验
在铣削生产线、电网两个工程场景的32个构造案例（含72个预埋故障）上测试，4款LLM作为审计Agent，2款LLM模拟人类工程师决策。对比单Agent审计基线，框架下模拟工程师采信的真实故障占比从68%提升至87%，误报率接近为0；双强LLM配对可满足所有故障组的资质要求，但无规则覆盖的安全确认项漏检率仍达50%，必须人工介入。

最值得记住的一句话：Agent的操作权限必须通过盲测中的实际故障检出能力挣得，而非由模型规模或宣传效果决定。
