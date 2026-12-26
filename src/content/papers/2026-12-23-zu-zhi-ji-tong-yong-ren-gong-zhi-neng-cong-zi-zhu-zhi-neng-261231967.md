---
title: 'Organizational AGI: From Autonomous Agents to Self-Evolving Organizations'
title_zh: 组织级通用人工智能：从自主智能体到自演化组织
authors:
- Cheng Yang
- Youjin Wang
- Kun Liu
- Haiyuan Wan
- Xiang Liu
- Yufei Lu
- Taiheng Pan
- Jieheng Zhang
- Xingguo Xu
- Xiao Sun
affiliations:
- NoetixAI Research
- Tsinghua University
- Sudo AI
- Dalian University of Technology
- Shanghai Artificial Intelligence Laboratory
arxiv_id: '2612.31967'
url: https://arxiv.org/abs/2612.31967
pdf_url: https://arxiv.org/pdf/2612.31967
published: '2026-12-23'
collected: '2026-12-26'
category: MultiAgent
direction: 多智能体 · 自演化组织架构设计
tags:
- MultiAgent
- Organizational AGI
- Self-Evolving
- Agent Collaboration
- Safety Governance
one_liner: 提出Organizational AGI范式，配套成熟度框架、参考架构及210套Agent系统量化分析
practical_value: '- 搭建电商多Agent协作链路（选品/投放/客服/审核联动）时，可复用三级共享内存架构（私有缓存/任务状态/全局规则），避免Agent替换后协作经验丢失，提升长周期运行稳定性

  - 多Agent协作拓扑无需固定为线性管线，可参考文中成本收益优化目标动态剪枝无用通信链路，降低协同 overhead，适配大促等峰值业务场景

  - 跨Agent任务交接落地结构化handoff机制，每个交接包携带id、状态版本号、前后置校验规则，减少投放、审核等链路的信息传递错误

  - 参考双轴成熟度框架分级落地Agent系统，从单任务执行到全自演化逐步迭代，配套权限校验与回滚机制，符合电商合规要求'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有单Agent与固定管线多Agent系统无法支撑长周期企业级任务：会话间上下文易丢失、共享资源无校验触发级联错误、单个Agent替换后协作经验完全清零，需将通用智能载体从单一模型转向持久化Agent组织。

### 方法关键点
- 定义5级组织工作层级，从单一输出（U1）到长期存续的自演化机构（U5）；提出双轴成熟度框架，横轴为组织自主度（A0-A4）、纵轴为运营保障度（R0-R4），明确各阶段能力要求
- 设计4模块参考架构：集体认知模块负责任务规划与三级共享内存、环境执行模块封装跨工具隔离执行能力、组织协同模块动态调整角色拓扑与结构化任务交接、安全管控模块负责权限校验与结构变更准入
- 设计成本收益导向的自演化优化目标，仅当结构调整的性能收益超过通信、校验、人工审核总成本时才落地变更，避免架构无意义膨胀

### 关键结果
基于210套Agent架构的跨系统分析，对比静态多Agent管线基线：自适应通信拓扑将串行任务准确率从60.2%提升至67.7%，并行任务准确率从54.5%提升至69.3%；自更新协同逻辑将前沿科研任务准确率从31.66%提升至53.33%，SWE-bench问题解决率从20%提升至50%；沉淀协作规则到全局库后，Agent替换后的准确率从25.4%提升至41.2%，长周期软件交付成功率从14.06%提升至19.76%；但复杂企业级任务仍有明显短板，生产SQL任务准确率从单查询91.2%骤降至21.3%，132个月模拟企业存活率仅16%。

**最值得记住的一句话**：多Agent系统的长期可靠性遵循短板效应，不由单Agent能力上限决定，而是由最脆弱环节与跨角色交接保真度共同决定。
