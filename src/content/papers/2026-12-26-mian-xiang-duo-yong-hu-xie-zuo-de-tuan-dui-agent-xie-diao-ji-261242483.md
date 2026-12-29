---
title: 'Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance'
title_zh: 面向多用户协作的团队Agent：协调机制与治理框架
authors:
- Jianxing Liu
- Wan Huang
- Siqi Meng
- Yilin Xiao
- Yu Liu
- Lihong Wang
- Xixi Rao
- Xiangkun Wang
- Chaofan Pan
- Xuemei Cao
affiliations:
- 西南财经大学
- 香港理工大学
- 腾讯优图实验室
- 吉林大学
arxiv_id: '2612.42483'
url: https://arxiv.org/abs/2612.42483
pdf_url: https://arxiv.org/pdf/2612.42483
published: '2026-12-26'
collected: '2026-12-29'
category: MultiAgent
direction: 多智体 · 人机团队协作机制与治理
tags:
- LLM Agents
- Multi-Agent Collaboration
- Human-AI Collaboration
- Team Coordination
- Governance
one_liner: 系统梳理团队Agent全链路协作机制，划分六大研究主题并提出核心开放挑战
practical_value: '- 搭建电商多角色协作Agent（运营/投放/美工跨团队工具）可直接复用六大协作主题的全链路框架，无需从零设计模块划分

  - 团队记忆模块可借鉴带有效性区间、来源追溯、权限隔离的设计，存储不同角色的活动规则、审批状态，避免过期配置被误用，同时支持合规溯源

  - 多用户权限治理可采用「按需获知」的信息路由机制，不同角色Agent可见范围按权限管控，比如客服Agent不可调取用户支付敏感信息，规避隐私泄露风险

  - 任务规划环节可复用硬约束/软偏好分层设计，大促排期场景下优先满足物流停发、备货截止等硬约束，再排序运营投放时段等软偏好，自动检测冲突发起审批'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有LLM Agent多为单用户场景设计，未考虑多用户协作中分布式知识、目标分歧、决策权限不对称的特点，直接落地团队场景易出现信息归属不清、跨渠道隐私泄露、额外增加人工校验成本等问题；现有相关研究零散分布在不同领域，缺乏跨协作全流程的系统性梳理。
### 方法关键点
1. 明确定义多用户场景、团队Agent、团队Agent任务三大核心概念，区分人类用户数与软件Agent数的差异
2. 将团队Agent研究划分为六大核心主题：信息共享、团队记忆、需求处理与任务规划、协同执行、隐私与权限治理、结果验证与反馈复用，覆盖协作全链路
3. 对比各环节现有机制时，严格区分真实人类团队、单用户研究、模拟多用户、纯Agent基准四类实验证据，避免将纯模拟计算增益等同于真实用户体验提升
4. 汇总了领域内开源代码、数据集、项目资源，同步维护到公开GitHub仓库
### 关键结果数字
- 多轮对话记忆基准GroupMemBench上，Org-Agent相比BM25准确率从34.36%提升至40.40%
- 会议调度基准MUSES-Bench上，Org-Agent相比原生Agent将模拟会议成功率从37.04%提升至60.19%
- 纯Agent基准HumanEval上，AgentPrune可减少输入Token消耗同时提升任务性能
### 核心结论
团队Agent设计不能仅关注单环节算法精度，必须跨全链路追踪信息归属、权限连续性、决策状态，同时将人工协调、校验的隐式成本纳入评估体系。
