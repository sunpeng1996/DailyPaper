---
title: 'Beyond Two-Tower, Back to Local: Reproducing and Benchmarking ContextGNN for
  Top-K Recommendation'
title_zh: ContextGNN在静态Top-K推荐场景的复现与性能基准测试
authors:
- Cosimo Curri
- Selma Jawhari Idrissi
- Daniele Malitesta
- Alejandro Ariza-Casabona
- Nikos Kanakaris
- Tommaso Di Noia
- Fedelucio Narducci
affiliations:
- Politecnico di Bari
- LUISS Guido Carli University
- University of Barcelona
- Amazon Web Services
arxiv_id: '2612.43341'
url: https://arxiv.org/abs/2612.43341
pdf_url: https://arxiv.org/pdf/2612.43341
published: '2026-12-27'
collected: '2026-12-29'
category: RecSys
direction: 推荐系统 · GNN双塔架构优化
tags:
- Two-Tower
- ContextGNN
- Top-K Recommendation
- GNN
- Reproducibility
one_liner: 复现静态Top-K场景下的ContextGNN，验证其性能主要由局部重排分支贡献
practical_value: '- 做双塔+GNN混合架构时，可优先将资源投入局部候选集重排分支，静态Top-K场景下全局双塔分支增益极低

  - 局部-全局分数融合可采用可学习门控插值替代硬替换策略，在部分数据集上Recall@20可提升约8%

  - 若需增强全局分支性能，可加入节点度特征、Node2Vec预训练embedding等图衍生输入特征，能提升全局分支Recall@20最多80%

  - 静态场景下落地ContextGNN可直接复用其局部分支做召回后重排，无需保留全局分支以降低推理开销'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
传统双塔推荐无法显式捕捉用户-物品交互上下文，ContextGNN结合局部GNN打分与全局双塔打分在时序推荐上表现优异，但静态Top-K场景下效果不及传统GNN推荐，需拆解双分支贡献明确优化方向。

### 方法关键点
- 复现原ContextGNN架构：包含局部分支（GNN编码用户邻域候选集做pairwise打分）、全局分支（双塔对全量item打分），默认对邻域内item用局部分数替换全局分数
- 测试6类优化变体：GNN深度/邻域采样宽度调整、多类输入特征（随机特征、度特征、Node2Vec特征）、GNN backbone（GraphSAGE/LightGCN/NGCF）、可学习局部-全局融合门控、图对比学习正则、硬负例采样
- 覆盖用户活跃度分层测试，验证不同交互量用户下的分支贡献差异

### 关键结果
在Amazon-Book、Yelp2018、Gowalla三个公开数据集测试，对比NGCF、LightGCN、UltraGCN等基线：
- 基线ContextGNN的全局分支Recall@20仅为局部分支的13%~30%，全模型性能与局部分支几乎一致
- 加入图衍生特征后全局分支Recall@20最高提升80%，但仍远低于局部分支
- 可学习门控融合在Amazon-Book上Recall@20较基线提升7.96%，但未在所有数据集上实现一致增益

静态Top-K场景下ContextGNN的性能几乎完全由局部重排分支驱动，全局双塔分支贡献极低。
