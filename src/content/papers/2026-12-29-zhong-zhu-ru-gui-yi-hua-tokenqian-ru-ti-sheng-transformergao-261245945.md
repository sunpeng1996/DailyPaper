---
title: Re-injecting the Normalized Token Embedding Stabilizes Transformer Training
  at High Learning Rates
title_zh: 重注入归一化Token嵌入提升Transformer高学习率训练稳定性
authors:
- Guilherme Dallmann Lima
- Ulisses Brisolara Corrêa
- Larissa Astrogildo de Freitas
- Marilia Rosa Silveira
affiliations:
- Federal University of Pelotas
arxiv_id: '2612.45945'
url: https://arxiv.org/abs/2612.45945
pdf_url: https://arxiv.org/pdf/2612.45945
published: '2026-12-29'
collected: '2026-12-30'
category: Training
direction: Transformer训练 · 高学习率稳定性优化
tags:
- Transformer
- Training Stability
- Learning Rate
- Residual Connection
- Token Embedding
one_liner: 提出仅修改Transformer每层输入的X0R方法，将最优学习率提升1.7~4倍，大幅降低高学习率下的训练发散风险
practical_value: '- 训练领域小模型（电商语义召回、类目匹配、轻量LLM）时可直接引入X0R，大幅放宽学习率调优范围，减少调参成本，降低训练发散概率

  - 针对深而窄的序列用户建模Transformer架构，引入X0R可解决基线无法从更高学习率、更深层数受益的问题，最多降低0.29 nats损失

  - X0R工程实现成本极低，仅需每层新增1个可学习标量+1次向量加法，训练吞吐量仅损失1%~5%，对现有训练流程侵入性极小，可快速落地验证'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
Transformer训练成本随规模快速攀升，更高学习率可加快训练收敛、降低算力成本，但极易触发损失突增、梯度爆炸甚至训练发散，现有稳定训练方法大多未针对学习率适用范围做系统优化，深层窄模型尤其容易受学习率上限限制，无法发挥架构潜力。

### 方法关键点
- X0R不修改残差流本身，仅在每层Transformer的输入侧，将归一化到与当前残差流同范数的初始token嵌入，通过每层独立的可学习门控β_l叠加到输入上，梯度不回传到残差流范数计算路径
- 可与ResFormer等值残差学习方法直接兼容，仅新增每层1个标量参数，β_l初始值设为0.1，训练时采用50倍主学习率、无权重衰减的优化策略
- 与直接将token嵌入混入残差流的x0 lambdas方法不同，X0R的嵌入注入为只读模式，不会被后续层放大，保持每层的嵌入贡献权重稳定

### 关键实验结果
在FineWeb-Edu数据集上训练102M~760M参数的Decoder-only LLM，基线为ResFormer：
- 4种宽/深配置下，X0R将最优学习率提升1.7~4倍，33次基线运行中有10次出现梯度突增，38次X0R运行仅2次出现梯度突增
- 基线不稳定的深层窄模型（48层512宽度）上，X0R最多可降低0.29 nats的验证损失；基线本身训练稳定的宽模型上，二者最优损失持平
- 训练吞吐量仅损失1%~5%，758M参数模型上可提升HellaSwag准确率0.8~0.9个百分点

**最值得记住的一句话**：X0R的核心价值是优化训练稳定性而非通用性能提升，当基线已在最优学习率下稳定训练时无额外收益，仅在基线受稳定性限制的场景（高学习率、深层窄模型）下能带来大幅增益
