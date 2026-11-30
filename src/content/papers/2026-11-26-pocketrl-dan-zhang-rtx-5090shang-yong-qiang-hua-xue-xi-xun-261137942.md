---
title: 'PocketRL: Training a 7B Language Model with Reinforcement Learning on One
  RTX 5090'
title_zh: PocketRL：单张RTX 5090上用强化学习训练7B大语言模型
authors:
- Stephen Chung
- Wenyu Du
affiliations:
- DualverseAI
arxiv_id: '2611.37942'
url: https://arxiv.org/abs/2611.37942
pdf_url: https://arxiv.org/pdf/2611.37942
published: '2026-11-26'
collected: '2026-11-30'
category: Training
direction: 大模型高效训练 · RLVR优化
tags:
- RLVR
- ActGRA
- Memory-efficient Training
- Low-precision Training
- PocketRL
one_liner: 提出内存高效的RLVR训练框架PocketRL，单张RTX5090即可训练7B LLM，成本仅为同类方案9%
practical_value: '- 小团队落地LLM4Rec、自定义Agent RL微调时可直接复用PocketRL开源框架，用消费级RTX5090即可完成7B量级模型训练，无需多卡A100集群，训练成本降低90%以上

  - ActGRA梯度压缩方案可迁移到推荐大模型微调流程：基于输入激活做QR分解生成投影基，比随机投影梯度保留率高6倍，精度不降的同时减少优化器状态显存开销

  - BF16权重加4bit舍入余数的低精度训练trick可直接复用：替换传统32位主权重方案，显存降低60%以上，避免小梯度更新丢失，且训练推理共享权重无需额外存副本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
RLVR（带可验证奖励的强化学习）已是大模型后训练的标准流程，但其极高的内存开销导致训练成本高企，7B模型训练需8张A100/16张H100，是中小团队落地LLM4Rec、自定义Agent RL微调的核心瓶颈。
### 方法关键点
- 提出ActGRA梯度压缩方案：对每层输入激活做QR分解生成低秩投影基，将梯度和优化器状态投影到低秩空间，无需存储全量梯度与优化器状态，秩128时梯度保留率达45%，是随机投影方案的6倍
- 低精度训练优化：训练与推理共享BF16权重，额外加4bit per weight存储舍入余数，避免小更新被截断丢失，无需单独存储32位主权重与16位推理权重
- 两套方案整合为开源PocketRL框架，无CPU offload，兼容现有RL算法
### 关键实验
在MATH系列数学推理数据集上对比TRL、LoGRA、OpenRLHF等5个主流RLVR框架：7B模型训练总内存降低84%，单张RTX 5090即可完整训练，总成本仅4.71美元，不到同类方案的9%，精度与多卡训练的SOTA模型持平；27B模型仅需4张RTX 5090即可训练，单步训练成本降低77%。
### 核心结论
消费级显卡即可完成7B量级大模型的RL训练，梯度压缩+低精度训练的组合可在不损失精度的前提下大幅降低显存开销。
