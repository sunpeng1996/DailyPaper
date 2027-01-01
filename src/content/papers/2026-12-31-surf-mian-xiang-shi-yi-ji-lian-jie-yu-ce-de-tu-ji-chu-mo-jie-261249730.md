---
title: 'SURF: Expressive Structural Adaptation for Billion-Scale Link Prediction with
  Graph Foundation Models'
title_zh: SURF：面向十亿级链接预测的图基础模型结构适配框架
authors:
- João Pedro Rodrigues Mattos
- Donald Loveland
- Shubham Vij
- Kyle Montemayor
- Matthew Kolodner
- Arlei Silva
- Neil Shah
- Yozen Liu
affiliations:
- Rice University
- Snap Inc.
arxiv_id: '2612.49730'
url: https://arxiv.org/abs/2612.49730
pdf_url: https://arxiv.org/pdf/2612.49730
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 图基础模型 · 大规模链接预测
tags:
- Graph Foundation Model
- Link Prediction
- MIPS
- Heterogeneous Graph
- Recommendation
one_liner: 冻结预训练图Transformer，新增轻量关系感知结构分支，兼容MIPS检索同时大幅提升链接预测效果
practical_value: '- 低侵入改造存量GFM召回链路：无需重训预训练图Transformer backbone，仅新增离线预计算的1-2跳Bloom结构签名、每个任务11个可训练参数，即可适配不同关系类型的推荐任务，改造成本极低

  - 兼容现有MIPS检索架构：结构分支的参数全部折叠到query侧，候选侧embedding可全局复用，无需修改现有FAISS/HNSW索引管线，无额外在线时延

  - 任务适配调优trick：多关系场景下必须给每个关系单独训练结构算子和融合权重，跨关系共享算子会导致负迁移，性能下降明显；score fusion前必须做RMS校准，否则MRR会下降2个百分点左右

  - 存储效果tradeoff参考：候选池规模越大，结构签名维度对效果的影响越明显，1024维签名降到128维时，4096负样本场景MRR下降7个点，1负样本场景仅下降1个点，可根据业务场景选择维度'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有图基础模型（GFM）落地推荐召回场景时存在三重瓶颈：邻域采样会丢失共同邻居、连接路径等关键结构证据；标准内积打分限制了结构信息的使用方式；共享结构机制在不同关系类型（如好友推荐/内容推荐）上存在负迁移。传统结构感知链接预测方法需要在线子图采样，无法兼容MIPS大规模检索架构，难以适配十亿级候选的工业场景。
### 方法关键点
- 离线双分支预计算：冻结预训练图Transformer（默认HGT）参数，离线预计算每个节点的语义embedding，以及1-2跳log-count Bloom结构签名，同时保留原始、L2归一化两个结构分支
- 轻量关系适配算子：每个任务仅需训练2个线性通道混合算子（共8个参数）+3个融合权重，合计11个可训练参数，无需反向传播更新backbone
- 内积化打分适配：所有关系相关计算全部折叠到query侧，候选侧embedding全局复用，最终打分等价于query与候选的内积，完全兼容现有MIPS检索链路
### 关键实验
覆盖16个公开数据集+Snap 3个十亿级生产任务，对比HGT、GraphBFF、AnyGraph等baseline：公开数据集上14/16个场景MRR超过原生backbone，最高提升近38个百分点；生产场景下3类backbone的MRR相对提升73.4%-183.6%，Hits@1提升246%-399.4%；在线检索10万候选仅需68.5ms，相比传统结构感知方法ULTRA快9250倍，搭配HNSW索引时延可低至0.253ms。
### 核心结论
工业场景下用GFM做推荐召回，无需将结构推理放到在线链路，仅用离线预计算结构签名+查询侧轻量适配，即可同时兼顾高结构表达性与低时延大规模检索能力。
