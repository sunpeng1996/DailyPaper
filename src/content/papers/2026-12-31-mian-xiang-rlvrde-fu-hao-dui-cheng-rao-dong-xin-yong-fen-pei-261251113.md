---
title: 'Sign-Symmetric Perturbation Credit for RLVR: Reward-Free Neutrality and Conflict
  Reasoning Without CoT Grading'
title_zh: 面向RLVR的符号对称扰动信用分配：无需CoT打分的无奖励中立与冲突推理
authors:
- Ziyang Xu
- Haitian Zhong
- Hao Zhou
- Hao Qin
- Chenhan Jin
- Shengze Xu
- Tieyong Zeng
affiliations:
- 香港中文大学
- 中国科学院自动化研究所
- 北京师范大学-香港浸会大学联合国际学院
- 广州南方学院
arxiv_id: '2612.51113'
url: https://arxiv.org/abs/2612.51113
pdf_url: https://arxiv.org/pdf/2612.51113
published: '2026-12-31'
collected: '2027-01-01'
category: Training
direction: LLM RL训练 · 冲突推理优化
tags:
- RLVR
- GRPO
- Credit Assignment
- Chain-of-Thought
- LLM Reasoning
one_liner: 提出无需CoT打分的Premise-Lift RLVR方法，搭配零无奖励偏置定理提升LLM冲突推理性能
practical_value: '- 做Agent推理能力RL微调时，可复用Premise-Lift的符号对称权重分配思路，无需额外标注CoT，仅用最小扰动prompt的前向对比就能定位核心推理token，降低标注成本，避免CoT优化带来的推理混淆问题

  - 对于推荐/广告场景的规则敏感推理任务（如合规校验、营销规则适配），可借鉴其冻结参考模型的扰动对比方法，定位prompt中规则相关核心token，提升模型对新规则的适配准确率，减少原有知识遗忘

  - 做RLHF/RLVR训练时，可复用其零无奖励偏置定理的验证思路，用随机奖励测试校验信用分配方法的噪声鲁棒性，避免无效梯度导致的训练不稳定、熵爆炸问题'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
当前基于结果监督的RLVR（如GRPO、Dr.GRPO）在处理扰动前提的冲突推理任务时，均匀token信用分配会混淆prompt相关步骤与冗余文本，导致负样本熵爆炸、推理准确率下降，而CoT打分又会引发推理混淆、可监控性降低问题，亟需无额外标注成本的高效信用分配方案。
### 方法关键点
- 证明零无奖励偏置定理：结果独立奖励下，符号对称是条件优势中立的充要条件，可保证on-policy梯度期望为零，非对称方法会导致KL膨胀最多158倍
- 提出Premise-Lift RLVR：仅用一次冻结参考模型的无标注最小前提扰动前向传播，计算token对扰动的敏感性生成符号对称权重，定位核心推理token，无额外rollout、权重或CoT标注成本
- 权重设计采用对数压缩+均值为1的归一化，降低冗余token的梯度权重，提升核心推理token的梯度占比最多4.75倍
### 关键结果
在4个4B-8B开源模型（Qwen3-8B/4B、Llama3.1-8B、Qwen2.5-7B）、数学推理、Knights and Knaves逻辑冲突、IFEval指令遵循3类任务上验证，对比GRPO、Dr.GRPO等基线：Qwen3-8B冲突推理任务较Dr.GRPO提升6.4pp，Qwen3-4B较Dr.GRPO提升13.4pp，训练额外耗时仅增加约7.5%，KL膨胀降低2-12倍。

最值得记住的一句话：无需CoT标注的符号对称扰动对比，是平衡RLVR训练效率、推理性能与可监控性的低成本可行路径。
