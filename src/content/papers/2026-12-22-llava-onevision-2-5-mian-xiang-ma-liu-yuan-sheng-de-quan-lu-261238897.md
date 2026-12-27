---
title: 'LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence'
title_zh: LLaVA-OneVision-2.5：面向码流原生的全帧率流式智能
authors:
- Yin Xie
- Yunyao Yan
- Weisong Liu
- Feilong Tang
- Zijun Li
- Kaicheng Yang
- Yize Liu
- Weiyang Jin
- Xinjie Zhang
- Xiaoyi Zhang
affiliations:
- Glint Lab
- MVP Lab
arxiv_id: '2612.38897'
url: https://arxiv.org/abs/2612.38897
pdf_url: https://arxiv.org/pdf/2612.38897
published: '2026-12-22'
collected: '2026-12-27'
category: Multimodal
direction: 多模态大模型 · 流式视频理解
tags:
- Multimodal-LLM
- Video-Understanding
- Streaming-Inference
- Low-Latency
- Codec-Tokenization
one_liner: 提出基于视频码流token化的多模态模型OV2.5，实现低延迟高准确率全帧率流式视频理解
practical_value: '- 电商直播质检、短视频内容理解场景可复用APC码流选块策略，在固定token预算下保留更多有效视觉信息，降低推理成本

  - 直播实时交互Agent、商品讲解数字人场景可借鉴fork-and-commit双工推理架构，大幅降低高并发下的交互延迟

  - 商品视频语义打标、违规内容识别场景可直接试用开源OV2.5 4B/9B小参数模型，兼顾准确率和推理速度'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
高帧率视觉感知是PC操作Agent、具身AI的核心能力，但现有多模态模型依赖均匀帧采样，无法兼顾高帧率输入的效率和感知精度，流式推理延迟过高。

### 方法关键点
1. 推出4B/9B参数的多模态模型OV2.5，统一离线/流式视频理解任务，共享权重，基于Codec tokenization支持最高30fps全帧率流式输入
2. 自适应峰值画布（APC）策略直接复用视频码流的编码成本信息选择帧块，在固定视觉token预算下保证全空间覆盖
3. fork-and-commit双工推理架构，父流持续处理输入帧的同时分叉解码器生成响应，结果回写父流内存

### 关键结果
OV2.5-9B在23个离线视频基准中22个优于均匀采样的Qwen3.5-9B，10个基准打平或超过后者最优效果，视觉token量降低2.3-24.1倍；流式理解OVO-Bench得分72.0，超MOSS-VL-11B；空间指代任务RefSpatial-Bench超Qwen3.5-9B 21.4分；1fps输入下峰值帧延迟从25.2s降至187ms
