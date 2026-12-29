---
title: Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents
title_zh: 面向自主实验室Agent的模拟到真实蒸馏与Adapter缩放方法
authors:
- Emmanuel A. Olowe
- Danial Chitnis
affiliations:
- The University of Edinburgh
arxiv_id: '2612.44020'
url: https://arxiv.org/abs/2612.44020
pdf_url: https://arxiv.org/pdf/2612.44020
published: '2026-12-26'
collected: '2026-12-29'
category: Agent
direction: Agent 小模型蒸馏与LoRA缩放优化
tags:
- Distillation
- LoRA
- Small Language Model
- Agent
- Sim-to-Real
one_liner: 通过模拟验证的教师蒸馏+训练后LoRA缩放，降低小模型Agent停滞率，提升长程任务完成率
practical_value: '- 做小模型Agent蒸馏时不要直接用满LoRA权重，可通过训练后缩放s=0.6~0.7的权重，在保留蒸馏收益的同时大幅降低循环、停滞等长程任务故障，不需要重新训练，成本极低

  - 蒸馏训练数据优先使用经过模拟执行验证的教师输出，避免引入错误流程，比纯人工标注/大模型无验证输出的质量更可控，适合业务端对Agent执行准确率要求高的场景（比如电商客服Agent、智能运营Agent）

  - 长程任务Agent评估需单独统计停滞、循环等异常行为指标，不能只看完成率，这类异常对业务体验的负面影响远大于普通执行错误'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
自主实验室Agent的测量自动化是典型长程任务，后续步骤高度依赖前序状态和读数，小模型可本地化部署但缺乏专业领域知识、长流程易漂移出错；传统大模型蒸馏得到的小模型容易陷入错误回溯循环、停滞率高，无法落地到真实硬件执行场景。

### 方法关键点
- 蒸馏流程：用35B参数的Qwen4大模型作为教师，在模拟环境中生成测量执行流程，仅保留通过控制器验证（命令、读数、结果、安全关机全部合规）的样本作为训练数据，覆盖434个任务家族共2528条流程、160个解读任务、400组对话
- 训练策略：对Qwen3.5-4B、9B小模型做LoRA微调（rank=128），固定主干权重仅学习Adapter参数
- 训练后优化：无需重训，通过缩放系数s调整LoRA权重的生效比例，公式为 `W = W0 + s * ΔW`，降低蒸馏带来的过拟合风险

### 关键结果
- 模拟环境61任务：4B小模型在s=0.7时完成数从基线18提升到33，停滞数从2降到5；s=1时完成数跌到22，停滞数飙升到18，出现明显性能悬崖
- 真实硬件48个控制+测量任务：4B模型s=0.7时完成数从15升到23，22个任务的停滞率从13/22降到3/22，循环次数从9降到1；9B模型s=0.65时完成数从18升到24，24个测量任务中正确配置数从1升到19

### 核心结论
小模型Agent蒸馏后不要直接使用全量LoRA权重，通过训练后缩放Adapter权重可以零成本同时提升任务完成率和稳定性
