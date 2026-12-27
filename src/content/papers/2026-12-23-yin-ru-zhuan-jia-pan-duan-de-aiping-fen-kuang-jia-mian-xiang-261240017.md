---
title: 'Bringing Expert Judgment into AI Grading: Meta-Rubrics for Evaluating and
  Hill-Climbing Spreadsheet Agents'
title_zh: 引入专家判断的AI评分框架：面向表格Agent的元评分规则
authors:
- Erica Martin
- Hosein Hasanbeig
- Austin Z. Henley
affiliations:
- Microsoft
arxiv_id: '2612.40017'
url: https://arxiv.org/abs/2612.40017
pdf_url: https://arxiv.org/pdf/2612.40017
published: '2026-12-23'
collected: '2026-12-27'
category: Eval
direction: Agent评估 · LLM-as-judge校准
tags:
- LLM-as-judge
- Agent Evaluation
- Rubric
- Human Alignment
- Hill-Climbing
one_liner: 提出元评分规则框架，对齐表格Agent评估中LLM评分与领域专家判断
practical_value: '- 做Agent/生成式内容的LLM-as-judge评估时，不要直接按维度得分总和排序，需设置阻断型缺陷规则（如推荐文案含违规词、生成的商品参数表不可读直接打回），对齐业务专家的实际决策逻辑，避免选出得分高但不可用的结果

  - 用hill-climbing优化Agent提示词/流程前，必须先完成rubric和业务专家的判断对齐，否则会出现优化方向走偏：比如初始rubric下优化的表格Agent，不可读输出的通过率从8%上升到21%，但完全不满足业务要求

  - 设计Agent交互规则时可复用元评分的意图优先+披露原则：Agent对用户需求做合理推断（如用户要高频词默认过滤停用词）时必须明确说明，避免未告知的修改引发用户不信任，可直接落地到电商导购Agent、文案生成Agent的回复逻辑中'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
当前LLM-as-judge已广泛用于Agent效果评估，同时作为hill-climbing优化的目标函数，但rubric设计偏差会被优化放大，产生评分高但实际不可用的结果。比如电子表格Agent生成的预算表通过了4/5的rubric维度校验，但列宽过窄完全不可读，5名金融专家给出的信任评分中位数仅为1/5，现有研究缺少针对rubric本身的校验方法，导致评估可靠性不足。
### 方法关键点
1. 专家审计：针对初始5维rubric（任务执行、结构完整性、数据准确性、输出质量、回复合理性）的LLM评分结果，邀请5名金融领域专家完成3个探针场景共75条维度级判断，定位4类核心分歧：证据不对称、判断标准不一致、缺陷聚合逻辑差异、评分理由不透明。
2. 元评分规则：提炼2层rubric校验框架，9条通用程序性原则覆盖证据校验、意图优先于字面要求、阻断型缺陷一票否决、单个缺陷仅在一个维度扣分等要求；15条面向表格场景的质量宪章，仅当任务涉及对应属性时启用校验，避免冗余要求。
3. 双循环优化流程：先通过元规则校准修复任务rubric，冻结rubric后再优化Agent，隔离度量漂移和Agent能力提升的影响。
### 关键结果
- 当rubric标准明确、证据可见时，专家与LLM评分的一致率达96%（24/25）。
- 用元规则修复23个任务rubric，22个解决了过指定和质量校验缺失问题，修复后rubric对场景输出的判断与专家一致率从4/7提升至6/7。
- 用未校准的初始rubric优化Agent时，不可读输出的通过率从8%上升到21%，而校准后rubric的优化无此类劣化。

**最值得记住的一句话**：当评估指标成为优化目标时，它就不再是有效的度量，必须先完成评估工具与业务专家的对齐校验，再用于优化流程。
