---
title: 'Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs'
title_zh: 《内存远远不够：LLM长期记忆的多维度利用优化框架MemOrch》
authors:
- Ivaxi Sheth
- Padmanabh Pande
- Diana Maria Avram
- Hugo D Lopes
- Mugurel-Ionut Andreica
affiliations:
- Google DeepMind
- Saarland University
arxiv_id: '2612.45291'
url: https://arxiv.org/abs/2612.45291
pdf_url: https://arxiv.org/pdf/2612.45291
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Agent 长期记忆利用优化
tags:
- LLM
- Long-term Memory
- Personalization
- Training-free
- Memory Utilization
one_liner: 提出无训练两阶段记忆编排框架，从四维度联合优化LLM记忆利用率，平均降18%错误
practical_value: '- 可直接复用四维度记忆利用评估框架，从欠个性化、过个性化、安全、核心质量四个维度诊断现有电商导购/推荐Agent的记忆使用问题，避免单点优化导致的负向迁移

  - 记忆三分类（主动使用/约束校验/无关过滤）策略可直接复用到电商用户偏好、隐私信息、无关记忆的分层处理逻辑，降低隐私泄露风险

  - 无训练的"预规划+后校验"两阶段架构无需微调现有模型，仅通过Prompt编排即可快速提升个性化推荐的准确率和安全性，适合快速迭代的业务场景

  - 资源有限的场景可仅部署预规划阶段，高风险场景（比如母婴/健康相关推荐）部署全链路，平衡推理成本和效果'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM驱动的对话/Agent系统的记忆管理多聚焦存储、更新、检索环节，默认检索到的记忆会被模型合理利用，但实际生产中存在两类极端问题：要么忽略相关用户偏好导致欠个性化，要么滥用记忆引发隐私泄露、过度迎合用户错误认知等安全问题，且单点优化某类问题往往会导致另一类问题的恶化，缺少多目标平衡的统一方案。

### 方法关键点
- 首次明确记忆利用的四维度评估体系：欠个性化（相关记忆未使用）、过个性化（无关/隐私记忆被滥用）、安全（记忆使用导致有害输出）、核心质量（记忆拉低回答本身合规性/质量）
- 推出无训练的MemOrch框架，包含两个互补阶段：预规划阶段生成前通过18个细分critic为每个记忆分配三类角色：主动使用（需体现在回答中）、约束校验（回答需符合但不主动提及）、无关过滤（完全不进入生成上下文），仅将规划后的结构化信息输入模型，避免原始记忆干扰；后校验阶段对生成的草稿做多维度审核，迭代调整记忆角色并修订回答，最多3轮，搭配校验门避免修订引入新问题
- 内置冲突处理规则：多critic意见冲突时优先级为 安全>Query显式指令>个性化需求

### 关键结果
在PersonaMem-v2、AlpsBench、PersistBench三个公开记忆基准，覆盖5款主流开源/闭源大模型测试，全量MemOrch平均降低18个百分点的过个性化与安全错误，同时降低欠个性化错误，保持核心回答质量，效果优于Self-Refine、结构化记忆等现有基线方案。

**最值得记住的一句话：记忆系统的优化核心不是召回什么记忆，而是明确每个记忆应该如何影响最终输出。
