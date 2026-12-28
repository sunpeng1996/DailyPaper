---
title: 'WorldVerse: Any Views To Compose, One World To Traverse'
title_zh: 《WorldVerse：支持任意视图组合与全局遍历的通用世界模型》
authors:
- Yuxue Yang
- Chenjie Cao
- Yisu Zhang
- Xuhui Zuo
- Yuyang Yin
- Junta Wu
- Lue Fan
- Chunchao Guo
- Tengfei Wang
- Zhaoxiang Zhang
affiliations:
- 中国科学院大学人工智能学院
- 中国科学院自动化研究所
- 腾讯混元
arxiv_id: '2612.39578'
url: https://arxiv.org/abs/2612.39578
pdf_url: https://arxiv.org/pdf/2612.39578
published: '2026-12-22'
collected: '2026-12-28'
category: Multimodal
direction: 3D世界模型 · 跨视图生成
tags:
- Diffusion Model
- World Model
- Novel View Synthesis
- Positional Encoding
- 3D Generation
one_liner: 基于视频扩散的通用世界模型，实现一致跨视图生成与灵活相机控制
practical_value: '- 可借鉴RankRoPE编码思路，优化3D商品多视角生成的空间一致性，提升AR试穿/试看的视角切换流畅度

  - 逐帧VAE+双向联合注意力解耦视图与序列的设计，可复用在商品短视频多片段自由拼接生成场景，降低计算开销

  - 统一3D渲染注入先验的方案可补全商品稀疏拍摄视角下的缺失视图，减少3D商品建模的素材采集成本'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有视图类生成模型无法保障轨迹平滑，轨迹类视频模型存在过渡帧算力浪费、跨路线/重访一致性差问题，难以支撑3D世界灵活遍历需求。
### 方法关键点
1. 逐帧VAE隐层搭配双向联合注意力，解耦视图与序列剪辑，单遍即可生成离散/连续/混合布局视图；
2. Rank-Based Rotary Positional Encoding (RankRoPE)用位姿排名替代帧索引，保障轨迹平滑、排列不变性与重访空间记忆；
3. 统一3D渲染引导模块注入点云/3D Gaussian Splatting (3DGS)先验+Plücker射线，仅用相机训练即可保留未观测/损坏区域的生成先验；额外适配4步自回归变体支持流式长时序探索。
### 关键结果
在单图探索（精确相机控制+空间记忆）、稀疏视角新视图合成、3DGS增强三类任务上性能达到SOTA。
