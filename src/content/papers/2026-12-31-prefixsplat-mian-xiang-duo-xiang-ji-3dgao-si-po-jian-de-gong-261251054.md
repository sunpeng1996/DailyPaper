---
title: 'PrefixSplat: Shared Level of Detail for Multi-Camera Gaussian Splatting'
title_zh: PrefixSplat：面向多相机3D高斯泼溅的共享细节层次算法
authors:
- Cosmin Bararu
arxiv_id: '2612.51054'
url: https://arxiv.org/abs/2612.51054
pdf_url: https://arxiv.org/pdf/2612.51054
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: 3D高斯泼溅 · 无训练渲染优化
tags:
- 3D Gaussian Splatting
- Level of Detail
- Multi-Camera Rendering
- Training-Free
- Real-Time Rendering
one_liner: 提出无需训练的多相机共享3D高斯泼溅细节层次方法，同等渲染开销下提升细节保留度
practical_value: 主要是学术贡献，聚焦3D实时渲染领域，面向电商/推荐/Agent业务可借鉴点有限
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有多相机3D高斯泼溅细节层次（LoD）方案存在需逐场景重训、多级别独立存储、全局截断损失细节的缺陷，无法匹配自动驾驶、无人机等场景下多镜头同时渲染城市场景的需求。
### 方法关键点
1. 无训练架构，按空间块对原始splat单次排序；
2. 各相机从块起始位置读取splat、按需终止，长请求天然覆盖短请求，实现单场景多相机共享；
3. 每块配备4字节下凸包摘要指导精度升级决策，采用颜色+覆盖度规则做splat选择。
### 关键结果
- 同等每块数量下，四相机测试相对PRoGS在9组场景+镜头组合中感知误差均更低；
- 共享范围方案比独立层级存储减少25.7~29.8%的独立原始记录；
- 同等瓦片限制下比屏幕密度法误差平均降低25.9%（标准场景）、12.8%（城市场景）；
- 单NVIDIA L40S卡上11路同步4K相机渲染中位数帧率达51~52FPS
