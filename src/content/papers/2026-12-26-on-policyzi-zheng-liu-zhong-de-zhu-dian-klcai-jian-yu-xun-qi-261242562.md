---
title: Pointwise KL Clipping and Late-Training Drift in On-Policy Self-Distillation
title_zh: On-Policy自蒸馏中的逐点KL裁剪与训练后期漂移问题研究
authors:
- Shangquan Sun
- Ting Gong
- Ruoyu Chen
- Siyuan Liang
affiliations:
- Nanyang Technological University
- University of Michigan
- Michigan State University
arxiv_id: '2612.42562'
url: https://arxiv.org/abs/2612.42562
pdf_url: https://arxiv.org/pdf/2612.42562
published: '2026-12-26'
collected: '2026-12-29'
category: Training
direction: LLM自蒸馏训练 · 稳定性优化与评估规范
tags:
- Self-Distillation
- OPSD
- LoRA
- KL Divergence
- Training Stability
- LLM Fine-tuning
one_liner: 揭示On-Policy自蒸馏性能退化的两大成因，给出公平对比与稳定训练的实操规范
practical_value: '- 做电商文案生成模型自蒸馏、Agent推理能力微调等自蒸馏类任务时，禁止用测试集选最优checkpoint，必须用独立held-out集选学习率，可稳定提升3个点左右效果，避免过拟合

  - LoRA微调出现训练后期性能下降时，优先降低学习率、监控LoRA矩阵Frobenius范数，无需盲目叠加trick，本文验证多数OPSD改进trick在学习率调优后无额外增益

  - 设计蒸馏损失时，裁剪类操作的梯度反向传播规则对效果的影响远大于损失值本身，不要随意修改反向传播逻辑，改动前必须做梯度方向验证'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
On-Policy自蒸馏（OPSD）无需额外奖励模型或外部教师，仅用自身带参考答案的冻结副本做监督就能提升LLM推理能力，训练成本极低，但普遍存在训练百余步后性能骤降的问题；现有研究普遍依赖测试集选最优checkpoint掩盖该缺陷，缺少公平的方法对比规范和稳定训练方案。
### 方法关键点
- 控制变量复现OPSD官方流程，基于Qwen3-1.7B/4B用LoRA在竞赛数学数据集上训练，逐token分析逐点KL裁剪的梯度方向，全程跟踪权重漂移轨迹
- 对比不同学习率、微batch size、损失反向传播规则、权重平均/早停等干预措施的效果，所有超参数选择基于独立held-out集，不泄露测试集信息
### 关键结果
数据集采用30k OpenThoughts数学题，测试集为AIME24、AIME25、HMMT25：
1. 官方OPSD中1/3以上位置的KL裁剪会反转梯度，将学生推离教师偏好token，但保留梯度方向的改进方案反而使性能下降5-7个点，裁剪的反向传播规则是核心负载点
2. 训练后期权重沿固定方向持续漂移而非震荡，导致错过最优解；基于held-out集选择1/2官方学习率，可将Qwen3-1.7B最终checkpoint得分从38.1提升到41.0，1/3学习率下可达42.3
3. 8种现有OPSD改进trick未调学习率时最多提升4.4个点，学习率调优后无任何额外增益；微batch size从4改为1即可提升2.8个点，实现细节对结果影响极大

最值得记住的结论：自蒸馏类训练中，仅基于held-out集调优学习率带来的增益超过绝大多数复杂算法改进，对比方法必须固定超参数、报告最终checkpoint而非最优checkpoint。
