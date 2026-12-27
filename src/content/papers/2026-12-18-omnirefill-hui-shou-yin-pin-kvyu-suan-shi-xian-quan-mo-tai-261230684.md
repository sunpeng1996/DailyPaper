---
title: 'OmniRefill: Reclaiming Audio KV Budgets for Active Visual Refilling in Omni-Modal
  Videos'
title_zh: OmniRefill：回收音频KV预算实现全模态视频主动视觉补全
authors:
- Zhiruo Zhou
- Zelin Li
- Xiwen Chen
- Kangkang Dong
- Xiaojun Zhu
- Houde Liu
affiliations:
- 清华大学
- 武汉理工大学
- 上海交通大学
arxiv_id: '2612.30684'
url: https://arxiv.org/abs/2612.30684
pdf_url: https://arxiv.org/pdf/2612.30684
published: '2026-12-18'
collected: '2026-12-27'
category: LLM
direction: 多模态大模型 · KV cache优化
tags:
- KV cache
- Multimodal LLM
- Training-free
- MoE
- Inference Optimization
one_liner: 无训练全模态KV缓存主动重分配框架，降KV占用同时提精度、加速推理
practical_value: '- 多模态Agent/直播/短视频理解场景可复用KV预算跨模态重分配思路：裁剪低价值音频/冗余文本token，空出空间补高价值视觉细节，无需重训即可提升长视频推理精度

  - 可直接复用sink-normalized差分显著性评分规则，快速定位多模态输入中用户关注的高价值片段，减少无效token占用

  - 无参数逆熵融合方法可迁移到多模态/多轮结果融合场景，给置信度更高的预测结果自动加权，无需训练就能提升输出稳定性

  - MoE级联推理的早停策略可复用：对低不确定性请求直接返回结果，高不确定性请求才触发重推理，可大幅降低大模型推理成本'
score: 8
source: arxiv-cs.MM
depth: full_pdf
---

### 动机
全模态大模型处理同步音视频时，音频token占KV cache的61.9%~77.8%，大幅挤占视觉token空间导致视觉细节缺失；现有KV压缩方案仅被动裁剪token，无法补回丢失的视觉信息，长视频推理精度与内存占用的矛盾突出。

### 方法关键点
1. 白盒探测定位核心瓶颈：音频token占比过高是视觉推理效果差的主因，裁剪低价值音频token即可大幅提升视觉注意力占比
2. 无训练三步核心流程：首先用sink-normalized差分显著性评分定位高价值音视频片段，原位裁剪低重要性音频token，空出的KV slot按单调RoPE规则补入高帧率局部视频帧/ROI区域，最后用逆熵融合合并全局粗粒度与局部细粒度预测结果
3. 适配MoE的两级级联推理：低熵请求早停返回，高熵请求触发KV重分配后再推理，进一步降低推理延迟

### 关键实验
覆盖MiniCPM-o 4.5、Qwen2.5-Omni-7B、Qwen3-Omni-30B三个模型，在WorldSense、Video-Holmes、Daily-Omni共6202条query的基准测试上：仅用0.835×KV容量就超过全KV精度，长视频场景下仅0.449×KV容量就提升精度4.52个点，30B MoE级联推理加速1.42×~1.73×且精度持平，12组相同KV预算对比全部优于现有无训练压缩方案。

**最值得记住的一句话**：共享KV缓存的瓶颈不是容量本身，而是跨模态预算错配，与其纠结要剪什么token，不如把有限空间分配给最有价值的证据。
