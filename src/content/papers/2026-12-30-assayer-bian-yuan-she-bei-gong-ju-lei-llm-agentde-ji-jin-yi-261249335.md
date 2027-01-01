---
title: 'Assayer: Aggressive Compilation, Conservative Release for Tool-Using LLM Agents
  on Edge Devices'
title_zh: Assayer：边缘设备工具类LLM Agent的激进编译与保守发布框架
authors:
- Agastya Seth
- Yash Tomar
- Sehej Jain
affiliations:
- Independent Researcher
arxiv_id: '2612.49335'
url: https://arxiv.org/abs/2612.49335
pdf_url: https://arxiv.org/pdf/2612.49335
published: '2026-12-30'
collected: '2027-01-01'
category: Agent
direction: 边缘LLM Agent编译与发布优化
tags:
- EdgeAgent
- LLMCompiler
- ReleaseGate
- AgentSafety
- ModelDistillation
one_liner: 提出跨6层优化+统计发布门控的边缘LLM Agent编译框架，大幅降延迟同时保效果与安全
practical_value: '- 边缘端Agent优化优先做「改变计算逻辑」的动作：将高频固定流程固化为代码模板、精简冗余prompt输出、选用小激活参数的MoE模型、蒸馏任务专属小模型、加投机解码，收益远高于单纯调量化、推理步长等配置，不会损失效果甚至可提升

  - Agent上线校验可复用门控逻辑：放弃传统的单样本负向翻转校验（不适用随机Agent），改用分请求类型的非劣效检验+零违规写入硬约束+资源达标校验，每次用全新未泄露的holdout集测试，避免过拟合测试集

  - 高风险Agent（如电商代客下单、自动发营销消息类）可加独立的确定性动作防护层：所有写入操作必须匹配用户明确请求、符合预设规则，不依赖大模型自身安全能力，可拦截几乎所有违规输出'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有边缘LLM Agent优化多针对单指标（速度/精度）做单层优化，每层优化的损失会引发行为级故障（比如错误写入日历、虚假宣称任务完成），传统perplexity、整体准确率指标完全无法检测这类问题，极易导致上线后出现安全事故。
### 方法关键点
- 6层跨栈编译优化：覆盖工作流、prompt套壳、权重、推理预算、模型选型、解码器6个维度，生成内容寻址的候选构建版本，支持跨层联合搜索最优配置
- 确定性写防护：所有写入操作独立于大模型做校验，必须匹配用户明确请求、符合预设规则（比如预约必须在用户指定时间窗口内），主动拦截违规操作
- 统计发布门控：候选版本必须通过4项校验才可上线：1）任务成功率对比基线非劣（95%置信度下降幅不超2个点）；2）零违规写入；3）内存/延迟符合设备预算；4）采用全新未泄露的holdout集测试，预注册协议可复现审计，失败版本绝不复用同一数据集重测
### 关键实验
在Apple M4 Pro上测试邮件/日历工具Agent，对比全推理的4B baseline：3B激活参数的MoE版本成功率99.7%，延迟降至0.21倍；蒸馏0.8B小模型成功率100%，延迟降至0.1倍；门控成功拦截了3个速度、精度都达标但存在安全违规的版本；传统单样本负翻转校验完全无法适配随机Agent，同效果版本通过率为0。
最值得记住的一句话：边缘Agent优化不能只看速度和整体精度，「激进优化+保守发布」的分离架构，是兼顾效率、效果、安全的核心路径。
