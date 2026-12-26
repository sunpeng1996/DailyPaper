---
title: Clarification Timing under a Fixed Search Budget
title_zh: 固定搜索预算下澄清问题的时机决策
authors:
- Zhimei Chen
- Mu Chen
affiliations:
- Independent Researcher, China
- Mohamed bin Zayed University of Artificial Intelligence, UAE
arxiv_id: '2612.41080'
url: https://arxiv.org/abs/2612.41080
pdf_url: https://arxiv.org/pdf/2612.41080
published: '2026-12-24'
collected: '2026-12-26'
category: Agent
direction: Agent 搜索澄清时机优化
tags:
- Clarifying Question
- Search Agent
- Search Budget
- Value of Information
- Controlled Evaluation
one_liner: 提出Onset控制协议，量化固定搜索预算下澄清问题时机对搜索效果的影响
practical_value: '- 电商/搜索Agent处理歧义query时，若搜索预算≤8次，优先在检索前发起澄清，可直接提升50%+的成功率，无需复杂的提问选择逻辑，固定询问最高概率意图即可达到最优效果

  - 若query歧义维度≥4（如包含多个属性歧义）且搜索预算充足，可先做半程探索、识别可返回结果的意图后再提问，效果更优

  - 可复用Onset的控制变量实验框架，在业务场景下隔离其他变量，量化澄清时机、交互成本的ROI，避免端到端评估的混淆偏差

  - 晚提问的损失全部来自无效探索浪费的检索预算，若搜索调用成本高，优先早提问还能降低平均检索次数，节省算力成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
深度搜索Agent处理歧义请求时，澄清时机的影响被端到端评估中的模型、提问措辞、搜索次数等变量混淆，无法单独量化；而搜索调用和用户交互都是有限额的稀缺资源，时机错配会直接浪费预算、降低成功率。

### 方法关键点
- 设计Onset控制协议，固定总搜索预算、意图先验分布、搜索规则，仅调整澄清问题的提问时机，隔离其他变量的干扰
- 基于AmbigNQ公开歧义问答数据集构建测试集，预存真实Web搜索片段的BM25排序结果，提前标记每个歧义意图的证据所在检索页
- 对比3类提问时机（搜索前、半程、预算耗尽前）、3种提问选择策略（固定问最高概率意图、信息增益最大化、信息价值最大化），采用无LLM、无人工参与的精确期望评估，排除采样误差

### 关键结果
实验在792条测试歧义问题上开展，基线为无澄清的纯搜索策略、全知意图Oracle。核心数字：
- 4次搜索预算下，搜索前提问成功率达0.446，较无澄清的0.283提升57.6%，较晚提问高0.016；且所有提问策略的意图准确率均为0.779，晚提问的损失全部来自无效探索浪费的检索预算
- 8次搜索预算下，时机带来的成功率差异不显著；针对歧义维度≥4的请求，半程提问较搜索前提问成功率高0.016
- 固定选最高概率意图的提问策略，效果与信息增益、信息价值策略几乎无差，无额外收益

**最值得记住的一句话**：小预算搜索场景下，澄清问题的提问位置远重要于措辞，优先先澄清再搜索是最优默认策略
