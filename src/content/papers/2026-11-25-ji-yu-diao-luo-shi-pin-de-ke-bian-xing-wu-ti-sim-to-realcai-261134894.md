---
title: 'What a Drop Reveals: Sim-to-Real Material Estimation for Deformable Objects
  from Video'
title_zh: 基于掉落视频的可变形物体Sim-to-Real材料参数估计
authors:
- Ziyue Peng
- Yanxi Hu
- Junyoung Kim
- Andrew Chen
- Jin Yang
- Chandrajit L. Bajaj
- Etienne Vouga
- William T. Freeman
- Qixing Huang
- Brandon Y. Feng
affiliations:
- University of Texas at Austin
- Massachusetts Institute of Technology
arxiv_id: '2611.34894'
url: https://arxiv.org/abs/2611.34894
pdf_url: https://arxiv.org/pdf/2611.34894
published: '2026-11-25'
collected: '2026-11-29'
category: Other
direction: Sim2Real迁移 · 可变形物体材料估计
tags:
- Sim2Real
- Material Estimation
- Optical Flow
- 3D Perception
- Deformable Object
one_liner: 仅用仿真数据训练，基于2D光流轨迹实现真实场景可变形物体材料参数估计
practical_value: '- Sim2Real场景下优先选择跨域感知一致性更高的特征，而非仅仿真侧效果最优的特征，可大幅提升迁移效果

  - 可引入仿真域带完美标注的教师模型引导学生模型训练，降低真实域标注成本的同时保障跨域性能

  - 跨域算法不能仅依赖仿真侧指标做选型，必须补充小批量真实域测试避免特征效果排序完全错位'
score: 4
source: arxiv-cs.LG
depth: abstract
---

### 动机
真实场景可变形物体材料参数标注成本极高，无法直接标注训练模型；仅用仿真数据训练的模型跨域迁移效果差，且仿真侧的特征效果排序与真实域完全错位，无法指导选型。
### 方法关键点
1. 放弃仿真侧效果最优但跨域噪声大的3D升维轨迹特征，选择跨域一致性更高的2D光流短轨迹作为输入
2. 用仿真域可获取完美3D形变信息的教师模型，引导学生模型学习从2D轨迹到3D形变的隐式映射，全程仅用仿真数据训练
### 关键结果
在自建的16类日常物体、共80次掉落实验的真实数据集上，预测结果比所有基线更接近参考材料值；推理速度仅12s/视频，比逐场景优化方法快245倍，后者仅精度略优但单样本需49分钟
