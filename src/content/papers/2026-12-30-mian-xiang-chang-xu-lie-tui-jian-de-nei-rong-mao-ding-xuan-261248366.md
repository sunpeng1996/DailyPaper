---
title: 'CMR: Content-Anchored Selective Memory Retrieval for Long-Sequence Recommendation'
title_zh: 面向长序列推荐的内容锚定选择性记忆检索方法CMR
authors:
- Pinbo Wang
- Zhijie Lai
- Yimei Zhang
- Ruiji Xu
- Linan Zhu
- Zhi Liu
- Guojiang Shen
- Xiangjie Kong
- Xiao Han
affiliations:
- Zhejiang University of Technology
- Zhejiang Key Laboratory of Visual Information Intelligent Processing
arxiv_id: '2612.48366'
url: https://arxiv.org/abs/2612.48366
pdf_url: https://arxiv.org/pdf/2612.48366
published: '2026-12-30'
collected: '2026-12-31'
category: RecSys
direction: 长序列推荐 · 记忆检索优化
tags:
- long-sequence recommendation
- memory retrieval
- cross-catalog transfer
- sequential recommendation
- controlled comparison
one_liner: 提出内容锚定的长序列推荐记忆检索框架，支持跨目录迁移与记忆增益可解释
practical_value: '- 长序列建模可采用「最近R条短窗口注意力+前序B条固定容量记忆库」架构，R控制注意力计算成本，B控制最长回溯长度，平衡效果和推理延时，适配线上大流量场景

  - 电商新品上架、跨品类迁移等目录变更场景，可采用离线预计算的PPMI共现谱嵌入/Item2Vec向量作为冻结检索Key，无需重训检索模块，仅需重构Key即可适配新目录，大幅降低迁移成本

  - 做长序列收益归因时，可设置「无记忆」「全记忆均匀读取」两个对照组，精准拆分读取长历史的基础收益和有效历史筛选的增量收益，避免盲目叠加模型参数

  - 超参初始值参考：记忆库容量B=256、短窗口长度R=10、损失温度0.3、记忆门控初始值0.9在电商图书类数据集上效果最优，可作为调优基准'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
长序列推荐存在两大工业落地痛点：一是全序列自注意力成本随长度指数上升，现有方法无法区分效果提升来自长历史覆盖还是有效样本筛选，收益不可归因；二是基于Item ID的记忆检索依赖固定商品目录，品类更新后检索模块直接失效，重训成本极高，同时长历史中有效样本稀疏，大量计算预算浪费在无关数据上。

### 方法关键点
- 拆分用户交互序列为最近R条短窗口（喂入2层Transformer生成查询向量）+ 前序B条固定容量记忆库，推理成本严格可控
- 设计三类对照读取策略：无记忆、全记忆均匀读取、基于内容Key的选择性读取，可量化拆分读取增益Δinfo和选择增益Δsel
- 采用离线预计算的冻结内容Key（PPMI共现谱嵌入/Item2Vec向量）做检索，仅需更新Key即可适配新目录，检索层参数无需重训
- 用可学习门控融合短窗口意图向量和记忆向量，联合全词表交叉熵损失训练

### 关键结果
在Amazon Books、Yelp18签到两个数据集上，对比SASRec、BERT4Rec、SINE等8个基线，全词表评估下：
- Amazon Books上HR@10达0.0351，较最优基线相对提升208%，HR@5提升793%
- Yelp18签到集上HR@10达0.0190，较最优基线相对提升150%
- 所有64组指标对比均通过Holm校正的显著性检验

### 核心结论
长序列推荐的核心收益并非来自更长的回溯窗口，而是来自对长历史中有效样本的精准筛选，内容锚定的检索Key是跨目录迁移的低成本解决方案
