---
title: 'ForeGuard: Task-Grounded Predictive Multimodal Safety for Embodied Agents'
title_zh: ForeGuard：面向具身智能体的任务锚定预测式多模态安全框架
authors:
- Bohao Liao
- Boyu Deng
- Qipeng Song
- Jin Cao
- Jieling Wang
- Jingchao Wang
affiliations:
- Xidian University
- National Key Laboratory of Multi-domain Data Collaborative Processing and Control
arxiv_id: '2612.41074'
url: https://arxiv.org/abs/2612.41074
pdf_url: https://arxiv.org/pdf/2612.41074
published: '2026-12-24'
collected: '2026-12-28'
category: Agent
direction: 具身Agent 多模态安全防护
tags:
- Embodied Agent
- Multimodal Safety
- World Model
- Prompt Injection
- Action Planning
one_liner: 提出任务锚定的具身Agent多模态安全框架，通过世界模型与策略副本推演预判动作风险
practical_value: '- 多模态风险联合检测思路可迁移到电商导购/客服Agent：融合用户指令文本、交互动作、商品/场景视觉特征，同步识别prompt
  injection、任务偏离风险

  - 世界模型+原策略副本交替推演的架构落地侵入性极低：无需修改原有Agent的核心逻辑，仅在动作执行前增加前置风险校验环节即可复用

  - 目标引导的实时校验方法可用于任务对齐监控：比如直播场控Agent、供应链调度Agent执行任务时，实时校验动作是否匹配原始目标，避免异常终止'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
具身Agent执行自然语言指令时易受外部消息篡改干扰，引发任务偏离、碰撞、异常终止等安全问题；现有安全方案忽略多模态特征间的风险关联，基于固定动作序列的预测未考虑Agent对未来观测的动态响应，风险漏判率高。
### 方法关键点
1. 提出ForeGuard任务锚定预测式多模态安全框架，融合文本双视角校验、动作条件空间查询、目标引导视觉匹配三类能力，可覆盖prompt injection、任务冲突、碰撞、异常停止四类风险检测
2. 采用世界模型预测观测+Agent原策略副本生成后续动作的交替推演机制，预判待执行动作的长期后果，输出预警支持Agent动态调整规划
### 关键结果
在UAV-ON数据集上对4类具身Agent测试，可提前识别部分潜在风险；攻击场景下平均碰撞率、异常停止率显著下降，有无攻击场景下平均任务成功率均实现提升
