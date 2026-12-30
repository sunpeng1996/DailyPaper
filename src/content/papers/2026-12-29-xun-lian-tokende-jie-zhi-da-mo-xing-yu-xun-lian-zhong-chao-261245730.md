---
title: What Does a Training Token Buy? Contextual Information Gain Beyond Perplexity
  Across Open Model Suites
title_zh: 训练token的价值：大模型预训练中超越困惑度的上下文信息增益测量
authors:
- Anton Kovalev
- Raphael Anaadumba
- Nazim A. Belabbaci
- Mohammad Arif Ul Alam
affiliations:
- University of Massachusetts Lowell
- Beth Israel Deaconess Medical Center
- Harvard Medical School
- North Carolina A&T State University
arxiv_id: '2612.45730'
url: https://arxiv.org/abs/2612.45730
pdf_url: https://arxiv.org/pdf/2612.45730
published: '2026-12-29'
collected: '2026-12-30'
category: Training
direction: 大模型预训练 · 损失分解与 scaling 规律
tags:
- LLM Pretraining
- Scaling Law
- Contextual Information Gain
- Perplexity
- Training Dynamics
one_liner: 提出上下文信息增益CIG分解预训练损失，量化7类开源LLM的预训练动态规律
practical_value: '- 垂直域小LLM训练可复用CIG分解方法，快速判断当前训练阶段：暖机期优先优化token频率，暖机后专注优化上下文建模能力，避免无效算力投入

  - 训练电商/广告场景垂直小模型时，无需严格受限于Chinchilla最优预算，173倍预算下损失仍可下降，1B以上模型重复过训练数据也无明显性能损失，适合小样本垂直场景

  - Agent用LLM选型时可引入CIG指标，区分模型性能提升是来自记忆高频token还是真实上下文理解能力，避免选到「伪高性能」的记忆型模型

  - 训练数据筛选可参考CIG值，优先选择上下文信息增益高的样本，提升垂直场景LLM的训练效率和推理表现'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
传统预训练困惑度仅能反映整体损失水平，无法区分性能提升来自上下文利用能力增强，还是全局token分布先验的优化；现有scaling规律研究多基于训练最终态，无法解释全流程训练动态，也未验证远超Chinchilla最优预算下的训练收益。
### 方法关键点
- 提出**Contextual Information Gain (CIG)** 指标：将holdout token的损失分解为带上下文的surprisal与无上下文（平均多参考上下文的预测分布）的surprisal的差值，对应模型层面上下文与token的点互信息
- 测试覆盖7个开源模型家族共790个预训练checkpoint（参数量14M~12B），在206份跨域holdout文本上验证，采用bits per byte为单位消除不同分词器的统计偏差
- 以单模型相邻checkpoint的损失散度为噪声底，保证所有观测趋势的统计显著性
### 关键结果
- 恒定学习率与数据分布下，预训练损失在最高173×Chinchilla最优预算下仍持续下降
- 相同训练token量下，大模型每翻倍训练token的损失降幅显著高于小模型，推翻加法scaling公式的无尺寸效应假设
- 预训练前1000步，全局token频率学习贡献40%~54%的损失下降，暖机后无上下文项的贡献不到3%，后续损失下降完全来自上下文利用能力提升
- 仅70M、160M参数量模型会在训练后期出现性能退化，1B以上模型重复过训练数据也无明显性能损失
### 核心结论
预训练token的价值在暖机后完全来自对上下文依赖关系的学习，大模型相同token投入下的上下文增益远高于小模型，无需严格卡Chinchilla最优预算即可持续获得收益
