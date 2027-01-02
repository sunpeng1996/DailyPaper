---
title: In Search of Lost Consistency in Dataset Distillation
title_zh: 数据集蒸馏中缺失的一致性问题研究
authors:
- Dingcheng Duan
- Haoyang Liu
- Weichen Zhou
- Kaijie Zhu
- Yilin Xia
- Nuno Vasconcelos
- Yijiang Li
affiliations:
- UC San Diego
- University of Illinois Urbana-Champaign
- University of Toyama
- University of California, Santa Barbara
arxiv_id: '2612.43762'
url: https://arxiv.org/abs/2612.43762
pdf_url: https://arxiv.org/pdf/2612.43762
published: '2026-12-23'
collected: '2027-01-02'
category: Training
direction: 数据集蒸馏 · 一致性评估与超参搜索优化
tags:
- Dataset Distillation
- Hyperparameter Optimization
- Neural Architecture Search
- Consistency Evaluation
- Data Efficiency
one_liner: 提出数据集蒸馏一致性评估基准与两阶段搜索策略，搜索阶段成本减半
practical_value: '- 做LLM/推荐模型小样本微调的数据集蒸馏时，不能仅关注下游准确率，需新增排序一致性指标，验证蒸馏数据筛选超参的效果与全量数据的对齐度

  - 超参搜索/模型结构搜索场景可采用两阶段策略：先用蒸馏小数据集做第一阶段粗筛，再用全量数据精筛，可降低约50%的搜索阶段计算成本

  - 对比不同数据集蒸馏方法时，需统一训练配置，同时评估准确率与一致性两个指标，避免评估结果失真'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有数据集蒸馏（DD）方法仅以准确率为核心评估指标，无法保证蒸馏数据在超参/结构搜索场景下的排序结果与全量数据集一致，实用落地性存疑。
### 方法关键点
1. 构建覆盖13种DD方法、5个数据集（含ImageNet-1K）、多类超参与卷积架构的测试基准DataDistillBed
2. 提出将蒸馏数据与全量数据的超参/架构排序一致性作为核心评估维度
3. 设计两阶段搜索策略：先以小蒸馏数据集粗筛候选，再用全量数据精筛
4. 提出统一训练配置的DD评估协议，要求同时上报准确率与一致性指标
### 关键结果
1. 每类50张图像时，蒸馏数据超参排序与全量的中位Spearman相关系数达0.83，架构排序相关系数仅0.52
2. 两阶段搜索策略可在搜索阶段实现成本减半，效果完全对齐全量数据基线
