---
title: Nesterov Policy Optimization
title_zh: Nesterov策略优化：低遗忘的大语言模型离线强化学习算法
authors:
- Yuzhong Zhao
- Lingjie Jiang
- Yilin Jia
- Xun Wu
- Daixuan Cheng
- Tengchao Lv
- Zhiliang Peng
- Shaohan Huang
- Li Dong
- Lei Cui
affiliations:
- Microsoft Research
arxiv_id: '2612.41057'
url: https://arxiv.org/abs/2612.41057
pdf_url: https://arxiv.org/pdf/2612.41057
published: '2026-12-23'
collected: '2026-12-26'
category: Training
direction: 大语言模型 · RL训练优化
tags:
- LLM
- Reinforcement Learning
- Policy Optimization
- Off-Policy RL
- Forgetting Mitigation
one_liner: 提出带Nesterov动态锚点的无IS离线RL算法，解决LLM RL任务提升与遗忘的权衡问题
practical_value: '- 电商场景下用RL微调商品文案生成、搜索query改写的LLM时，可直接替换现有GRPO/PPO为NPO，既能提升文案点击率/query转化率，又不会导致模型通用语义理解能力退化，避免冷门query识别准确率下降

  - NPO的动态锚点设计可复用在各类LLM后训练pipeline中，默认超参数（β=0.99、α=0.9）即可适配大部分场景，相比静态锚定SFT模型的方案，任务性能上限可提升15%以上

  - 存在策略陈旧、训练推理量化mismatch的离线RL场景（比如用历史用户反馈样本做RL训练），可复用NPO的无IS ratio损失设计，消除IS方差过大导致的训练波动与后期坍塌问题'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
工业场景下LLM RL后训练普遍采用离线异步架构，存在rollout策略陈旧、训练推理量化 mismatch 问题，现有算法（GRPO、Score Centering等）要么训练后期任务准确率坍塌，要么通用文本PPL大幅漂移、通用能力严重遗忘，而静态锚定初始SFT模型的方案又会限制任务性能上限，亟需平衡任务提升与遗忘的训练算法。

### 方法关键点
- 基于Policy Mirror Descent设计无importance sampling (IS) ratio的损失函数，避免策略陈旧带来的IS方差爆炸，损失由奖励对齐项和锚点KL正则项两部分组成
- 采用Nesterov动态锚点机制：维护参数的慢移动平均m，锚点由当前参数和m插值得到，β控制锚点记忆长度，α控制锚点与当前策略的距离，既抑制参数漂移又不限制任务性能上限

### 关键实验
基于Qwen3.6-35B做异步FP4训练，对比GRPO、GSPO、SC、TIS-SC、BPO等主流基线：Countdown任务Pass@1达83.98%（比最强基线高15.82pp），AIME 2024-2026数学题平均Pass@1达51.67%（比最强基线高3.34pp），多环境Agent RL平均成功率达85.81%（比最强基线高22.66pp）；所有任务下通用文本PPL漂移不超过±0.05，远低于基线的0.1~63+。

### 核心结论
在离线LLM RL场景下，使用带前瞻的动态移动锚点而非固定初始模型作为正则参考，是兼顾任务性能提升与通用能力保留的核心路径。
