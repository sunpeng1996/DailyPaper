---
title: Patch-Conditioned Regression Recovery from Partial Success in Coding Agents
title_zh: 面向编码Agent部分成功场景的补丁条件回归修复
authors:
- Lang Hong Nguyet Anh
- Ho Viet Duc Luong
affiliations:
- Hanoi University of Science and Technology
arxiv_id: '2612.41320'
url: https://arxiv.org/abs/2612.41320
pdf_url: https://arxiv.org/pdf/2612.41320
published: '2026-12-24'
collected: '2026-12-28'
category: Agent
direction: 编码Agent 部分成功场景回归修复优化
tags:
- Coding Agent
- Agent Resilience
- Program Repair
- Benchmark
- Regression Recovery
one_liner: 提出编码Agent部分成功场景下的PCRR回归修复任务，配套67样本基准并验证现有模型性能上限
practical_value: '- 设计业务Agent容错机制时可参考PCRR双约束思路，要求修复次生问题时不破坏已达成的正确业务目标，例如促销规则配置Agent改bug时不丢失已生效的满减逻辑

  - Agent效果评估新增「中间状态可恢复性」维度，替代单一的最终成败判定，有效降低业务Agent上线后的故障风险

  - 给Agent的提示词显式列出双任务约束（保留已有正确结果+修复新增错误），可稳定提升次生问题修复率，该结论可直接复用在各类业务Agent的prompt优化中'
score: 6
source: arxiv-cs.CL
depth: abstract
---

### 动机
现有编码Agent仅以最终补丁是否解决问题为评估标准，未覆盖「部分成功」中间态：即生成的补丁修复了目标问题，但引入原有正常功能的回归，这类场景下的修复能力缺乏系统研究与基准支撑。
### 方法关键点
定义Patch-Conditioned Regression Recovery (PCRR)任务，要求Agent修复引入的回归时，不能撤销已实现的目标问题修复；构建Repair-the-Repair基准，覆盖43个SWE-bench问题的67个经行为验证、来自编码Agent自然输出的部分成功状态。
### 关键结果
跨3个模型族、2种恢复条件测试，Recovery@1仅为11.9%~23.9%，完全恢复难度极高；失败案例多为保留目标修复但未解决回归，而非为修复回归丢失目标结果；显式告知Agent双恢复义务可稳定提升回归修复率，但对目标保留和完全恢复的效果存在模型依赖；同一问题不同中间态的恢复结果差异显著，可恢复性同时取决于原问题和Agent生成的中间状态。
