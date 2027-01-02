---
title: On-the-go Personalization in Low-Vision AR Headsets with AI Agents
title_zh: 面向低视力AR头显的AI Agent动态个性化适配框架
authors:
- Hrishikesh Haritas
- Meghna Rai
affiliations:
- Carnegie Mellon University
- Language Technologies Institute, School of Computer Science, CMU
arxiv_id: '2612.50993'
url: https://arxiv.org/abs/2612.50993
pdf_url: https://arxiv.org/pdf/2612.50993
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: Agent 多模块动态调度与场景适配
tags:
- LLM Agent
- Modular Design
- Dynamic Scheduling
- Edge AI
- Personalization
one_liner: 提出ModuLens框架，用LLM Agent动态调度AR增强模块适配用户场景与设备约束
practical_value: '- 可复用快慢双循环架构：低延迟核心需求走快回路、重计算非实时需求走慢回路，适配边缘端算力约束的Agent系统均可借鉴，如端侧推荐、线下AR广告投放系统

  - 可调用能力标准化为带元数据（参数、延迟、资源要求）的模块，Agent基于场景、资源、用户需求自动调度的设计，可直接迁移到电商多策略推荐、多工具调用Agent系统

  - 小LLM直接生成调度方案效果弱于手写规则的结论，说明边缘端轻量Agent落地可优先采用「规则兜底+LLM调优预设」的混合方案，降低不可控风险'
score: 7
source: arxiv-cs.HC
depth: abstract
---

### 动机
当前低视力AR头显的视觉增强效果需手动调整，无法随环境、算力、电量动态适配，场景化工具需用户手动安装切换，使用门槛高。
### 方法关键点
提出ModuLens框架：1）将所有AR增强功能封装为带参数、延迟、资源要求元数据的可调用模块；2）采用快慢双循环架构，碰撞检测等高实时性需求走快循环，OCR等重计算需求走慢循环；3）LLM Agent基于用户特征、场景、设备算力约束自动调度配置模块，支持语音反馈调整。
### 关键结果
10名低视力用户模拟测试显示：用户专属预设将不可用视图占比从49%降至26%，随场景自动切换预设进一步降至23%；小LLM直接生成的调度方案不可用占比为42%，效果弱于手写规则的36%
