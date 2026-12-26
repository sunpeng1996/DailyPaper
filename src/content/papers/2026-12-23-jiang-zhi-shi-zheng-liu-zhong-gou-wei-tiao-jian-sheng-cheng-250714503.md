---
title: Knowledge Distillation as Conditional Generation
title_zh: 将知识蒸馏重构为条件生成任务的新框架CondKD
authors:
- Jiequan Cui
- Beier Zhu
- Qingshan Xu
- Pengguang Chen
- Bei Yu
- Hanwang Zhang
- Richang Hong
affiliations:
- HFUT
- USTC
- SmartMore
- CUHK
- NTU
arxiv_id: '2507.14503'
url: https://arxiv.org/abs/2507.14503
pdf_url: https://arxiv.org/pdf/2507.14503
published: '2026-12-23'
collected: '2026-12-26'
category: Training
direction: 模型训练 · 知识蒸馏优化
tags:
- Knowledge Distillation
- Conditional Generation
- Diffusion Model
- Model Compression
- Representation Learning
one_liner: 将知识蒸馏重构为条件生成任务，提出CondKD框架实现无/有监督KD性能新SOTA
practical_value: '- 做推荐/广告大模型蒸馏小模型部署时，可直接替换传统KD为CondKD框架，无需复杂调参，无标注数据场景下比KL基线提升超15%

  - 高维Embedding蒸馏（如用户/物品语义特征、多模态特征）可复用SplitTok trick，将高维特征切分为≤256维的子token逐维训练，解决高维优化崩溃问题

  - 有监督蒸馏场景可复用Distribution Contraction技术，将标签信息直接融入生成目标，避免多任务损失权重调参，适配多任务推荐系统的蒸馏需求

  - 推理阶段直接移除扩散头，用线性探测替代扩散采样，部署成本与普通KD完全一致，无额外延迟开销'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
传统知识蒸馏采用确定性匹配师生特征或预测的范式，忽略学生特征对教师知识可预测性的样本级差异，高维特征蒸馏易出现优化崩溃，结合分类损失的多任务训练需要大量超参数调优，在无标注数据占比高的场景效果不佳。
### 方法关键点
- 重构知识蒸馏为条件生成任务：以学生特征为条件，用扩散模型建模教师特征的条件分布，捕捉知识转移的样本级不确定性，无需强制确定性特征匹配
- **SplitTok**：将高维教师特征切分为带位置索引的低维token（推荐≤256维），逐token训练扩散模型，彻底解决高维特征优化不稳定问题
- **Distribution Contraction**：将教师特征向对应类原型线性收缩，把标签监督直接融入生成目标，无需额外增加分类损失，理论证明是多任务学习的稳定梯度替代，消除多任务调参成本
- 推理优化：训练完成后移除扩散头，用线性探测替代扩散迭代采样，推理延迟与普通KD完全一致
### 关键实验
在CC3M、ImageNet、ImageNet-LT、CIFAR-100上验证：无监督KD场景下，CC3M数据集上CondKD比KL基线高16.29%；有监督KD场景下，BEiTv2-Large蒸馏ResNet-50 600epoch达到82.36% top-1准确率，刷新SOTA；长尾数据集ImageNet-LT上，无监督CondKD甚至超过带标签监督的IKL-KD方法。训练耗时仅比传统KD高约30%，无推理额外开销。
### 核心结论
知识蒸馏无需做强制确定性特征匹配，用条件生成建模转移不确定性，配合简单的特征切分和目标收缩技巧，即可在几乎不增加落地成本的前提下大幅提升蒸馏效果
