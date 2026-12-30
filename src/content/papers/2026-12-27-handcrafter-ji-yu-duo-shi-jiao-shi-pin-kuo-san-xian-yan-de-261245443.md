---
title: 'HandCrafter: Monocular 3D Hand Motion Reconstruction with Multi-View Video
  Diffusion Priors'
title_zh: HandCrafter：基于多视角视频扩散先验的单目3D手部运动重建
authors:
- Zimu Zhang
- Chenghong Li
- Ziming Quan
- Lingwei Dang
- Wei Min
- Yebin Liu
affiliations:
- Tsinghua University
- South China University of Technology
- Shadow AI
arxiv_id: '2612.45443'
url: https://arxiv.org/abs/2612.45443
pdf_url: https://arxiv.org/pdf/2612.45443
published: '2026-12-27'
collected: '2026-12-30'
category: Other
direction: 计算机视觉 · 3D手部运动重建
tags:
- 3D Reconstruction
- Video Diffusion
- Monocular Vision
- Hand Motion
- Generative Prior
one_liner: 提出融合多视角扩散先验的生成式框架，解决遮挡场景下单目3D手部运动重建难题
practical_value: 主要是学术贡献，业务可借鉴点有限
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
单目视频3D手部运动重建在人手-物体交互（HOI）场景中受持续遮挡影响存在严重空间歧义，且高质量多视角HOI标注数据稀缺，制约模型性能与泛化性。

### 方法关键点
1. 引入生成式多视角框架：先用开源几何基础模型将输入单目视频warp生成空间对齐的不完整新视角，再经适配的视频扩散模型补全得到完整多视角表示，最终恢复手部运动；
2. 采用无裁剪重建方案：无需手部检测裁剪流程，基于稀疏2D关节锚点做空间定位，直接从跨视角扩散表示解码统一MANO参数；
3. 训练策略优化：混合少量多视角标注数据与大规模可扩展单目监督数据，扩充训练分布优化跨视角与时序建模能力。

### 关键结果
在重度遮挡场景下重建性能显著优于现有方案，在各类真实世界HOI场景中均具备强泛化能力。
