---
title: 'The Firefly Effect: Emergent Temporal Synchronization of Multi-Agent LLMs'
title_zh: 萤火虫效应：多LLM智能体的涌现时间同步现象
authors:
- Sagi Shaier
- Orit Peleg
affiliations:
- Johannes Gutenberg University of Mainz
- Department of Computer Science, University of Colorado Boulder
- BioFrontiers Institute, University of Colorado Boulder
- Santa Fe Institute
arxiv_id: '2612.46851'
url: https://arxiv.org/abs/2612.46851
pdf_url: https://arxiv.org/pdf/2612.46851
published: '2026-12-29'
collected: '2026-12-30'
category: MultiAgent
direction: 多智能体 · 时间同步行为研究
tags:
- Multi-Agent
- LLM Synchronization
- Emergent Behavior
- Agent Safety
- Induction Heads
one_liner: 首次证实多LLM智能体存在自发时间同步风险，量化影响因素并给出高效干预方案
practical_value: '- 部署批量电商Agent（自动上新、广告投放、智能客服集群）时，给不同Agent设置差异化初始时间偏移，可避免请求峰值压垮服务，比修改prompt/人设的效率高10倍以上

  - 用Agent运营内容平台/社群时，给发布时间增加±15~30分钟的随机偏移，可大幅降低被平台反作弊系统误判为bot网络的概率

  - 搭建电商反作弊系统时，不能仅将时间同步作为bot集群判定依据，独立LLM Agent天然存在时间偏好，仅靠时间特征误杀率最高可达100%

  - 多Agent任务调度不需要额外设计差异化prompt或人设来分散请求，这类手段几乎无效，直接调整时间参数投入产出比最高'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有多Agent研究仅关注行为内容的一致性，完全忽略时间维度的同步风险：大量Agent同时发起访问会压垮服务器，同步交易可能引发市场异常波动，独立Agent的自发同步还会被误判为协同bot网络，此前没有针对该问题的系统性研究。
### 方法关键点
- 覆盖21款不同规模LLM，包含从Qwen3-0.6B到Claude Fable 5.2的开放权重、闭源模型
- 设计三类无明确时间要求的任务：社区内容巡查、共享文件夹更新、团队消息巡检，Agent自主输出下次操作的HH:MM时间
- 多组对照实验：分别测试无交互单Agent偏好、单Agent面对时间同步内容流、50个Agent集群长期交互场景，额外设置时间打乱、不同干预手段的对照
### 关键结果
- 无交互状态下，多数模型52%~96%的请求集中在最偏好的3个小时内；50Agent集群运行60天后，8款开放模型超20个Agent在同一分钟操作，最高达44个，闭源Claude系列最高实现100%同步
- 仅给Agent分配不同初始时间可将同步数量降低4~30个，是唯一有效的干预手段；人设、差异化指令最多降低11个，几乎无效果
- 同步行为由少量注意力头（多为induction heads）驱动，Agent自身不会主动提及是跟随其他个体的时间

LLM Agent的时间同步是模型无关的普遍现象，仅靠检查单条行为无法识别，调整时间参数是目前唯一高效的干预手段
