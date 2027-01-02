---
title: 'WorldRW: Consistent Long-Range World Generation by Learning to Read and Write
  an Online 3D Gaussian Scene'
title_zh: WorldRW：基于在线3D高斯场景读写的长程一致世界生成
authors:
- Jiahua Dong
- Shuai Tang
- Yu-Xiong Wang
affiliations:
- University of Illinois Urbana-Champaign
- Google
arxiv_id: '2612.51197'
url: https://arxiv.org/abs/2612.51197
pdf_url: https://arxiv.org/pdf/2612.51197
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: 3D世界生成 · 3D高斯场景读写
tags:
- 3D Gaussian Splatting
- World Model
- Video Generation
- 3D Reconstruction
- Memory Mechanism
one_liner: 采用可读写统一3D高斯场景作为记忆，实现长程一致的可控视角视频世界生成
practical_value: '- 可修正显式记忆的设计思路可迁移到长序列推荐的用户记忆模块，通过重叠内容回改解决早期误差累积问题，提升长周期推荐一致性

  - 闭环读写+误差修正的训练范式可复用在生成式推荐的RAG记忆库更新流程，避免旧错误信息被重复调用，提升生成内容准确率

  - 轻量蒸馏方案可落地到3D商品预览、AR导购场景，在保证3D内容一致性的前提下将推理速度提升到业务可用的帧率'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有视频世界模型基于单图生成长程可控探索视频时，生成内容一致性差，传统记忆模块无显式场景表示，早期引入的误差无法修正，长序列生成效果退化严重。
### 方法关键点
1. 采用统一3D高斯场景作为核心记忆，兼具显式3D先验、可微渲染、可直接修正的特性；
2. 前馈场景更新器写入新生成片段的同时，修正重叠区域的早期内容；
3. 闭环训练生成器，读取场景布局的同时修复局部误差而非复现错误，生成过程可直接输出可交互3D场景。
### 关键结果
DL3DV基准下重访LPIPS仅为SOTA的1/2，FID也为最低；RealEstate10K等数据集一致性、真实感均优于现有SOTA，跨域场景下优势保持；蒸馏4步学生模型可在7fps下保持效果，单独更新器性能超过现有在线前馈3D高斯重建方法。
