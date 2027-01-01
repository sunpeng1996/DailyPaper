---
title: 'Self-Critic Reinforcement Learning: Learning to Critique Transfers to Generation'
title_zh: 《自批评强化学习：学习评判能力可迁移到生成任务》
authors:
- Jun Qin
- Moustafa Alzantot
- Zhen Lin
- Chu-Cheng Lin
- Yunting Song
affiliations:
- Google
arxiv_id: '2612.49345'
url: https://arxiv.org/abs/2612.49345
pdf_url: https://arxiv.org/pdf/2612.49345
published: '2026-12-30'
collected: '2027-01-01'
category: Training
direction: 大模型训练 · 自批评强化学习
tags:
- Reinforcement Learning
- GRPO
- LLM Alignment
- Self-Critique
- Label-free Training
one_liner: 提出共享参数的自批评RL框架，仅训练评判能力即可提升生成质量与推理效率
practical_value: '- 优化LLM驱动的电商商品文案、导购Agent应答时，可引入仅训练评判分支的轻量对齐方案：人工构造好/坏样本对（如将优质文案故意加入错误信息、语病），仅训练模型的评判能力即可提升生成质量，还能降低推理Token消耗，压缩推理成本

  - 电商场景的多步推理任务（如复杂用户问题应答、商品合规校验）可复用标签自监督范式：无需人工标注黄金答案，通过自生成样本+自动构造负例的方式完成模型迭代，大幅降低标注成本

  - 该框架的rubric动态加权方法可直接迁移到电商/推荐场景的LLM-as-a-Judge评估链路，自动降低格式等表面指标权重，优先对齐信息正确性、导购转化相关的核心业务指标，提升评估准确性'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM后训练方法（如GRPO、DPO）要么依赖黄金标注/参考答案，要么需要独立训练奖励模型，易出现推理冗余、长度偏差问题，且未利用校验与生成能力的共享表征空间，标注成本高、推理效率低。

### 方法关键点
- 单模型共享参数架构，同时承担生成器、评委双角色，支持两种训练模式：仅训练评判分支（答案Token不回传梯度）、联合训练生成+评判分支
- 构造三类自监督评判任务，无需外部标注即可获得训练信号：正确/损坏样本对判别、偏好对多维度评分、联合生成自校验对齐
- 在线动态学习rubric权重，自动降低格式等非核心指标权重，优先对齐正确性、有用性等核心维度，避免表面指标劫持训练
- 推理阶段完全关闭评判分支，仅需单趟前向传播，无额外推理开销

### 关键结果
- 竞赛数学（AIME 2024-2026）：Qwen3-1.7B仅做标签自监督的评判分支训练，准确率从41.3%提升至47.2%，较带黄金标注的GRPO高5.86pp，无需任何参考答案
- 开放偏好对齐（HelpSteer2）：仅训练评判分支效果与DPO持平，MT-Bench Coding效果超过DPO，推理Token消耗较DPO低15-17%
- 多跳QA（MuSiQue）：联合训练模式较GRPO跨域 pooled win rate 高1.8pp，整体推理Token消耗降3.4-5.6%，MT-Bench场景下降11.7-14.4%

### 核心结论
仅训练模型的自我评判能力（生成答案不回传梯度），即可通过共享表征迁移提升生成质量与推理效率，无需额外外部标注、无推理侧额外开销
