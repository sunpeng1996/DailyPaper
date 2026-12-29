---
title: 'Constant Share: Compute-Optimal Recursive Self-Improvement'
title_zh: 固定比例分配：面向递归自改进系统的计算最优调度策略
authors:
- Erfan Darzi
- Aliasghar Pourghani
- Shahab Rahimirad
- Sheng He
affiliations:
- Harvard University
- Massachusetts Institute of Technology
- Purdue University
arxiv_id: '2612.45343'
url: https://arxiv.org/abs/2612.45343
pdf_url: https://arxiv.org/pdf/2612.45343
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Agent自改进 · 计算资源最优分配
tags:
- Self-improvement
- Stopping Rule
- Compute Allocation
- LLM Agent
- Resource Optimization
one_liner: 提出不依赖迭代观测、仅分配总预算4%算力用于自改进的停止规则，性能接近事后最优
practical_value: '- 做Agent/prompt自优化时可直接复用4%规则：仅分配4%总调用预算做优化，剩余96%用于业务部署，无需观测迭代进度即可获得接近最优效果，避免过度优化浪费算力

  - 若有同任务同模型的历史运行数据，可先计算准确率弹性ε，用ε/(1+ε)替换4%作为优化预算比例进一步提升收益；弹性为负时直接放弃自优化

  - 做A/B测试/推荐系统策略迭代时，可参考该思路，先基于总流量预算分配固定小比例做策略探索，剩余流量直接上线最优版本，平衡探索和收益

  - 若自优化后的prompt/Agent推理token成本显著上升，需重新核算投入产出比，当准确率增速低于成本增速时及时停止自优化'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有自改进AI系统（prompt优化、Agent迭代等）缺乏统一的算力分配规则，要么优化不足性能差，要么过度优化消耗大量算力导致部署阶段资源不足，甚至出现全量迭代效果不如不迭代的情况；传统基于停滞轮次的停止规则没有考虑总预算约束，且停滞信号对后续收益几乎无预测性，无法实现全局最优。

### 方法关键点
- 建立自改进系统的收益公式：总正确答案数 = （总调用预算 - 优化阶段调用数）× 优化后模型准确率，目标是最大化该值
- 理论证明：当版本迭代顺序随机时，观测迭代进度的停止规则收益不优于固定数量候选的规则；最优优化预算比例由准确率弹性（每增加1%优化调用带来的准确率提升百分比）决定，固定比例分配在最坏情况的收益保证优于所有自适应规则
- 4%规则：默认分配总预算的4%用于自改进，不观测任何迭代得分，达到预算阈值后立即停止优化、进入部署阶段

### 关键结果
基于823条真实自改进运行日志（覆盖prompt优化、GEPA、HyperAgents等场景），对比无优化、全量迭代、14种主流停止规则：
- 4%规则在8192~262144调用预算区间的平均收益比事后最优比例仅低1%以内
- 比无优化基线高18%，比全量迭代基线高3%，比5轮停滞停止规则高4%
- 新模型长运行场景下，比全量迭代基线高10%

最值得记住的一句话：在大部分自改进场景下，固定分配4%总预算用于优化的简单规则，收益超过几乎所有复杂的自适应停止策略
