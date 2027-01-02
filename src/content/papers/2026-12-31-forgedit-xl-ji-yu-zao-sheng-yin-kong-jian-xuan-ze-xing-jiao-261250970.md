---
title: 'Forgedit-XL: Selective Cross-Attention Forgetting from Noised Latents for
  Text-Guided Image Editing'
title_zh: Forgedit-XL：基于噪声隐空间选择性交叉注意力遗忘的文本引导图像编辑
authors:
- Shansi Han
- Richard Qi
- Chongji Chang
affiliations:
- Guangdong University of Technology
- VIVO
arxiv_id: '2612.50970'
url: https://arxiv.org/abs/2612.50970
pdf_url: https://arxiv.org/pdf/2612.50970
published: '2026-12-31'
collected: '2027-01-02'
category: Multimodal
direction: 多模态生成 · 文本引导图像编辑
tags:
- Diffusion Model
- SDXL
- Text-Guided Image Editing
- Cross-Attention
- Latent Space
one_liner: 基于SDXL的轻量文本引导图像编辑框架，有效平衡重建保真度与编辑灵活度
practical_value: '- 电商商品图批量修改场景可复用轻量训练策略：仅微调SDXL交叉注意力层投影参数，无需全量微调，大幅降低训练成本，可满足换背景、改款式等轻量化编辑需求

  - 商品图编辑可复用选择性遗忘策略：保留浅层编解码器权重锚定商品/模特主体ID，剪枝深层中间块提升编辑灵活度，避免主体特征漂移

  - 反向扩散初始化技巧可迁移：从原图噪声隐空间启动采样，结合源/目标文本token插值，兼顾原始布局保留与prompt对齐度'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有文本引导图像编辑方案难以平衡重建保真度与可编辑性，存在两大核心痛点：全量微调扩散模型易过拟合原图布局，导致非刚性编辑（如改姿态、视角、风格）失效；从纯高斯噪声启动反向扩散会引发主体ID漂移，破坏面部、服饰纹理等细粒度特征。
### 方法关键点
1. 基于冻参数SDXL构建框架，仅学习UNet全交叉注意力层的轻量参考投影参数，无全量微调成本
2. 推理侧执行选择性交叉注意力遗忘：剪枝深层中间块释放编辑灵活度，保留浅层编解码器非对称权重锚定主体特征
3. 反向扩散从原图的噪声隐空间初始化采样轨迹，通过源/目标文本嵌入的逐token插值实现编辑方向的精准调控
### 关键结果
在TEdBench基准集上，跨多类图像编辑任务实现了SOTA级的主体身份保留能力与Prompt对齐精度
