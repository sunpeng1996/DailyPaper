---
title: 'InterReason: Sharing and Shaping Situated Reasoning with AR Agents'
title_zh: InterReason：面向AR Agent的情境推理共享与交互调控框架
authors:
- Chenfei Zhu
- Bingyi Liu
- Xiyun Hu
- Yuzhao Chen
- Xinyi Wang
- Karthik Ramani
affiliations:
- School of Mechanical Engineering, Purdue University
- Department of Computer Science, Purdue University
- Elmore Family School of Electrical and Computer Engineering, Purdue University
- Edwardson School of Industrial Engineering, Purdue University
arxiv_id: '2612.49956'
url: https://arxiv.org/abs/2612.49956
pdf_url: https://arxiv.org/pdf/2612.49956
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: AR Agent 情境推理交互设计
tags:
- AR-Agent
- Situated-Reasoning
- Human-Agent-Interaction
- Interactive-Reasoning
- Wearable-AI
one_liner: 提出AR Agent交互推理框架InterReason，支持用户查看、干预Agent物理任务的情境推理过程
practical_value: '- 可复用「共享推理基底+混合主动协调」框架设计思路，优化导购Agent、线下AR试穿/选品Agent的交互逻辑，支持用户直接干预推荐推理过程，提升可控性

  - 推理过程结构化（任务考量→观测→解释）的可视化方案可迁移到生成式推荐系统可解释性优化，向用户暴露推荐逻辑推导链路，降低信任成本

  - 多模态（语音+手势+物理动作）输入对接推理模块的设计方法，可用于线下AR购物场景的用户意图快速识别，无需精准Query即可调整推荐结果'
score: 6
source: arxiv-cs.HC
depth: abstract
---

### 动机
现有可穿戴AI Agent的推理过程对用户完全不透明，用户仅能接收最终输出，无法查看、干预正在进行的推理流程，在推理依赖动态环境变化的物理任务中灵活性、可控性不足。

### 方法关键点
将任务推理拆解为任务考量、观测、解释三类结构化可共享元素，通过三大设计实现交互：1）构建共享推理基底，推理过程与对应物理对象/区域绑定展示，保留全链路历史可查；2）支持多模态推理参与，用户可直接修改推理元素、通过语音/手势指向物理对象、通过物理动作提供新证据；3）混合主动协调机制，同时支持用户主动干预、Agent按需发起输入请求。基于AR技术实现原型系统。

### 关键结果
16名参与者的混合方法评估显示，InterReason可有效帮助用户理解、调控Agent行为，不同任务场景下用户参与推理的形式存在显著差异，感知价值随用户需求动态变化。
