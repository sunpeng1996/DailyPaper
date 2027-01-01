---
title: 'Learning What to Improve: Group-Level Gap Detection for Self-Evolving Agents'
title_zh: 面向自进化Agent的群体级需求缺口检测框架
authors:
- Florin Cuconasu
- Kwei-Herng Lai
- Mohammad Alqudah
affiliations:
- Sapienza University of Rome
- Microsoft
arxiv_id: '2612.50973'
url: https://arxiv.org/abs/2612.50973
pdf_url: https://arxiv.org/pdf/2612.50973
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 自进化Agent · 多用户需求检测
tags:
- Self-Evolving-Agent
- Gap-Detection
- Multi-User
- LLM-Agent
- Iterative-Optimization
one_liner: 提出无需预定义奖励的群体级缺口检测框架，通过迭代可读定义提升检测召回率
practical_value: '- 电商客服/社群运营Agent可直接复用这套框架，从多用户对话中自动挖掘待优化功能点，无需依赖用户主动投诉或人工标注反馈

  - 采用自然语言可读gap定义而非隐式模型权重的设计，可直接对接人工审核流程，避免Agent迭代方向不可控，适配合规要求高的业务场景

  - 无标注生产场景的无门限迭代策略可复用在推荐系统隐性需求挖掘中，从用户行为序列自动迭代需求识别规则，无需每次重标训练集'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有自进化Agent依赖预定义奖励、测试或评估器确定优化方向，但在服务多用户群体的场景下，需求缺口的证据分散在多个用户的多轮对话中，没有单一投诉或错误反馈能直接暴露完整问题，现有单轮评估方法无法捕捉跨用户跨对话的隐性缺口，导致Agent不知道该优化什么。

### 方法关键点
- 用自然语言编写的可读gap定义替代静态规则或模型权重，包含决策规则、判定维度、正负样本，支持人工审核与追溯
- 核心组件：洞察提取器从对话和弱反馈中挖掘当前定义的盲区，优化器结合历史修改记忆生成候选新定义，更新策略决定是否采纳（有标注场景用验证集非回归门限，无标注场景直接采纳）
- 持久化缺口内存跨对话积累证据，识别跨多轮、多用户的重复问题

### 关键实验
数据集：103条合成多轮对话（含187个标注缺口）+ 微软内部183条真实生产对话（含17个人工标注缺口），对比baseline为初始静态定义、GEPA prompt优化方法。核心结果：合成数据集上相比静态定义平均召回提升14.8%，无标注生产场景下平均召回提升38.2%，所有模型F1均正向提升。

### 核心结论
自进化Agent的核心瓶颈首先是「知道该优化什么」，而非「怎么优化」，从群体活动中自动迭代优化目标比优化方法本身更能带来性能提升。
