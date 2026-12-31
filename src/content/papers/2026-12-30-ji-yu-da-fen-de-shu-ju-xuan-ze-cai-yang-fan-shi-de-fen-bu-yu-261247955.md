---
title: 'Scores Are Not Selections: Sampling Regimes of Score-Based Data Selection'
title_zh: 基于打分的数据选择采样范式：得分不等同于最终选样
authors:
- Yuxin Zhang
arxiv_id: '2612.47955'
url: https://arxiv.org/abs/2612.47955
pdf_url: https://arxiv.org/pdf/2612.47955
published: '2026-12-30'
collected: '2026-12-31'
category: Training
direction: 大模型预训练 · 数据选择采样范式
tags:
- Data_Selection
- Sampling_Regime
- LLM_Pretraining
- Temperature_Tuning
- Evaluation
one_liner: 揭示基于得分的数据选择的三类采样范式，证明现有开源实现多与论文描述存在偏差
practical_value: '- 做召回/排序的score-based样本筛选（如负样本采样、训练数据去噪）时，不能仅优化得分函数，需结合温度校验实际采样范式，避免复杂打分逻辑的实际效果和随机/topk采样无差异

  - 上线基于得分的样本选择策略前，先核算三个核心指标：得分标准差与温度比值ρ、与topk选样的Jaccard重叠J、与均匀采样的总变差TV，确认采样符合预期，规避开源实现与论文描述不一致的坑

  - 做多领域训练数据配比（如电商多行业样本混合）时，可通过调整温度进入tilt范式，平衡头部高价值样本和尾部多样性，参考DSIR调温到tilt可恢复44%通用域损失的经验

  - 复现论文策略效果不达预期时，优先排查采样逻辑是否与论文一致，如QuRating官方文档默认命令实际是topk，和论文的tilt采样效果差0.16nats'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前基于得分的LLM预训练数据选择方法普遍仅关注得分函数设计，忽略了得分分布与采样温度的匹配关系，导致开源实现的实际采样效果常与论文描述不符，效果波动大且结论难以复现。
### 方法关键点
- 将基于得分的采样划分为三类范式：均匀采样（与均匀采样的总变差TVinc<0.01，得分标准差/温度比值ρ极小）、tilt倾斜采样（介于两者之间）、topk采样（与纯topk选样的Jaccard重叠J>0.9，ρ极大）
- 提出用得分在截断点的密度而非仅得分标准差判断范式边界，解决重尾/偏斜得分分布下的范式误判问题
- 对OPUS、DSIR、QuRating、ODM四个主流数据选择方法的开源实现做全量范式校验
### 关键实验
在SlimPajama、FineWeb-Edu、Pile数据集上训练124M参数GPT风格模型验证效果：1. QuRating官方文档默认命令实际为topk采样，比论文描述的τ=2倾斜采样在SlimPajama上效果差0.16nats；2. DSIR开源实现的重采样接近topk，与纯topk采样的训练效果差异仅0.006nats，等效性极强；3. OPUS开源实现实际接近均匀采样，和纯随机采样的训练效果完全一致，但耗时高4.8倍；4. 将DSIR温度调整到tilt范式，可恢复44%通用域的训练损失。
### 核心结论
任何基于得分的选择策略的效果增益，必须和其采样范式同时报告，否则结论不具备可复现性。
