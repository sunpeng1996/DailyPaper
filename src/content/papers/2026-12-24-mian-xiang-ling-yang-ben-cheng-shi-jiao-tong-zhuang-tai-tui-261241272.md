---
title: 'Semantically-guided Dynamic Metric Learning for Zero-Shot Urban Traffic State
  Inference: Leveraging LLM-Augmented Knowledge Graphs'
title_zh: 面向零样本城市交通状态推断的LLM增强KG语义引导动态度量学习
authors:
- Guilong Li
- Qionghua Liao
- Junlin He
- Hanyu Sun
- Zihan Wan
- Wei Ma
arxiv_id: '2612.41272'
url: https://arxiv.org/abs/2612.41272
pdf_url: https://arxiv.org/pdf/2612.41272
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 零样本时序推断 · LLM增强知识图谱
tags:
- Zero-Shot Learning
- Knowledge Graph
- LLM
- Metric Learning
- Time Series Inference
one_liner: 提出融合LLM增强KG的动态度量学习框架，实现无传感器节点的零样本交通状态推断
practical_value: '- 冷启动/零样本推荐场景可借鉴LLM增强KG的思路生成新item/新用户的语义先验embedding，替代纯特征拼接的冷启动方案

  - 度量学习适配时序上下文的设计可复用到时序推荐的相似item召回、用户兴趣迁移建模场景，提升泛化性

  - 训练阶段用LLM注入语义知识、推理阶段切为轻量模型的架构，可大幅降低生成式推荐/LLM4Rec的线上推理成本'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
城市交通全量节点部署传感器成本极高，现有零样本交通状态推断方法仅依赖空间邻近性，泛化性不足，无法适配动态时序关联的交通场景。
### 方法关键点
1. 构建LLM增强的异质KG，将交通节点建模为语义实体，结合KG嵌入技术生成节点语义先验embedding
2. 提出时序感知的动态度量学习模型，在隐空间刻画不同时间上下文下的节点间交通状态相似度，替代传统静态度量匹配
3. 训练阶段注入LLM语义能力，推理阶段无需调用LLM，仅用轻量度量模型完成推断
### 关键结果
在真实交通流、停车数据集上效果超越所有SOTA基线（含纯LLM方案），推理延迟达毫秒级，计算成本远低于推理阶段需调用LLM的方案
