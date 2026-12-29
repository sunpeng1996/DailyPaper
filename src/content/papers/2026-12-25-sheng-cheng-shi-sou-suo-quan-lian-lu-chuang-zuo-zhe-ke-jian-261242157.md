---
title: Who Gets Seen? Creator Visibility from Ranking to Generation
title_zh: 生成式搜索全链路创作者可见性研究：从排序到生成阶段
authors:
- Niloufar Naeeni
- Shayan Alipour
- Mehdi Kargar
- Morteza Zihayat
affiliations:
- Toronto Metropolitan University
arxiv_id: '2612.42157'
url: https://arxiv.org/abs/2612.42157
pdf_url: https://arxiv.org/pdf/2612.42157
published: '2026-12-25'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · 全链路曝光公平性优化
tags:
- Generative Search
- Learning-to-Rank
- Exposure Fairness
- LLM4Rec
- RAG Pipeline
one_liner: 提出曝光感知排序框架EAR，在保留相关性前提下优化生成式搜索全链路创作者曝光分布
practical_value: '- 可复用EAR的 pairwise 损失改造思路：在排序目标中加入「用户/创作者历史关注度+当前query下排序置信度」的联合信号，在不损失
  relevance 前提下平衡头部/腰尾部创作者/商家的曝光，适合内容平台、电商达人推荐场景

  - 生成式RAG推荐系统的公平性评估不能只看排序阶段结果，必须追踪到最终生成的响应，否则会低估头部效应的实际影响

  - 可参考论文的控制变量实验方法：固定候选集仅调整排序顺序，量化不同LLM对输入位置的敏感程度，选择适配业务的生成底座，降低位置偏差的影响

  - 电商达人/商家推荐场景可直接复用曝光度指标计算逻辑，量化不同群体的实际曝光占比，辅助业务的生态平衡策略设计'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
生成式搜索已成为线上曝光的核心分配渠道，现有研究大多只关注排序阶段的公平性，忽略了下游LLM生成阶段会重新调整曝光分布；创作者搜索场景下，头部创作者往往同时具备高关注度和高相关性，直接打压头部会损伤推荐相关性，亟需在保相关性前提下平衡全链路曝光的方案。

### 方法关键点
- 提出Exposure-Aware Ranking (EAR) pairwise 学习框架：将创作者历史关注度`a(c)`和当前query下的排序置信度`ρ`结合，生成query感知的曝光信号`e`，修改RankNet的pairwise损失，要求低 relevance 高曝光的候选和更高 relevance 候选之间的分差更大，不会直接反转相关性排序
- 构建端到端生成式搜索 pipeline：检索出top50候选后，经EAR重排取top10送入LLM生成最终top5推荐，固定候选集、prompt等变量，仅调整排序策略验证曝光传播规律

### 关键结果
基于Kaito（1893条项目query、1085个创作者）、GiveRep（1166条query、548个创作者）两个公开创作者数据集，对比多种公平性/流行度感知排序基线及3个生成底座：
1. EAR在两个数据集、三个重排backbone下均实现nDCG提升+曝光降低，BGE-base+EAR配置下nDCG@5比最优基线高41.3%
2. EAR干预后，生成结果中高关注度创作者的占比从无重排时的55.6%~63.6%降至31.9%~33.9%，腰尾部创作者占比提升30%以上
3. 排除相关性、位置因素后，创作者历史关注度仍和生成阶段入选概率正相关，不同LLM的位置敏感性差异可达40%

**最值得记住的结论**：生成式搜索场景下的曝光公平性必须覆盖排序-生成全链路，仅优化排序阶段无法保证最终曝光分布符合预期。
