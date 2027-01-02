---
title: 'Dropout Forcing: Unbiased Historical Regularization for Minute-Scale Video
  Generation'
title_zh: Dropout Forcing：面向分钟级视频生成的无偏历史正则化方法
authors:
- Zanwei Zhou
- Yizhen Zhang
- Xijun Wang
- Xiaobo Shu
- Ziheng Chen
- Yuchi Xu
- Wenbo Su
- Wei Shen
- Bo Zheng
affiliations:
- Shanghai Jiao Tong University
- Alibaba ATH
arxiv_id: '2612.49296'
url: https://arxiv.org/abs/2612.49296
pdf_url: https://arxiv.org/pdf/2612.49296
published: '2026-12-29'
collected: '2027-01-02'
category: Multimodal
direction: 多模态视频生成 · KV cache正则优化
tags:
- KV_cache
- Regularization
- Autoregressive_Generation
- Multimodal_Generation
- Inference_Acceleration
one_liner: 提出无偏历史正则化方法Dropout Forcing，解决自回归视频生成的历史误差传播问题并降低推理延迟
practical_value: '- 自回归类生成式推荐（如用户长序列行为建模、序列推荐解码）可复用无偏Value Dropout思路：仅对历史Value加dropout、保留Key避免注意力偏置，缓解历史行为噪声/误差传播问题

  - 线上推理场景可利用该方法训练的模型对不完整历史的鲁棒性，按需丢弃长序列历史KV token，在效果损失可接受的前提下降低KV cache占用、提升推理吞吐

  - 多轮交互Agent的记忆模块优化可参考该正则思路，避免过度依赖错误历史记忆，同时降低长对话上下文推理延迟'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
自回归视频生成依赖缓存的历史帧KV维持时序连续性，但会导致生成误差向后续帧传播；直接丢弃固定历史KV的正则方案会改变softmax分母，引入注意力偏置，实际落地效果不佳。

### 方法关键点
1. 每个去噪步重新采样随机掩码，将KV丢弃替换为仅对历史Value做无偏倒置Dropout，保留所有Key确保softmax分母不变，维持注意力权重无偏，同时保证注意力输出期望不变。
2. 该方法训练出的模型天然对不完整历史鲁棒，推理阶段可直接丢弃部分历史KV，同时实现加速与效果提升。

### 关键结果
在60s、240s长视频生成任务上，跨Self Forcing、Causal Forcing、LongLive三个基线均稳定提升视觉质量、运动动态与时序稳定性，单chunk推理延迟降低11.1%。
