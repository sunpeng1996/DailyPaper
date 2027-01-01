---
title: 'Tangra: Adaptive Bidirectional Activation Compression for Attention-FFN Disaggregated
  MoE Serving'
title_zh: Tangra：面向Attention-FFN解耦MoE服务的自适应双向激活压缩
authors:
- Johnson Umeike
- Lindsey Song
- Shubh Sharma
- Bahar Asgari
affiliations:
- University of Maryland, College Park
arxiv_id: '2612.50965'
url: https://arxiv.org/abs/2612.50965
pdf_url: https://arxiv.org/pdf/2612.50965
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: MoE推理服务 · 激活压缩 性能优化
tags:
- MoE
- Activation Compression
- Inference Serving
- Quantization
- Disaggregated Architecture
one_liner: 提出AFD架构MoE服务的自适应双向激活压缩系统，最高降2.2倍推理延迟无显著精度损失
practical_value: '- 生成式推荐/Agent服务侧若采用MoE模型的AFD部署架构，可直接复用双向压缩方案：相比单向压缩，TPOT最高再降42%，无需额外训练，绝大多数场景无精度损失

  - 内核融合优化可复用：将激活编解码逻辑与residual-add、RMSNorm现有内核融合，消除额外全局内存访问和内核启动开销，适配普通LLM和MoE推理场景

  - 格式不变权重折叠技巧可复用：Hadamard逆变换一次性预折叠进FFN输入权重，无需多存权重副本即可实现无开销的步级精度切换，适配动态负载场景

  - 步分桶速率控制逻辑可复用：按请求step类型（纯解码/含prefill混合）和载荷大小分桶动态选压缩精度，平衡延迟和效果，适合电商大促等流量波动大的场景'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
Attention-FFN解耦（AFD）是MoE大模型服务的主流部署架构，可独立扩缩Attention和FFN GPU池提升资源利用率，但跨池的激活传输成为核心性能瓶颈。现有激活压缩方案要么仅压缩正向路径，要么全局采用固定量化精度，未考虑两个核心特性：正反路径对量化误差的容忍度不对称，不同服务step（纯解码/含prefill的混合step）的载荷差可达32倍，导致压缩收益有限甚至反而劣化性能。

### 方法关键点
- 双向独立精度配置：正向、返回路径分别设置量化精度，适配不同路径的误差容忍度
- 内核融合编解码：将Attention侧的编解码逻辑融合到现有residual-add、RMSNorm内核，消除额外内核启动和全局内存开销
- 格式不变权重折叠：Hadamard逆变换一次性预折叠进FFN输入权重，所有精度共用同一份权重，实现无开销的步级精度切换
- 步分桶速率控制器：按step类型和载荷大小分桶，在线profile各精度组合的延迟，在用户指定的精度预算下选择延迟最低的方案

### 关键实验
测试覆盖DeepSeek、Qwen、Mixtral共5款主流MoE模型，跨A6000/A100/H100三种GPU、IB/RoCE两种网络，对比BF16、DeepEP等基线。固定精度下中位数TPOT相对BF16最高降2.2倍，输出token吞吐量最高提2.03倍，绝大多数场景无统计显著的精度损失；相对DeepEP单向FP8压缩，8位下TPOT最高降1.42倍，6位下最高降1.76倍；自适应控制器在生产对话迹测试中，相对固定6位传输，延迟仅高4%，但困惑度下降的质量成本降低7.8倍。

### 核心结论
AFD架构MoE服务的压缩收益核心是匹配双向路径的误差容忍度和单步载荷特征，而非一味追求最高压缩比。
