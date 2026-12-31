---
title: Self-evolving AI agents acquire and transfer experimental know-how
title_zh: 自进化AI智能体可获取并迁移实验实践知识
authors:
- Kailu Zhou
- Abdur-Raheem Al-Hallak
- Logan Sundaram
- Ruhi Yusuf
- Jianyao Gu
- James Hu
- Shawn Chen
- Yulong Dong
- Zheshen Zhang
affiliations:
- University of Michigan, Ann Arbor
arxiv_id: '2612.48797'
url: https://arxiv.org/abs/2612.48797
pdf_url: https://arxiv.org/pdf/2612.48797
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 智能体自进化 · 跨任务知识迁移
tags:
- Self-evolving Agent
- Multi-Agent System
- Shared Memory
- Knowledge Transfer
- LLM Agent
one_liner: 提出eSPIRIT多智能体框架，通过分层共享记忆实现实验实操知识的跨任务跨设备迁移
practical_value: '- 可复用分层记忆架构：把实操知识拆为工作流、工具协同、经验、数据四层，无需微调LLM即可实现智能体能力迭代，可直接迁移到电商运营Agent、推荐AB实验Agent，沉淀大促调参、流量分配等隐性经验，避免重复踩坑

  - 跨任务知识迁移范式：旧任务沉淀的操作逻辑（而非仅任务数据）可迁移到同域新任务，例如从成熟品类选品流程沉淀的记忆迁移到新品类，可降低冷启动时间50%以上

  - 三角色多Agent分工框架：理论设计/落地执行/复盘监督的角色拆分，比单Agent执行复杂任务的准确率和效率更高，可复用到搜索推荐的全链路实验自动化场景，减少人工介入成本'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
实验领域的实操经验（know-how）多为隐性知识，仅能随人传递，积累慢、复用难；现有AI智能体仅能保留单会话经验，无法将自主探索得到的实操知识跨智能体、跨任务迁移，导致大量重复劳动。

### 方法关键点
- 三层多智能体架构：Theorist Agent负责仿真方案设计，Experimentalist Agent负责真实环境执行，Supervisor Agent负责任务协调、经验蒸馏
- 分层共享记忆设计：记忆分为工作流、工具协同规则、经验教训、实测数据四层，自进化全程无需微调底层LLM，仅更新记忆即可实现能力提升
- 可解释记忆蒸馏逻辑：每次任务结束后自动从会话记录提炼可复用记忆条目，明确生效条件，支持人工审核修正

### 关键实验
在两个物理实验平台验证，对比无记忆基准组：
1. 量子光接收机任务：继承6QAM任务记忆的智能体做8QAM设计，达相同错误率的时间缩短50%以上；最终设计的8QAM接收机错误率比传统最优设计低29%，首次突破标准量子极限
2. 光子芯片孤子生成任务：仅靠1次人类演示沉淀的记忆，智能体100%在6分钟内生成孤子，无记忆组30分钟内成功率为0；记忆迁移到差异芯片后，仅补充少量跑数即可在33分钟内生成孤子

### 核心结论
智能体的能力迭代不一定需要微调模型，将实操经验以可解释的分层记忆形式沉淀、复用、迁移，即可实现跨场景的效率跃升。
