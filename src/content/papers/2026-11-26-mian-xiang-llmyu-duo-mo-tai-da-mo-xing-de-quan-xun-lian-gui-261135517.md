---
title: Universal scaling law
title_zh: 面向LLM与多模态大模型的全训练轨迹通用缩放定律
authors:
- Zhiqi Bu
- Junlin Han
- Zeyuan Allen-Zhu
- Ashok Cutkosky
- Aaron Defazio
- Mike Lewis
- Lin Xiao
affiliations:
- FAIR, Meta Superintelligence Labs
arxiv_id: '2611.35517'
url: https://arxiv.org/abs/2611.35517
pdf_url: https://arxiv.org/pdf/2611.35517
published: '2026-11-26'
collected: '2026-11-30'
category: Training
direction: 大模型训练 · 通用缩放定律
tags:
- scaling-law
- training-dynamics
- LLM
- multi-modal
- convex-optimization
- MoE
one_liner: 结合端点缩放定律、缩放坍缩与凸优化理论，实现大模型任意规模任意训练阶段的全指标预测
practical_value: '- 训练电商/推荐场景垂直LLM（如商品理解、query改写、导购Agent模型）时，可基于该定律从小规模实验外推大规模训练的全周期效果，无需全量训练即可预判是否达标，大幅降低试错算力成本

  - 微调或预训练场景模型时，直接复用1/√T的学习率、权重衰减缩放策略，无需跨规模重复搜索超参，大幅缩短调参周期

  - 训练MoE结构的大规模语义模型（如Semantic ID生成、多模态召回模型）时，可采用TPPactive/TPPbody替代总TPP维持缩放坍缩，更适配MoE的稀疏参数特性

  - 可提前预测不同训练阶段的下游业务指标（如推荐召回准确率、query理解正确率），灵活选择最优checkpoint上线，无需等待训练完成'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
传统缩放定律仅能预测大模型训练终点的交叉熵损失，无法刻画全训练周期的损失、下游指标、参数范数等动态变化，也难以适配MoE、多模态等多样的模型结构，大模型训练算力成本极高，缺乏低成本的性能预测工具降低试错开销。

### 方法关键点
- 核心框架：将端点缩放定律的绝对性能预测与缩放坍缩的相对轨迹规律结合，推导得到通用缩放定律，支持任意训练阶段、任意模型规模的指标预测
- 引入凸优化理论指导超参配置：学习率、权重衰减采用1/√T缩放，保证不同规模训练的优化timescale一致，维持缩放坍缩特性
- 新增训练进度偏移`Toffset`、损失偏移`Loffset`修正缩放坍缩变换，大幅提升轨迹拟合精度
- 给出通用轨迹的闭式参数化形式，与学习率调度形状直接绑定，无需纯经验拟合

### 关键结果
- 在0.43B~7B LLaMA、Qwen3-MoE、14B多模态Transfusion模型上验证，7B模型全训练轨迹损失预测相对误差<0.5%
- 对2.8T参数的超大MoE模型，从130×更小的规模外推训练轨迹，平均相对偏差0.34%，终点损失误差<0.3%
- 覆盖25种预训练数据集、10种模型规模的2750条训练轨迹上验证，下游指标预测平均误差0.31%~1.32%，拟合R²>0.995

### 核心结论
只要固定每参数token数（TPP）、学习率调度形状、超参按1/√T缩放，大模型全训练轨迹会坍缩到统一普适曲线，可从小规模实验低成本外推大规模训练的全周期表现
