---
title: 'Dory2.0 4B: A Looped Language Model That Teaches Itself'
title_zh: Dory2.0 4B：可自我教学的循环语言模型
authors:
- Faisal Ladhak
- Shantanu Acharya
- Adi Renduchintala
- Brian Chmiel
- Santiago Akle Serano
- Simeng Sun
- Krishna C Puvvada
- Boris Ginsburg
affiliations:
- NVIDIA
arxiv_id: '2612.47240'
url: https://arxiv.org/abs/2612.47240
pdf_url: https://arxiv.org/pdf/2612.47240
published: '2026-12-28'
collected: '2026-12-31'
category: LLM
direction: 循环LLM架构与推理效率优化
tags:
- Looped-LLM
- Depth-Distillation
- KV-Cache
- Self-Speculative-Decoding
- Parameter-Efficiency
one_liner: 4B参数循环LLM，单checkpoint适配多算力预算，4循环效果媲美35B模型
practical_value: '- 循环架构可复用在垂类小LLM上，单checkpoint支持不同算力级别的推理场景，比如端侧/云侧推荐Agent、query理解等场景的灵活部署，无需训练多个不同参数量的模型，大幅降低训练与部署维护成本

  - 深度蒸馏技巧可直接迁移，用同模型高算力推理版本（多循环/大batch增强推理结果）作为teacher蒸馏低算力版本，低成本提升小模型在推荐推理、文案生成、工具调用等任务上的效果，无需依赖外部大模型作为teacher

  - last-loop KV缓存优化可直接应用于长上下文推荐场景，比如用户长行为序列建模、长文档检索问答等LLM推理场景，KV内存不随循环数增长，仅损失约10%效果，大幅降低长上下文推理的内存开销

  - 自投机解码技巧可复用在生成类业务，比如推荐文案生成、Agent工具调用结果生成等场景，无需额外训练小draft模型，就能获得1.2~1.8倍的解码吞吐量提升，降低生成延迟'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
常规LLM适配不同推理算力预算需训练多套不同参数量模型，训练、部署成本高；现有推理算力扩容方案多依赖增加推理链长度，KV缓存开销随生成token数线性增长。循环LLM通过复用同参数块提升有效深度，但存在不同循环数效果差距大、推理效率低的痛点。

### 方法关键点
- 混合架构：由14层输入块、24层共享循环块（仅3层attention，其余为Gated DeltaProduct+MLP，长上下文下单token算力不随序列长度增长）、14层输出块组成，支持1~4次循环可调，单checkpoint有效深度从52层到124层可调，无额外参数
- 训练优化：预训练采用延迟混合深度调度，前半段训练用1循环，后半段混合1~4循环，仅增加31%训练算力开销；新增深度蒸馏阶段，同模型k+1循环输出作为teacher蒸馏k循环的student，全循环数效果均提升，单循环增益最大
- 推理优化：last-loop KV缓存将attention KV内存维持在单循环大小，保留90%多循环效果增益；自投机解码用1循环做draft、4循环做verify，无需额外draft模型

### 关键结果
13项涵盖Agent、代码、数学、长上下文的benchmark平均得分从1循环的43.3提升到4循环的58.6，媲美9倍参数量的Qwen3.6 35B模型；4循环相比1循环输出长度减少44%，2循环在10/13的benchmark上单位解决任务成本低于1循环；自投机解码最高达到标准4循环解码1.78倍的吞吐量。

### 核心结论
小参数量循环LLM可通过调整循环数实现效果与算力的灵活权衡，无需额外参数就能覆盖从低延迟到高精度的多场景需求
