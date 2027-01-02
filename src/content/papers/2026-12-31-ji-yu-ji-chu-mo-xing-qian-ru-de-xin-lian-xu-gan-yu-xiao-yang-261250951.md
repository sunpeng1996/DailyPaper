---
title: Few-Shot Causal Effect Estimation for New Continuous Treatments via Foundation
  Model Embeddings
title_zh: 基于基础模型嵌入的新连续干预小样本因果效应估计
authors:
- Sophie M. Woodward
- James C. Kitch
- Mauricio Tec
- Francesca Dominici
- Claudio Battiloro
affiliations:
- Harvard University
- Amazon AGI
- Brown University
arxiv_id: '2612.50951'
url: https://arxiv.org/abs/2612.50951
pdf_url: https://arxiv.org/pdf/2612.50951
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: 因果推断 · 小样本连续干预效应估计
tags:
- Causal Inference
- Few-Shot Learning
- Foundation Model
- Embedding
- Transfer Learning
one_liner: 提出基于干预属性嵌入加权的迁移框架，实现稀疏观测新连续干预的暴露响应函数小样本估计
practical_value: '- 电商新营销权益（如补贴额度、折扣比例）这类连续干预冷启动时，可复用「大模型嵌入表征干预属性+跨相似任务加权迁移」的思路，解决新干预因果效应难快速评估的痛点

  - 多业务线数据无法互通的隐私约束场景下，可直接复用该轻量框架的跨任务加权逻辑，无需原始数据交互即可迁移历史因果模型的经验

  - 做因果效果评估前，可参考其理论结论，先通过嵌入相似度、历史任务样本量判断跨任务迁移是否能带来收益，提前规避负迁移'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有连续干预的暴露响应函数（ERF）估计仅支持固定干预类型，无法应对新出现、观测稀疏的连续干预小样本评估需求，这类新干预通常存在可利用的文本、结构等多模态属性信息。
### 方法关键点
1. 用预训练基础模型编码各干预的多模态属性得到嵌入，以嵌入相似度衡量不同干预任务的相关性
2. 将每种干预类型视为独立任务，基于干预嵌入相似度给历史任务的因果模型加权，组合得到新干预的ERF估计模型
3. 框架轻量可解释，兼容分布式、隐私受限的部署场景
### 关键结果
理论层面明确了任务相似度、样本量、协变量偏移三者对跨任务迁移收益的影响阈值；在合成及真实数据集验证中，对稀疏新干预的ERF估计效果显著优于传统固定任务因果方法。
