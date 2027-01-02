---
title: 'ByteHand: How Many Bytes Do We Need for 2D Hand Pose Estimation?'
title_zh: ByteHand：极小存储开销的2D手部姿态估计方法
authors:
- Daniel Sungho Jung
- Kyoung Mu Lee
affiliations:
- IPAI, Seoul National University
- Dept. of ECE & ASRI, Seoul National University
arxiv_id: '2612.47693'
url: https://arxiv.org/abs/2612.47693
pdf_url: https://arxiv.org/pdf/2612.47693
published: '2026-12-29'
collected: '2027-01-02'
category: Other
direction: 端侧极小存储AI模型优化
tags:
- EdgeAI
- ModelCompression
- 2DPoseEstimation
- LowResource
- OnDeviceInference
one_liner: 通过滤波器复用、局部坐标优化实现千字节级存储的2D手部姿态估计
practical_value: '- 电商AR试穿、手势互动导购等端侧场景可复用滤波器旋转反射复用思路，大幅降低端侧模型存储开销

  - 端侧轻量化模型设计可借鉴「特征跨变换复用、下游任务分模块轻量优化」的思路，在KB级存储约束下保障核心效果

  - 极小存储端侧模型设计需将推理代码占用纳入总预算，避免仅优化参数量忽略实际部署的空间开销'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
智能眼镜等可穿戴设备本地多任务并行时存储资源极其紧张，现有轻量化手部姿态估计方案仅优化模型参数量，未将推理代码占用纳入总存储预算，实际端侧部署空间开销仍过高，无法适配KB级存储约束的手势交互场景。
### 方法关键点
1. 基于循环相关机制实现外观滤波器在旋转、反射维度的复用，无需为不同手部姿态学习独立特征，大幅压缩所需参数量
2. 单独对每个手指进行打分，在局部骨骼坐标下优化关节点位置，降低坐标回归任务的参数需求
3. 总存储预算同时覆盖模型权重与推理代码，保障端侧部署的实际空间开销可控
### 关键结果
在FreiHAND标准数据集上测试：仅1017字节总存储（含代码和权重）时PCK@0.1指标达33.07%；16374字节总存储时PCK@0.1达55.44%，可支撑基础手势交互需求
