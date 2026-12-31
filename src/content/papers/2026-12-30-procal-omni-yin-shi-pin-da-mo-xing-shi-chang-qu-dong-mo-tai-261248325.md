---
title: 'ProCal-Omni: Zero-Eviction Calibration for Duration-Driven Modality Starvation
  in Audio-Visual LLMs'
title_zh: ProCal-Omni：音视频大模型时长驱动模态饥饿的零驱逐校准方案
authors:
- Zhiruo Zhou
- Zelin Li
- Xiwen Chen
- Yinghao Wang
- Kangkang Dong
- Xiaojun Zhu
- Houde Liu
affiliations:
- 清华大学
- 武汉理工大学
- 上海交通大学
- 哈尔滨工业大学（深圳）
arxiv_id: '2612.48325'
url: https://arxiv.org/abs/2612.48325
pdf_url: https://arxiv.org/pdf/2612.48325
published: '2026-12-30'
collected: '2026-12-31'
category: Multimodal
direction: 多模态LLM推理 · 零KV驱逐模态校准
tags:
- Multimodal LLM
- KV Cache
- Inference Optimization
- Modality Alignment
- Triton
one_liner: 零调参单步无KV驱逐的音视频LLM模态校准方法，跨架构稳定提升极端时长场景精度
practical_value: '- 多模态商品短视频/广告理解场景可复用B-SPC校准逻辑：仅对占比少的模态的attention logit加固定偏移，无需重训即可缓解长短视频的双向模态饥饿问题，提升语义理解精度

  - 多模态Agent多轮会话场景可复用Prefix-Split SDPA方案：前缀KV完全保留无修改，支持共享前缀KV复用，多轮对话延迟较预填充阶段降低28倍，远优于KV
  eviction类方案

  - 低资源/端侧短视频理解场景可复用纯CPU PFA关键帧采样逻辑：基于语音基频和停顿选帧，无GPU开销，较音量采样方案的Hit@3提升10.44pp，匹配固定视觉token预算

  - 大模型推理优化可复用分层校准思路：仅校准前50%全局注意力层，不修改深层推理层，既保留模型原生推理能力，又降低优化实现复杂度'
score: 8
source: arxiv-cs.MM
depth: full_pdf
---

### 动机
音视频多模态LLM的token化存在天然不对称：音频token随时长线性增长，视觉token受固定帧预算限制，导致短视频中视觉token淹没稀疏语音信号，长视频中音频token占比过高挤压视觉表达，现有方案要么永久驱逐KV丢失后续上下文，要么多轮解码延迟提升3.66倍，要么仅能单向增强单一模态，无法覆盖双向模态饥饿场景。
### 方法关键点
1. 设计B-SPC双向softmax分区校准：根据音视频token比r，仅给少数派模态的pre-softmax logit加固定偏移∆cal，抵消数量差异带来的注意力偏差，完全保留多数派模态和文本token的相对排序
2. 仅校准前50%全局注意力层，深层推理层不做修改，避免破坏语言推理能力；通过Prefix-Split SDPA和Triton融合解码实现零KV驱逐，前缀KV完全不变，无额外持久显存开销，原生支持共享前缀KV复用
3. 短视频（r<1）场景配套纯CPU PFA帧分配器，基于语音基频和停顿特征选择和语音事件对齐的关键帧，不增加GPU开销，不突破原有视觉token预算
### 关键结果
跨Dense（Qwen2.5-Omni-7B）、Hybrid（Gemma-4-12B）、Sparse MoE（Qwen3-Omni-30B）三类架构，4个公开基准共7102条query测试：极端模态饥饿场景精度最高提升8.7pp，平衡场景无精度损失；GPU prefill开销<1.1%，30分钟视频解码开销<2%；多轮会话KV复用效率与原生模型一致，后续轮次精度较KV eviction类方案最高提升6.17pp。
**最值得记住的一句话**：多模态LLM的结构性模态失衡无需重训，仅通过推理阶段校准前半层注意力的少数派logit即可低成本解决，同时完全保留KV复用能力。
