---
title: 'SimProgrammer: Simulating Human Behaviors with LLM-generated Programs'
title_zh: SimProgrammer：基于LLM生成程序的人类决策行为模拟框架
authors:
- Daisuke Kikuta
affiliations:
- NTT, Inc.
arxiv_id: '2612.45002'
url: https://arxiv.org/abs/2612.45002
pdf_url: https://arxiv.org/pdf/2612.45002
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Agent 人类决策行为模拟
tags:
- LLM Agent
- Behavior Simulation
- Program Generation
- Iterative Optimization
- Human Decision Making
one_liner: 提出端到端自动化人类决策模拟框架，自动生成仿真环境与行为程序，效果优于现有基线
practical_value: '- 电商大促、营销策略迭代前可复用这套框架做用户行为仿真，模拟不同人群对促销规则的反应，提前预判效果、规避风险，替代小流量AB测降低试错成本

  - 可复用行为程序模板设计，将用户决策逻辑拆分为初始化、动作选择、记忆更新三个模块，拆分全局规则参数和用户个性化参数，兼顾群体行为规律和个体差异，比直接prompt
  LLM做用户模拟的方案可解释性更强、推理成本更低

  - 迭代优化流程可迁移到其他LLM代码生成场景，比如生成推荐规则、人群圈选逻辑：生成候选→离线验证打分→最优结果回喂LLM迭代，能有效提升生成代码的准确率'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
传统人类决策模拟依赖专家手动设计行为模型与仿真环境，现有基于LLM的方案要么直接 prompt LLM 作为模拟Agent（泛化性差、不可控），要么仅生成行为模型，仍需手动搭建环境、完成评估，全流程自动化程度低，难以快速落地到业务场景做决策仿真。

### 方法关键点
- 端到端自动化流程：输入任务描述、人类行为数据、评估指标后，自动完成仿真环境构建、行为程序生成、仿真执行、效果评估全链路，支持GUI/CLI/API多接口，降低使用门槛。
- 通用行为程序模板：将用户决策逻辑拆分为三个核心函数：`start` 初始化用户记忆、`choose` 输出动作概率、`update` 跨轮次更新记忆；参数拆分为所有用户共享的全局参数和用户个性化参数，同时覆盖群体行为规律与个体决策差异。
- 迭代优化机制：每轮生成多个候选程序，在训练集拟合参数、验证集计算log loss打分，将当前最优程序及其得分回喂给LLM，引导生成更优候选，迭代到预设次数后基于多指标几何均值选择最优程序。

### 关键实验
在7个公开人类决策基准（包含囚徒困境、公共品博弈、出行/机票选择、多属性决策等）上对比XGBoost、多分类logit、直接prompt LLM Agent、GeCCo、CogFunSearch等基线，15个评估指标中拿下9个第一、4个第二，预测同一用户后续行为的场景下全指标领先；基于GPT-6.2 Sol生成12个候选程序仅需约1美元、耗时2小时，落地成本极低。

### 核心结论
用LLM生成可解释、可执行的行为程序做人类模拟，比直接用LLM作为模拟Agent的方案兼具更好的效果、可解释性和部署可行性。
