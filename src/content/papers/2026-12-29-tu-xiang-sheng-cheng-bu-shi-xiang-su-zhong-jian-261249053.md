---
title: Image Generation Is Not Pixel Reconstruction
title_zh: 图像生成不是像素重建
authors:
- Kam Woh Ng
- Zhong Ken Hew
- Chee Seng Chan
affiliations:
- Independent Researcher
- Universiti Malaya
arxiv_id: '2612.49053'
url: https://arxiv.org/abs/2612.49053
pdf_url: https://arxiv.org/pdf/2612.49053
published: '2026-12-29'
collected: '2027-01-02'
category: Other
direction: 图像生成 · 分阶段生成架构优化
tags:
- ImageGeneration
- FlowMatching
- GenerativePrior
- EfficientGeneration
- RenderingOptimization
one_liner: 提出基于先生成场景再渲染细节的GiR图像生成框架，降算力同时提升生成质量
practical_value: '- 分阶段生成思路可直接迁移到电商商品图/营销文案生成场景：先确定核心结构（商品主体/文案核心信息），再渲染细节（纹理/措辞润色），大幅降低生成阶段token量，提升推理效率

  - 冻结上游主干模块、仅微调下游渲染/输出层的方案，可复用在多尺寸营销物料生成场景，大幅降低微调数据量与训练成本

  - 粗粒度表示做核心逻辑、细粒度模块做输出优化的拆分逻辑，可用于多模态推荐的召回排序链路，粗粒度特征做召回降低算力消耗，细粒度特征做精排保障匹配效果'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有隐空间图像生成器基于像素重建学习表征，保留过多图像专属细粒度细节，生成时token量大算力消耗高；而全局场景结构固定后，细细节存在大量合理实现空间，无需在先验阶段完全确定。
### 方法关键点
GiR生成框架遵循「先生成场景，后渲染细节」原则，复用单个冻结视觉编码器的两种输出：1）全局token+平均池化特征构成紧凑场景状态，用Flow Matching训练独立State Prior建模；2）未池化中间特征通过特征空间能量得分监督单步随机生成渲染器，支持单参考图生成多样化合理细节。
### 关键结果
- ImageNet-256上4×4粗粒度网格实现最优端到端生成FID，验证粗粒度先验+细粒度渲染的效果优势
- GiR-B达到2.31 FID，算力仅为SD-VAE单解码步骤的1/5
- 冻结State Prior仅微调渲染器4个epoch，ImageNet-512上FID达2.02
