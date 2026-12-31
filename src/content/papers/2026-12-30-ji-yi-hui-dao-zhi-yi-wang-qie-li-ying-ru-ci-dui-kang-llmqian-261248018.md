---
title: 'Remembering Can Cause Forgetting, and Should: Retrieval-Induced Inhibition
  Against Proactive Interference in LLMs'
title_zh: 记忆会导致遗忘且理应如此：对抗LLM前摄干扰的检索诱导抑制机制
authors:
- Arya Fayyazi
- Saeid Shokoufa
- Seyedarmin Azizi
- Erfan Baghaei Portaghloo
- Mehdi Kamal
- Massoud Pedram
affiliations:
- University of Southern California
arxiv_id: '2612.48018'
url: https://arxiv.org/abs/2612.48018
pdf_url: https://arxiv.org/pdf/2612.48018
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM上下文记忆 · 前摄干扰抑制
tags:
- Retrieval-Induced Inhibition
- Proactive Interference
- Long Context
- Attention Mechanism
- Training-free
one_liner: 提出无需训练的检索诱导抑制RII机制，大幅提升LLM对上下文更新后最新事实的召回准确率
practical_value: '- 搭建电商/推荐Agent记忆模块时，可引入RII机制解决用户偏好、商品库存、收货地址这类高频更新信息的前摄干扰问题，无需额外训练，对旧有效信息的损伤远低于滑动窗口、H2O等现有方案。

  - 上线前可做业务场景校验：若上下文重复cue（如用户ID、商品ID）对应内容更新的占比超过0.22，RII的收益大于副作用，适合落地。

  - 复用RII的检索头定位+注意力抑制逻辑，可优化LLM rerank阶段的注意力分布，降低过时历史点击、购买记录的权重，提升用户偏好变更后的推荐准确率。'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
LLM处理长上下文时存在严重前摄干扰：同一实体的旧信息会显著干扰最新信息的召回，实体更新次数越多准确率越低，现有解决方案要么需要额外训练遗忘模块，要么依赖人工标注更新位置，无法适配自然文本的无标注场景，在用户偏好频繁更新的电商、Agent场景实用性不足。

### 方法关键点
- 完全无训练，仅修改注意力逻辑，仅1个强度超参数，适配7B~72B全系列主流模型。
- 先定位模型的16个检索头（即induction head），记录其读取上下文时对重复cue对应旧值的注意力权重。
- 基于token surprisal做门控，过滤“的”“是”这类无意义高频重复，生成抑制trace，同时针对attention sink做适配优化。
- 二次读取上下文时，用trace降低检索头对旧值的logit；最新值无后续cue检索，天然不会被抑制。

### 关键结果
在14个7B~72B参数模型上测试：PI-LLM基准（单key 24次更新）上Qwen2.5-7B准确率从0.017提升至0.733，Qwen2.5-72B从0.457提升至0.664；FC-Fresh事实更新基准上Mistral-7B准确率提升0.484，效果远超H2O、DoLa等现有无训练方案；仅需前置无标签校验，即可提前识别RII无效的模型，避免副作用。

**最值得记住的一句话：基于人类记忆的检索抑制原理，无需训练解决LLM前摄干扰的核心前提是，重复cue的后续内容大多为更新而非新增信息。**
