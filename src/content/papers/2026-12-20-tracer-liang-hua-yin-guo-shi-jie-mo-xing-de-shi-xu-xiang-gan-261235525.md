---
title: 'TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized
  Causal World Models'
title_zh: TRACER：量化因果世界模型的时序响应感知K/V校准方法
authors:
- Yufeng Yuan
- Shuaiting Li
- Jiahao Wang
- Jingye Chen
- Qiuyu Wang
- Hao Ouyang
- Yujun Shen
- Haibin Shen
- Yao Yao
affiliations:
- Nanjing University
- Zhejiang University
- Ant Group
arxiv_id: '2612.35525'
url: https://arxiv.org/abs/2612.35525
pdf_url: https://arxiv.org/pdf/2612.35525
published: '2026-12-20'
collected: '2026-12-28'
category: Training
direction: 大模型量化优化 · KV cache校准
tags:
- Quantization
- KV cache
- LoRA
- Causal World Model
- Diffusion Transformer
one_liner: 通过因果注意力敏感性引导低秩K/V校准，大幅降低量化因果世界模型的长序列生成漂移
practical_value: '- 做LLM/生成式推荐长序列推理的量化优化时，可复用因果注意力敏感性思路，优先给对下游预测影响大的K/V通道分配低秩校正预算，避免长序列生成效果断崖式下跌

  - 现有量化后低秩补偿方案可直接替换为TRACER的加权SVD压缩逻辑，仅增加极微离线校准成本，就能在不提升推理latency的前提下恢复量化损失的效果

  - 针对长序列依赖的DiT类生成模型（电商短视频生成、商品3D展示生成）的低比特部署，可直接套用TRACER的两阶段轨迹重收集校准流程，不需要全量重训'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
因果世界模型（用于可交互视频生成、具身Agent）的DiT backbone参数量大，推理内存占用高、延迟高，权重激活量化是常用降本手段，但直接套用现有量化方法会导致长时序生成时视觉效果持续恶化，核心原因是KV cache的量化误差会随序列推进不断累积放大，现有低秩补偿策略对所有通道平等分配预算，浪费了有限的低秩容量。

### 方法关键点
- 定义因果注意力敏感性指标，量化每个KV缓存通道的扰动对后续所有序列块注意力输出的影响程度，实测发现通道间影响差异可达10倍以上
- 基于该敏感性指标加权分配低秩校正预算，通过带权重的SVD将校正残差压缩为低秩因子，仅需要极少量额外参数
- 采用两阶段轨迹重收集校准：用前一轮校正后的模型生成量化轨迹，再基于轨迹上的真实输入和注意力统计拟合校正参数，不需要依赖全精度模型的生成轨迹

### 关键实验
在4个不同规模的因果世界模型（1.3B~14B）、4种常用量化器（GPTQ、TurboBoA、SVDQuant、DVD-Quant）上测试：W3A8量化下平均成像质量提升2.43分，最高提升5.39分，长序列尾部成像质量平均提升3.22分；W4A8量化下相对BF16版本最高降低59%峰值内存、30.7%端到端延迟，额外开销仅≤2.95% latency、≤0.05GiB内存。

最值得记住的一句话：长序列依赖的自回归生成模型量化的核心瓶颈是KV投影层的误差累积，优先校正对下游注意力影响大的通道，能以极低的成本大幅缓解长序列生成漂移。
