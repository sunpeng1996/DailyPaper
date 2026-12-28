---
title: 'Beyond target-score optimization: safety-gated recursive self-improvement
  of clinical AI agents'
title_zh: 超越目标得分优化：带安全门控的临床AI Agent递归自改进
authors:
- Suyang Xi
- Songtao Hu
- Shansong Wang
- Mojtaba Safari
- Mingzhe Hu
- Qiyi Xie
- Chenxi Yang
- Luke del Balzo
- Zhaolin Chen
- Xiaofeng Yang
affiliations:
- The University of Chicago
- University of Pennsylvania
- Vanderbilt University
- Emory University
- Monash University
arxiv_id: '2612.41292'
url: https://arxiv.org/abs/2612.41292
pdf_url: https://arxiv.org/pdf/2612.41292
published: '2026-12-24'
collected: '2026-12-28'
category: Agent
direction: Agent自进化 · 安全门控优化
tags:
- AI Agent
- Recursive Self-Improvement
- Safety Gate
- Lineage-guided Search
- Self-evolution
one_liner: 提出带安全门控的临床AI Agent递归自改进框架ClinEvolve，兼顾优化收益与决策安全性
practical_value: '- 可复用安全门控机制：推荐/广告Agent自迭代时，新增业务规则校验（如合规、负向反馈率阈值）作为接受迭代的前置条件，避免指标涨但体验/合规崩的问题

  - 迭代评估优化：不要只看目标核心指标（如CTR、GMV），额外统计新增bad case占比，将其作为迭代是否通过的核心参考，降低策略迭代的隐性代价

  - 搜索策略优化：策略迭代时可采用lineage-guided搜索替代贪心搜索，通过后代版本的长期增益选最优版本，避免陷入局部最优

  - 可迁移自改进架构：做跨场景适配Agent时，可设计元Agent同时优化任务策略和自身的修复逻辑，提升跨环境、跨backbone的迁移效果'
score: 7
source: arxiv-cs.AI
depth: abstract
---

### 动机
递归自改进允许AI Agent改写自身程序与生成改写的逻辑，但仅优化目标得分无法感知修改带来的隐性问题：改对部分决策的同时可能引入更多新错误，在高风险场景代价不可接受。
### 方法关键点
ClinEvolve框架核心设计：
1. 沙箱内的元Agent同时修复临床决策执行程序、改写自身的修复逻辑
2. 所有修改必须通过预留样本集上的预设安全门（新增错误不超过阈值）才会被正式接受
3. 采用lineage-guided搜索，按后代版本的增益而非自身单版本得分筛选最优版本，规避贪心搜索的局部最优问题
### 关键结果数字
- 2400例急腹症患者数据集上，指南遵循错误率从32.6%降至23.3%，新增错误决策占比10.1%，接近未修改Agent的重跑波动9.7%
- 移除安全门后目标收益更高，但新增错误占比几乎翻倍
- 自改进后的修复器在全新Agent上可降10.5个百分点的错误率，优于原始修复器的7.3个百分点，且跨模型backbone、跨疾病、跨EHR环境均保持优势
