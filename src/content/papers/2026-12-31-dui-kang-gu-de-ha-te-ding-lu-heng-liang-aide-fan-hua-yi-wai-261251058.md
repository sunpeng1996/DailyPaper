---
title: 'Fighting Goodhart''s Law: Measuring Generalization Surprise in AI'
title_zh: 对抗古德哈特定律：衡量AI的泛化意外
authors:
- Lexin Zhou
- Michel Liao
- Ruiyu Wang
- Kaiqu Liang
- Boyi Wei
- Zeyu Shen
- Wenhao Chai
- James Zhang
- Luxi He
- Hayoung Jung
affiliations:
- Princeton University
- University of Toronto
- Stanford University
- Imperial College
arxiv_id: '2612.51058'
url: https://arxiv.org/abs/2612.51058
pdf_url: https://arxiv.org/pdf/2612.51058
published: '2026-12-31'
collected: '2027-01-02'
category: Eval
direction: AI评估 · 泛化能力度量与基准构建
tags:
- AI Evaluation
- Generalization
- Benchmark
- Goodhart's Law
- Model Testing
one_liner: 提出泛化意外指标与配套基准集，解决传统AI评估忽略的不可预测泛化能力评测问题
practical_value: '- 可复用泛化意外度量逻辑，对召回/排序模型做离线评估，识别公开测试集得分虚高、但线上泛化差的模型，避免Goodhart效应导致线上效果跳水

  - 可参考SurpriseBench构建思路，针对推荐/搜索场景的长尾query、冷启动用户/物品构建专属测试集，提前暴露LLM4Rec、Agent决策的意外失效模式

  - 可在LLM4Rec、Agent系统的上线评估环节增加泛化意外指标，优化现有模型卡评估维度，降低上线后的预期外风险'
score: 6
source: arxiv-cs.LG
depth: abstract
---

### 动机
传统AI评估体系忽略模型不可预测的泛化能力评测，易触发古德哈特定律：模型在标准基准上得分相近，但真实泛化能力差异显著，甚至存在过拟合测试集、奖励黑客导致的性能虚高问题。

### 方法关键点
1. 「泛化意外」指标基于人类期望模型，量化给定公开评测结果时，模型在新问题上的表现带来的意外程度
2. 构建含81个多样化基准的GeneralBench评测集，覆盖5类AI系统评测场景，同步发布SurpriseBench长尾失效测试集

### 关键结果数字
- 泛化意外指标可区分标准基准得分无差异的模型的真实泛化能力
- SurpriseBench中前沿AI系统最高得分仅22%，所有失效模式均无法从现有前沿评估中发现
- 可定位现有模型卡的评估缺口，输出优化方向降低预期外偏差
