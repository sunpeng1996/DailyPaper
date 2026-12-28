---
title: 'FineCtrl-TTS: Fine-Grained Evaluation and Control for Customer-Service Speech
  Synthesis'
title_zh: FineCtrl-TTS：面向客服场景语音合成的细粒度评估与控制框架
authors:
- Yueyi Chen
- Xitong Chen
- Yichen Xu
- Kai Chang
- Yizhou Peng
- Changsong Liu
- Eng Siong Chng
- Chenyang Lyu
- Yuejiao Wang
affiliations:
- Alibaba Group
- Renmin University of China
- Tsinghua University
- Nanyang Technological University
arxiv_id: '2612.36760'
url: https://arxiv.org/abs/2612.36760
pdf_url: https://arxiv.org/pdf/2612.36760
published: '2026-12-22'
collected: '2026-12-28'
category: Other
direction: 多模态交互 · 客服TTS细粒度控制与评估
tags:
- TTS
- customer service
- controllable synthesis
- speech evaluation
- dataset construction
one_liner: 提出模型无关的客服TTS细粒度控制框架，配套构建专用数据集与可审计多维度评估协议
practical_value: '- 电商客服Agent语音交互场景可复用该框架的细粒度控制逻辑，通过全局指令+token级非语言标签实现客服语气、停顿、语速的精准调控，提升用户沟通体验

  - 垂直场景生成类任务评估可参考ContextualHL协议设计思路，拆分核心业务维度做专项评估，避免通用指标无法感知业务关键差异的问题

  - 小样本微调场景可参考该工作的结构化训练对构建方法，用千级规模标注数据即可大幅提升垂直场景生成效果，降低标注成本'
score: 6
source: arxiv-cs.MM
depth: abstract
---

### 动机
客服场景TTS除自然度、说话人一致性外，还需要符合角色的风格、可控非语言事件、真实对话感，但传统感知质量、说话人相似度指标无法覆盖这些业务核心需求。
### 方法关键点
1. 提出模型无关的FineCtrl-TTS框架，融合utterance级风格、语速指令与token对齐的非语言标签，实现细粒度语音控制；
2. 构建FineCustomer专用数据集，包含3135条结构化训练对、1000条留出评估样本；
3. 提出ContextualHL可审计评估协议，分别评估风格贴合度、非语言事件实现度、对话交付效果三个核心维度。
### 关键结果
在CosyVoice3上微调后，ContextualHL平均得分在FineCustomer-RealWorld数据集从0.54提升至0.78，在FineCustomer-SeedBench从0.43提升至0.74，传统评估指标无明显变化，消融实验与人工评估验证了细粒度控制设计的有效性。
