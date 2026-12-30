---
title: 'After Cold Start: Why Post-Cutoff Items Still Miss the Candidate List'
title_zh: 冷启动后：训练截断后上线的物品为何仍进不了候选集
authors:
- Xiang Chen
- Kong Wang
affiliations:
- Tongji University
- Hunan University
arxiv_id: '2612.45997'
url: https://arxiv.org/abs/2612.45997
pdf_url: https://arxiv.org/pdf/2612.45997
published: '2026-12-29'
collected: '2026-12-30'
category: RecSys
direction: 推荐召回 · 训练后新物品冷启动优化
tags:
- Cold-start Recommendation
- Candidate Retrieval
- Post-cutoff Items
- Graph Traversal
- Temporal Evaluation
one_liner: 基于6域推荐流量回放定位训练截断后物品召回失败根因，提出选择性深度召回优化策略
practical_value: '- 召回阶段可对深度邻居（如rank33-64）做冷热分层，仅补充冷物品邻居，6个域均能提升高交互（≥20次）冷物品覆盖率0.393~4.127pp，避免全量扩召回导致的原有热物品排序下降

  - 冷物品候选槽位填充优先用30日流行度策略，实测用户平均覆盖率比用户个性化路径高1.892pp，实现成本极低，适合作为冷召回的基线

  - 做召回优化归因时可复用三阶段失败定位方法（未被召回→未入池→排序落选），快速定位瓶颈阶段，避免盲目优化排序层

  - 新物品召回评估不要只看全局覆盖率，需拆分高/低交互冷物品的召回效果，避免全局指标掩盖细分群体的优化收益'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前冷启动研究多聚焦零交互新物品，但大量积累了足够交互的训练截断后上线物品仍然无法进入候选集，召回瓶颈根因不清晰，全量扩召回反而会挤压原有高价值物品槽位，劣化整体效果。

### 方法关键点
- 覆盖Steam、MovieLens、4个亚马逊类目共6个域，回放57.5万次日推荐请求，拆分训练截断前Warm物品、截断后Cold物品两类
- 设计三阶段召回失败归因框架：未被任何召回通道提案→未进入候选打分池→排序后落选
- 搭建CT-SSR实验系统，控制召回深度、邻居类型、槽位分配策略，对比个性化路径、流行度等冷物品填充方案
- 验证选择性扩召回策略：对每个anchor的33~64名邻居，仅准入Cold物品，过滤Warm物品

### 关键结果
- 54.62%积累≥20次交互的Cold物品未进入Top120候选集，其中97.49%的缺失源于没有被任何召回通道提案
- 仅加入33~64位Cold邻居的策略，在6个域提升高交互Cold物品覆盖率0.393~4.127pp，若同时加入Warm邻居则会损失0.261~6.062pp的覆盖率
- 冷槽位填充对比：30日流行度策略的用户平均覆盖率比用户个性化路径高1.892pp（95%CI [1.4813, 2.3071]）

### 核心结论
召回深度扩容的收益远不如对扩容邻居做冷热分层筛选，冷物品召回的基线优先级远高于复杂的个性化路径策略
