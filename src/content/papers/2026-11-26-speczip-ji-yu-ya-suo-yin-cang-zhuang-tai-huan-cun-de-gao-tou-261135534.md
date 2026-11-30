---
title: 'SpecZip: Efficient Speculative Drafter Training on Compressed Hidden-State
  Caches'
title_zh: SpecZip：基于压缩隐藏状态缓存的高效投机解码Drafter训练框架
authors:
- Minsub Kim
- Jaeeun Kil
- Sungjae Lee
- Jiwon Ryu
- Jeongtae Lee
- Hanbae Seo
- Hoseung Kim
- Sunghwan Shim
- Jaegwang Lee
- Hyunjoon Jeong
affiliations:
- NAVER Cloud
arxiv_id: '2611.35534'
url: https://arxiv.org/abs/2611.35534
pdf_url: https://arxiv.org/pdf/2611.35534
published: '2026-11-26'
collected: '2026-11-30'
category: Training
direction: LLM投机解码 · 训练缓存压缩
tags:
- Speculative Decoding
- Cache Compression
- PCA
- LLM Serving
- Training Efficiency
- MoE
one_liner: 提出PCA-反向注水压缩方案，将投机Drafter训练缓存压缩16倍，几乎无损保留推理接受长度
practical_value: '- 对于业务侧定制轻量投机Drafter加速LLM服务的场景，可直接复用PCA-RWF压缩方案，16倍压缩训练缓存的同时保留99%以上接受长度，无需额外共享存储，降低训练成本

  - 训练阶段存在输入压缩导致的训推不匹配问题时，可借鉴「优先保留更多低精度特征维度而非少量高精度维度」+「推理时投影移除训练未覆盖特征维度」的优化思路，缓解效果损失

  - 大模型训练存在IO瓶颈的场景，可复用「GPU侧异步解压+压缩特征直接喂入首层线性层跳过全量重构」的工程trick，几乎不增加单步训练耗时的同时降低存储带宽需求'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
投机解码是LLM服务降本加速的核心方案，EAGLE-3、DFlash等新型Drafter依赖目标LLM隐藏状态训练，离线训练可降低2-3倍GPU耗时，但BF16隐藏状态缓存可达34-55TB，远超单8卡节点本地磁盘容量，从共享存储读取又会导致IO瓶颈；现有KV缓存压缩方法直接迁移会导致Drafter接受长度大幅下降，核心原因是未考虑训练侧的训推不匹配：训练时低方差分量被丢弃，推理时Drafter接收全量隐藏状态，未训练的权重会将这些分量转化为噪声。
### 方法关键点
- 压缩算法：采用PCA+反向注水（PCA-RWF）方案，按特征方差分配比特位，无per-token额外开销，相同存储下比KVTC多保留1.3-1.9倍特征维度，降低丢弃方差占比
- 训推不匹配修复：可选在Drafter首层添加投影层，移除压缩阶段丢弃的特征维度，避免未训练权重引入噪声
- 工程优化：GPU侧异步解压仅保留的特征维度，解压与训练并行，且直接将压缩特征喂入首层线性层，跳过全量隐藏状态重构
### 关键实验
在Qwen3-4B、Llama-3.1-8B、Gemma-4-12B、Qwen3.5-122B MoE四个目标模型上测试，对比OPQ、KVTC等基线：16倍压缩下缓存降至2.2-3.4TB可放入单节点SSD，Drafter接受长度保留BF16基线的99-101%；训练吞吐量比在线训练高1.95-3.25倍，解压仅增加5%单步耗时，推理速度与BF16基线差距<2%。
### 核心结论
基于压缩特征的模型训练中，丢弃特征维度带来的训推不匹配损失远高于特征量化噪声，相同存储预算下优先保留更多维度比提升单维度量化精度更重要。
