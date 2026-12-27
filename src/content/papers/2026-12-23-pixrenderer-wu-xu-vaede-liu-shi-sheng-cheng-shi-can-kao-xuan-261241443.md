---
title: 'PixRenderer: VAE-Free Streaming Generative Reference Rendering'
title_zh: PixRenderer：无需VAE的流式生成式参考渲染框架
authors:
- Guian Fang
- Dongyue Lu
- Shengju Qian
- Hanlin Chen
- Dixuan Lin
- Junchao Huang
- Lutao Jiang
- Yuchao Gu
- Xin Wang
- Mike Zheng Shou
affiliations:
- NUS
- LIGHTSPEED
- CUHK(SZ)
- SLAI
- HKUST(GZ)
arxiv_id: '2612.41443'
url: https://arxiv.org/abs/2612.41443
pdf_url: https://arxiv.org/pdf/2612.41443
published: '2026-12-23'
collected: '2026-12-27'
category: Other
direction: 生成式渲染 · 无VAE流式推理优化
tags:
- Generative Rendering
- Streaming Inference
- VAE-Free
- Efficient Generation
- Real-Time Rendering
one_liner: 提出5B参数无VAE流式生成参考渲染器，同等画质下速度翻倍、显存减半、响应延迟降2.3倍
practical_value: '- 去除推理链路冗余VAE模块的设计思路，可迁移到生成式推荐的多模态内容生成场景，直接实现推理提速、显存占用降低

  - 上下文结构编码跨denoising步复用的trick，可复用在LLM4Rec流式输出、RAG多轮生成场景，减少重复计算开销

  - 时序特征融合保障输出一致性的方法，可用于电商商品短视频生成、广告素材流式生成场景，降低画面抖动'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有生成式参考渲染器依赖3D VAE，存在推理延迟高、参考颜色泄露、解码速度慢于少步denoising速度的问题，无法满足交互式场景低延迟、高可控的需求。
### 方法关键点
1. 设计VAE-Free In-Context Structure Conditioning机制，对随机变色的参考图编码几何特征，跨denoising步骤复用编码结果，支持用户自定义参考贴合度，可蒸馏到4步推理；
2. 提出Feature-Coupled Streaming Decoder，用2D卷积将冻结主干的内部特征直接映射到像素，跨时间融合特征保障运动流畅性。
### 关键结果
同等画质下，单GPU运行速度提升1倍，峰值显存降低近50%，响应速度快2.3倍；双工作站GPU下可达25.65FPS实时渲染，在通用渲染、长时序生成、几何冲突控制任务上均优于同规模流式渲染器。
