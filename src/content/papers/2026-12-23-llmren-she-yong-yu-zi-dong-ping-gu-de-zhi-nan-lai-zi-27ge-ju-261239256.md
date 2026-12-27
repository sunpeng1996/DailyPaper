---
title: 'Guidelines for Using LLM-Based Personas in Automated Evaluation: Lessons from
  27 Human-Centered Datasets'
title_zh: LLM人设用于自动评估的指南：来自27个人类中心数据集的经验
authors:
- Mingyuan Zhong
- James Fogarty
- Jacob O. Wobbrock
affiliations:
- University of Washington
arxiv_id: '2612.39256'
url: https://arxiv.org/abs/2612.39256
pdf_url: https://arxiv.org/pdf/2612.39256
published: '2026-12-23'
collected: '2026-12-27'
category: Eval
direction: LLM自动评估 · 人设Prompt设计
tags:
- LLM Persona
- Automated Evaluation
- Prompt Design
- User Simulation
- HCI
one_liner: 基于27个人类中心数据集实验总结11条LLM人设自动评估设计准则
practical_value: '- 电商/推荐业务做用户偏好模拟评估时，可给LLM人设注入用户历史评分提升单item打分准确率，但不要依赖其输出做item排序对齐

  - 用LLM做人群偏好调研、产品体验评估时，单人设单次Prompt性价比最高，无需多轮多个人设重复提问，可大幅降低评估成本

  - 用LLM人设检测特定人群（如银发用户、无障碍用户）的产品问题时，需增加人工校验环节，抵消人设带来的假阳性误判风险'
score: 7
source: arxiv-cs.HC
depth: abstract
---

### 动机
LLM人设已广泛应用于用户体验、无障碍评估等人类中心任务，但跨场景有效性缺乏系统性验证，模拟不同需求人群时的偏差风险尚未明确。
### 方法
针对3个核心问题展开研究：1）何时使用人设Prompt；2）如何利用用户历史信息；3）如何估计群体意见分布，共分析27个公开人类中心数据集。
### 关键结果
1. 人设可提升用户特定问题检出率，但会提升假阳性率；
2. 注入用户历史评分可提升单item预测准确率，但无法优化item排序对齐效果；
3. 同问题多个人设提问相比单次提问无额外预测价值；
最终汇总形成11条可落地的LLM人设评估设计指南。
