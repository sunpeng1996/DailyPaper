---
title: Whose Line Is It Anyway? LLM-Mediated Interaction Design in Dramamancer
title_zh: Dramamancer平台中LLM介导的开放式人机交互设计策略研究
authors:
- Shm Garanganao Almeda
- Tiffany Wang
- Nicholas Jennings
- Hongwei Zhou
- Yuqian Sun
- Melissa Roemmele
- Isabel Li
- John Joon Young Chung
- Yi Wang
- Max Kreminski
affiliations:
- University of California, Berkeley
- MIT
- Stanford University
- Midjourney
- Cornell Tech
arxiv_id: '2612.50896'
url: https://arxiv.org/abs/2612.50896
pdf_url: https://arxiv.org/pdf/2612.50896
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: LLM Agent 开放式交互管控设计
tags:
- LLM Agent
- Interaction Design
- Open-ended Interaction
- Uncertainty Management
- Human-Agent Interaction
one_liner: 基于Dramamancer 8个月部署数据，总结LLM介导开放式交互的不确定性管控设计策略
practical_value: '- 电商导购/客服Agent场景可复用「确定性规则兜底+LLM灵活响应」分层策略：核心业务链路（下单、退单、合规应答）用硬编码触发规则约束边界，非核心交互（寒暄、商品科普）放开给LLM生成，平衡可控性与用户体验

  - 设计Agent交互逻辑时可动态调整管控抽象层级：只对核心交互节点做强约束，非关键环节允许LLM灵活输出，降低交互设计的全场景覆盖成本

  - 可建立运营/设计人员的实践社区，沉淀不同场景下的LLM不确定性应对策略，快速迭代Agent交互规则，避免纯靠预设prompt覆盖所有边界的问题'
score: 7
source: arxiv-cs.AI
depth: abstract
---

### 动机
开放式人机交互中LLM Agent的响应轨迹自由度极高，交互设计师难以预先覆盖所有边界场景，缺乏成熟的不确定性管控设计框架
### 方法关键点
以LLM驱动的交互式叙事平台Dramamancer为研究对象，分析8个月公开部署全量数据、2个月7名创作者（含3名开发团队成员）的一手实践记录，提炼可复用的交互设计策略
### 关键结果数字
总结出两类核心LLM交互管控方案：一是用确定性触发规则、硬编码工具规避LLM生成不确定性，二是动态调整管控的风格、范围、抽象层级，仅对核心交互节点做约束，非核心环节放开灵活性，可直接迁移到跨领域LLM介导的交互系统设计中
