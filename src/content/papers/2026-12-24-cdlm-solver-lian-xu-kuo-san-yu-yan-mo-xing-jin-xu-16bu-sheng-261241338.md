---
title: 'CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand
  Tokens in 16 Steps'
title_zh: CDLM-Solver：连续扩散语言模型仅需16步生成千词文本
authors:
- Mingzhi Zhang
- Weijian Luo
- Tianyang Hu
- Jun S. Liu
affiliations:
- Polyadic Research Group
- Peking University
- Xiaohongshu Dots Studio
- The Chinese University of Hong Kong, Shenzhen
- Tsinghua University
arxiv_id: '2612.41338'
url: https://arxiv.org/abs/2612.41338
pdf_url: https://arxiv.org/pdf/2612.41338
published: '2026-12-24'
collected: '2026-12-27'
category: LLM
direction: 扩散大语言模型 · 推理采样优化
tags:
- Continuous Diffusion LM
- Training-free Sampling
- Parallel Generation
- Inference Optimization
- NFEs Reduction
one_liner: 免训练CDLM采样器，16步生成1024token，比原生1024步快45倍且质量更优
practical_value: '- 电商推荐文案、商品标题批量生成等扩散式生成场景，可直接复用该训练-free采样优化方案，无需重训模型即可大幅降低推理延迟、提升生成质量，适配线上高吞吐需求

  - 跨token依赖强化的trick（预测值外推+噪声投票修正）可迁移到扩散式生成推荐（如用户兴趣序列生成、召回候选项生成）的采样环节，减少商品与文案不匹配、推荐结果逻辑矛盾等问题

  - 集中计算在commitment window的思路可复用在所有迭代式生成任务的推理优化上，跳过无效计算阶段，进一步压缩线上推理成本

  - 采样阶段的composition projection防重复方法，可直接套用到生成式推荐的文案/话术生成场景，降低重复推荐、重复话术的用户体验问题'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
连续扩散语言模型（CDLM）支持并行文本生成，推理步数不随序列长度增长，但原生采样器存在token间依赖被低估、生成文本错配多、步数多延迟高的问题，单纯增加积分步长提升有限，还会升高重复率，亟需免训练的高效采样方案释放预训练CDLM的生成潜力。

### 方法关键点
- 训练-free采样优化，仅修改采样流程不改动预训练权重：通过外推模型预测值变化强化跨位置反馈，放大兼容token组合的偏好、抑制错配组合
- 定位commitment window：仅在token间影响强、跨位置反馈有效的噪声区间集中做模型推理，跳过无效计算阶段
- 两项校正策略：噪声投票撤回降低初始随机噪声的过度影响，composition projection限制跨位置过度复制，降低重复率
- 兼容带self-conditioning和不带self-conditioning的两类CDLM（LangFlow、FLM）

### 关键结果
在LangFlow、FLM两个预训练CDLM，OpenWebText、LM1B两个数据集上验证：16 NFEs下生成1024token文本，比原生1024步采样快45倍，Gen-PPL降低33%~57%，同时样本熵更高，盲测LLM评判显著优于原生采样，效果甚至超过有监督训练的少步学生模型。

> 最值得记住的一句话：预训练扩散语言模型的生成潜力远未被原生采样器释放，仅优化采样流程强化跨token依赖，就能同时实现推理成本下降与生成质量提升
