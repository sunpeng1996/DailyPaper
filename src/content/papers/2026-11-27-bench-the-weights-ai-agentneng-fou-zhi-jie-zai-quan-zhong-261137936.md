---
title: 'Bench the Weights: Can AI Agents Debug Neural Networks?'
title_zh: Bench the Weights：AI Agent能否直接在权重空间调试神经网络
authors:
- Robin Faro
- Antonio Lopardo
- Andrea Miele
- Aurelien Lucchi
- Ilija Bogunovic
affiliations:
- University of Basel
arxiv_id: '2611.37936'
url: https://arxiv.org/abs/2611.37936
pdf_url: https://arxiv.org/pdf/2611.37936
published: '2026-11-27'
collected: '2026-11-30'
category: Agent
direction: Agent 权重空间编程能力评估
tags:
- Agent
- Weight-space Programming
- Model Debugging
- Benchmark
- LLM Capability
one_liner: 构建42任务权重空间神经网络调试基准，评估19款前沿大模型的直接权重编辑与故障修复能力
practical_value: '- 可复用论文的bug注入+性能恢复率评估框架，测试自研Agent对推荐模型、精调LLM的小范围权重故障修复能力，替代部分重训流程，节省算力

  - 搭建Agent工具链时可新增「无即时收益中间编辑保留」+「修改前后配对测试」逻辑，避免因单步修复无指标提升就回滚正确操作，适配多步故障修复场景

  - 上线后的推荐/广告模型出现小范围故障时，可优先用CPU环境跑权重调试Agent，仅修改≤3%的权重即可快速修复，无需占用GPU资源重训

  - 内部Agent调试任务可适当放宽时间预算，实验显示2小时时长能让Gemini 4 Neon的修复率从25%提升至83%，远高于短时间下的表现'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
当前AI Agent对模型的操作主要依赖代码编辑+梯度训练流程，无法直接在权重层面对精调故障、模型退化等问题做快速修复；同时缺乏标准化基准衡量通用Agent的权重空间编程能力，现有评测要么聚焦代码任务，要么是固定规则的模型编辑算法，无法反映Agent自主定位、修复权重bug的真实水平。
### 方法关键点
- 测试集含42个公开预训练模型，覆盖NLP、图像分类、语音、多模态等7个领域，参数量范围1M~230M，每个模型注入2~3个靶向bug，仅修改≤3%的权重，满足三个约束：难通过权重统计发现、单bug修复恢复率<20%无捷径、可完全反向修复
- 评测规则：Agent无梯度计算权限、无原始权重访问权，仅可在25分钟CPU环境内执行最多50次前向推理，编辑不超过3%的参数，最终以隐藏测试集上的性能恢复率作为核心指标
- 配套全链路轨迹追踪能力，记录Agent的每一步编辑、假设、工具调用，可细粒度拆解「找到bug但未修复」「回滚正确中间编辑」等失败原因
### 关键结果
- 评估19款前沿大模型，GPT-6.2 Astra表现最优，平均恢复80%的损失性能，解决73%的测试任务（≥75%恢复率）；其余大部分模型平均恢复率仅10%~38%
- 时间是影响修复效果的核心变量：Gemini 4 Neon在2小时预算下，恢复率从25分钟的25%提升至83%，超过同设置下的GPT-6.2 Sol
- 85%的修复失败源于Agent回滚了无即时收益的正确中间编辑：由于单bug修复无明显指标提升，大部分模型会直接撤销正确操作，仅头部模型会保留这类编辑并继续排查其余bug
### 核心结论
权重空间编程能力在2026年下半年的前沿大模型上提升极快，搭配合理的中间编辑保留策略与充足的调试时间，Agent可实现大部分小范围权重故障的快速修复
