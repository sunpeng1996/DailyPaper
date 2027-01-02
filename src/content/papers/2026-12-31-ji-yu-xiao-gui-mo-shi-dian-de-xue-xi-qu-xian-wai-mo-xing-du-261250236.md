---
title: How Much Is Left to Learn? Predicting Model Accuracy Beyond the Learning Curve
title_zh: 基于小规模试点的学习曲线外模型精度预测方法
authors:
- Zhiyan Wang
- Xinyi Xu
affiliations:
- Independent Researcher
arxiv_id: '2612.50236'
url: https://arxiv.org/abs/2612.50236
pdf_url: https://arxiv.org/pdf/2612.50236
published: '2026-12-31'
collected: '2027-01-02'
category: Training
direction: 模型训练效果预估 · 学习曲线外推
tags:
- Learning Curve
- Model Performance Prediction
- Ridge Regression
- Nonlinear Learner
- Pilot Evaluation
one_liner: 基于小规模标注试点生成等难度孪生样本，外推模型精度较基线误差降50%
practical_value: '- 电商新场景冷启动时，可先用小批量试点数据跑基线，用该方法外推数据扩容后的精度增益，判断是否值得投入成本采集更多历史/用户数据

  - 搜推广多模型选型阶段，可基于等难度孪生样本预评估不同模型在目标数据量下的效果，选型准确率较传统方法高8pct，大幅降低选型试错成本

  - 模型迭代阶段可先通过该方法估算当前模型的精度天花板，提前终止无收益的训练数据扩容项目，节省数据采购与GPU计算成本'
score: 6
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有学习曲线拟合方法仅依赖数据量单一维度，无法区分同周期数据冲击，外推阶段误差极高，无法快速判断新增数据、更换模型的精度增益，在搜推广等需快速验证新场景的领域会产生极高的试错成本。

### 方法关键点
1. 针对线性模型推导岭回归平方偏差的稳定外推指数，基于三类条件二阶矩直接估计预测风险；
2. 针对非线性模型，基于试点数据二阶矩生成等难度孪生样本，直接在目标数据量下训练评估，避免外推误差。

### 关键结果数字
在27个数据集回溯测试中，该方法预测岭回归、GBDT、NN的滚动测试R²误差仅为7种基线的1/2；最优模型选型准确率达75%，较最强基线高8pct，效果兼容Transformer及多种试点数据量。
