---
title: Regret-Minimax Clipping under Unknown Gradient Noise
title_zh: 未知梯度噪声下的最小最大后悔裁剪方法
authors:
- Elioth Sanabria
affiliations:
- Lehigh University, Department of Decision and Technology Analytics (DATA)
arxiv_id: '2612.49485'
url: https://arxiv.org/abs/2612.49485
pdf_url: https://arxiv.org/pdf/2612.49485
published: '2026-12-30'
collected: '2027-01-02'
category: Training
direction: 大模型训练 · 一阶优化器设计
tags:
- Optimizer
- Minimax Regret
- Gradient Clipping
- LLM Training
- Preconditioner
one_liner: 基于最小最大后悔理论提出Rhea优化器，小参数LLM训练效果优于Muon和AdamW
practical_value: '- 梯度裁剪环节可替换为论文提出的无尺度配对响应公式$(X+Y)/(|X|+|Y|)$，无需人工调固定裁剪阈值，适配推荐/广告模型分布式训练、在线流训练时梯度噪声不稳定的场景

  - 生成式推荐LLM微调、Agent大模型微调场景可直接替换AdamW为Rhea优化器，相同训练步数下可获得更低损失，收敛效率更高

  - 最小最大后悔的优化思路可迁移到召回/排序模型的实时梯度更新逻辑，解决线上动态流量下梯度噪声尺度未知导致的更新不稳定问题'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有一阶优化器的梯度裁剪依赖人工设定的固定阈值，需预先掌握梯度噪声尺度，实际训练中噪声尺度通常未知，调参成本极高；而signSGD等纯符号梯度方法会丢失梯度幅值信息，更新效率低。
### 方法关键点
1. 推导未知噪声尺度下的regret-minimax裁剪理论，给出1/2次独立同分布观测下的最优后悔界，提出无尺度配对响应规则适配对称噪声场景的梯度更新
2. 基于尺度不变性、单调性约束推导幂律预条件器家族，设计出行级RMS预条件的Muon变种优化器Rhea
### 关键结果
100M参数TinyStories训练任务中，1B tokens时Rhea的损失为1.2030，优于Muon的1.2077和AdamW的1.2450，在500M、1B checkpoint处损失均为三类优化器最低
