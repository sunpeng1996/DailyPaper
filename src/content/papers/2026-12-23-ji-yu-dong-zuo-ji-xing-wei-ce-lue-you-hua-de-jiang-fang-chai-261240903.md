---
title: Variance-Reduced Post-Training via Action-Level Behavior Policy Optimization
title_zh: 基于动作级行为策略优化的降方差后训练方法
authors:
- Jingkai Huang
- Berkin Cilingiroglu
- Tommaso Dreossi
- Qinxun Bai
- Zhengyuan Zhou
arxiv_id: '2612.40903'
url: https://arxiv.org/abs/2612.40903
pdf_url: https://arxiv.org/pdf/2612.40903
published: '2026-12-23'
collected: '2026-12-27'
category: Training
direction: 策略梯度训练 · 降方差优化
tags:
- PolicyGradient
- VarianceReduction
- PostTraining
- BehaviorPolicy
- TrainingOptimization
one_liner: 提出动作级行为策略优化AL-BPO框架，通过优化动作采样分布降低策略梯度方差提升样本效率
practical_value: '- 做LLM对齐、推荐系统RLHF后训练时，可引入AL-BPO优化动作采样分布，降低策略梯度方差，减少训练所需的交互样本量

  - 策略梯度类任务的梯度方差分解思路可复用，将不可控的状态项和可控的动作项分离，优先优化动作侧采样策略降方差

  - 小样本训练/低资源调优场景下，AL-BPO的闭式解动作采样优化可直接复用，无需大幅改动现有训练框架即可提升样本效率'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
策略梯度（PG）方法高方差问题严重限制样本效率，现有降方差技术多聚焦固定采样策略下的估计器设计，默认同策略动作采样分布并非方差最优。
### 方法关键点
1. 提出AL-BPO框架，保持状态分布同策略的前提下，将行为策略作为每个状态下的动作级建议分布优化
2. 将单步重要性采样PG估计器的方差拆分为不可约状态项、可控动作项，后者可通过AL-BPO以闭式解最小化
### 关键结果
- 精确critic与采样oracle条件下，只要分数加权critic依赖动作，AL-BPO的非凸SGD界严格优于同策略采样
- 实测样本效率显著提升，已落地用于Qwen3-4B-Instruct的射频天线设计任务后训练
