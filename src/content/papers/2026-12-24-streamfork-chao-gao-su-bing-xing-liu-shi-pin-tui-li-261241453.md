---
title: 'StreamFork: Ultra-Fast Parallel Streaming Video Reasoning'
title_zh: StreamFork：超高速并行流视频推理
authors:
- You Qin
- Bobo Li
- Roger Zimmermann
- Hao Fei
affiliations:
- National University of Singapore
- University of Oxford
arxiv_id: '2612.41453'
url: https://arxiv.org/abs/2612.41453
pdf_url: https://arxiv.org/pdf/2612.41453
published: '2026-12-24'
collected: '2026-12-28'
category: Reasoning
direction: 流视频推理 · 低延迟并行优化
tags:
- Video Reasoning
- Parallel Inference
- Shared Cache
- Attention Mechanism
- Low Latency
one_liner: 提出双系统并行流视频推理框架，大幅降低大模型调用开销，提升推理速度与预警准确率
practical_value: '- 双系统分流架构可直接迁移至直播电商智能助理场景：用轻量小模型做触发判定，仅必要时调用大模型生成回复，最高降本超90%

  - 单内容一次编码+多请求共享缓存的方案，可复用至多并发直播内容审核、实时互动推荐场景，消除重复编码开销

  - 累积和规则+分幕调优的时序触发校准方法，可用于直播商品上架预警、用户高意向互动触发等时序敏感业务场景'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有流视频助理每次帧更新都调用大模型生成器，多并发请求会重复编码相同帧，等待成本占比极高，推理效率低下
### 方法关键点
1. 双系统架构：轻量monitor无需解码即可完成决策打分，仅触发阈值时调用冻结的responder大模型
2. 单次编码存入有界共享缓存，所有并发请求复用，避免重复计算
3. AV-Fork Attention为每个请求分配私有分支，计算精度与单路独立推理完全一致
4. 累积和规则+episode调优校准首次预警的触发时机
### 关键结果
4个主动推理基准效果全提升，OneStreamer-4B调用量降低41.4%~99.4%；OmniMMI-PA首次预警准确率从50.5%提升至64.0%；ProactiveVideoQA单更新服务耗时降低3.53倍；16并发场景下监控速度提升8.36倍
