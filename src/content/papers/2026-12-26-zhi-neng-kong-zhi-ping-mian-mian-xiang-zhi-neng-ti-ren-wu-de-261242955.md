---
title: 'The Intelligence Control Plane: Optimizing Intelligence per Joule and per
  Dollar for Agentic Tasks'
title_zh: 智能控制平面：面向智能体任务的单位能耗与成本效率优化
authors:
- Jon Saad-Falcon
- Avanika Narayan
- Catherine Deng
- Ravenor Davion
- Elliot Slusky
- Amirreza Zeinali
- Matthew Hart
- John Hennessy
- Azalia Mirhoseini
- Christopher Ré
affiliations:
- Stanford University
arxiv_id: '2612.42955'
url: https://arxiv.org/abs/2612.42955
pdf_url: https://arxiv.org/pdf/2612.42955
published: '2026-12-26'
collected: '2026-12-29'
category: Agent
direction: Agent 任务部署 · 成本能耗优化
tags:
- Agent Deployment
- Cost Optimization
- Energy Efficiency
- Model Cascading
- LLM Inference
- Resource Scheduling
one_liner: 提出跨模型/中间件/硬件的智能控制平面，本地优先策略将Agent任务成本较Claude Fable 5.1降53倍
practical_value: '- 可直接复用local-first escalation架构部署电商客服、订单履约、导购类Agent：先由轻量本地模型处理请求，仅失败任务逐级升级到更高配模型，在失败可观测场景可降低50%以上的推理成本

  - 升级触发信号优先选执行轨迹特征而非prompt静态特征：用执行错误、超时、轻量轨迹judge做判定的AUC比prompt路由高30~40pp，无需额外训练路由模型即可落地

  - 成本核算对齐业务目标：按「完成的业务任务」而非单token/单query统计成本，适配电商推荐/广告的转化达成类目标核算，避免为降低单query成本放弃业务成功率

  - 硬件所有权决定最优策略：自有GPU资源的场景优先下沉任务到本地/自托管开源模型，租用算力场景可适当提高闭源API调用比例，平衡准确率与成本'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前Agent任务已转向多轮、工具调用的长链路模式，但行业仍以单query/单token口径核算成本、选型模型，未覆盖模型、中间件、硬件的全链路资源消耗，也未关联任务完成率，导致成本浪费、选型与业务目标错配。
### 方法关键点
- 提出Intelligence Control Plane（ICP）统一框架，从模型、中间件、硬件三个维度建模全链路执行路径，将三者的绑定实例定义为Intelligence System
- 设计local-first escalation调度策略：所有任务先由本地轻量模型尝试，仅通过执行轨迹信号（错误、超时、轻量judge判别）判定为失败的任务，逐级升级到自托管开源大模型、闭源API，所有尝试的资源消耗均计入任务总成本
- 双口径成本核算：自有硬件按边际能耗成本计算，租用算力按租赁价格计算，统一以「完成的任务数」为分母计算单位成本、能耗
### 关键实验结果
- 覆盖4个Agent基准（TerminalBench V2.1、SWE-bench Verified、GAIA、Terminal-Bench 4.0）、18个模型tier的测试显示：
  - 自有硬件场景下，Qwen3.8-27B→GLM-5.3→GPT-6 Astra配置在TerminalBench V2.1上准确率达86.3%，仅比Claude Fable 5.1低5.1pp，成本低53倍，75.1%的任务在本地完成，仅7.6%调用闭源API
  - 执行轨迹类升级信号AUC达0.88~0.90，远高于prompt静态路由信号的0.42~0.55
  - 任务失败可观测的场景下local-first策略最优，失败不可观测、本地模型成功率极低的场景则优先从自托管开源模型开始调度
### 核心结论
Agent部署的最优单元是匹配业务准确率、成本要求的全链路系统，而非单独的榜单模型
