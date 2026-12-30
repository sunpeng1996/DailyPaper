---
title: 'BaseQuant: High-Fidelity Quantisation for Local LLM Inference'
title_zh: BaseQuant：面向本地LLM推理的高保真量化方案
authors:
- Fabian Waschkowski
- Prabod Rathnayaka
- Steve Siu
- Kogul Srikandabala
- Isura Manchanayake
- Lukas Wesemann
affiliations:
- Base Compute, Melbourne, Australia
arxiv_id: '2612.45785'
url: https://arxiv.org/abs/2612.45785
pdf_url: https://arxiv.org/pdf/2612.45785
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: LLM本地推理 · 高保真量化优化
tags:
- Quantization
- Local-LLM
- LLM-Inference
- GGUF
- MoE
- KL-Divergence
one_liner: 提出面向本地LLM推理的高保真量化框架，同等体积下相比基准量化KL divergence最高降低81%
practical_value: '- 本地部署端侧LLM做推荐/Agent时，可直接复用BaseQuant开源的7款预量化模型，相比Unsloth等基准量化在Agent任务下误差最高降81%，减少多步推理误差累积

  - 自定义量化LLM时，可参考「按张量敏感度分配精度」的策略：FFN/路由专家用3-5bit，注意力投影/共享专家/循环参数保留8bit或BF16，兼顾体积和推理效果

  - 量化校准数据集要匹配实际部署场景：覆盖Agent工具调用、长文本、多语言等业务真实输入分布，避免量化后在特定业务场景下精度骤降

  - 业务侧如果用llama.cpp生态，可直接替换BaseQuant的GGUF格式量化模型，无需修改现有推理链路即可获得更高保真度'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
本地LLM推理是端侧Agent、隐私敏感推荐场景的核心技术路径，但现有量化方案的精度损失在Agent多步推理场景下会逐层累积，直接影响任务成功率；常规基准测试无法反映真实部署场景下的效果偏差，亟需高保真量化方案在压缩体积的同时，最小化与全精度模型的输出分布差异。
### 方法关键点
- 逐张量混合精度分配：不按模型统一设置位宽，占参量大头的FFN/路由专家用3-5bit（IQ4 XS/Q4 K等），注意力投影、共享专家、循环参数等敏感张量保留8bit或BF16，同层不同张量也可灵活分配精度
- 校准感知Rounding：结合llama.cpp的importance matrix权重调整 rounding 误差，BaseRT专属格式还可叠加GPTQ校准进一步降低偏差
- 场景匹配校准数据：校准集覆盖Agent工具调用、代码、长文本、多语言等本地部署常见输入分布，避免量化后业务场景精度骤降
### 关键实验
对比同体积下Unsloth、Aleph Alpha等主流基准量化方案，覆盖10类测试场景（Agent编码、工具调用、长上下文等），核心结果：Gemma 4 E4B-it的KL divergence较基准降81%，Bienenelfe-Mini降69%，Qwen4-35B-A3B、Qwen3.8-27B降15%；工具调用场景下Qwen3.8-27B误差较基准降22%；生成的GGUF格式可直接兼容现有llama.cpp生态，BaseRT专属格式推理速度比同体积GGUF快1.52倍。
### 核心结论
量化效果的核心是对齐业务部署场景的输入分布，而非追求通用基准测试分数，同体积下高保真量化可大幅降低Agent多步推理的误差累积。
