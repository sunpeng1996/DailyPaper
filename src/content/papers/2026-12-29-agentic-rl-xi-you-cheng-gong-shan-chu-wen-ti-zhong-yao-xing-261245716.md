---
title: 'Deleted Rare Successes: Importance-Ratio Masking and Knowledge Collapse in
  Agentic RL'
title_zh: Agentic RL 稀有成功删除问题：重要性比掩码与知识坍缩
authors:
- Chuanqi Gao
- Liang Li
- Yelei Xiao
- Sijun Liu
- Can Guo
affiliations:
- Central South University
arxiv_id: '2612.45716'
url: https://arxiv.org/abs/2612.45716
pdf_url: https://arxiv.org/pdf/2612.45716
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: Agent 训练 · 知识坍缩优化
tags:
- Agentic_RL
- Knowledge_Collapse
- Long-tail_Knowledge
- Importance_Ratio_Masking
- Reinforcement_Learning
one_liner: 提出尾感知掩码TAM，在任务得分相当的前提下将Agentic RL长尾知识损失降低50%~68%
practical_value: '- 训练电商搜索/导购Agent时，不要直接使用默认的重要性比全删除策略，优先保留低概率的成功轨迹梯度，可大幅减少长尾商品、冷门属性的知识遗忘

  - 评估Agent RL训练效果时，不要仅关注主任务指标，需新增闭卷长尾知识审计（按流行度分桶测pass@k），避免长尾效果下跌被头部指标掩盖

  - TAM实现成本极低，仅需在现有RL pipeline中新增`v_t = log π_old + H_old`判断逻辑，无额外超参，可快速迁移到GRPO/PPO等主流RL训练框架'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
Agentic RL 被广泛用于训练搜索、代码推理等工具调用Agent，业界普遍认为真实环境数据反馈可避免知识坍缩，但实际上环境仅对最终结果打分、不提供正确示范，长尾知识的强化高度依赖随机生成的稀有成功轨迹；主流RL框架默认的重要性比掩码策略为了训练稳定性会删除超出阈值的token梯度，却从未验证这一操作对长尾知识的影响，会引发隐性的知识坍缩，且主任务指标完全无法体现该损失。
### 方法关键点
- 设计闭卷审计流程：提取训练前模型已掌握、且训练数据中未出现的事实集K0，按流行度分桶，训练前后对比尾桶pass@16变化，同时提出锐化指数β量化答案向头部集中的程度
- 从理论上证明重要性比删除的是固定概率阈值以下的token，硬问题上删除的几乎都是稀有成功轨迹，且模型参数共享会将伤害扩散到未训练的相似事实
- 提出Tail-Aware Masking（TAM）：对删除后会加剧分布锐化的token（稀有成功、高概率失败）仅做权重截断而非梯度删除，其余token保持原有删除逻辑，无额外超参
### 关键实验
在Qwen2.5-3B搜索Agent、代码Agent两个场景，对比PPO、DPPO等7种现有方法：① 无删除的RL训练已会使尾知识准确率下降2.3个百分点，全删除策略会额外再降2.0个百分点，但任务得分反而提升0.5个点，长尾损失完全被主指标掩盖；② TAM在任务得分与全删除策略相当的前提下，可减少50%~68%的尾知识损失，搜索场景下优于现有最优方法DPPO的42%。
### 核心结论
智能体RL训练的稳定性规则不能只看稳定性和任务得分，更要关注删除的究竟是哪部分梯度。
