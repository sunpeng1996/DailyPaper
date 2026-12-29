---
title: 'Decorum: Rule Evolution in Multi-Agent Forums'
title_zh: DECORUM：多智能体论坛场景下的规则演化框架
authors:
- Anthony Baez
- Max Holschneider
- Tawab Safi
affiliations:
- MIT
arxiv_id: '2612.45269'
url: https://arxiv.org/abs/2612.45269
pdf_url: https://arxiv.org/pdf/2612.45269
published: '2026-12-28'
collected: '2026-12-29'
category: MultiAgent
direction: 多智能体协作 · 规则演化
tags:
- MultiAgent
- RuleEvolution
- AgentCollaboration
- PromptEngineering
- SystemSafety
one_liner: 提出基于强制规则演化的多智能体论坛协作框架，性能超越prompt演化与传统协作拓扑
practical_value: '- 多智能体协作系统优先用**代码hook强制规则**替代prompt引导规则，规则生效一致性从<10%提升到100%，可直接用于电商客服多智能体、推荐内容审核链路的协作管控，避免LLM漏遵守规则导致的badcase

  - 可复用「基于历史任务trace迭代规则→验证规则实际生效→仅保留能提升性能的规则」的演化机制，优化多智能体广告素材生成、电商选品等协作流程，搜索空间远小于直接优化智能体拓扑

  - 论坛式中心化共享信息的拓扑比并行聚合、评审聚合等传统拓扑解决率高10%+且成本相当，可迁移到多智能体用户评论分析、商品卖点提取等需要多角色分工的任务'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
当前多智能体系统直接优化协作拓扑的搜索空间爆炸（仅5个智能体就有2.7×10^14种配置），且prompt引导的协作规则易被LLM忽略，导致协作效率低、鲁棒性差、优化过程不可控，需要可解释、可管控、搜索空间小的协作优化方案。

### 方法关键点
- 采用论坛式中心化拓扑：权威agent统筹任务拆分、线程分配，所有worker共享论坛上下文，通信全链路可监控
- 规则存储于rulebook.yaml，由agent执行前的hook强制校验，违反规则的动作直接被拦截，无需依赖LLM主动遵守prompt
- 规则演化流程：proposer agent读取历史任务trace迭代修改规则集，新规则集只有在明确提升任务解决率、且验证规则确实生效的情况下才会被保留

### 关键实验
基于SWE-Bench-Pro代码任务、Silo-Bench分布式协调任务（含分布内和OOD测试集），对比并行聚合、评审聚合、prompt演化等baseline：规则演化版DECORUM在SWE-Bench-Pro测试集解决率达81.7%，比prompt演化高9.2个百分点，比传统拓扑高12.5~22.5个百分点；Silo-Bench暖启动下OOD任务解决率70.4%，比prompt演化高26个百分点；对抗agent植入bug场景下仍保持最高解决率77.5%。

### 核心结论
多智能体协作优化中，可强制生效的规则演化比拓扑搜索、prompt演化的效率、性能、鲁棒性都更高，且搜索空间更可控。
