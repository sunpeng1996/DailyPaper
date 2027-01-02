---
title: 'ACGaussian: Atlas-Compressed Object Semantics for 3D Gaussian Splatting'
title_zh: ACGaussian：面向3D高斯泼溅的图集压缩对象语义方法
authors:
- Xu Wang
- Haojie Chen
- Lingzhuo Liu
- Qiudan Zhang
- Yun Zhang
affiliations:
- Shenzhen University
- Sun Yat-sen University
arxiv_id: '2612.41929'
url: https://arxiv.org/abs/2612.41929
pdf_url: https://arxiv.org/pdf/2612.41929
published: '2026-12-24'
collected: '2027-01-02'
category: Other
direction: 3D高斯泼溅 · 语义特征压缩
tags:
- 3D-Gaussian-Splatting
- Semantic-Feature-Compression
- Autoencoder
- Rate-Distortion-Optimization
- Post-hoc-Codec
one_liner: 提出后处理语义压缩框架ACGaussian，不修改3DGS几何渲染接口，实现近800倍语义载体压缩且精度损失极小
practical_value: '- 电商3D商品展示、AR试穿等场景可直接复用该压缩方案，大幅降低3D模型存储开销与传输带宽消耗，不影响原有渲染逻辑

  - 高维语义特征压缩场景可借鉴「区域共享+低维投影+结构化字典」三级压缩框架，兼顾压缩比与语义一致性

  - 存量模型优化可复用其后处理设计思路，无需修改原有模型结构与下游接口即可实现存储、算力成本降低'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
Semantic 3D Gaussian Splatting (3DGS) 为每个高斯基元附加高维语义特征，导致存储开销过高、传输带宽不足，现有方案要么需重构场结构，要么通用向量编码忽略3D结构的行共享特性。
### 方法关键点
1. 设计post-hoc编解码器ACGaussian，完全不改动原有3DGS几何结构与下游渲染接口；
2. 基于训练视图掩码提议与alpha贡献识别3D共享区域，搭配逐点自编码器将源特征投影到低维隐空间；
3. 采用语义&渲染感知的率失真优化，构建包含共享基、分配索引、残差码字的结构化字典实现压缩，共享策略同时受3D邻接与掩码约束，保证语义一致性。
### 关键结果
在3D-OVS数据集上，将3DGS语义载体从625.9MB压缩至0.8MB，压缩比达782x，语义分割mIoU仅从原版的86.7降至86.2，精度损失可忽略。
