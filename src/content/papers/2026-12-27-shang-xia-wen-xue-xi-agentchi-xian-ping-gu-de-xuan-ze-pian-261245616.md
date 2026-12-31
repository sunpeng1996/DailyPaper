---
title: When Offline Evaluation Picks the Wrong In-Context Agent
title_zh: 上下文学习Agent离线评估的选择偏差与失效机制研究
authors:
- Bahiskara Ananda Arryanto
affiliations:
- Universitas Pembangunan Nasional “Veteran” Jawa Timur, Indonesia
arxiv_id: '2612.45616'
url: https://arxiv.org/abs/2612.45616
pdf_url: https://arxiv.org/pdf/2612.45616
published: '2026-12-27'
collected: '2026-12-31'
category: Eval
direction: Agent评估 · 离线在线性能偏差
tags:
- In-Context Learning
- Offline Evaluation
- Closed-Loop Agent
- LLM Agent
- Model Selection
one_liner: 量化上下文Agent离线评估与在线闭环性能偏差，给出失效条件与低预算校验方案
practical_value: '- 业务上线交互类Agent（如推荐探索Agent、导购Agent、客服Agent）时，不要仅依赖固定日志的离线评估结果：离线日志已完成的探索会掩盖模型本身的探索能力缺陷，导致上线后长尾/冷门场景表现暴跌

  - 可复用10%预算的successive halving在线校验方案：仅用全在线评估10%的成本，就能将故障定位类任务的选模型后悔从0.24降至0.02，适合上线前快速校验模型效果

  - 若必须使用离线评估，需保证离线日志的动作分布与上线后模型的预期动作分布对齐，尤其是长尾任务的覆盖度，避免离线日志覆盖了长尾而模型上线后无法自行探索到长尾目标

  - 不要将split-half可靠性作为离线评估有效性的唯一判断标准：即使可靠性超过0.9，离线和在线的模型排名仍可能反转'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前上下文学习Agent（包括LLM Agent、决策Transformer等）的大规模筛选普遍采用固定历史的离线评估，成本仅为在线闭环评估的几十分之一，但上线后Agent需自主生成交互轨迹，大量实践中离线选出的最优模型上线表现远差于预期，该偏差的产生条件、可复现性及优化方案缺乏系统研究。
### 方法关键点
- 将离线评估与在线性能的闭环差距D拆分为两类可量化来源：缺失证据（模型自主探索能力不足，离线日志已预先采集到关键信息）、误读证据（模型读取自身生成的带噪轨迹的能力弱于读取干净的离线日志）
- 提出基于总变差（TV）距离的离线选择安全边界：当离线评估中模型的领先幅度超过2倍的模型自有轨迹与离线日志的TV距离时，离线选择的结果才具备在线可靠性
- 设计历史替换测试可快速定位失效来源，同时提出仅需10%全在线评估预算的successive halving自适应校验方案，成本接近纯离线评估
### 关键结果
- 构造的DarkRoom任务中，离线选的最优DPT模型在线损失比在线最优高0.51（0-1 scale），仅能覆盖7%的长尾目标区域；故障定位微调LLM任务中，离线最优模型在线差距达0.24；BoxingGym科学发现任务中，离线选出的Qwen3 32B在线错误是在线最优Phi-4的1.7倍
- 15个开源通用LLM测试集中离线评估未出现失效（差距≤0.03），通用模型的信息读取能力与探索能力正相关
- 10%预算的successive halving方案可将故障定位任务的选模型后悔从0.24降至0.02，效果接近全在线评估
### 核心结论
高离线拆分可靠性不代表离线评估能预测闭环性能，只要候选模型的探索能力、自有轨迹读取能力存在异质性，离线评估就可能选出上线表现更差的Agent
