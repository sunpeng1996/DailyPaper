---
title: 'Back from the Future: Simulation-Grounded Foresight for Consequential Decisions
  with LLM Agents'
title_zh: 面向LLM Agent高风险决策的仿真驱动前瞻支持框架Forescape
authors:
- Gaole He
- Yifan Zhang
- Tianle Ren
- Ying Huang
- Brian Y. Lim
affiliations:
- National University of Singapore
arxiv_id: '2612.50913'
url: https://arxiv.org/abs/2612.50913
pdf_url: https://arxiv.org/pdf/2612.50913
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 人机协作决策信任校准
tags:
- LLM Agent
- Human-Agent Collaboration
- Decision Support
- Calibrated Reliance
- Simulation
one_liner: 提出可插拔的仿真前瞻决策支持层Forescape，提升LLM Agent人机协作的决策表现与依赖校准
practical_value: '- 电商/广告场景涉及不可逆操作（如大额补贴发放、广告预算投放、用户权益调整）的Agent工作流，可复用Diverge-Simulate-Foresight流水线，先在沙箱仿真多候选方案的后续后果再推给运营审核，大幅降低误操作带来的业务损失

  - 人工审核Agent提案的场景可参考展示设计：优先用结构化对比表呈现各选项的任务影响、成本、后续可行性，同时关联标注后果与原始需求的匹配关系，可降低决策认知负担，提升审核准确率

  - 评估人机协作效果可复用两个核心指标：正确依从率（接受正确提案的比例）、正确否决率（否决错误提案的比例），量化校准人对Agent的依赖程度，避免过信赖/过不信任的极端情况'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
当前LLM Agent已可自主执行多步任务，但高风险、不可逆操作仍需人工审核；现有审核流程仅展示Agent提案，无下游后果信息，用户需自行推演后果，易出现盲目信任错误提案、或过度否决正确提案的问题，导致人机协作效率低、决策风险高。

### 方法关键点
- 设计可插拔的Forescape决策支持层，仅在Agent提出不可逆操作时触发，不干扰正常可逆操作的执行效率
- 核心采用Diverge-Simulate-Foresight流水线：首先生成包含原提案在内的3个差异化可执行候选方案，然后在沙箱环境仿真每个方案的后续执行轨迹，最后合成结构化的前瞻后果信息
- 设计4种前瞻信息展示形式，交叉验证「效用信息（结构化多维度对比表）」「理由信息（关联任务要求的匹配标注）」的单独与组合效果

### 关键实验
281名被试的组间实验，对比无前瞻基线与4种前瞻展示方案，覆盖零售、航空6个多步决策任务：
- 相比无前瞻基线，带仿真前瞻的方案最优决策率提升21%，任务成功率提升27%，对错误提案的正确否决率提升34%，同时对正确提案的依从率保持在89%的高位
- 同时包含效用+理由信息的Explanatory Foresight表现最优，正确否决率比其他3种前瞻方案再高18%

### 核心结论
面向人的Agent决策支持，核心不是解释Agent的内部推理逻辑，而是直观展示每个选项的执行后果以及和目标的匹配关系
