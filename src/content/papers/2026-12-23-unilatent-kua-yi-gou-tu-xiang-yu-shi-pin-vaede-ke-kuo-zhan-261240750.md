---
title: 'UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video
  VAEs'
title_zh: UniLatent：跨异构图像与视频VAE的可扩展隐空间对齐
authors:
- Zihao He
- Songhua Liu
affiliations:
- School of Artificial Intelligence, Shanghai Jiao Tong University
arxiv_id: '2612.40750'
url: https://arxiv.org/abs/2612.40750
pdf_url: https://arxiv.org/pdf/2612.40750
published: '2026-12-23'
collected: '2026-12-28'
category: Other
direction: 跨VAE隐空间对齐 · 视觉生成
tags:
- VAE
- Latent Alignment
- LoRA
- Generative Model
- Video Generation
one_liner: 提出O(N)复杂度统一隐空间枢纽，实现13种2D/3D VAE的无像素互操作
practical_value: '- 跨模态生成场景可复用O(N)统一隐空间架构，替代O(N²)两两映射桥，大幅降低多生成模型适配成本

  - 多LoRA合并到冻结主干的方案可直接复用，削减多任务LoRA存储开销3倍以上，无额外推理损耗

  - 无像素跨VAE转换方法可用于电商短视频/商品图快速风格迁移、超分管线，避免像素编解码耗时'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
不同视觉生成模型的VAE隐空间互不兼容，解码器、超分器、编辑器、扩散Transformer均被限制在独立分词器孤岛，跨VAE转码需O(N²)的两两桥接方案，成本高且依赖像素编解码带来额外损耗。
### 方法关键点
设计基于统一标准隐空间U的O(N)复杂度隐枢纽UniLatent，通过解析相位核、对称嫁接、离线谱回拉技术，无需非锚点对即可实现13种2D/3D VAE的无像素互操作；将每个编解码器对应的LoRA合并到单个冻结主干，无合并开销。
### 关键结果数字
主干存储降低3.14倍，紧凑秩下小模型副本体积近减半；两跳路由在未见过的视频任务上性能持平全预算两两桥，编辑效果提升7.59dB；NPU上视频处理速度最高提升4.12倍，A800上所有3D路由均实现加速。
