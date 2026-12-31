---
title: 'AGAM: Alignment-Gated Momentum For Deep Learning Optimization'
title_zh: AGAM：用于深度学习优化的对齐门控动量机制
authors:
- Omar AlSuwaidi
- Mohamed AlHajri
- Yusra Abdulrahman
affiliations:
- Khalifa University
- American University of Sharjah
arxiv_id: '2612.49043'
url: https://arxiv.org/abs/2612.49043
pdf_url: https://arxiv.org/pdf/2612.49043
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: 深度学习训练 · 动量优化器增强
tags:
- Optimizer
- Momentum
- Training Efficiency
- LLM Fine-tuning
- AdamW
one_liner: 提出无额外超参数的即插即用对齐门控机制，可增强各类主流动量优化器的训练稳定性与效果
practical_value: '- 可直接将AGAM门控逻辑嵌入业务模型训练常用的AdamW、Lion等优化器，仅需2行代码修改无额外超参数，可快速验证训练收益

  - 做推荐场景LLM微调（如用户意图理解、商品文案生成、Agent工具调用微调）时，替换原有优化器可降低batch噪声、loss曲面变化带来的训练不稳定问题

  - 大模型预训练/微调场景下无需调整原有超参数配置即可接入，几乎无额外计算开销，适合快速上线迭代'
score: 7
source: arxiv-cs.LG
depth: abstract
---

### 动机
现有动量优化器默认历史梯度累积方向可指导稳定下降，但实际训练中loss局部几何变化、mini-batch噪声会导致历史动量与当前梯度失配，降低训练效率，且现有改进方案普遍引入额外超参数、部署成本高。
### 方法关键点
1. 设计即插即用的AGAM门控机制，仅需2行代码修改，无额外超参数、计算开销可忽略；
2. 基于张量级的历史动量与当前梯度方向对齐系数，动态衰减历史动量的贡献，保留原有优化器全部状态无需额外存储；
3. 可无缝适配SGDM、AdamW、Lion等所有主流动量优化器，理论上证明AGAM-SGD具备严格下降特性。
### 关键结果
在ResNet图像分类、MAE ViT预训练、LLM微调三类任务上，AGAM增强的优化器均稳定优于原生优化器及其他对齐感知基线方案。
