---
title: 'Change the Base, Change the Game: Rethinking Pan-sharpening'
title_zh: 换基即提效：全色锐化任务的思路重构与性能优化
authors:
- Jeonghyeok Do
- Geunhyuk Youk
- Munchurl Kim
affiliations:
- KAIST
arxiv_id: '2611.32002'
url: https://arxiv.org/abs/2611.32002
pdf_url: https://arxiv.org/pdf/2611.32002
published: '2026-11-23'
collected: '2026-11-29'
category: Other
direction: 计算机视觉 · 全色锐化图像重建
tags:
- Pan-sharpening
- Image Reconstruction
- Residual Learning
- Zero-shot Inference
- Efficient Training
one_liner: 提出无需训练的PanBase插值基，嵌入现有全色锐化网络即可提指标、平均加快4.4倍训练收敛
practical_value: '主要是计算机视觉领域学术贡献，电商/推荐/Agent核心业务可借鉴点有限，仅图像相关业务可参考：

  - 残差学习架构中可替换模糊初始基为融合多源信息的无训练高精度基，降低模型学习负担

  - 基于物理特性设计的闭式计算预处理模块可大幅加快模型收敛、提升零样本泛化能力'
score: 4
source: huggingface-daily
depth: abstract
---

### 动机
现有全色锐化（PS）网络普遍在4倍插值的模糊低分辨率多光谱（LRMS）输入基础上学习残差，仅通过残差校正融合全色（PAN）图像的清晰空间信息，初始基模糊导致模型学习负担大、收敛慢。
### 方法关键点
1. 基于传感器物理特性构造无训练的PanBase作为初始基，每个光谱带仅需估计9个闭式校准系数，同时融合PAN的空间细节与LRMS的光谱信息，满足传感器模糊下的LRMS观测一致性；
2. 仅需两步即可嵌入现有带全局残差跳接的骨干网络：替换跳接的初始基为PanBase、将其作为额外输入拼接。
### 关键结果
在WorldView-3、QuickBird、高分2号数据集上大部分降分辨率/全分辨率指标提升，训练收敛平均加快4.4倍；在WorldView-2上零样本测试时，PanBase无需目标传感器拟合或神经优化即可达到有竞争力的重建效果。
