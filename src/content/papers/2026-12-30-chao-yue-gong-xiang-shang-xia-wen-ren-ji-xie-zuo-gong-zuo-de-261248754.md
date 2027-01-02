---
title: 'Beyond Shared Context: Infrastructuring Human-Agent Work'
title_zh: 超越共享上下文：人机协作工作的基础设施构建实践
authors:
- Siân Lindley
- Lev Tankelevitch
- Advait Sarkar
- Jack Williams
- Richard Banks
- Christian Poelitz
- Britta Burlin
- Yoonseo Choi
- Taketomo Isazawa
affiliations:
- Microsoft Research, UK
- Microsoft, Norway
- School of Computing, KAIST, Republic of Korea
arxiv_id: '2612.48754'
url: https://arxiv.org/abs/2612.48754
pdf_url: https://arxiv.org/pdf/2612.48754
published: '2026-12-30'
collected: '2027-01-02'
category: Agent
direction: 人机协作 · 协同工作基础设施
tags:
- Human-Agent Collaboration
- Infrastructuring
- Longitudinal Case Study
- Repository-based System
- Relationship Curation
one_liner: 基于9个月人机协作环境纵向案例，提出人机协同关系治理的三类维度与实践方法
practical_value: '- 搭建企业/电商运营类多Agent协同系统时，可借鉴仓库作为单源真值的设计，将目标、规范、Agent指令存储为人机双可读的Markdown+结构化元数据，大幅降低信息对齐成本

  - 多Agent任务流设计可复用「Agent+技能+工具+自动化工作流」分层架构，将通用任务流程沉淀为可复用技能，避免重复Prompt工程，降低维护成本

  - 长期运行的人机协作系统不要假设信息自动同步，需设计关系治理机制，明确操作、解释、社会三类关系的维护责任，定期对齐目标、规范的语义一致性，避免Agent执行偏差

  - 内部迭代Agent系统时可结合仓库提交日志、用户反馈做长期效果复盘，而非仅依赖短期实验室实验评估系统价值'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
当前生成式AI推动人机协作跳出传统应用桎梏，可基于目标、规范等以人为中心的抽象概念开展协作，但现有研究多关注技术实现，缺乏对长期人机协作场景下共享规则、语义对齐、关系维护等实践问题的系统性观察，且普遍假设共享上下文即可自动实现协同，忽略了协同关系需要持续治理的实际需求。

### 方法关键点
- 搭建基于GitHub仓库的实验性人机协作环境Assembly，核心设计为所有目标、规范、Agent指令、工作流都以人类和Agent双可读的Markdown+结构化元数据存储，内置GraphRAG、Memora等检索组件支撑上下文复用
- 开展9个月的纵向反身案例研究，研究团队同时作为系统开发者和使用者，收集仓库提交日志、工作制品、会议记录、成员反思等多源数据开展分析
- 划分人机协作关系为操作、解释、社会三个维度，提出关系治理（relationship curation）核心概念，总结不同场景下关系的保留、重协商、允许分歧三类策略

### 关键结果数字
9个月运行周期内，累计沉淀29个可复用Agent配置、11项通用技能、48个工具组件、136条目标定义、87项规范，支撑27个项目输出的协同生产；验证仅靠共享上下文无法保证语义一致，额外添加上下文最多可提升20%以上推理成本但不一定改善任务效果。

### 核心结论
人机协同系统的设计不应假设全局同步或自主维护，而要支持关系的可审查与针对性重配置，把人类的情境判断作为协同可持续性的核心支撑
