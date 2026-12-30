---
title: 'From Lexical Baselines to Agentic Retrieval-Augmented Generation: Structured
  Skill and Responsibility-Level Extraction with the SFIA Framework'
title_zh: 基于SFIA框架的结构化技能与层级提取：从词汇基线到智能体RAG
authors:
- Ranuga Disansa
- U. S. Samarasinghe
- Lasith Gunawardena
affiliations:
- Informatics Institute of Technology, Colombo, Sri Lanka
- Department of Information Technology, University of Sri Jayewardenepura, Colombo,
  Sri Lanka
arxiv_id: '2609.35806'
url: https://arxiv.org/abs/2609.35806
pdf_url: https://arxiv.org/pdf/2609.35806
published: '2026-12-23'
collected: '2026-12-30'
category: Agent
direction: Agentic RAG 结构化标签提取方案对比
tags:
- Agentic RAG
- Multi-Agent
- Skill Extraction
- Structured Prediction
- Information Retrieval
one_liner: 对比5种技能提取方案，首次提供SFIA框架下带层级的技能提取可复现基线
practical_value: '- 闭集标签+层级预测类任务（如电商类目分层打标、用户价值分层、广告定向标签召回）不要盲目堆叠多智能体架构，多智能体在该类场景下无精度收益还会导致延迟翻倍，单Agent
  RAG的成本收益比更高

  - RAG召回候选+LLM显式输出层级的混合方案，比直接从召回结果继承层级的方案层级预测MAE低50%以上，可直接复用在各类带层级的结构化标签提取场景

  - 做智能体选型时，单Agent表现优异的模型不一定适配多Agent场景，需单独做多轮多Agent的鲁棒性测试，避免工具调用失败、推理预算耗尽等问题

  - 构建领域结构化知识语料库时，可复用论文的「爬虫+全局上下文摘要Agent+提取Agent+规则校验+多Agent校验」全自动pipeline，零人工标注即可生成高准确率结构化语料'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有技能提取系统仅输出平层标签，无法匹配技能对应的责任层级，SFIA作为全球IT领域通用的标准化技能-责任层级框架，此前没有可复现的LLM自动化提取方案，同时行业也缺少Agentic RAG、多智能体等复杂架构与基础检索、零样本LLM在闭集结构化预测任务上的性价比对比结论。

### 方法关键点
- 全自动SFIA 9语料生成pipeline：通过爬虫、全局上下文摘要Agent、技能提取Agent、规则校验+多Agent校验，生成覆盖147个技能共669条(skill, level, description)的结构化语料，残差错误仅0.45%
- 对比5类主流提取策略：BM25词汇基线、稠密检索+LLM重排、零样本schema约束LLM、单Agent Agentic RAG（内置稠密+稀疏双检索工具）、三Agent（检索-匹配-校验）串行多智能体系统
- 评估维度覆盖技能匹配的P/R/F1、层级预测的MAE/准确率/±1准确率、单样本推理延迟

### 关键实验结果
基于30份专家标注的欧洲ICT岗位profile数据集测试，因SFIA版本差异召回上限被限制在0.69；稠密检索+重排方案获得最高技能F1 0.232；单Agent RAG方案获得最低层级预测MAE 0.68、最高层级准确率0.526；三Agent多智能体方案相比单Agent延迟翻倍（327s vs 167s/样本），技能F1无提升、层级预测精度反而下降。

### 核心结论
闭集结构化预测场景下，复杂多智能体分解的收益远低于成本，「召回候选+LLM显式决策标签与层级」的轻量混合架构性价比最高。
