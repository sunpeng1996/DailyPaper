---
title: 'The Shape of Robustness: Understanding and Mitigating Corpus Poisoning Through
  Embedding Geometry'
title_zh: 基于嵌入空间几何特性的语料投毒鲁棒性分析与防御方案
authors:
- Matan Ben-Tov
- Yoray Herzberg
- Mahmood Sharif
affiliations:
- Tel Aviv University
arxiv_id: '2612.42831'
url: https://arxiv.org/abs/2612.42831
pdf_url: https://arxiv.org/pdf/2612.42831
published: '2026-12-26'
collected: '2026-12-29'
category: RAG
direction: RAG系统 · 语料投毒防御 嵌入几何优化
tags:
- RAG
- Corpus Poisoning
- Embedding Geometry
- Adversarial Defense
- Contrastive Learning
one_liner: 揭示嵌入空间几何特性与语料投毒鲁棒性的关联，提出无推理开销的训练时防御方案HEART
practical_value: '- 电商搜索/商品RAG系统防恶意SEO/投毒时，可先排查现有嵌入模型的三个几何属性：低本征维度、高均匀性、低hubness，优先筛选鲁棒性更高的底座模型，无需先改架构

  - HEART的训练技巧可直接复用：对比微调阶段加入簇内查询和质心排斥损失，仅离线微调嵌入模型，无需改动检索管线、无额外查询延迟，适合生产环境落地

  - 上线新嵌入模型前，可使用论文开源的PoisonTEB测试集做投毒鲁棒性验证，提前规避恶意SEO、竞品投毒等风险，无需自建攻击测试集'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
稠密嵌入支撑的语义检索、RAG系统广泛依赖公开语料，极易遭语料投毒攻击：攻击者插入恶意段落即可针对大量目标query抢占top召回位，现有防御多为推理阶段后处理，会增加查询延迟、改动检索管线，且不同嵌入模型的投毒抗性差异原因长期不明，缺乏系统性分析。

### 方法关键点
- 对40个主流嵌入模型做大规模分析，明确鲁棒嵌入空间的三个核心几何特征：低本征维度、高空间均匀性、低hubness（少异常高连通点），且对比损失的温度参数可同时调控三个属性。
- 提出HEART训练方案：对比微调阶段新增两个优化，一是先对查询做语义聚类，簇内采样训练批次；二是新增查询与批次内查询质心的排斥损失，直接对抗投毒攻击的最优目标（质心嵌入）。
- 构建PoisonTEB标准化评测套件，覆盖5种投毒攻击、12个领域数据集，可快速评估不同模型的投毒抗性。

### 关键结果
- HEART对所有测试攻击的成功率平均降低70%以上，仅带来不到3个百分点的NDCG@10性能损失，无额外推理延迟。
- 相比所有基线防御（hubness reduction、RAG后处理、几何正则等），HEART在低/高投毒预算下均取得最优的鲁棒性-效用trade-off，高预算下的优势更明显。

最值得记住的结论：嵌入空间几何特性是优化检索系统投毒鲁棒性的核心抓手，训练阶段做几何塑形的收益远高于推理阶段后处理。
