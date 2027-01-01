---
title: 'FIRMAS: An Evidence-Grounded Multi-Agent Review System for Quantamental Equity
  Allocation'
title_zh: FIRMAS：面向量化基本面股票配置的证据锚定多智能体研报系统
authors:
- Loris Bergeron
- Jérôme François
- Radu State
- Jean Hilger
affiliations:
- Banque de Luxembourg
- University of Luxembourg
arxiv_id: '2612.50755'
url: https://arxiv.org/abs/2612.50755
pdf_url: https://arxiv.org/pdf/2612.50755
published: '2026-12-31'
collected: '2027-01-01'
category: MultiAgent
direction: 多智能体协作 · 证据锚定决策优化
tags:
- Multi-Agent
- Evidence Grounding
- Hallucination Mitigation
- Portfolio Allocation
- LLM Application
one_liner: 搭建14角色分层多智能体研报系统，实现全链路证据可追溯且组合收益跑赢动量基准
practical_value: '- 分层多智能体架构可直接复用：将电商选品、广告投放审核等业务流程拆分为执行层（信息采集分析）、合成层（信息整合）、决策层（最终评级）三层角色，每个角色职责对齐真实业务岗位，大幅降低prompt调试成本，同时可无缝对接现有业务流程降低落地阻力

  - 双阶证据护栏机制适配内容审核场景：先校验原始输入到执行层输出的一致性，再校验执行层输出到合成层输出的一致性，不删除有问题的内容仅做标记，既降低 hallucination
  风险，又保留人工审核的入口，适合电商文案生成、商品评价解析等场景

  - LLM软判断+确定性规则解耦架构：将LLM生成的标签信号（如商品好评等级、广告素材评级）和后续的业务分配规则（如好评率达标才进推荐池）完全解耦，既发挥LLM的多源信息整合能力，又保证业务逻辑可解释、可审计，符合监管合规要求'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM Agent生成的专业领域报告普遍缺乏证据锚定，幻觉问题导致内容可信度不足，无法满足金融等强监管场景下决策可追溯的硬性要求；同时量化基本面策略需整合量化数据与多源基本面信息，传统人工处理成本高、效率低，亟需自动化方案。
### 方法关键点
- 分层14角色多智能体架构：分为7名细分方向分析师（L1A）输出带证据链接的笔记、3名投资总监（L1B）合成研报、4人投资委员会（L2）输出股票三档评级信号，全链路保留证据溯源链路
- 双阶证据护栏：EG1校验分析师笔记与原始检索证据/计算数据的一致性，EG2校验合成研报与底层笔记的一致性，对无依据/矛盾声明仅做标记不删除，附带警告向下流转
- LLM判断+确定性规则解耦：先按12-1动量规则选出Top5股票，仅保留委员会评级为FAVORABLE的标的等权分配，无符合标的则保持原有持仓，所有配置决策可追溯到原始证据
### 关键实验结果
测试集为2025年52周15只欧洲大盘股，对比动量策略（MOM）、等权组合、指数组合等基准：
- FIRMAS组合毛累积收益74.19%、扣除交易成本后净收益58.03%，显著高于MOM的37.25%、34.18%，Sharpe比率2.65领先所有基准
- 证据护栏标记7.1%的分析师笔记、13.3%的合成研报存在问题，合成阶段无依据声明占比从2.1%升至10.6%
- 全链路单份研报推理成本仅0.03欧元，具备大规模落地可行性
### 核心结论
多智能体系统落地高合规要求场景的核心是，将LLM的软判断能力与确定性业务规则解耦，通过全链路证据校验缓解幻觉，同时保证决策全链路可追溯
