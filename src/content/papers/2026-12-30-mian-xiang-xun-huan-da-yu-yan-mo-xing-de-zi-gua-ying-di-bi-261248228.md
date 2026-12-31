---
title: 'Not Every Loop Needs Every Bit: Adaptive Low-Bit Reuse for Looped Language
  Models'
title_zh: 面向循环大语言模型的自适应低比特复用量化方法EchoQuant
authors:
- Xiangyang Yin
- Xingyu Liu
- Yulu An
affiliations:
- New York University
arxiv_id: '2612.48228'
url: https://arxiv.org/abs/2612.48228
pdf_url: https://arxiv.org/pdf/2612.48228
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: 循环LLM · 低比特量化 · 推理加速
tags:
- Looped-LLM
- Quantization
- Inference-Acceleration
- Weight-Reuse
- Low-Bit
one_liner: 提出EchoQuant自适应复用循环Transformer权重低比特修正值，大幅降低解码内存开销与延迟
practical_value: '- 业务中使用循环架构LLM做Agent推理、生成式推荐文案的场景，可直接复用EchoQuant策略，在精度损失<0.5pp的前提下降低小batch解码延迟1.2~2.8x，适配线上低延迟要求

  - 4bit权重重拆为高3位+低1位的思路可迁移到普通Transformer的KV cache、模型权重压缩场景，针对重复访问的权重块复用低比特修正值，缓解内存带宽瓶颈

  - 自适应锚点调度无需重新量化即可切换精度-速度trade-off，可在业务高峰用低读比特保延迟，低峰用全比特保效果，适配动态流量需求'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
循环Transformer（Looped LLM）通过重复调用共享权重块提升推理精度，无需新增参数量，但小batch场景下反复读取共享权重会导致解码内存-bound；传统固定比特量化无法灵活平衡读取开销与精度，需要在固定量化权重、固定循环次数的前提下降低权重读取开销。

### 方法关键点
- 权重拆分：将4-bit量化权重拆分为高3位基础权重和低1位修正权重，观测到低1位对层输出的贡献在连续循环间相似度超过90%，可跨循环复用
- 自适应锚点选择：校准阶段选少数锚点循环读取全部4bit权重，其余循环仅读高3位，复用最近锚点的低1位修正值，最小化与全精度模型的KL散度
- 层粒度复用决策：每层单独判断复用低比特修正的误差是否小于省略低比特的误差，仅在收益高的层开启复用
- 定制GPU kernel：缓存锚点的层输入输出，仅用1次矩阵乘法完成复用计算，无需额外读取低比特权重

### 关键实验
在4款主流循环LLM（Ouro-2.6B、Huginn、Dory1.0-4B、Inkling-2-Mini）上测试，覆盖RTN、GPTQ、LoopQuant三种量化方法，对比Marlin、Humming等基线：
1. 2个锚点配置下平均降低13.7%的共享权重读取量，平均精度仅下降0.33pp
2. 单batch解码速度最高达3-bit Humming的2.80x，平均提速1.48x
3. 仅1个锚点时，仅需3%~10%的额外读取开销即可填补3-bit到4-bit量化间50%+的精度gap

**最值得记住的一句话**：循环架构下模型权重的存储精度和每轮读取精度无需绑定，少量锚点读取+跨轮低比特复用可以用极小精度损失换得大幅内存开销降低
