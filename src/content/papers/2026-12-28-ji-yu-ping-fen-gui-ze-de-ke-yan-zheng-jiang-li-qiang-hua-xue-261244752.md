---
title: 'Rubrics as Selectors: Quality-Aware Trajectory Downsampling for Reinforcement
  Learning with Verifiable Rewards'
title_zh: 基于评分规则的可验证奖励强化学习轨迹下采样框架RaS
authors:
- Jiaye Feng
- Jie Huang
- Yuankun Liu
- Tong Mo
- Weiping Li
affiliations:
- School of Software and Microelectronics, Peking University
arxiv_id: '2612.44752'
url: https://arxiv.org/abs/2612.44752
pdf_url: https://arxiv.org/pdf/2612.44752
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: LLM强化训练 · 轨迹质量筛选
tags:
- RLVR
- Trajectory Downsampling
- Rubric
- LLM Training
- Reinforcement Learning
one_liner: 提出RaS框架通过领域适配评分规则筛选RLVR高过程质量轨迹，提升训练效率与效果
practical_value: '- 做电商搜索推荐的LLM微调（如query改写、生成式推荐话术优化）、Agent工具调用对齐时，无需修改原始业务reward，可复用外部LLM+自定义领域rubric的模式筛选高过程质量的正轨迹做下采样，既降低训练算力，又避免reward
  hacking问题

  - 正负样本比例保持、长度匹配的下采样设计可直接复用：筛选高价值正样本后，匹配长度与正样本均值接近的负样本，能保留原始奖励分布的优势估计，避免引入分布偏移导致的训练不稳定

  - LLM RL训练无需用全部生成轨迹更新，仅用50%左右的高质量轨迹即可获得比全量更新更优的效果，可降低40%+ actor优化FLOPs与训练时间，适合大模型RL对齐的工程落地'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
RLVR（可验证奖励强化学习）仅通过最终结果对错输出二元奖励，过程存在逻辑错误、推导缺失、冗余步骤的轨迹只要结果正确也能获得正奖励，这类低质量正样本会作为伪监督信号误导策略学习；现有过程监督方法要么直接修改奖励函数容易引入评估误差，要么筛选规则不可解释、跨领域迁移性差，亟需一种不改动原始奖励、可解释的高质量轨迹筛选方案。

### 方法关键点
- 设计RaS在线轨迹下采样框架，针对不同领域定制可适配的多维度评分规则（数学领域侧重步骤有效性、推导充分性，代码领域侧重算法有效性、逻辑与实现一致性），用外部LLM judge仅对结果正确的轨迹做多维度打分加权排序
- 保留排名前50%的高质量正样本，匹配长度与正样本均值接近的负样本，组成原规模一半的更新集，保证正负样本比例与原始分布基本一致，不改动原始二元奖励，仅用筛选后的样本做策略更新
- 全量生成的轨迹保留用于探索，仅减少actor优化阶段的计算量，优势估计基于筛选后的子集重新计算，保证奖励信号稳定性

### 关键实验
在数学推理（MATH-500、Minerva Math）、代码生成（MBPP+、HumanEval+）任务上，基于Qwen3-4B、MiMo-7B两个底座模型测试，对比全量更新RLVR、最大方差下采样、随机下采样等基线，RaS最高提升2.9个百分点Avg@k，actor更新FLOPs降低47.6%~55.5%，端到端训练时间减少10.8%~26.3%，领域内效果全面优于基线，领域外效果竞争力相当。

**最值得记住的结论**：获得相同正奖励的轨迹训练价值不一定相等，优先选择过程质量更高的样本更新，能在降低训练成本的同时提升策略效果。
