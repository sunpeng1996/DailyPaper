---
title: 'DriftSID-Bench: Measuring Semantic-ID Codebook Drift, Head-vs-Cold Trade-Offs,
  and Serving Physics in Generative Recommendation'
title_zh: DriftSID-Bench：生成式推荐语义ID漂移与服务性能评测基准
authors:
- Rishabh Misra
arxiv_id: '2612.42339'
url: https://arxiv.org/abs/2612.42339
pdf_url: https://arxiv.org/pdf/2612.42339
published: '2026-12-25'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · Semantic ID 评测基准
tags:
- Semantic-ID
- Generative-Recommendation
- Benchmark
- Codebook-Drift
- Cold-Start
- Serving-Latency
one_liner: 提出首个严格因果无泄漏的生成式推荐语义ID纵向评测基准，覆盖码本漂移、冷热权衡、服务延迟
practical_value: '- 语义ID tokenizer选型优先采用SRQ-VAE，相比普通RQ-VAE层间残差耦合降低1.9~6.7倍，跨时间漂移的碰撞率全领域最低，更适合长期冻结码本的生产场景

  - 冷启动占比高的业务优先保留Dense-SASRec类连续语义检索基线，其Day0冷启召回比离散SID模型高1.9~6.7倍，无需处理离散碰撞问题

  - 低延迟要求的离散SID推理场景，优先采用MTP-Rank并行多token预测+listwise损失校准，相比Trie Beam Search P99延迟降低1.3~2.3倍，同时冷启召回更高

  - 生产环境不要单独更新Semantic ID码本而不更新下游模型：码本重训会导致99%以上历史ID变化，冻结模型准确率下降34%~92%；优先选择冻结码本只更新下游模型，可恢复97%左右的全重训精度，无需重新索引全量物品'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有生成式推荐的Semantic ID评测存在系统性方法缺陷：普遍先在全量多年物品数据集上训练RQ-VAE码本，再做时序拆分，完全泄露了未来物品分布，不符合生产中码本冻结后无法回溯修改历史ID、新物品持续流入的真实场景，掩盖了长期码本漂移、冷启碰撞、服务性能等核心生产问题，亟需严格遵循因果约束的纵向评测基准。
### 方法关键点
- 严格零泄漏设计：所有tokenizer、标准化参数、模型仅在前4个时序窗口（T1-T4）训练，后续窗口（T5-T12）的样本、物品完全不可见
- 覆盖3个开源许可领域（时尚、媒体、知识），共39.6万时序交互、2.3万用户、1.2万物品，其中57.3%物品在T4码本冻结后新增，包含8.3万Day0冷启评测事件
- 评测维度覆盖4类tokenizer、6类序列推荐架构，同时统计码本漂移碰撞率、分层召回/NDCG、推理延迟三类生产核心指标
### 关键实验结果
- SRQ-VAE相比普通RQ-VAE层间残差耦合降低1.9×~6.7×，全领域OOD碰撞率最低
- 连续语义检索Dense-SASRec的Day0冷启Recall@10比离散SID模型高1.9×~6.7×
- 并行MTP-Rank相比3步Trie Beam Search，单查询GPU P99解码延迟降低1.3×~2.3×，同时冷启召回表现更优
- T8时间点单独重训码本不更新下游模型，会导致99%以上历史ID变化，冻结模型准确率下降34%~92%；冻结码本仅重训下游模型，可恢复96%~97%的全联合重训精度
### 核心结论
生成式推荐的离线评测必须对齐生产时序因果约束，否则所有指标都会严重高估实际线上效果。
