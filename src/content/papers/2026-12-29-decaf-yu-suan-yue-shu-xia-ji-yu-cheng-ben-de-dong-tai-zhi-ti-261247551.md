---
title: 'DECAF: Cost-based Dynamic Agentic Planning under Budget Constraints'
title_zh: DECAF：预算约束下基于成本的动态智能体规划框架
authors:
- Seongyun Lee
- Gangwoo Kim
- Çağatay Demiralp
- Suvodeep Majumder
- Konstantinos Kanellis
- Song Feng
affiliations:
- KAIST AI
- Amazon
arxiv_id: '2612.47551'
url: https://arxiv.org/abs/2612.47551
pdf_url: https://arxiv.org/pdf/2612.47551
published: '2026-12-29'
collected: '2026-12-31'
category: Agent
direction: 智能体规划 · 预算约束下成本优化
tags:
- Agent Planning
- Cost Optimization
- Budget Constraint
- LLM Agent
- Tool Use
one_liner: 提出联合规划决策框架DECAF，在保证成功率的前提下降低15-22%的智能体调用成本
practical_value: '- 电商智能客服、导购Agent可直接复用预算分配逻辑：先预留执行资金再做规划，避免无效思考消耗过多token成本

  - 多工具调用的推荐场景（如导购查库存、算优惠、下单链路）可复用路径选择的成本正则化策略，在效果损失可接受的前提下大幅降低调用成本

  - 重规划触发阈值规则（进度缺口≥δmin+λ$*重规划成本+slack）可直接迁移，避免不必要的重规划浪费资源'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前LLM Agent的规划过程常消耗大量token/工具调用成本，甚至超过任务执行本身的开销，固定规划策略要么浪费预算要么无法保证成功率，缺乏统一的成本感知的规划、选路、重规划联合决策机制。

### 方法关键点
- 三阶段联合决策架构：1）规划图构建阶段：先预留执行所需资金，仅在预算充足时新增规划草稿，合并不同草稿的有效状态降低重复计算；2）路径选择阶段：用带成本正则的整数规划选最优可行路径，平衡路径得分与执行成本；3）执行修复阶段：仅当实际进度与预测的差值超过阈值时触发重规划，避免无效重试。

### 关键实验
在AppWorld、ALFWorld、Sokoban、MuSiQue、MCP-Universe 5个基准上对比TAPE、CATS等7个基线，DECAF成本降低15-22%，成功率提升0.8-3.0个百分点；无预算上限对比TAPE时，平均准确率提升4.2个百分点，仅消耗65%的token成本。

**最值得记住的一句话**：即使是可负担的重规划也可能是浪费，仅当进度缺口足够覆盖重规划成本时重试才划算。
