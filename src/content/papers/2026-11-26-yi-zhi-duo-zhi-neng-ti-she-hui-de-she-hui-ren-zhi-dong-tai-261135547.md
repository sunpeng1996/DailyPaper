---
title: Collective Intelligence or Collective Error? Social-Epistemic Dynamics in Diverse
  Multi-Agent Societies
title_zh: 《异质多智能体社会的社会认知动态：集体智慧还是集体错误？》
authors:
- Akash Das
- Ishan Roy
arxiv_id: '2611.35547'
url: https://arxiv.org/abs/2611.35547
pdf_url: https://arxiv.org/pdf/2611.35547
published: '2026-11-26'
collected: '2026-11-30'
category: MultiAgent
direction: 多智能体协作 · 社会认知动态优化
tags:
- MultiAgent
- LLM
- Collective Intelligence
- Social Dynamics
- Epistemic Alignment
one_liner: 揭示异质多智能体集体可靠性核心取决于社会影响力与认知能力的对齐度而非单纯多样性
practical_value: '- 搭建多Agent协作系统（如选品会审、营销方案评估、内容审核）时，不要盲目堆异质性Agent，优先将Agent话语权权重与历史任务准确率绑定，对齐社会影响力与认知能力，可带来3~5pp的性能提升

  - 需规避集体决策错误场景（如爆款选品踩坑、广告投放策略失误）时，可引入evidence-gated更新机制：当新输入信息与已有证据冲突时，降低来源身份权重，避免被高地位低能力Agent带偏，可减少约50%的社会override效应

  - 多Agent系统的收敛不可直接作为决策可靠信号，需监控认知多样性留存率，若多样性快速降到0.3以下，大概率是社会影响力压过了证据本身，需及时调整交互规则'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
当前多Agent系统普遍依赖异质性LLM Agent协作，业界默认多样性即可带来集体智慧，但实际交互中Agent会过度信任社会影响力高的信息源，反而放大集体错误。现有研究大多仅关注多样性对性能的提升效应，未区分证据驱动的认知更新与来源驱动的社会影响的差异，也未明确社会结构对集体可靠性的作用机制，亟需系统性梳理异质多Agent社会的认知动态规律。
### 方法关键点
- 提出社会认知框架，将多Agent社会拆解为Agent群体、交互拓扑、异质性配置、社会地位、信任度5个独立可调控维度，可单独控制社会影响力与认知能力的对齐度（SEA）
- 明确拆分认知影响（由任务相关证据驱动的信念更新）和社会影响（由信息源置信度、地位、信任度驱动的信念更新），可量化两类因素对集体决策的单独贡献
- 提出evidence-gated更新机制：当收到的信息与已有证据冲突时，选择性降低社会影响权重，在不阻断交互的前提下缓解社会诱导的错误
### 关键实验
基于Qwen、Llama、Gemma、Phi系列异质LLM，在GSM8K、MMLU-Pro、GPQA、TruthfulQA、ALFWorld 5个基准测试，对比7种典型社会结构配置：
- 单纯无结构异质性仅能带来0.5~2pp的准确率提升，且仅保留35%的初始认知多样性
- 社会影响力与认知能力强对齐的结构，可带来3.5pp（GSM8K）、5.0pp（MMLU-Pro）、3.9pp（ALFWorld）的准确率提升
- 社会影响力与认知能力反向对齐的对抗结构，会带来2.8pp（GSM8K）、5.4pp（MMLU-Pro）、1.8pp（ALFWorld）的准确率下降
- evidence-gated机制可降低约52%的社会override效应，大幅缓解对抗结构下的性能损失
### 核心金句
多Agent系统的集体可靠性不取决于Agent的能力或多样性本身，而取决于其社会结构是否会放大认知可靠的信息。
