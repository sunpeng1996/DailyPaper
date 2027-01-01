---
title: Eliciting User Intent through Adaptive Multiple-Choice Questions for Interactive
  Recommendation
title_zh: 面向交互式推荐的自适应选择题式用户意图挖掘框架
authors:
- Jujia Zhao
- Ruihao Yu
- Xin Xin
- Zhumin Chen
- Suzan Verberne
- Zhaochun Ren
affiliations:
- Leiden University
- Shandong University
arxiv_id: '2612.49707'
url: https://arxiv.org/abs/2612.49707
pdf_url: https://arxiv.org/pdf/2612.49707
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 交互式推荐 · 主动意图挖掘
tags:
- InteractiveRecommendation
- PreferenceElicitation
- BayesianModel
- ValueOfInformation
- LLMDistillation
one_liner: 提出ChoiceRec自适应选择题式交互推荐框架，低用户成本下大幅提升推荐效果与交互效率
practical_value: '- 交互范式可直接迁移到电商新用户冷启动、模糊搜索导购场景：给用户提供3-4个意图选项替代开放式提问，降低用户表达成本，同时系统可预判每个选项的反馈效果，避免语义歧义

  - 提问模块的候选构造逻辑可复用：从当前排序的Top高优item、推荐 cutoff 边界item、高不确定性方向item三类聚类生成选项，保证提问对最终排序的影响最大化

  - 交互触发策略可直接落地：用Value of Information估算提问的信息增益，仅当增益超过交互成本时触发提问，平衡推荐效果提升与用户体验

  - 工程实现上可参考蒸馏方案：用大模型生成标注数据，QLoRA微调1-2B小模型做线上选项文本生成，兼顾效果、延迟与成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有交互式推荐存在两大痛点：开放式对话要求用户主动表述模糊需求，认知成本高；用户反馈语义歧义大，系统无法提前预判反馈对意图建模的影响，导致交互效率低、推荐效果提升有限，亟需低交互成本、可预判反馈价值的主动意图挖掘机制。
### 方法关键点
- 维护贝叶斯高斯隐式意图记忆，存储用户意图的均值向量与各维度不确定性，初始化基于用户历史交互item embedding的平均归一化结果
- 「问什么」模块：从三类决策敏感item中选候选（当前Top高优item、推荐截断边界附近item、高不确定性方向item），聚类后生成3个可区分的意图选项加「以上都不是」选项；通过QLoRA蒸馏1.5B小模型生成选项的自然语言描述，降低线上调用成本
- 「什么时候问」模块：用Value of Information（VOI）估算提问带来的预期信息增益，仅当增益超过预设交互成本时触发提问，避免频繁打扰用户
- 意图更新逻辑：用户选中选项后通过拉普拉斯后验更新意图记忆，选中「以上都不是」则保持意图均值、扩大不确定性；排序时结合意图匹配度与不确定性探索分生成最终排序
### 关键实验结果
在Amazon Book、MovieLens 1M、LastFM三个公开数据集上对比11个SOTA基线（含非交互、传统交互、Agent类推荐）：NDCG@10相对最优基线提升27.0%~222.7%，全交互路径成功率PR@10提升40.0%~220.3%，平均首命中轮次AR@10下降30%以上，模拟用户选择与真人标注一致性超过93%。
### 核心结论
给用户提供「选择题」而非「填空题」的交互范式，是兼顾用户交互成本与推荐效果提升的高落地性优化方向
