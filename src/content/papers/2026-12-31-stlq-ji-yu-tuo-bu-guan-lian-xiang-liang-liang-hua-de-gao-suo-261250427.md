---
title: 'STLQ++: Efficient Index Construction and Search with Topological Linkage Vector
  Quantization'
title_zh: STLQ++：基于拓扑关联向量量化的高效索引构建与检索
authors:
- Kuizhi Liu
- Xindi Ma
- Xiangyu Wang
- Keyong Hong
- Junying Zhang
- Qi Jiang
- Chen Gong
- Jianfeng Ma
affiliations:
- Xidian University
arxiv_id: '2612.50427'
url: https://arxiv.org/abs/2612.50427
pdf_url: https://arxiv.org/pdf/2612.50427
published: '2026-12-31'
collected: '2027-01-01'
category: Other
direction: 向量近似最近邻检索 · 拓扑关联量化
tags:
- Vector Quantization
- ANNS
- SIMD
- ADC
- IVF
one_liner: 优化拓扑关联量化全流程，实现百万/十亿级向量库更优召回-吞吐tradeoff
practical_value: '- 向量检索召回阶段可复用RSD编码器优化PQ/AQ量化编码，减少迭代refinement开销，在有限bit预算下提升量化精度，降低召回计算成本

  - 检索阶段可复用SIMD加速+缓存友好内存布局的优化思路，将并行打分与顺序依赖的得分积累解耦，在有拓扑依赖的检索场景下提升QPS

  - 可复用轻量ADC校准方法，复用现有norm标签学习全局scale/bias参数，无额外存储开销即可优化距离估计精度，在方向重构误差小的数据集上可直接提升召回率

  - 大规模向量库构建可复用交替全量-重放训练pipeline，固定拓扑后复用结构更新参数，大幅降低拓扑类量化方法的离线构建成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有多码本量化（MCQ）方法独立编码向量，忽略近邻向量间的空间冗余，限缩了有限bit预算下的量化精度；此前提出的STLQ利用有向森林挖掘跨向量冗余，但存在索引构建成本高、检索存在顺序依赖无法并行、距离估计存在偏差等问题，难以落地到大规模推荐、RAG等业务的向量检索场景。
### 方法关键点
- 编码层：提出k阶排序单偏差（RSD(k)）统一编码器，在每层量化时探索有限偏差路径，大幅降低编码迭代refinement开销，同时优化码本与系数的bit分配
- 构建层：采用交替全量-重放训练pipeline，全量轮更新拓扑、重放轮固定拓扑仅更新参数，摊薄拓扑构建成本；父节点候选选择替换HNSW为结构精确kNN，降低常数开销
- 检索层：将并行码本打分与顺序父节点得分积累解耦，配合SIMD指令、缓存友好内存布局，解决拓扑依赖的并行问题；复用现有1字节norm标签做轻量ADC校准，无额外存储即可修正范数偏差
### 关键实验
在DEEP、SIFT、BigANN等8个百万/十亿级向量数据集上对比LSQ++、STLQ、QINCo等基线：1）STLQ++相比STLQ编码速度提升2.7~7.3x，十亿级BigANN数据集96bit位宽下top-1 R@1达29.51%，160bit下达49.57%，均优于LSQ++；2）检索阶段相比STLQ QPS提升2.3~2.65x，与LSQ++吞吐相当的前提下召回率更高；3）轻量校准在方向重构误差小的数据集上可提升R@1 0.3~4.2个百分点。
### 核心结论
挖掘跨向量的空间冗余可在不增加bit预算的前提下提升量化精度，通过解耦依赖的工程优化可抵消拓扑结构带来的性能开销
