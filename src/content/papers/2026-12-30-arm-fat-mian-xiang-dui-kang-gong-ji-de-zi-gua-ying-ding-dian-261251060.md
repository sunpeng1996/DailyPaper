---
title: 'ARM-FAT: Adaptive veRtex Mixup Federated Adversarial Training Against Adversarial
  Attacks'
title_zh: ARM-FAT：面向对抗攻击的自适应顶点混合联邦对抗训练框架
authors:
- Eyüpcan Çelik
- Mehmet Kemal Güllü
affiliations:
- İzmir Bakırçay University, Türkiye
arxiv_id: '2612.51060'
url: https://arxiv.org/abs/2612.51060
pdf_url: https://arxiv.org/pdf/2612.51060
published: '2026-12-30'
collected: '2027-01-02'
category: Training
direction: 联邦学习 · 对抗攻击防御训练
tags:
- Federated Learning
- Adversarial Training
- Mixup
- Distributed Training
- Robustness
one_liner: 提出基于余弦相似度动态加权AVmixup损失的联邦学习对抗攻击防御方法ARM-FAT
practical_value: '- 联邦推荐/联邦广告跨端训练场景，可引入自适应加权AVmixup损失，低侵入提升模型对抗攻击鲁棒性，符合隐私合规要求

  - 分布式训练下平衡模型性能与鲁棒性，可复用余弦相似度动态调整混合损失系数的设计思路，无需额外标注成本

  - ARM-FAT兼容FedAvg、FedProx等主流联邦聚合算法，现有联邦推荐系统升级防御能力改造成本极低'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
联邦学习（FL）无需集中式数据池，适配数据隐私合规要求，但分布式异构的系统特性使其极易遭受对抗攻击，现有防御方案鲁棒性、通用性不足。
### 方法关键点
1. 基于AVmixup算法构建ARM-FAT防御框架，同时优化干净数据表征损失、鲁棒表征损失、动态加权AVmixup损失三类目标
2. 基于向量余弦相似度计算自适应系数，动态调整AVmixup损失权重，适配不同客户端的异构数据分布
### 关键结果
在MNIST、Fashion-MNIST、CIFAR-10、CIFAR-100共4个数据集，IID/非IID数据分布、不同客户端密度、FedAvg/FedProx聚合等多种场景下，ARM-FAT对全品类对抗攻击的防御效果全面优于现有SOTA基线或性能相当，可扩展性强
