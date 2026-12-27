---
title: 'SingVL: Strengthening and Unifying Specialist Capabilities in Vision-Language
  Models'
title_zh: SingVL：强化并统一视觉语言模型的专项能力
authors:
- SingVL Team
- Yichen Bai
- Jialun Cai
- Zhihao Chen
- Liangbo He
- Yan Hong
- Lan Li
- Siyuan Li
- Wei Li
- Yan Li
affiliations:
- AI Security Lab, Ant Group
arxiv_id: '2612.33738'
url: https://arxiv.org/abs/2612.33738
pdf_url: https://arxiv.org/pdf/2612.33738
published: '2026-12-19'
collected: '2026-12-27'
category: Multimodal
direction: 多模态大模型 · 专项能力统一训练
tags:
- Vision-Language Model
- SFT
- Knowledge Distillation
- Multimodal LLM
- Inference Optimization
one_liner: 提出四阶段训练的统一多模态模型SingVL，兼顾通用能力与专项能力，支持规则引导的快慢协同评估
practical_value: '- 多专项能力融合可复用四阶段训练框架：先训练各垂直赛道专家模型，再通过专家增强SFT+多教师on-policy蒸馏做能力统一，避免能力冲突，适配电商多模态商品理解、内容审核等多任务场景

  - RI-Mask多规则分支共享内容计算的推理优化方案，可直接迁移至多模态风控、多维度商品属性识别等需并行执行多规则的业务，大幅降低推理延迟

  - 快慢协同评估范式可复用至多模态Agent决策：快速路径做粗筛，慢路径做细粒度证据分析，平衡内容审核、商品质量打分等场景的效率与准确率'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
通用多模态模型普遍存在局部感知、时序推理、扰动文本识别、领域知识应用能力短板，分开优化各专项能力无法保证单模型可同时协同调用多种能力。
### 方法关键点
采用四阶段构建循环：1）专项强化：针对8个专家赛道定向求解，积累监督源；2）专家增强SFT：用示范数据对齐任务行为，缩小专家与学生模型差距；3）多教师on-policy蒸馏（MOPD）：结合任务路由数据与教师分布监督学生生成轨迹，无需合并专家权重即可巩固专项能力且保留通用能力；4）多维度评估归因定位错误，迭代优化。同时提出RI-Mask实现多规则分支共享内容计算，降低多规则推理开销。
### 关键结果
在107个评估配置上测试，SingVL在通用公开、公开安全、内部专项、端到端内容审核四类任务上平均表现均优于基座，其中内部专项任务平均得分提升10.61分。
