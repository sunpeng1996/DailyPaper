---
title: Reinforcement Learning for Diffusion LLMs via Energy-Based Gibbs Alignment
title_zh: 基于能量吉布斯对齐的扩散大语言模型强化学习方法
authors:
- Yijia Fan
- Jing Yang
- Mingyu Liu
- Kaitong Cai
- Jian Wang
- Keze Wang
- Jusheng Zhang
affiliations:
- Sun Yat-sen University
- Snap Inc.
arxiv_id: '2612.45238'
url: https://arxiv.org/abs/2612.45238
pdf_url: https://arxiv.org/pdf/2612.45238
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: LLM对齐 · 扩散大模型强化学习
tags:
- Diffusion-LLM
- Reinforcement-Learning
- Energy-Based-Model
- RLHF
- Gibbs-Distribution
one_liner: 提出DGA双阶段对齐框架，绕开扩散LLM序列对数似然计算瓶颈，实现高效稳定RL对齐
practical_value: '- 电商文案/推荐理由生成场景若采用dLLM，可直接复用DGA双阶段对齐框架，无需计算dLLM难以获取的序列对数似然，训练效率比现有RL方案高18%-49%，推理用直接采样满足线上低延迟要求

  - 当业务侧奖励稀疏（如仅点击/转化二元信号），可复用对比式能量排名思路，通过轻量LoRA适配器学习能量函数，将稀疏奖励转化为密集质量打分，为模型优化提供更平滑的梯度，缓解稀疏奖励训练不稳定问题

  - 加权扩散对齐中的权重裁剪、按奖励符号约束权重正负的trick可直接迁移到各类生成模型的RL对齐流程中，有效降低重要性采样方差，仅需修改损失函数加权逻辑即可落地'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
扩散大语言模型（dLLM）作为非自回归文本生成范式，具备并行解码、双向上下文建模的优势，天生适配电商实时文案生成、推荐理由生成等低延迟业务场景，但现有RL对齐方法高度依赖序列对数似然计算，而dLLM的边际似然需要积分所有降噪路径，完全不可解；现有替代方案要么引入树搜索带来极高计算开销，要么用近似梯度导致训练不稳定，难以落地工业场景。
### 方法关键点
- 将dLLM的RL对齐转化为分布匹配问题：定义由奖励加权的吉布斯最优目标分布，以及由dLLM输出+残差能量函数修正的联合分布，通过最小化两者的KL散度实现对齐，完全绕开序列对数似然计算
- 双阶段优化流程：第一阶段做对比式能量排名，基于同prompt下样本的奖励差构造偏好对，学习prompt条件的残差能量函数建模样本相对质量，无需计算复杂的配分函数
- 第二阶段做加权扩散对齐：用能量生成的重要性权重给标准掩码扩散损失加权，配合权重裁剪、可选的掩码KL信任域约束，稳定更新dLLM参数，全程兼容LoRA微调
### 关键结果
基于LLaDA-8B基座实验，相同rollout预算下，对比Diffu-GRPO、d-TreeRPO等SOTA dLLM RL方法：Sudoku任务Pass@1提升34.2个点，Countdown提升17.6个点，GSM8K提升3.2个点，MBPP提升3.1个点；GSM8K训练仅需7.4小时，比Diffu-GRPO快18%，比d-TreeRPO快49%，推理用直接采样无额外开销。
### 核心结论
对于似然计算不可行的生成模型，基于能量的相对质量建模+加权损失对齐是比强行估计概率梯度更稳定高效的RL对齐路径。
