---
title: 'The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache'
title_zh: 2KB Token：直接访问跨层共享KV缓存的LLM推理加速方案
authors:
- Lucian Bicsi
affiliations:
- Hashgrid
- University of Bucharest
arxiv_id: '2612.40502'
url: https://arxiv.org/abs/2612.40502
pdf_url: https://arxiv.org/pdf/2612.40502
published: '2026-12-23'
collected: '2026-12-26'
category: LLM
direction: LLM推理 · KV缓存压缩优化
tags:
- KV Cache
- LLM Inference
- Quantization
- Long Context
- Triton Kernel
one_liner: 跨层共享int4编码将KV缓存压缩64-72倍，解码速度优于bf16 FlashDecoding
practical_value: '- 部署LLM驱动的电商客服、长序列用户行为建模、商品文案生成服务时，可直接复用该方案，24GB L4即可支撑64路32k长上下文并发，大幅降低长文本场景部署成本

  - 现有KV eviction策略（如SnapKV、StreamingLLM）可与该方案正交组合，结合SnapKV可实现1KB/token 144倍压缩无精度损失，适配长会话推荐、全周期用户行为检索场景

  - 工程上可复用cyclic sector sharding与编码空间直接attention的实现，比逐层重建K/V的压缩方案快7.9~9倍，适配高并发搜索Query改写、广告创意生成等低延迟要求场景'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
长上下文LLM推理的核心瓶颈是KV缓存显存与带宽占用：Qwen3-4B单token bf16 KV占147KB，24GB GPU仅能支撑4路32k序列并发，现有压缩方案要么因eviction丢失长上下文信息，要么需逐层重建K/V导致解码变慢，无法同时兼顾高压缩比、无损精度、低延迟三个核心需求。
### 方法关键点
- 将所有层的K/V压缩为单个2KB int4共享编码，仅保留前4个sink token与最近128个token为bf16精度，编码后无需重建K/V，直接在编码空间完成attention计算
- 采用global+cyclic sector sharding策略，每层仅读取编码的3/8分片，HBM访问量比bf16低2.67倍，无额外精度损失
- 固定LLM权重，仅需单GPU训练4~6小时轻量线性编解码器，通过带重复片段的KL自蒸馏修复自由生成场景下的长文本复制误差
### 关键实验
在Qwen3-4B、Llama-3.1-8B上测试：LongBench保留98.8%~99.3%的bf16精度，32k RULER needle检索精度与bf16持平；24GB L4上解码速度比同batch的bf16 FlashDecoding快1.05~1.13倍，并发batch扩大21~32倍，峰值吞吐提升2.0~5.25倍；结合SnapKV可实现1KB/token 144倍压缩无精度下降。
### 核心结论
跨层KV冗余远大于层内冗余，共享编码+编码空间直接attention的设计可以同时实现超高压缩比、无损精度和更快的解码速度
