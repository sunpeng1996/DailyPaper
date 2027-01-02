---
title: 'More Steps Do Not Help: Overcoming Sampling Bias in Time-Series Diffusion
  Models'
title_zh: 步数越多效果未必越好：解决时序扩散模型的采样偏差问题
authors:
- Du Yin
- Estrid He
- Julián Jerónimo Bañuelos
- Yang Yang
- Feng Hu
- Yuchen Luo
- Yue Tan
- Hao Xue
- Stephan Sigg
- Flora Salim
affiliations:
- University of New South Wales
- RMIT University
- Aalto University
- Griffith University
- Hong Kong University of Science and Technology (Guangzhou)
arxiv_id: '2612.50395'
url: https://arxiv.org/abs/2612.50395
pdf_url: https://arxiv.org/pdf/2612.50395
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: 时序扩散模型 · 采样偏差校准
tags:
- Diffusion Model
- Time Series
- Sampling Bias
- Calibration
- Fast Sampling
one_liner: 提出无额外推理开销的FMC/FMC+校准方法，解决时序扩散采样偏差，20步性能远超长步长采样
practical_value: '- 电商场景生成用户行为时序、交易时序做数据增强时，可直接复用FMC校准逻辑，无需重训现有扩散模型即可大幅提升生成样本质量

  - 扩散模型做生成式推荐（如用户未来消费序列生成、时序营销文案生成）的低延迟采样场景，20步加FMC即可替代数百步采样，大幅降低推理成本

  - 合成时序的评估可复用本文的均值、功率谱校验方法，提前发现生成样本的分布漂移问题，无需等待下游A/B测试'
score: 6
source: arxiv-stat.ML
depth: abstract
---

### 动机
时序扩散模型快速采样器宣称20步即可媲美数百步长采样，但实测发现无论快速还是长步长采样器，生成结果均偏离真实数据的均值与功率谱，核心原因是采样过程中状态脱离训练时的加噪数据分布。

### 方法关键点
提出Forward-Marginal Calibration（FMC）：无需重训模型，也不增加单样本推理步数，仅在采样过程中把状态拉回训练数据的已知边际分布即可校正漂移；FMC+额外补充最终输出的校正步骤。

### 关键结果
20步采样下，FMC在4类时序扩散模型上相对全步长确定性采样器，Context-FID相对降低60%~74%；在110个新训模型上，FMC+相对未校准采样器的Context-FID降低59%。
