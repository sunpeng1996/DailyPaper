---
title: 'OmniPlex-RL: Context Compaction for Native Omni-Modal Agentic Reinforcement
  Learning'
title_zh: OmniPlex-RL：原生全模态智能体强化学习的上下文压缩方法
authors:
- Haoran Luo
- Shangyang Wu
- Ziyue Zhu
- Qika Lin
- Jiapu Wang
- Siqiang Luo
- Luu Anh Tuan
affiliations:
- Nanyang Technological University
- Beijing University of Posts and Telecommunications
- National University of Singapore
- Nanjing University of Science and Technology
- VinUniversity
arxiv_id: '2612.50992'
url: https://arxiv.org/abs/2612.50992
pdf_url: https://arxiv.org/pdf/2612.50992
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 全模态Agent · 上下文压缩与RL优化
tags:
- Omni-modal Agent
- Context Compaction
- Reinforcement Learning
- Hypergraph Memory
- Single-Rollout RL
one_liner: 通过分段上下文+超图内存+单轮RL优化全模态智能体长序列处理，平均F1领先SOTA 4.5
practical_value: '- 上下文分段触发逻辑可复用：当上下文占用达到窗口90%或累计4次工具调用时主动折叠，避免窗口溢出提前终止会话，适合长会话电商导购Agent、长文档商品内容解析场景

  - 全模态超图内存设计可迁移：将多模态观测（商品图文/短视频片段/客服对话）和触发的工具调用绑定为可寻址单元，后续需要时可重新拉取原始数据，解决上下文压缩丢失多模态细节的问题，适合多模态召回、商品素材语义索引场景

  - 单轮RL训练优化技巧可借鉴：取消GRPO的多rollout分组，改用按模态的滑动批次基线计算优势，降低RL训练算力成本3/4，同时避免分组优势全零导致的无学习信号问题，可用于Agent的工具调用策略、导购话术优化的RL训练

  - 成本优化结论可直接复用：即使把上下文窗口放大4倍，带压缩的方案效果依然优于无压缩的大窗口方案，且推理token成本降低60%，业务上优先做上下文压缩而非盲目升级大窗口模型'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有原生全模态Agent可直接处理像素、页面、音视频帧等原始数据，但存在三大痛点：一是多模态观测单次要占用~2K token，上下文窗口往往在调用预算耗尽前就饱和，任务提前终止；二是传统上下文压缩将多模态内容转译为文本，丢失原始感知细节，证据无法溯源；三是上下文折叠后拼接训练存在跨段信用分配问题，常用的GRPO类多rollout RL方案有68.4%的训练步优势全为零，无有效学习信号。

### 方法关键点
- 分段触发机制：当上下文占用达到窗口的90%，或累计完成4次工具调用时，主动关闭当前分段，生成仅记录事实不带判断的证据笔记，避免窗口溢出
- 全模态超图内存：将每个观测的文本笔记、原始媒体、触发的工具调用绑定为可寻址超图单元，后续分段可通过调用地址重新拉取原始媒体，解决压缩丢细节问题
- 单rollout RL优化：每个分段作为独立样本训练，取消多rollout分组，改用按模态的滑动批次基线计算优势，新增无工具调用零奖励的交互门槛，降低训练成本同时解决无信号问题

### 关键实验
在12个覆盖文本、多模态、全模态的基准数据集（含5个训练集外OOD数据集）上测试，所有方法共用Qwen2.5-Omni-3B backbone，OmniPlex-RL平均F1达27.0，领先最强基线4.5个点，折叠场景下领先6.1个点，黄金答案留存率从9.7%提升至29.6%，训练算力成本仅为多rollout GRPO的1/4。

### 核心结论
全模态Agent的上下文优化优先做可溯源的定向压缩，而非盲目扩大上下文窗口，既能提升效果还能大幅降低推理和训练成本。
