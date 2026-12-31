---
title: Bayesian Optimization for Full Scaling Analysis of Foundation Models
title_zh: 面向基础模型全缩放分析的贝叶斯优化方法
authors:
- Nastaran Alipour
- Donat Sinani
- Johannes Hog
- Steven Adriaensen
- Jenia Jitsev
- Frank Hutter
- Danny Stoll
affiliations:
- University of Freiburg
- Zuse School ELIZA
- Jülich Supercomputing Centre
- LAION
- Prior Labs
arxiv_id: '2612.47552'
url: https://arxiv.org/abs/2612.47552
pdf_url: https://arxiv.org/pdf/2612.47552
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: 大模型训练 · 缩放分析与超参外推
tags:
- Bayesian-Optimization
- Scaling-Law
- Hyperparameter-Optimization
- Foundation-Model
- Gaussian-Process
one_liner: 提出ScAn-BO贝叶斯优化算法，可从小规模训练外推20倍算力下基础模型的最优全配置
practical_value: '- 训练垂直域LLM/推荐大模型时，可复用ScAn-BO的思路，用小算力实验外推20倍算力下的最优模型结构+超参组合，大幅降低大模型预训练调参成本

  - 超参优化场景可借鉴其联合建模尺度参数与超参的GP设计，引入缩放定律作为先验，解决外推场景下远离观测分布的预测偏差问题

  - 多预算调参场景可复用其对数成本加权的信息增益采集函数，优先选择单位成本下信息增益最高的实验，最大化有限算力的调参收益'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
大模型全算力规模下直接调参成本过高，现有缩放定律仅覆盖损失预测、算力在模型与数据间的分配，无法覆盖全部结构参数与训练超参的最优配置外推，现有全配置外推算法性能甚至不如随机搜索，需更可靠的全缩放分析方法。

### 方法关键点
- 联合建模尺度参数（模型宽度、深度、训练数据量等）与训练超参数（学习率、权重衰减等），高斯过程先验均值内置缩放定律，核函数学习最优配置随算力的漂移规律
- 采集函数基于目标算力下最优配置的信息增益做对数成本加权，优先选择对目标配置最有价值的小规模实验
- 同一GP模型同时用于实验选择和目标算力下的最优配置外推，无需单独做每个参数的幂律拟合

### 关键实验
在LLM、VLM、新增的TFM（表格基础模型）三个基准上测试，外推至最大观测实验20倍算力的目标规模，对比CARBS、随机搜索+幂律拟合两个基线，所有搜索预算下平均排名第一；LLM场景下0.5倍目标算力的搜索预算时相对后悔比最优基线低5.9倍；VLM场景下仅用0.25倍目标算力的搜索预算即可实现比基线2倍预算下低50%的相对后悔。

### 核心结论
基础模型缩放时的结构与超参无需提前用启发式方法固定，可通过贝叶斯优化从小规模实验联合推断得到，大幅降低大模型训练的试错成本
