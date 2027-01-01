---
title: Understanding the Principles and Techniques of Efficient LLM Inference
title_zh: 高效大语言模型推理的核心原理与优化技术解析
authors:
- Zhenyu Wang
- Shahriar Nirjon
affiliations:
- University of North Carolina at Chapel Hill
arxiv_id: '2612.51084'
url: https://arxiv.org/abs/2612.51084
pdf_url: https://arxiv.org/pdf/2612.51084
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM高效推理 · 异构调度优化
tags:
- LLM Inference
- Heterogeneous Computing
- KV Cache
- Speculative Decoding
- Quantization
one_liner: 推导CPU/GPU异构推理切换阈值，系统梳理四大类LLM推理优化技术及适用场景
practical_value: '- 端侧Agent/电商智能导购等场景部署LLM时，可参考论文给出的异构切换阈值公式，prefill阶段跑GPU、decoding阶段切CPU，在可控的KV
  cache传输开销下降低端到端交互延迟。

  - 线上LLM推理服务（如商品文案生成、搜索query改写）调度时，可根据请求的prompt长度、预期输出长度动态选择处理器、batch size、是否开启投机解码，平衡首Token延迟、
  inter-token latency和整体吞吐。

  - KV cache优化可优先复用共享前缀（如电商导购系统提示词、同类商品公共属性描述），结合量化、分页分配技术，提升单卡可承载的并发请求数。'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有LLM推理优化技术的效果高度依赖处理器架构、工作负载特征和性能指标，缺少统一分析框架指导不同场景下的技术选型；尤其CPU/GPU异构场景下prefill、decoding两阶段性能差异大，不合理的调度会显著拉高延迟、降低吞吐，难以满足电商/推荐/Agent场景的交互性能要求。

### 方法关键点
- 拆分LLM推理为prefill、decoding两个阶段，基于roofline模型分析两个阶段的计算、内存访问特征，推导CPU/GPU异构执行的切换阈值公式，明确满足切换收益的prompt长度、输出长度区间，同时量化了输出长度预测误差、吞吐波动对阈值的影响边界。
- 系统梳理四大类推理优化技术：权重表示与计算内核、上下文与内存管理、投机解码、部署与调度，分别对比每类技术在CPU/GPU上的实现差异和适用场景。

### 关键实验结果
基于已公开的20组模型-设备配置的实测数据验证分析结论，19组在标称条件下存在正的异构切换阈值，16组在±5%的吞吐波动下仍保留正阈值；例如移动端4bit Llama-3.2-1B模型，GPU prefill吞吐744 tokens/s是CPU的2.27倍，CPU decoding吞吐76.1 tokens/s是GPU的1.65倍，异构调度可兼顾两阶段性能。

### 最值得记住的一句话
没有通用最优的LLM推理优化方案，需要结合部署硬件、工作负载的prompt/输出长度特征、性能优先级（TTFT/ITL/吞吐）选择适配的技术组合。
