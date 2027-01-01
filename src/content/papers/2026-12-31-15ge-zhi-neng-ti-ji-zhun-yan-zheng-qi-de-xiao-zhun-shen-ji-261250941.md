---
title: 'Verifying the Verifiers: A Calibrated Audit of 15 Agent Benchmarks'
title_zh: 15个智能体基准验证器的校准审计研究
authors:
- Dingjie Song
- Yaoyao Qian
- Lichao Sun
- Tianyu Shi
- Eric Yang
affiliations:
- Gradient Network
- Lehigh University
arxiv_id: '2612.50941'
url: https://arxiv.org/abs/2612.50941
pdf_url: https://arxiv.org/pdf/2612.50941
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 基准验证器缺陷审计
tags:
- Agent Benchmark
- Evaluation
- Verifier
- Audit
- Calibration
one_liner: 提出校准型审计框架Verifier2，量化15个主流Agent基准的验证缺陷率及对榜单的影响
practical_value: '- 自研电商导购/客服Agent做效果验证时，可复用Verifier2的6步审计流程检查验证器的false pass/fail问题，避免训练时强化错误行为

  - 上线推荐/Agent业务效果基准时，不要仅靠「移除缺陷任务后排名不变」判定基准可靠，该方法对低于8~16分的偏差检测能力极弱，建议搭配重判+难度匹配的方差校验

  - 用开源Agent基准做模型选型时，需注意17%~96%的任务存在严重缺陷，榜单分差小于10分时不要直接判定模型优劣，补充业务场景实测'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
Agent基准的验证器直接决定模型得分排名、也作为RL训练的奖励信号来源，但现有验证器审计无统一校准标准，缺陷率不可比，也不清楚缺陷对排名的实际影响，错误验证器会导致训练崩溃、模型排序失真。

### 方法关键点
- 提出Verifier2审计pipeline：先由GPT-6.2 Sol作为审计器按6步固定协议扫描任务缺陷，再由Opus 5.5作为独立第三方裁判判定缺陷有效性，合并重复问题后用固定规则划分严重等级
- 构建含1778个已知标注缺陷的数据集校准审计器召回率，prompt优化时平衡召回率和误报率
- 对15个主流AI实验室发布的Agent基准共1417个任务做统一审计，结合公开leaderboard数据评估缺陷对得分、排名的实际影响

### 关键实验
对比baseline为同模型单句prompt，Verifier2在已知缺陷测试集上召回率70%，比单句prompt高19个百分点；15个基准的严重缺陷任务占比17%~96%，大部分基准缺陷以false fail为主；翻转判定为错判的结果后，8个榜单的平均得分变动范围为-5.0到+9.7分；常规的移除缺陷任务的鲁棒性校验仅能检测到平均8.8~16分以上的模型得分偏差，对小偏差完全不敏感。

### 核心结论
基准报告必须说明验证器的校验方式以及鲁棒性检查的最小可检测效应，分差小于10分的Agent基准榜单排名不具备统计可靠性。
