---
title: Extracting a Bit More from Microscaling Formats
title_zh: 微缩放格式冗余位挖掘：LLM低比特推理量化方案MXpand
authors:
- Ian Colbert
- Ryan Swann
- Vage Egiazarian
- Erik Schultheis
- Alireza Khodamoradi
- Nicholas J. Fraser
- Dan Alistarh
affiliations:
- AMD
- ISTA
arxiv_id: '2612.45276'
url: https://arxiv.org/abs/2612.45276
pdf_url: https://arxiv.org/pdf/2612.45276
published: '2026-12-28'
collected: '2026-12-29'
category: LLM
direction: LLM低比特量化 · 推理效率优化
tags:
- LLM Quantization
- Microscaling Format
- Inference Optimization
- Low Precision
- MXFP
one_liner: 复用MX格式闲置缩放位设计4.25BPV量化格式，兼容原生FP6算术，兼顾精度与推理效率
practical_value: '- 电商/推荐场景常用的7B/70B级LLM做RAG、Agent推理时，可直接复用MXpand量化方案，在AMD MI355X
  GPU上用4.25BPV的权重存储，实现比MXFP8高1.05~1.96倍的推理速度，同时精度损失控制在1.8%以内，大幅降低推理成本

  - 对于需要部署大模型（如405B）做商品文案生成、复杂用户意图理解的业务，MXpand可将Llama3.1 405B塞进单张MI355X GPU，避免多卡通信开销，单卡输出吞吐量是双卡优化FP8方案的1.74倍，适合小流量高复杂度的推理场景

  - 量化策略上可借鉴晶格约束网格搜索（LGS）结合GPTQ的离线量化流程，在不增加推理开销的前提下提升低比特量化的精度恢复率，适配业务领域微调后的大模型'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
LLM参数规模暴涨导致推理时内存占用高、计算成本高，低比特量化是核心优化手段，但现有MX微缩放格式的4比特量化精度损失大，6比特量化存储开销高，且多数低比特量化方案不兼容原生硬件算术，需额外转FP16或定制硬件，落地成本高。

### 方法关键点
- 挖掘MX格式E8M0缩放位的闲置空间：LLM权重组的缩放值仅用到[2^-16, 2^5]范围，仅需5比特即可编码，剩余比特可作为码本选择位，不增加存储开销
- 设计MXpand(4,6)格式：每个权重存为4比特码本索引，32个权重共享1字节元数据（1比特码本选择位+7比特缩放位），整体存储为4.25BPV（和MXFP4一致），解码后为原生MXFP6 operand，可直接被AMD MI355X GPU的矩阵核心执行，且该GPU上MXFP4和MXFP6峰值吞吐量一致
- 离线量化用晶格约束网格搜索（LGS）构造FP6晶格码本，支持结合GPTQ、哈达玛旋转等现有后训练量化方法进一步提升精度
- 推理支持两种解码策略：小batch解码用tile-local即时解码，避免全局内存读写；大batch预填充用decode-once一次解码全局复用，平衡计算开销

### 关键结果
实验在AMD Instinct™ MI355X GPU上开展，对比基线包括MXFP4、MXFP6、MXFP8、双卡优化FP8方案：
1. 部署能力：MXpand可将Llama 3.1 405B塞进单张MI355X，而MXFP6、MXFP8均超出单卡显存容量
2. 性能：单卡405B推理输出吞吐量是双卡FP8方案的1.74倍；prefill阶段比MXFP8快1.05~1.41倍，decode阶段快1.29~1.96倍
3. 精度：在6个Llama3、Qwen3模型上，结合GPTQ量化时BF16精度恢复率达98.2%，比同存储的MXFP4高0.6个百分点

### 核心启示
标准化数值格式的闲置编码位是可挖掘的低成本优化资源，结合硬件原生算术能力设计量化方案可同时兼顾存储、精度、推理效率三个核心指标
