---
title: 'The System--Specification Alignment Problem: Forming, Assessing, and Warranting
  Competence in Artificial Agents'
title_zh: 系统-规范对齐问题：人工Agent能力的构建、评估与可信度保障
authors:
- Kobe Knowles
- Michael Witbrock
- Gillian Dobbie
affiliations:
- University of Auckland
- NAOInstitute
arxiv_id: '2612.49639'
url: https://arxiv.org/abs/2612.49639
pdf_url: https://arxiv.org/pdf/2612.49639
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 能力构建与可信度评估框架
tags:
- Agent Competence
- System-Specification Alignment
- Evaluation Framework
- Out-of-distribution Generalization
- Imitation Learning
one_liner: 提出系统-规范对齐问题（SSAP）框架，将Agent能力构建与验证作为统一迭代设计问题
practical_value: '- 评估业务Agent（如电商导购、客服Agent）或大模型能力时，不要仅看基准指标，需设计超出训练分布的诊断用例，排除捷径学习、数据记忆等干扰，验证真实泛化能力

  - 迭代优化AI系统时，严格区分调参用验证集与完全独立的效果验证holdout集，参与过系统设计/调优的证据不能再用于效果验证，避免过拟合迭代过程

  - 训练多步任务Agent时，可通过限制观测范围、增加环境交互要求的方式，迫使Agent学习通用执行流程而非依赖位置/样本特定规则，提升跨场景适配能力'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有Agent能力构建与评估流程分离，高基准得分无法证明Agent掌握目标能力，可能依赖训练分布内的捷径或数据记忆，且训练过程的随机波动会导致落地效果不稳定，缺乏统一框架同步解决能力构建与可信度验证问题。
### 方法关键点
- 定义系统-规范对齐问题（SSAP），将Agent形成系统（环境、架构、训练流程）与评估系统作为统一整体迭代优化，对齐预设能力目标与适用范围
- 三条证据约束：Form统计多独立运行的效果分布与训练成本，Assess通过诊断测试排除指标的对立解释（如记忆、位置相关捷径），Warrant仅在证据支持的范围内声明能力边界
- 迭代原则：指导系统重设计的证据纳入形成流程，后续效果验证必须使用完全未参与设计的全新独立数据
### 关键结果
以整数四则运算为测试场景：
- 初始9×9视野Agent在5位以内运算准确率≥0.986（加减乘），除法0.850，超过5位准确率骤降，8位时接近0
- 改用5×5视野迫使Agent学习通用运算流程与移动策略，12位加法准确率仍达0.837、减法达0.746，远优于原系统的0准确率
- 严格遵循证据原则的情况下，所有能力声明仅覆盖证据支持的范围，不做超范围推断
### 核心结论
所有AI系统的能力声明都必须严格限定在证据支持的范围内，脱离适用场景的高指标没有业务价值。
