---
title: 'DocDUR-Net: Degradation-Aware Unified Document Image Restoration'
title_zh: DocDUR-Net：感知退化的统一文档图像修复网络
authors:
- Haowei Xu
- Peirong Zhang
- Xuhan Zheng
- Lianwen Jin
affiliations:
- South China University of Technology
arxiv_id: '2611.34860'
url: https://arxiv.org/abs/2611.34860
pdf_url: https://arxiv.org/pdf/2611.34860
published: '2026-11-25'
collected: '2026-11-29'
category: Other
direction: 文档图像修复 · 多退化统一自适应处理
tags:
- Document Image Restoration
- Degradation Perception
- Unified Model
- Adaptive Feature Fusion
- OCR Preprocessing
one_liner: 实现无需外部任务选择的自适应文档图像修复，性能优于现有统一修复方法
practical_value: '- 电商场景下用户/商家上传的小票、资质、售后凭证等OCR前处理阶段，可引入该框架替代多套单退化修复模型，大幅降低部署与维护成本

  - 退化感知模块(DPM)的设计思路可迁移至多模态内容理解的前置预处理链路，实现无需人工标注退化类型的自适应预处理

  - 框架支持自动/手动双模式，有明确退化类型先验时可切换手动模式，兼顾通用场景与特定高优场景（如模糊票据修复）的性能'
score: 4
source: arxiv-cs.CV
depth: abstract
---

### 动机
现实采集的文档图像常存在阴影、模糊、反光等多种退化，单退化修复方法需提前做模型选型，现有统一修复方案依赖外部任务选择，无法实现全自动化修复流程。
### 方法关键点
1. 设计DocDUR-Net，无需外部任务输入，直接从输入图像推导修复引导信号
2. 新增退化感知模块(DPM)提取退化表征、预测退化权重
3. 引入退化先验引导的自适应特征融合(DP-AFF)，融合可学习退化先验与输入提取的退化特征，将引导信息注入共享修复主干，同时支持自动、手动双模式
### 关键结果
在公开文档图像修复基准测试中，平均PSNR达29.405dB、SSIM达0.960，为当前统一修复方法最优，性能与单退化专属方法持平。
