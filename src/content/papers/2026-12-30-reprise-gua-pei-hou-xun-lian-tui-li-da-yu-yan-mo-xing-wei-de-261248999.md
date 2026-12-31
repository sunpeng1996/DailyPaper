---
title: 'Reprise: Adapting Post-Trained Reasoning Language Models for Looping'
title_zh: Reprise：适配后训练推理大语言模型为循环结构的方法
authors:
- Miles Williams
- Rui Li
- Young D. Kwon
- Stylianos I. Venieris
affiliations:
- Samsung AI Center, Cambridge, UK
arxiv_id: '2612.48999'
url: https://arxiv.org/abs/2612.48999
pdf_url: https://arxiv.org/pdf/2612.48999
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM推理优化 · 循环架构适配
tags:
- Looped LLM
- Knowledge Distillation
- Parameter Efficiency
- Reasoning LLM
- LoRA
- KV Cache
one_liner: 提出LRI架构与IPD训练方法，将后训练推理LLM转为循环模型，精度最高较原模型提升10.5个点
practical_value: '- 端侧轻量化推荐/Agent场景可复用LRI架构，无需增加参数量，仅通过循环中间层即可提升小模型的多步推理能力，适配端侧资源约束

  - 微调后训练模型时可借鉴IPD策略，从原始模型的推理轨迹采样做蒸馏，避免常规SFT破坏原有指令跟随、对话等后训练能力，大幅降低掉点风险

  - 循环模型部署时可复用仅保留最后一轮KV cache的优化技巧，内存开销与原模型完全持平，几乎无额外部署成本即可获得推理精度提升

  - 复杂用户意图理解、多轮推荐路径规划等需要多步推理的Agent任务，可直接复用这套循环改造方案，用小模型达到接近更大模型的推理效果'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有循环LLM要么从零训练需要数万亿token，算力成本极高，要么仅适配预训练基座，改造后会破坏后训练（SFT/RLHF后）模型的原有能力，精度甚至低于原模型，无法落地实用。
### 方法关键点
- 架构上采用**Loop Residual Injection (LRI)**：拆分模型为前序层、循环核心层、后序层，每轮循环输入以原前序层输出为基底，叠加归一化后的上一轮循环残差的可学习投影，投影矩阵初始为0，确保改造初始的输出与原模型完全一致
- 训练上采用**Initial-policy Distillation (IPD)**：仅从原始后训练模型采样推理轨迹，用更大的教师模型做token级反向KL蒸馏，所有循环轮次的损失等权重计算，配合LoRA微调，不破坏原始模型的已有能力
- 部署优化：循环层可共享KV cache，仅保留最后一轮的KV，内存开销与原模型完全一致
### 关键实验
在覆盖数学推理、代码、知识理解的10个基准数据集上测试，对比Qwen3系列、MiniCPM5-1B及现有循环适配方案：Reprise较Qwen3-0.6B平均精度提升10.5个点，较Qwen3-1.7B提升5.0个点，较MiniCPM5-1B提升4.8个点，全面优于LoopUS、TaH等现有方案；仅保留最后一轮KV cache的精度损失小于0.7个点；IPD训练效率是On-policy Distillation的30倍以上，7倍更少的训练token即可达到非循环模型的最优精度。
### 核心结论
后训练模型的循环适配不需要从零训练或重做全量SFT，以原始模型能力为起点做最小改动的架构调整和蒸馏，即可在几乎无额外部署成本的前提下大幅提升推理能力。
