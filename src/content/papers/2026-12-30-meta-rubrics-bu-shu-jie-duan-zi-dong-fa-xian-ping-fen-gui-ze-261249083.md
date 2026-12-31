---
title: 'Meta-Rubrics: Learning to Discover Rubrics at Deployment for Efficient Task
  Adaptation'
title_zh: Meta-Rubrics：部署阶段自动发现评分规则实现高效任务适配
authors:
- Anikait Singh
- Chelsea Finn
- Aviral Kumar
- Rémi Munos
affiliations:
- Meta Superintelligence Labs
- Stanford University
- Carnegie Mellon University
arxiv_id: '2612.49083'
url: https://arxiv.org/abs/2612.49083
pdf_url: https://arxiv.org/pdf/2612.49083
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 开放场景任务适配
tags:
- LLM Agent
- Meta-Learning
- Reward Modeling
- Rubric Learning
- Test-Time Adaptation
one_liner: 通过元学习联合优化评分规则生成器与LLM法官，仅需少量交互数据即可实现开放场景LLM Agent快速适配
practical_value: '- 电商个性化文案生成场景，可复用少量用户历史交互数据自动生成用户偏好评分规则，代替人工标注的偏好评估维度，降低个性化适配的标注成本

  - 推荐系统冷启动场景，可借鉴候选集扩增方法，通过引导生成多样化策略的候选样本，提升小样本下奖励模型的泛化能力，减少对冷启动样本量的依赖

  - LLM Agent落地时，可复用该框架的「规则生成+打分」分离架构，将适配目标的推断与策略优化解耦，同时支持推理时Best-of-N搜索和LoRA轻量微调两种适配模式，兼顾效率与效果'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
开放场景下LLM Agent部署时普遍存在任务目标模糊、无专属评估器的问题，现有适配方案存在明显短板：ICL在小样本下效果提升有限，进化搜索类方法依赖可靠评估信号，而这类场景下天然不存在验证-生成（VG）gap——评估者首先需要明确任务成功的定义才能判断结果好坏，因此亟需仅靠少量环境交互即可自动推断奖励函数、放大VG gap引导策略适配的方案。
### 方法关键点
- 框架由两大模块组成：rubric生成器基于少量任务交互支撑集输出自然语言形式的任务专属评分规则，LLM法官基于规则对候选轨迹打分，两者通过带分支rollout的RL联合优化，目标是让打分结果与oracle奖励的排序保持一致
- 训练阶段引入候选集扩增策略：引导模型生成基于不同解决策略的多样化样本，避免奖励模型过拟合支撑集的伪相关特征，大幅提升泛化能力
- 部署阶段支持两种适配模式：无参数更新的Best-of-N推理搜索，以及基于LoRA的轻量RL微调，可按需适配不同落地场景的效率、效果需求
### 关键实验
在两类任务上验证效果：1）Amazon评论生成用户模拟任务，2）LLM训练数据筛选任务；对比基线覆盖ICL、Self-Refine、普通LLM-as-judge、BT/CE参数化奖励模型等主流方案。核心结果：评论生成任务k=32采样时得分0.55，较最优基线高0.16，覆盖42%的oracle提升空间；数据筛选任务打分与oracle的Spearman相关系数达0.67，远高于普通LLM法官的0.05；基于推断奖励做LoRA微调后，评论生成的oracle reward从0.31提升至0.38，优于RLER等同类适配方案。
### 核心结论
开放场景小样本适配时，先推断任务目标再优化策略，比直接优化策略的样本效率更高。
