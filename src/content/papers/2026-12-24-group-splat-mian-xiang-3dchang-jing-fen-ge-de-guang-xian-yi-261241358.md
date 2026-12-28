---
title: 'Group-Splat: Ray-Consistently Quantized Gaussian Features for 3D Scene Segmentation'
title_zh: Group-Splat：面向3D场景分割的光线一致性量化高斯特征方法
authors:
- Gilhan Park
- Tae-Young Kim
- SuBeen Lee
- Sanghoon Han
- Jae-Pil Heo
affiliations:
- Sungkyunkwan University
- LG Electronics AI Lab
arxiv_id: '2612.41358'
url: https://arxiv.org/abs/2612.41358
pdf_url: https://arxiv.org/pdf/2612.41358
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 3D场景分割 · 3D高斯喷溅优化
tags:
- 3D_Gaussian_Splatting
- Feature_Quantization
- 3D_Segmentation
- Pseudo_Label
- Codebook_Learning
one_liner: 提出带码本量化、光线同组约束和抗噪目标的3DGS分割框架，解决伪标签冲突与特征混合问题
practical_value: '- 带正交约束的可学习码本特征量化思路，可迁移到推荐多视图标签冲突场景，强制用户/物品特征归属单一语义簇，缓解特征漂移

  - 同路径特征同组约束的思路，可用于缓解推荐多阶段召回、排序链路特征融合时的混合降质问题

  - 噪声鲁棒训练目标可复用在基于伪标签/弱监督的推荐模型训练流程，降低低成本标注噪声的负面影响'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
基于3D Gaussian Splatting（3DGS）的3D场景分割方案依赖零-shot跟踪模型生成的2D伪标签做监督，核心存在两个痛点：一是伪标签跨视图一致性差，同一物体在遮挡、视角切换场景下易被分配不同实例ID，冲突的监督信号导致高斯特征无法收敛到单实例表示；二是光线方向α-blending操作会混合不同高斯的特征，生成判别性不足的像素表示。
### 方法关键点
1. 引入带正交约束的可学习码本，将每个高斯特征向量量化到最近原型，强制高斯归属单一语义组，避免收敛到模棱两可的中间表示；
2. 新增光线内高斯同组约束，减少渲染阶段的特征混合，缓解像素特征降质问题；
3. 设计噪声鲁棒训练目标，降低伪标签噪声对训练过程的干扰。
### 关键结果
在3D场景分割任务上达到SOTA性能，对噪声伪标签的鲁棒性显著优于现有基线方案。
