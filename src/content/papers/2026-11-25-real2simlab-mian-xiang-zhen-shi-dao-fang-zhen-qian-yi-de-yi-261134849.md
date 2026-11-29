---
title: 'Real2SimLab: A Unified Platform for Real-to-Simulation Transfer'
title_zh: Real2SimLab：面向真实到仿真迁移的统一平台
authors:
- Yongchang Zhang
- Jie Huang
- Yunhe Ni
- Ningyu Zhou
- Guangyu Zhao
- Ruixun Liu
- Rui Huang
- Yidi Wu
- TianZe Zhang
- Zixiang Jiang
affiliations:
- 北京大学通用人工智能国家重点实验室
- Ngoro Robotics
- 北京大学物理学院
- 香港大学
arxiv_id: '2611.34849'
url: https://arxiv.org/abs/2611.34849
pdf_url: https://arxiv.org/pdf/2611.34849
published: '2026-11-25'
collected: '2026-11-29'
category: Agent
direction: Coding Agent评测 · 真实到仿真迁移
tags:
- Coding Agent
- Real-to-Simulation
- Evaluation Platform
- Training Pipeline
- Benchmark
one_liner: 统一真实到仿真迁移评测流程，提供无数据污染的训练数据pipeline，支持47种coding agent评测
practical_value: '- 多场景统一评测架构可复用：针对Agent/LLM4Rec模型在多业务数据集上的评测，沿用「保留各场景原生打分逻辑+统一输入输出接口」的设计，避免N×M适配成本

  - 训练数据去污染方案可借鉴：构造微调/RAG训练数据集时，过滤已出现在测试/benchmark中的样本，复用评测逻辑计算reward，保证训练评估指标对齐

  - 多Agent批量评测的工程框架可参考，快速完成不同基座Agent、LoRA微调版本的横向效果对比'
score: 4
source: arxiv-cs.CV
depth: abstract
---

### 动机
真实到仿真迁移领域各benchmark输入、输出、打分逻辑独立，N种方法在M个benchmark上评测需完成N×M次适配，成本极高；现有训练数据存在与benchmark样本重叠的污染问题，易导致评估结果失真。
### 方法关键点
1. 搭建统一评测平台，保留各benchmark原生打分逻辑，仅需对评测方法做一次输入输出接口适配，即可完成全benchmark批量评测
2. 提供训练数据生成pipeline，前置过滤所有benchmark包含的视频样本避免数据污染，复用评测侧同一套代码计算生成仿真程序的reward，保证训练评估指标对齐
### 关键结果
目前支持47种coding agent、5种非Agent方法在6个benchmark上的一键评测；同步开源包含近300篇真实到仿真领域论文的研究地图Awesome-Real2Sim
