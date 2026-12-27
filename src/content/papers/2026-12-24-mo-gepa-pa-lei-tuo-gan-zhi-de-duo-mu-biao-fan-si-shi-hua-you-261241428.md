---
title: 'MO-GEPA: Pareto-Aware Multi-Objective Search in Reflective Text Evolution'
title_zh: MO-GEPA：帕累托感知的多目标反思式Prompt进化优化方法
authors:
- Shabnam Hassani
- Amin Nikanjam
- Soroosh Shahtalebi
affiliations:
- Huawei Canada
arxiv_id: '2612.41428'
url: https://arxiv.org/abs/2612.41428
pdf_url: https://arxiv.org/pdf/2612.41428
published: '2026-12-24'
collected: '2026-12-27'
category: LLM
direction: 多目标Prompt优化 · 效果-成本权衡
tags:
- Prompt-Optimization
- Multi-Objective-Optimization
- Pareto-Front
- Reflective-Evolution
- LLM-Inference-Cost
one_liner: 在反思式Prompt进化框架中加入帕累托感知选择与多样性归档，实现效果与推理成本的多目标权衡
practical_value: '- 电商/广告场景的文案生成、Query改写、智能客服等LLM应用可直接复用该框架，同时优化任务效果与推理token成本，避免单目标优化带来的算力浪费

  - 多目标推荐系统的候选集筛选可迁移其多样性归档trick，在保留帕累托最优解集的同时减少36%的候选量，降低后续排序模块的算力消耗

  - 线上部署可从生成的帕累托前沿动态选择适配方案：大促流量高峰优先选低成本Prompt，平峰期优先选高效果Prompt，灵活适配业务约束

  - 业务Prompt迭代可借鉴其反思式突变机制，基于真实业务反馈（点击率、转化、用户满意度）自动优化Prompt，降低人工调优成本'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有反思式Prompt优化方法（如GEPA）大多聚焦单目标效果提升，忽略工业落地时的推理成本、延迟等硬约束；而现有多目标Prompt优化方法（如MO-CAPO）依赖模板交叉改写，进化效率低，无法覆盖足够多的效果-成本权衡点，难以适配业务动态的成本-效果需求。

### 方法关键点
1. 扩展GEPA的反思式突变机制，将帕累托支配准则加入候选接受和父代选择逻辑，只要新Prompt不被父代支配就保留，覆盖更多中间权衡点
2. 新增多样性感知归档模块，基于归一化的目标空间距离筛选归档候选，避免重复保留相似的帕累托解，压缩候选集规模
3. 无需预设多目标权重，自动探索完整的帕累托前沿，支持业务侧按需选择适配的trade-off方案

### 关键实验结果
在AG News、GSM8K、Subj三个数据集，Qwen3-30B、Mistral-3.2-24B两个开源模型上测试，对比MO-CAPO、NSGA-II-PO等SOTA多目标Prompt优化器：
- 5/6的模型-数据集设置下，MO-GEPA的nR2更低、超体积更高，效果显著优于基线
- 多样性归档可减少36%的Prompt候选量，同时保留99.2%的训练集超体积，12/18的运行中归档选出的Prompt在测试集仍为非支配解，远高于帕累托基础变体的7次
- 选择训练集效果最高的Prompt时，MO-GEPA的精度仅比单目标GEPA低0.03，推理成本降低2.3-9.2倍

### 核心结论
反思式进化+帕累托优化的组合，可以在几乎不损失效果的前提下大幅降低LLM推理成本，是工业级LLM应用落地的高效技术路径
