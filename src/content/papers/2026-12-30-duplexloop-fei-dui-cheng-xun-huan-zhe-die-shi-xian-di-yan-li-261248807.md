---
title: 'Listen Deep, Speak Fast: Folding Looped Language Models for Full-Duplex Spoken
  Dialogue'
title_zh: DuplexLoop：非对称循环折叠实现低延迟高推理全双工语音对话
authors:
- Shuxin Zhuang
- Wenpeng Zhang
- Changyi Ma
- Runsheng Yu
affiliations:
- City University of Hong Kong
- Jilin University
- Hong Kong University of Science and Technology
arxiv_id: '2612.48807'
url: https://arxiv.org/abs/2612.48807
pdf_url: https://arxiv.org/pdf/2612.48807
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: 大模型推理优化 · 全双工语音对话
tags:
- LoRA
- KV Cache
- Inference Acceleration
- Looped LLM
- Full-Duplex Dialogue
one_liner: 提出非对称循环折叠框架，在保留推理精度前提下将全双工语音对话解码速度提升4倍
practical_value: '- 搜推场景可复用非对称计算范式：离线召回/用户建模阶段用多轮循环提升特征精度，在线推理阶段用折叠LoRA压缩延迟，适配离线在线分治的架构特性

  - Fold-LoRA轻量适配方案可直接迁移：仅用4%参数量即可对齐多轮循环计算效果，比全量微调成本低、上线速度快，适合多场景快速迭代

  - 双KV缓存+融合重放策略可复用在多轮对话Agent、实时客服等场景，避免跨轮状态漂移，额外开销仅1-2ms几乎可忽略

  - 低延迟要求的实时场景（如直播话术生成、实时推荐理由生成）可参考动态选型逻辑：短latency预算用单折叠，宽松预算用双折叠平衡效果与速度'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
全双工语音对话需要同时满足实时响应与复杂推理能力，循环LLM通过共享层重复计算加深隐式推理效果，但自回归解码时每生成一个token都要跑完所有循环步，延迟陡增4倍；直接降低说话阶段循环深度会导致推理精度暴跌至1%，现有early exit、蒸馏等方案均无法兼顾精度与延迟。
### 方法关键点
- 非对称计算拆分：听音阶段跑4轮全循环提取深度语义，直接复用深度音频KV cache供给说话阶段，避免重复计算
- Fold-LoRA适配器：仅在注意力、FFN层添加轻量LoRA（总参占比4%），将多轮循环计算压缩至1-2轮前向传播，对齐全循环输出分布
- 融合重放机制：维护双KV缓存，每轮对话边界将折叠生成的回复与下一轮输入音频融合做一次全循环预填充，避免跨轮状态漂移
### 关键结果
基于1.4B、2.6B Ouro系列循环LLM测试，对比非循环LLaMA-Omni2、原生循环模型、early exit等基线：单轮折叠实现约4倍解码提速，首音频响应时间减半，推理精度仅比原生4循环低4.4pp；双轮折叠实现约2倍解码提速，精度差缩小至0.4pp；低延迟预算下，单轮折叠的Spoken GSM8K精度反超原生4循环模型。
> 最值得记住：对于计算流程存在天然不对称性的场景，分阶段做针对性优化，往往能在几乎无损精度的前提下获得数量级的延迟收益
