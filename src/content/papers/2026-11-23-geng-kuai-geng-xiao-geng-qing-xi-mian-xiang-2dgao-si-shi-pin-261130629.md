---
title: 'Faster, Smaller, and Better-Looking: Fast-GSVC for 2D Gaussian Video Coding'
title_zh: 更快更小更清晰：面向2D高斯视频编码的Fast-GSVC框架
authors:
- Longan Wang
- Yuang Shi
- Chia Qian Tan
- Wei Tsang Ooi
affiliations:
- National University of Singapore
arxiv_id: '2611.30629'
url: https://arxiv.org/abs/2611.30629
pdf_url: https://arxiv.org/pdf/2611.30629
published: '2026-11-23'
collected: '2026-11-29'
category: Other
direction: 2D高斯视频编码 · 系统性能优化
tags:
- 2D Gaussian Splatting
- Video Coding
- System Acceleration
- Quantization
- Optical Flow
one_liner: 提出兼顾编码速度、压缩率与画质的2D高斯视频编码框架Fast-GSVC，实现13.4倍编码加速
practical_value: '- 粗到细渐进优化+光流引导时序传播的加速思路，可迁移到时序用户行为建模、生成式推荐多步候选生成的提速场景

  - 保留时空相关性优化量化的思路，可用于推荐系统特征压缩、大规模Embedding离线存储降本

  - 训练阶段改进初始化+平滑激进参数更新的提速trick，可复用在LLM4Rec、LoRA微调大模型的训练加速环节

  - 短视频电商、直播业务团队可直接试用Fast-GSVC框架，降低视频存储/传输带宽成本'
score: 4
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有2D高斯作为视频显式表征的方案编码耗时极高，且现有编码的量化微调流程未利用帧间时序相关性，压缩性能存在明显瓶颈。
### 方法关键点
1. 针对2DGS训练核心瓶颈，通过改进初始化策略、更平滑的激进参数更新、粗到细渐进式高斯优化、光流引导高斯初始化与时序传播四重手段实现训练加速
2. 优化量化微调流程，保留时空相关性以集中残差分布，同时引入时序感知量化进一步提升率失真性能
### 关键结果
在UVG数据集上：
- 编码耗时最高降低92.5%，较基线GSVC实现13.4倍加速
- 相同PSNR下文件体积最高降低58%
- 相同每像素比特数下PSNR最高提升2.5dB
