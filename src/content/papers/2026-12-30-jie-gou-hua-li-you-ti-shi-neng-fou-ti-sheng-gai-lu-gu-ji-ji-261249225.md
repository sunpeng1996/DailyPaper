---
title: Do Structured Rationale Prompts Improve Probability Estimates? A Retrospective
  Metaculus Study
title_zh: 结构化理由提示能否提升概率估计？基于Metaculus的回顾性研究
authors:
- Pareel Amre
- Adam Jatowt
- Michael Färber
- Subhendu Khatuya
arxiv_id: '2612.49225'
url: https://arxiv.org/abs/2612.49225
pdf_url: https://arxiv.org/pdf/2612.49225
published: '2026-12-30'
collected: '2027-01-01'
category: LLM
direction: LLM提示优化 · 概率估计校准
tags:
- PromptEngineering
- ProbabilityEstimation
- BrierScore
- LLMReasoning
- Calibration
one_liner: 实测结构化理由提示对LLM概率估计的效果，因模型而异，Qwen3思维链模式可显著降Brier分
practical_value: '- 做LLM驱动的需求预测、营销效果预估类任务时，不要盲目添加结构化理由要求：大部分场景下中性提示的Brier分和准确率更优，仅小参数量化模型可从特定结构提示获益

  - 业务中使用LLM输出的confidence字段必须明确定义含义：同一份输出按「选中答案置信度」和「目标事件概率」两种解读，Brier分排名完全相反，避免错用导致决策失误

  - 搭建预测类Agent时优先开启模型内置的thinking/推理模式：Qwen3开启thinking后Brier分下降0.031，且对无效输出 fallback
  0.5的场景下增益仍稳定，可直接复用该配置

  - 概率估计类任务的基线模型选型可参考实验结论：相同任务下GPT-OSS-120B > Qwen3-32B > Qwen2.5-7B的Brier表现，可直接作为基线选型参考'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM已广泛应用于业务预测、风险评估等场景，提示中对理由输出的结构化要求会改变输出的概率值，但固定输入下的效果差异缺乏量化验证，直接影响预测类系统的决策准确性。
### 方法关键点
- 数据集：1580个已结项的Metaculus二元预测问题，配套3387篇对应新闻，固定输入跨提示对比
- 提示配置：1个中性理由基线prompt，8个结构化prompt（覆盖源可信度评估、时间锚点、推理步骤等要求）
- 测试模型：Qwen2.5-7B-Instruct、Qwen3-32B、GPT-OSS-120B，覆盖不同参数规模与推理模式
- 评估：主指标为Brier score（越低越好），辅助指标为标签准确率、校准误差
### 关键结果
- 100题分层抽样中，24组结构化提示与基线的Brier差要么包含0，要么基线更优；255题面板中仅量化Qwen2.5可从结构化提示获益，最大Brier降0.068，增益集中在概率与答案不一致的场景
- Qwen3开启thinking模式后Brier降0.031（95% CI [0.015,0.047]），无效输出fallback 0.5时增益仍稳定；GPT-OSS提升推理努力度的增益受无效输出影响明显
- T=0时基线prompt的标签准确率最高达76.73%，结构化提示普遍准确率更低；confidence字段的两种解读会完全反转Brier排名

> 最值得记住的一句话：结构化理由提示对LLM概率估计无通用增益，业务落地前必须做针对性验证，且必须明确定义输出概率字段的含义
