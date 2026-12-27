---
title: 'Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure'
title_zh: Ramulus：覆盖从选题到结题全流程的长周期科研多智能体系统
authors:
- Guanlin Mo
- Kangke Cheng
- Hu Ding
affiliations:
- University of Science and Technology of China
arxiv_id: '2612.41435'
url: https://arxiv.org/abs/2612.41435
pdf_url: https://arxiv.org/pdf/2612.41435
published: '2026-12-24'
collected: '2026-12-27'
category: MultiAgent
direction: 多智体长周期任务执行优化
tags:
- MultiAgent
- PersistentState
- ResearchAgent
- LongSession
- TaskScheduling
one_liner: 提出基于外部科研树的多智能体系统，实现全流程长周期科研，解决了40年未决的几何公开问题
practical_value: '- 可复用「核心状态外置、单任务分配独立Agent」架构，解决LLM长会话上下文退化、信息遗忘问题，可落地于长周期用户兴趣追踪、多轮对话导购Agent等场景，无需依赖超大上下文窗口

  - 多角色Agent（提案/验证/审核）分治 + 无LLM规则引擎管控状态流转的模式，可迁移到生成式推荐的物料合规校验、营销文案A/B测试全流程自动化，避免单Agent输出逻辑漂移、结果出错

  - 任务启动前先做小范围预探索再评估可行性的流程，可用于推荐新场景冷启动、新召回策略上线前的小流量验证，大幅降低全量试错成本'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有LLM Agent仅能支撑短周期任务，长会话下判断能力显著退化，且会话结束后工作成果无法跨会话复用，无法适配需要多阶段迭代、跨任务依赖的长周期复杂任务；同时任务选题阶段缺乏预验证机制，易投入大量资源到无价值、不可行的方向。
### 方法关键点
- 外置「科研树」作为唯一可信持久化存储：根节点存储任务目标、结题条件与可信前置结论，子节点存储已验证claim、证据与状态，所有Agent仅拥有读权限，无LLM的规则引擎作为唯一写入方，保证状态流转可信
- 单任务分配独立Agent：每个子任务（新claim提案/claim验证/结果校验/路线决策）均分配全新Agent，任务完成即销毁，从根源避免长会话能力退化
- 内置长周期任务管控规则：每3个节点强制回溯审核路线、禁止随意修改结题条件、仅允许3种合规理由终止路线，避免任务偏离初始目标
- 选题阶段增加预探索流程：候选任务生成后先做小规模预尝试，再由独立Agent评估价值、novelty与可行性，筛选高价值任务再启动全量流程
### 关键结果数字
- 解决了悬停近40年的平面Delaunay三角剖分最坏拉伸因子公开问题，证明精确值为1.5934986...，此前业界最好结果为上下界1.5932~1.5949
- 对比单Agent：3个理论问题的求解结果中，短多智能体流程的结果100%通过两轮独立校验，单Agent的结果0%通过
- 衍生的稠密检索能力验证工具CapCert测得：每文档64字节存储下，32维半精度索引仅能覆盖23%~26%的多答案查询，512维二进制索引可100%覆盖
### 最值得记住的一句话
长周期复杂任务的瓶颈从来不是单Agent的能力上限，而是可信状态的持久化流转与多Agent的协作规则设计
