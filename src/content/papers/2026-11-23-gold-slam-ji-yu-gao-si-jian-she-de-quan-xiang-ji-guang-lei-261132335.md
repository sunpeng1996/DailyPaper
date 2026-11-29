---
title: 'GOLD-SLAM: Gaussian-splatting Omnidirectional LiDAR-Depth SLAM'
title_zh: GOLD-SLAM：基于高斯溅射的全向激光雷达深度SLAM系统
authors:
- Weicong Zhang
- Yuan Huang
- Yu Zheng
- Lin Chenxiao
- Yingying Li
- Lilong Fan
- Liangdong Zhuang
- Yufan Chen
- Ruiping Liu
- Junwei Zheng
affiliations:
- Hunan University
- Tsinghua University
- China Railway Construction Bridge Engineering Bureau Group Co., Ltd.
- Karlsruhe Institute of Technology
- University of Oxford
arxiv_id: '2611.32335'
url: https://arxiv.org/abs/2611.32335
pdf_url: https://arxiv.org/pdf/2611.32335
published: '2026-11-23'
collected: '2026-11-29'
category: Other
direction: 全向SLAM · 高斯溅射三维重建
tags:
- Gaussian-Splatting
- SLAM
- LiDAR
- 3D-Reconstruction
- Omnidirectional-Vision
- Dataset
one_liner: 解决全景相机与激光雷达视场不匹配问题，提出高精度全向高斯溅射SLAM系统及多场景测试数据集
practical_value: 主要是学术贡献，业务可借鉴点有限
score: 4
source: huggingface-daily
depth: abstract
---

### 动机
全景相机单帧可捕获近球形视场，但与LiDAR视场不匹配，成为依赖LiDAR深度先验的全景Gaussian splatting SLAM的核心技术瓶颈。
### 方法关键点
1. 球形域执行跟踪建图，利用LiDAR覆盖缺失区域的视觉跟踪特征优化位姿估计，兼顾高质量渲染与精准几何重建
2. 提出深度感知地图扩展与剪枝（DAEP）策略，解决增量建图时新观测表面覆盖不足、浮点伪影问题
3. 采集覆盖弱几何、高动态、全向、低光照、简单场景的无人机数据集WHOLE，拓展测试场景覆盖度
### 关键结果
- 相比现有全景基线，平均PSNR提升5.56-9.10 dB，平均Depth-L1降低71.9%-83.9%
- 16GB Jetson Orin NX嵌入式平台可实现在线运行，仅需牺牲少量重建精度
