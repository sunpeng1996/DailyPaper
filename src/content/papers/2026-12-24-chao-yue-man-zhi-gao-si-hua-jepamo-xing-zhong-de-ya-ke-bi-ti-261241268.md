---
title: 'Beyond Full Rank: Jacobian Volume Inversion in Gaussianized JEPAs'
title_zh: 超越满秩：高斯化JEPA模型中的雅可比体积反转问题
authors:
- Recep Kerem Çelik
- Can Göloğlu
arxiv_id: '2612.41268'
url: https://arxiv.org/abs/2612.41268
pdf_url: https://arxiv.org/pdf/2612.41268
published: '2026-12-24'
collected: '2026-12-28'
category: Eval
direction: 自监督模型 · OOD检测评估
tags:
- JEPA
- OOD Detection
- Jacobian
- Self-supervised Learning
- Representation Learning
one_liner: 揭示高斯化JEPA基于雅可比体积的OOD打分存在排序反转问题，归因于视图不变性约束并提供理论证明
practical_value: '- 做电商内容/商品的OOD检测（如异常商品识别、垃圾内容过滤）时，不能仅依赖雅可比体积这类零样本打分，必须额外验证排序正确性，不能仅用embedding秩、协方差误差、线性probe精度作为合格指标

  - 训练召回/排序用的自监督embedding时，若需兼顾视图不变性与密度感知能力，优先选择带KL约束的训练目标，避免SIGReg正则压缩高密度样本区域的雅可比，影响下游打分排序效果

  - 采用随机投影近似低维embedding雅可比对数体积做密度估计时，需注意各向异性谱带来的正向偏差，上线前做偏差校准'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
JEPA类联合嵌入模型可将数据映射为标准高斯分布，业内常用雅可比对数体积作为零样本OOD打分（JEPA-SCORE），但该打分的排序正确性此前未得到充分验证。
### 方法关键点
1. 在FashionMNIST、CIFAR-10数据集上测试不同高斯化JEPA、DINO系列模型的OOD打分表现
2. 理论推导排序反转成因是视图不变性约束与高斯拟合目标冲突，证明SIGReg正则会限制高密度样本区域的编码器斜率
3. 证明随机投影近似雅可比体积的方法在各向异性谱下存在正向偏差，核心边界通过Lean 4验证
### 关键结果
即使embedding秩利用率>98%、协方差误差≤0.31、线性probe精度最高达89.3%，OOD AUROC最低可到0.02（随机水平为0.5）；预训练JEPA、DINO系列对patch打乱、语义相近的OOD样本打分高于分布内样本。
