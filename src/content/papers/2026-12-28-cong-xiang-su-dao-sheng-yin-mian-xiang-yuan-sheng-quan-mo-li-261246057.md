---
title: From Pixels to Sounds -- Towards Native Omni-Modal Understanding
title_zh: 从像素到声音：面向原生全模态理解的统一建模框架
authors:
- Ningning Wang
- Zhiyuan Han
- Wenwen Tong
- Hewei Guo
- Haiwen Diao
- Jiahao Wang
- Lewei Lu
- Ziwei Liu
- Beier Zhu
- Xun Yang
affiliations:
- USTC
- SenseTime Research
- NTU
arxiv_id: '2612.46057'
url: https://arxiv.org/abs/2612.46057
pdf_url: https://arxiv.org/pdf/2612.46057
published: '2026-12-28'
collected: '2027-01-01'
category: Multimodal
direction: 多模态大模型 · 原生无编码器全模态建模
tags:
- Omni-modal Model
- Encoder-free
- Audio-visual Reasoning
- RoPE Extension
- Progressive Training
one_liner: 提出无独立模态编码器的原生全模态模型NEO-Omni，音视频理解性能超同类基线
practical_value: '- 短视频/直播电商的商品素材理解场景可复用无编码器原生架构，省去多模态编码器适配、投影层对齐的额外开发成本

  - 跨模态时序对齐可借鉴「时序交织token+扩展Native RoPE」方案，大幅提升直播/短视频内容与用户兴趣的语义匹配精度

  - 多模态能力迭代可复用渐进式训练范式，从跨模态对齐到通用理解逐步迭代，降低训练数据量与算力门槛'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
现有全模态模型依赖独立的模态编码器，无法原生捕捉细粒度时序、语义跨模态关联，训练推理链路复杂且性能上限较低。
### 方法关键点
1. 提出NEO-Omni原生全模态无编码器架构，音频、视觉、文本token直接输入统一主干完成跨模态交互；
2. 按时间顺序交织音视频token，扩展Native RoPE实现多模态token共享时间轴对齐；
3. 采用渐进式训练流程，从语音-文本对齐到通用音频理解再到音视频推理，仅用81B额外训练token从零习得听觉感知能力。
### 关键结果
NEO-Omni-9B在10个音视频理解基准上平均超过同架构Gemma 4 12B Unified 9.58个点；2B版本也在8/10基准（含全部6个音视频基准）上超过前者，性能与同量级带编码器稠密模型相当。
