---
title: 'R^2: Geometric Regressors Are Effective Point Cloud Registration Learners'
title_zh: R²：几何回归器是高效的点云配准学习器
authors:
- Hao Deng
- Xiangtai Yang
- Runzhao Yao
- Hao Hu
- Zhiqiang Tian
- Lin Wang
- Shaoyi Du
affiliations:
- 西安交通大学人机混合增强智能国家重点实验室
- 南开大学人工智能学院
- 西北大学电子信息学院
arxiv_id: '2612.37025'
url: https://arxiv.org/abs/2612.37025
pdf_url: https://arxiv.org/pdf/2612.37025
published: '2026-12-21'
collected: '2026-12-28'
category: Other
direction: 3D点云配准 · 几何回归学习
tags:
- Point Cloud Registration
- Geometric Regressor
- 3D Perception
- Canonical Space
- ICLR 2027
one_liner: 提出将点云配准转化为共享几何回归的R²框架，无需RANSAC实现更优速度精度权衡
practical_value: 主要是学术贡献，业务可借鉴点有限
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有3D点云配准方法依赖显式对应关系或描述子学习，推理需RANSAC后处理速度慢，训练依赖逐点对应标注成本高，部分重叠场景下对齐精度不足。

### 方法关键点
1. 将点云配准重构为单样本共享几何回归任务，为双视角局部观测预测成对条件约束的统一规范空间；
2. 基于紧凑几何锚点为所有采样点（含非重叠区域）分配规范坐标，通过互近邻匹配自动生成对应关系，结合闭式SVD-based Kabsch求解器直接得到刚性变换；
3. 设计跨视角几何耦合损失补充坐标回归损失，仅需成对姿态监督即可训练，无需逐点对应标注。

### 关键结果
在3DMatch、3DLoMatch数据集上配准精度达到主流水平，无RANSAC推理管线实现更优的速度-精度trade-off。
