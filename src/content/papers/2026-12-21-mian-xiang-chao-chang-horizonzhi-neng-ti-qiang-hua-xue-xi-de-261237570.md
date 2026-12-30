---
title: Focal Credit Assignment for Ultra Long-Horizon Agentic Reinforcement Learning
title_zh: 面向超长horizon智能体强化学习的焦点信用分配方法FocalRL
authors:
- Shengda Fan
- Zihao Tang
- Shengze Huang
- Murong Ma
- Haizhen Huang
- Weiwei Deng
- Yeyun Gong
- Jian Jiao
- Yankai Lin
affiliations:
- Renmin University of China
- Microsoft
- Zhejiang University
- National University of Singapore
arxiv_id: '2612.37570'
url: https://arxiv.org/abs/2612.37570
pdf_url: https://arxiv.org/pdf/2612.37570
published: '2026-12-21'
collected: '2026-12-30'
category: Agent
direction: 长horizon LLM Agent 信用分配优化
tags:
- RL
- LLM Agent
- Credit Assignment
- GRPO
- Long Horizon
one_liner: 通过定位轨迹关键错误节点做局部rollout优化，显著提升长horizon LLM智能体RL训练效果
practical_value: '- 电商多轮导购、售前咨询、搜索类Agent的RL训练可复用该框架，定位交互中的关键错误节点做局部优化，比全轨迹GRPO训练节省token成本，同时缓解长序列信用噪声问题

  - 针对长交互任务GRPO训练中30%分组无奖励方差、无有效梯度的痛点，可直接复用局部rollout分组机制，大幅提升有效训练样本占比

  - 做Agent过程奖励时，可参考「错误定位+修复rubric三级打分」的设计，比全流程PRM标注成本低，且奖励和任务目标的对齐度更高'
score: 9
source: huggingface-daily
depth: full_pdf
---

### 动机
现有基于结果的GRPO等RL方法在数百轮交互的超长horizon LLM Agent训练中存在严重信用分配缺陷：全轨迹所有动作共享同一奖励的机制，会引入前置交互的历史价值偏移、后续交互的随机噪声两类偏差，且近30%的训练组奖励方差为0，无有效梯度信号；同时轨迹中大部分动作对结果影响极小，仅少数关键决策决定最终成败，全局均匀分配监督的训练效率极低。
### 方法关键点
- 用LLM错误定位器对比同组的失败/成功轨迹，定位失败轨迹的关键错误节点，同时生成包含「避错要求+修复方向」的评测rubric，整个流程无需测试时代理
- 恢复错误节点前的上下文作为公共前缀，采样最多数轮的局部rollout，消除历史偏移的同时降低长序列随机噪声影响
- 局部rollout基于rubric做三级打分，和全轨迹结果奖励的GRPO分组分别归一化后，合并做策略更新
### 关键实验结果
在BrowseComp、GAIA等5个深度搜索基准、2个软件工程基准上测试，对比GRPO、Tree-GRPO、ARPO等同参基线：FocalRL-9B在BrowseComp上准确率达57.9%，为10B以下模型SOTA，比同参数GRPO高14.4个百分点；SWE-bench Verified上比GRPO高5个百分点，训练总成本仅比GRPO高7%。
### 核心结论
长horizon Agent训练无需对全路径均匀分配监督信号，聚焦关键错误节点做局部优化即可用极低额外成本获得大幅效果提升
