---
title: Bounding Token Divergence to Unlock Stable Reinforcement Learning for Large
  Language Models
title_zh: 约束token divergence实现大语言模型稳定强化学习训练
authors:
- Yan Sun
- Jia Guo
- Zhenyu Huang
- Zihao Wang
- Zujie Wen
- Zhiqiang Zhang
- Jun Zhou
- Stanley Kok
affiliations:
- Ant Group
- National University of Singapore
arxiv_id: '2612.42394'
url: https://arxiv.org/abs/2612.42394
pdf_url: https://arxiv.org/pdf/2612.42394
published: '2026-12-25'
collected: '2026-12-29'
category: Training
direction: 大语言模型RL训练稳定性优化
tags:
- Reinforcement Learning
- MoE
- RLVR
- GRPO
- Binary KL
- Token Divergence
one_liner: 提出基于对称二元KL的KPop过滤机制，解决RLVR中训练推理引擎概率偏差导致的训练不稳定
practical_value: '- 做LLM4Rec、智能导购Agent的RL微调时，若采用推理训练分离架构+MoE模型，可直接替换原有固定比例截断逻辑为KPop，避免长尾item
  Semantic ID、小众query对应稀有token的探索梯度被误过滤，提升效果上限

  - KPop仅需要单token概率输入，O(1) per token计算成本，无需额外前向或全词表logit，可直接嵌入现有GRPO/PPO训练流程，几乎无额外工程开销

  - KPop与DPPO等信任区域方法完全互补，可组合使用同时解决引擎偏差和策略漂移问题，现有DPPO训练链路可直接叠加KPop过滤层

  - 电商场景MoE模型RL训练时，KPop的自适应阈值泛化性远优于固定比例阈值，仅需小批量pilot跑二元KL分布即可确定δ参数，大幅降低调参成本'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
当前大模型RLVR训练普遍采用推理训练分离架构：高吞吐推理引擎负责生成rollout，训练引擎负责计算梯度更新权重。即使两边加载完全相同的权重，浮点计算非确定性、MoE路由随机性仍会导致两个引擎对同一token的概率计算出现偏差，污染重要性采样权重，最终导致训练不稳定甚至崩溃。现有IcePop等固定比例过滤方法会过度过滤低概率稀有token，丢失关键探索梯度，限制效果提升。

### 方法关键点
- 理论证明softmax归一化会产生异方差噪声：高概率token的概率偏差被softmax吸收，低概率token的偏差被放大，固定比例阈值天然存在稀有token过过滤问题
- 用训练、推理引擎token概率的对称二元KL作为过滤判断标准，代替固定比例阈值：低概率token容忍度更高，高概率token容忍度更严格，完美匹配噪声分布
- 对称设计同时限制两个方向的二元KL，避免单向约束的方向泄露问题，精准过滤两个引擎概率偏差过大的异常token
- 兼容所有现有重要性采样修正、信任区域方法，可直接叠加使用

### 关键实验
实验覆盖dense模型（Qwen3-4B）和MoE模型（Ring-mini、100B参数Ring-flash），对比GRPO、IcePop、TIS等基线：
- Ring-mini MoE上，KPop的AIME2025 Pass@1比IcePop高3个百分点，比原生GRPO高8个百分点，原生GRPO400步后崩溃，IcePop稳定但准确率进入平台期
- 100B参数Ring-flash MoE上，对称KPop比IcePop在LiveCodeBench提升1.4个百分点，ARC-AGI-2提升4.2个百分点，数学任务提升2个百分点左右
- KPop保留的稀有token梯度是IcePop的2倍左右，全程梯度范数稳定无爆炸

最值得记住的一句话：大模型分离式RL训练中的token偏差噪声是异方差的，自适应对称二元KL过滤比固定比例阈值更能兼顾训练稳定性和探索性。
