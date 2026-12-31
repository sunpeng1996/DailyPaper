---
title: 'Train Short, Draft Long: Extending the Prediction Horizon of Block Diffusion
  Drafters'
title_zh: 短训长生：扩展块扩散草稿模型的预测窗口
authors:
- Jiahao Kuang
- Yuanbin Wu
- Tao Ji
affiliations:
- East China Normal University
- Fudan University
arxiv_id: '2612.47706'
url: https://arxiv.org/abs/2612.47706
pdf_url: https://arxiv.org/pdf/2612.47706
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM推理 · 投机解码加速
tags:
- Speculative Decoding
- Attention Mask
- Block Diffusion
- Inference Acceleration
- Extrapolation
one_liner: 提出无需训练的DStretch注意力掩码，扩展块扩散草稿模型的预测窗口，提升投机解码速度
practical_value: '- 生成式推荐、Agent工具调用、商品文案生成等场景的LLM推理链路可直接复用DStretch掩码设计，无需重训现有块级并行草稿模型即可提升推理吞吐、降低响应延迟

  - 训练资源有限的场景可采用「短块训练+DStretch推理扩展」方案，5-token块训练的DSpark加2位扩展即可达到7-token训练模型99.23%的效果，单步训练FLOPs降20%，大幅降低落地成本

  - 长序列生成场景可搭配Delayed Stretch变体，延迟2层插入扩展槽可保留83%以上的性能增益，同时减少20%的推理计算量'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
块扩散型并行草稿模型是投机解码的主流方案，可单步生成固定长度的token块，大幅降低大模型推理延迟，但训练时固定的块大小会限制推理时的单步预测token数，直接追加mask的naive扩展会破坏原生块的预测效果，导致平均接受长度下降，现有方案需要重训才能调整预测窗口，落地成本高。

### 方法关键点
- 设计因果扩展注意力掩码：原生块内保留双向注意力且完全不可见扩展位，每个扩展位仅可访问整个原生块、更早的扩展位和自身，完全避免新增位置对已有预测的干扰
- 完全训练无关：仅修改推理时的注意力掩码即可实现预测窗口扩展，无需改动原有模型的权重和训练流程
- 可选Delayed Stretch优化：前d层仅处理原生块，第d层再复制原生最后一位的隐藏状态初始化扩展槽，进一步降低推理计算量

### 关键结果
在SPEED-Bench数据集上测试Qwen3-4B/8B搭配DSpark/DFlash草稿模型：
- 从7token扩展到14token时，DStretch比naive双向扩展的平均接受长度高9.59~15.95%，比原生7-token方案高3.17~7.38%
- 5-token块训练的DSpark模型用DStretch扩展2位，可达到7-token训练模型99.23%的平均接受长度，单步训练FLOPs降低约20%
- Delayed Stretch延迟2层插入扩展槽，可节省20%的查询计算量，同时保留83~88%的性能增益

最值得记住的一句话：无需重训的注意力掩码设计即可充分挖掘块扩散草稿模型的泛化能力，实现「短训长生」的推理效率提升。
