---
title: 'CIPS: Correct-Incorrect Prefix Score as a Baseline for RL with Verifiable
  Rewards'
title_zh: CIPS：用于可验证奖励强化学习的正误前缀得分基线
authors:
- Alexander Weers
- Daniel Rueckert
- Martin J. Menten
affiliations:
- Technical University of Munich
- Munich Center for Machine Learning
- Imperial College London
arxiv_id: '2612.36549'
url: https://arxiv.org/abs/2612.36549
pdf_url: https://arxiv.org/pdf/2612.36549
published: '2026-12-21'
collected: '2026-12-31'
category: Training
direction: 可验证奖励RL · LLM训练优化
tags:
- RL
- GRPO
- Credit Assignment
- LLM Training
- Verifiable Rewards
one_liner: 提出无需额外奖励模型或采样的CIPS前缀基线，较Dr.GRPO训练提速25%且推理效果更优
practical_value: '- 做Agent推理类任务的RL训练时，可复用CIPS思路，用同批次错误输出作为对照组消除输出格式、提示语等伪特征干扰，无需额外训练PRM，大幅降低训练成本

  - 对电商/推荐场景中可验证结果的生成任务（如合规营销话术、优惠券核销文案生成），可用CIPS替代GRPO的组均值基线，几乎无额外耗时前提下提升训练效率25%

  - 当训练任务难度较高、初期正样本极少时，CIPS仅靠参考答案+同批次错误样本即可提供有效梯度信号，避免冷启动阶段无梯度更新的问题'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
RLVR是提升LLM推理能力的主流方案，但序列级奖励的信用分配粒度过粗；过程奖励模型PRM标注成本高易发生奖励黑客，蒙特卡洛采样法计算开销大；仅用正确答案前缀似然的方法易受输出格式、应答提示等伪特征干扰，无法准确反映真实推理进展。

### 方法关键点
- 利用同批次其他rollout的正误答案分别构建答案库，无需额外采样或标注成本
- CIPS得分是正确答案库与错误答案库的对数似然差，仅当前缀提升正确答案相对似然时才判定为推理进展，可抵消伪特征的共同影响
- 作为前缀依赖的基线替代GRPO的组均值，通过在线拟合的动态系数匹配奖励尺度，无需超参数调优，保留原REINFORCE梯度无偏性

### 关键结果
覆盖Qwen3、Llama3.2两个模型家族的1.7B-8B共5种参数规模，在数学推理、Countdown组合推理任务上测试，对比Dr.GRPO、VinePPO、TIPS等基线：
- 全参数规模下CIPS平均效果优于Dr.GRPO 0.1~1.6个百分点，其中Qwen3-1.7B平均提升1.6点（+4.4%）
- 单步训练耗时与Dr.GRPO几乎一致，达到Dr.GRPO最终性能仅需75%的训练时间
- 仅用全错误样本组训练时，Dr.GRPO无梯度性能停滞，CIPS仍能将MATH-500 pass@1从31.0提升至45.0

### 核心结论
用同批次错误答案的似然作为对照，即可低成本消除伪特征干扰，获得比PRM、蒙特卡洛采样更高效的细粒度信用分配信号。
