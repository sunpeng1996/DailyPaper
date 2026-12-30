---
title: Investigating Memorization of Training Data in Large Language Models for Personalized
  Federated Learning
title_zh: 个性化联邦学习场景下大语言模型训练数据记忆效应研究
authors:
- Tinnakit Udsa
- Natnasa Lertmahakul
- Can Udomcharoenchaikit
- N. Asokan
- Sarana Nutanong
- Norrathep Rattanavipanon
affiliations:
- Vidyasirimedhi Institute of Science and Technology
- University of Waterloo
- KTH Royal Institute of Technology
- Prince of Songkla University, Phuket Campus
- Independent Researcher
arxiv_id: '2612.46765'
url: https://arxiv.org/abs/2612.46765
pdf_url: https://arxiv.org/pdf/2612.46765
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: 个性化联邦学习 · LLM记忆风险研究
tags:
- LLM
- Personalized Federated Learning
- Data Memorization
- Privacy Risk
- Federated Learning
one_liner: 提出个性化联邦学习场景下LLM训练数据记忆量化框架，系统揭示该场景记忆风险规律与核心影响因素
practical_value: '- 采用pFL训练端侧个性化推荐/用户Agent时，需针对同客户端来源的prompt与生成内容做敏感信息过滤，避免用户本地训练数据被LLM记忆泄漏

  - 评估pFL场景LLM隐私风险时，可复用文中的量化框架，从训练动态、推理设置、数据相似度三个维度快速度量记忆风险

  - 跨商家/用户联邦训练推荐模型时，可通过强化不同客户端数据分布隔离的策略，降低跨端记忆泄漏的整体风险'
score: 7
source: arxiv-cs.CL
depth: abstract
---

### 动机
现有联邦学习（FL）场景下LLM训练数据记忆效应已有相关研究，但个性化联邦学习（pFL）因存在多客户端独立个性化模型，原有FL记忆度量方法无法直接复用，pFL场景隐私风险边界尚不明确。
### 方法关键点
提出覆盖pFL全链路的记忆量化框架，兼容多客户端个性化模型、训练数据两大核心维度，跨多NLP任务、数据集、模型架构、pFL算法开展大规模对照实验。
### 关键结果
- 当诱导prompt与评估文本同属一个客户端时，记忆效应稳定高于跨客户端配对场景，且与评估所用个性化模型的来源无关，验证pFL场景依然存在稳定记忆泄漏风险
- 识别出训练动态、推理设置、数据相似度为影响记忆水平的三大核心因素
