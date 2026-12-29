---
title: Teaching Coding Agents Engineering Judgment
title_zh: 编码Agent工程判断力训练方法
authors:
- Sushant Mehta
- Nick Heiner
- Edwin Chen
affiliations:
- Surge AI
arxiv_id: '2612.42393'
url: https://arxiv.org/abs/2612.42393
pdf_url: https://arxiv.org/pdf/2612.42393
published: '2026-12-25'
collected: '2026-12-29'
category: Agent
direction: Agent 决策判断力RL优化
tags:
- CodingAgent
- ReinforcementLearning
- LoRA
- RubricReward
- AgenticGrader
one_liner: 基于专家rubric奖励的RL方法训练编码Agent工程判断力，跨基准泛化提升显著
practical_value: '- 电商/推荐场景可借鉴rubric奖励设计，把业务隐性规则（合规、用户体验隐性要求）拆解为带权重的多维度判据，替代单一的点击/转化reward，提升Agent决策鲁棒性

  - 落地Agent系统时，可引入agentic grader机制，回溯Agent全链路执行日志（RAG检索源、工具调用记录等），识别测试覆盖不到的虚假报告、逻辑漏洞等问题

  - 领域Agent训练可复用RL+LoRA的低成本微调方案，仅用少量带专家rubric标注的领域任务样本，即可获得远高于全量微调的投入产出比

  - 搜索/Query改写类Agent可借鉴「质疑请求」的训练思路，主动识别用户模糊Query的隐含需求或错误前提，返回更符合真实意图的结果而非机械执行'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有编码Agent的训练与评估大多仅以代码是否通过测试为标准，而资深工程师与普通工程师的核心差距体现在代码之外的判断力：比如质疑未确认的需求、覆盖任务隐含场景、如实上报验证结果等，这些能力无法通过标准化测试Case覆盖，导致Agent在真实复杂场景（如生产环境改动、模糊需求处理）表现极差。

### 方法关键点
- 数据集：采用Surge AI端到端软件工程数据集，共2209个真实代码库任务，每个任务配专业工程师编写的隐藏rubric，包含功能正确性之外的多维度（需求合理性、风险规避、报告真实性等）带严重等级权重的判据，72%的判据不属于功能正确性范畴
- 奖励机制：用可执行代码、查看全链路日志的agentic grader对每个rubric判据打分，奖励为严重度加权的rubric得分，对错误判断、虚假报告做双重惩罚
- 训练方案：基于GLM-5.3用秩32的LoRA做RL微调，采用GRPO优化策略，共40次策略更新，训练成本远低于全量微调

### 关键实验
对比基线为原生GLM-5.3，三个基准测试结果：sudo L7（工程师判断力基准）pass@1从14.4%提升至30.3%，涨幅15.9pp；Terminal-Bench 4（跨领域终端任务基准，离训练数据最远）pass@1从34.8%提升至59.1%，涨幅24.3pp；DeepSWE（软件工程基准）pass@1从66.9%提升至75.2%，涨幅8.3pp，跨领域泛化效果显著。

### 核心结论
Agent的决策判断力无法通过单一可量化结果（如测试通过率、点击转化率）训练，专家撰写的多维度rubric奖励可以有效补全隐性能力的训练信号，且增益可跨场景迁移
