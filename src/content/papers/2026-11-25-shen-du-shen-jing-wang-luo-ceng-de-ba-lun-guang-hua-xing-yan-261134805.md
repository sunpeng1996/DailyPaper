---
title: Barron Smoothness for Layers in Deep Neural Networks
title_zh: 深度神经网络层的巴伦光滑性研究
authors:
- G. Welper
affiliations:
- School of Mathematical and Statistical Sciences, University of Texas Rio Grande
  Valley
arxiv_id: '2611.34805'
url: https://arxiv.org/abs/2611.34805
pdf_url: https://arxiv.org/pdf/2611.34805
published: '2026-11-25'
collected: '2026-11-29'
category: Other
direction: 深度神经网络近似理论 · Barron范数推广
tags:
- Barron-Norm
- DNN-Approximation
- Optimization-Landscape
- Deep-Learning-Theory
- Finite-Width-Network
one_liner: 提出逐层推广的Barron范数刻画DNN近似误差，给出优化地形局部极小等分布判定准则
practical_value: 主要是学术贡献，业务可借鉴点有限
score: 4
source: arxiv-cs.LG
depth: abstract
---

### 动机
现有浅层神经网络的Barron范数近似误差理论体系成熟，但深层网络对应的量化分析框架仍缺失，无法精细刻画深层网络的近似能力边界与优化特性。
### 方法关键点
1. 将DNN近似误差拆解为两步求解：先确定每层最优无限宽极限，再对所有层做最优离散化得到有限尺寸网络；
2. 对Barron范数做逐层推广，在期望意义下等价刻画有限宽网络离散化阶段的近似误差；
3. 借鉴自适应样条、有限元领域的等分布原理分析DNN的优化地形。
### 关键结果
1. 期望下有限宽网络近似误差平方与逐层Barron范数平方成正比，与网络宽度m成反比；
2. 证明DNN优化地形的局部极小值满足等分布准则。
