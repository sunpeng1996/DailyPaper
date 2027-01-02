---
title: 'SLIDE: Semantic Layout Information Decodability and Evolution in Vision-Language
  Models for Document Understanding'
title_zh: SLIDE：面向文档理解的VLM语义布局信息可解码性与演化研究
authors:
- Rayane Bencharef
- Mohamed Cheriet
affiliations:
- École de Technologie Supérieure (ETS), Montréal, Canada
arxiv_id: '2612.51009'
url: https://arxiv.org/abs/2612.51009
pdf_url: https://arxiv.org/pdf/2612.51009
published: '2026-12-31'
collected: '2027-01-02'
category: Multimodal
direction: 多模态大模型 · 文档布局表征可解释性
tags:
- VLM
- Document Understanding
- Layout Representation
- Interpretability
- Linear Probing
one_liner: 揭示VLM各层布局编码规律，验证可通过隐特征调控干预布局识别结果
practical_value: '- 电商商品详情页/海报OCR结构化业务可参考分层探测结论，从VLM不同层抽取对应布局特征，降低特征抽取成本

  - 多模态商品召回/排序场景可复用分层编码规律，针对性抽取视觉几何/语义逻辑特征，提升跨模态匹配效果

  - 文档/海报布局可控生成场景可借鉴稀疏自编码器挖掘隐特征的方法，低成本调控布局类别输出'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有VLM在文档理解任务上性能提升显著，但内部对布局信息的编码机制不明确，缺乏可解释性支撑架构优化与可控干预。

### 方法关键点
针对3个主流VLM的全核心模块，采用patch级无偏线性探测，在DocLayNet、PubLayNet数据集上逐层分析几何、逻辑两类布局信息的可解码性；结合视觉/空间扰动测试表征鲁棒性，配套稀疏自编码器挖掘布局关联隐特征，验证激活干预的可控性。

### 关键结果数字
几何类布局（如图片）在视觉编码器浅层即可解码，80%以上逻辑类布局（如标题、说明文字）的峰值解码性出现在语言模型中间层；仅需调控小比例隐特征，即可将布局探测logits精准导向目标类别。
