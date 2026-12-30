---
title: Scaling General Architectures and Optimizers with Automatic Parameterization
title_zh: 基于自动参数化的通用架构与优化器超参数缩放方法
authors:
- Shikai Qiu
- Martin Marek
- Zixi Chen
- Andres Potapczynski
- Andrew Gordon Wilson
affiliations:
- New York University
- Perplexity AI
arxiv_id: '2612.46437'
url: https://arxiv.org/abs/2612.46437
pdf_url: https://arxiv.org/pdf/2612.46437
published: '2026-12-29'
collected: '2026-12-30'
category: Training
direction: 大模型训练 · 超参数自动缩放
tags:
- Hyperparameter Tuning
- Scaling Law
- Model Training
- AutoP
- Optimizer
one_liner: 提出AutoP框架，自动推导任意神经网络架构与优化器的超参数缩放规则，无需人工推导
practical_value: '- 训练业务定制大模型（如商品语义表征、生成式推荐模型）时，可直接用AutoP推导宽度、深度、batch size对应的学习率、初始化超参数缩放规则，大幅降低调参成本

  - 迁移Lion等新优化器到业务模型训练时，无需手动推导适配规则，用AutoP直接生成跨模型大小的超参数迁移规则，缩短新优化器落地周期

  - 对开源Transformer架构做二次开发适配电商/广告场景时，可直接调用AutoP获取缩放规则，保障大模型训练稳定性'
score: 7
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有超参数缩放规则均针对特定架构、优化器、缩放维度单独人工推导，易出错，无通用方案适配不断新增的模型架构与优化器。
### 方法关键点
基于「训练程序随规模缩放后仍保持等价」的核心原则，以最大平衡性为约束（非线性层输入的初始权重、更新量、常量项均不可被忽略），将超参数缩放规则转化为指数不等式自动求解，实现AutoP通用框架。
### 关键结果
- 可复现μP、深度缩放、batch size缩放等已有规则，同时支持无公认缩放规则的场景（如Lion的学习率与batch size线性正相关）
- 无修改适配HuggingFace Transformers库全部35种Flax模型族，12种实测模型的最优学习率可跨宽度完美迁移
- 支持17种优化器的最优学习率跨配置迁移
