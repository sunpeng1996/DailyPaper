---
title: Uncertainty-Aware Risk Control for AI Agents
title_zh: 面向AI Agent的不确定性感知风险控制框架
authors:
- Michail Spitieris
- Massimiliano Ruocco
- Per Gunnar Auran
affiliations:
- SINTEF Digital, Norway
- NTNU, Norway
arxiv_id: '2612.48205'
url: https://arxiv.org/abs/2612.48205
pdf_url: https://arxiv.org/pdf/2612.48205
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 多步推理风险控制
tags:
- Agent
- Uncertainty Estimation
- Risk Control
- Intervention Policy
- Conformal Calibration
one_liner: 提出ucagent框架，在多步LLM Agent中实现错误率可控前提下最小化干预成本
practical_value: '- 多步业务Agent（如导购Agent、搜索query拆解Agent）可复用校准阈值干预逻辑：用置信度加权的step error阈值触发审核，比随机审核降低50%+成本，同时保证错误率达标

  - 不确定性得分选型无需盲目追求高AUROC：得分的阈值分布、和业务干预成本的适配性比单纯排序能力更影响最终成本

  - 可直接复用Learn-then-Test校准流程：用少量同分布标注任务校准干预策略，可统计保证最终错误率不超过预设阈值，适合对容错率有要求的业务（如营销文案生成、售后Agent）

  - 短链任务（2-4步）可优先用固定阈值校准方案：性能和复杂价值最优策略接近，工程实现成本极低'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
多步LLM Agent的早期决策错误会沿推理链传播，即使后续步骤全部正确也会导致最终结果错误；现有干预策略要么随机审核成本过高，要么缺乏最终错误率的统计保障，无法在运营成本和业务风险之间做可控权衡，难以落地对容错率有明确要求的ToC/ToB Agent场景。
### 方法关键点
- 分两阶段实现风险可控：训练阶段估计每步错误概率、不同干预动作的风险降低收益；校准阶段用Learn-then-Test统计检验，选择满足预设错误率约束的最低成本策略
- 支持4种step级不确定性得分：不一致度、语义熵、口头置信度、置信度加权一致性，经isotonic回归映射为实际错误概率
- 干预选择基于价值最优准则：对比重采样、回退、本地审核、大模型咨询、全量移交等动作的风险降低收益与成本，选择净价值最高的动作
- 适配真实业务场景：支持审核漏判、大模型咨询错误等非理想干预场景，自动调整干预策略
### 关键实验
在MuSiQue、2WikiMultiHopQA、FinQA三个多步推理数据集上测试，对比随机审核、全量审核等baseline：10%错误率目标下，校准阈值策略比随机审核在MuSiQue上降低57%成本，错误率仅从7.0%上升到8.5%；接入低成本大模型咨询的策略比仅人工审核再降15%成本；2-4步短链任务下，简单阈值策略和复杂全量控制器的成本差不超过0.09单位，错误率差不超过1个百分点。
### 核心结论
不确定性得分的step-level AUROC高低无法直接预测最终干预策略的成本，得分的阈值分布、和业务场景的适配性比单纯排序能力更重要
