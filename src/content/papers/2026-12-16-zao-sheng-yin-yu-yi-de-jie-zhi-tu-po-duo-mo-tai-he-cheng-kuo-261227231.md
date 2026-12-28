---
title: 'Noisy Latent Semantics Matter: Pushing the Reconstruction-Diffusability Frontier
  of VAEs for Multimodal Synthesis'
title_zh: 噪声隐语义的价值：突破多模态合成VAE的重建-扩散能力边界
authors:
- Shilong Zhang
- Shoufa Chen
- Yatai Ji
- Hui Ding
- Wei Peng
- Fanny Yang
- Lu Guo
- Mindi Yuan
- Wei Liu
- Ping Luo
affiliations:
- The University of Hong Kong
- Meta AI
- Meta Superintelligence Labs
arxiv_id: '2612.27231'
url: https://arxiv.org/abs/2612.27231
pdf_url: https://arxiv.org/pdf/2612.27231
published: '2026-12-16'
collected: '2026-12-28'
category: Multimodal
direction: 多模态生成 · VAE隐空间优化
tags:
- VAE
- Latent Diffusion
- Multimodal Synthesis
- Noisy Latent Alignment
- Representation Learning
one_liner: 通过噪声隐语义对齐方案NoLA VAE，大幅提升多模态生成的重建-扩散能力上限
practical_value: '- 电商商品图/短视频生成场景，可直接用NoLA VAE替换现有扩散模型的VAE模块，在不损失重建精度的前提下提升生成质量，降低生成瑕疵率

  - 多模态召回、多模态Semantic ID构建场景，可复用噪声隐态对齐思路，优化隐空间表征的同时兼顾可建模性与重建精度，解决现有trade-off问题

  - 跨模态Agent的多模态理解-生成链路隐空间统一，可遵循公开的表征目标选择原则，按需组合不同预训练表征对齐目标，提升对应模态的任务性能'
score: 7
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有VAE作为隐扩散模型核心组件，长期存在重建精度与扩散可建模性的两难困境，仅对齐干净隐态与预训练表征的现有方案优化空间有限。
### 方法关键点
噪声隐语义对齐（NoLA）框架引入语义去噪器，将不同噪声水平的隐态与预训练表征对齐，针对性解决信息盗用、高噪声偏置、干净目标混淆、通道不平衡4个核心障碍；同时建立表征目标选择原则，擅长特定理解任务的预训练表征可提升对应模态的扩散能力，支持多目标组合。
### 关键结果
NoLA VAE相较社区公开VAE，大幅提升图像、视频的重建-扩散能力上限，方案可自然扩展到语音等其他模态
