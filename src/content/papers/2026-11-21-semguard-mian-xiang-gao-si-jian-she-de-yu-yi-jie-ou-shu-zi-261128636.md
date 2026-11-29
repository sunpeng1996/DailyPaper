---
title: 'SemGuard: Semantics-Decoupled Watermarking for Gaussian Splatting'
title_zh: SemGuard：面向高斯溅射的语义解耦数字水印方法
authors:
- Yingying Shi
- Zhong Zhou
- Bin Zhou
arxiv_id: '2611.28636'
url: https://arxiv.org/abs/2611.28636
pdf_url: https://arxiv.org/pdf/2611.28636
published: '2026-11-21'
collected: '2026-11-29'
category: Other
direction: 3D资产版权保护 · 数字水印
tags:
- DigitalWatermarking
- GaussianSplatting
- CLIP
- SemanticDecoupling
- 3DAssetProtection
one_liner: 提出语义解耦水印框架SemGuard，解决CLIP引导高斯溅射水印提取的场景语义干扰问题
practical_value: '- 电商3D商品/数字藏品的版权保护可复用该语义解耦思路，降低商品本身语义对水印提取的干扰

  - 渐进式干扰训练 curriculum 可迁移到其他多模态水印任务，提升解码器鲁棒性

  - 预训练后冻结解码器跨资产复用的架构，可降低批量3D资产加水印的计算成本'
score: 6
source: arxiv-cs.MM
depth: abstract
---

### 动机
Gaussian Splatting是高保真3D/4D场景渲染的高效方案，随着3D资产商业化共享普及，版权保护需求迫切；现有CLIP引导的高斯水印方案仅用文本预训练通用解码器，未考虑水印提取时的场景依赖语义干扰，鲁棒性不足。
### 方法关键点
1. 提出SemGuard语义解耦水印框架，预训练阶段融合消息相关CLIP文本特征、未加水印场景的消息无关视觉特征，构造可控语义干扰的训练样本；
2. 采用渐进式语义干扰课程学习，逐步提升视觉特征权重，让解码器先学习稳定消息表示，再适配强语义干扰场景；
3. 固定消息长度和语义图像池完成预训练后，解码器可冻结复用在语义覆盖范围内的所有高斯资产，无需重复训练。
### 关键结果
在静态/动态高斯溅射资产测试集上，水印提取可靠性达标同时渲染保真度优于基线方案；静态资产测试中，抗裁剪、压缩等图像空间失真的鲁棒性显著提升。
