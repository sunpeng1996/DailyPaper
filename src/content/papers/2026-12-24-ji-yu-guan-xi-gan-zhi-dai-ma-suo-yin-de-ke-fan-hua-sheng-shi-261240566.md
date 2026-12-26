---
title: Generalizable Generative Recommendation with Relationship-Aware Code Indices
title_zh: 基于关系感知代码索引的可泛化生成式推荐框架GenGR
authors:
- Jujia Zhao
- Xinyu Lin
- Suzan Verberne
- Zhaochun Ren
affiliations:
- Leiden University
- National University of Singapore
arxiv_id: '2612.40566'
url: https://arxiv.org/abs/2612.40566
pdf_url: https://arxiv.org/pdf/2612.40566
published: '2026-12-24'
collected: '2026-12-26'
category: GenRec
direction: 生成式推荐 · Semantic ID 泛化优化
tags:
- Generative Recommendation
- Semantic ID
- Codebook
- Generalization
- Beam Search
one_liner: 通过关系感知代码索引优化训练与推理环节，提升生成式推荐泛化能力
practical_value: '- Semantic ID 生成环节可复用几何引导重索引 trick：对每个 codebook 的编码按 embedding 距离重排，用索引差替代实时
  embedding 相似度计算，额外开销极低（单 codebook 重排<1s CPU），无需修改原有 item-code 映射

  - 训练侧可直接套用邻域监督优化：对生成目标的邻域编码分配梯度权重，替代硬 one-hot label，在低资源/冷启动场景可提升相似 item 的信息共享，实验显示相对硬目标
  NDCG@10 提升最高超2%

  - 推理侧可移植自适应邻域解码策略：beam 搜索前按预测熵动态调整邻域概率扩散强度，在不提升 beam 宽度、不增加推理耗时的前提下提升召回率，对比普通 beam
  search 同等耗时下 NDCG@10 最高提升1.6%'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有基于 Semantic ID 的生成式推荐默认 codebook 内编码相互独立，one-hot 监督、标准 beam 解码未利用编码间的语义邻域关系，相似编码无法共享信息，导致模型对未见过的 item 转移序列泛化性差，冷启动/低交互场景效果受限。

### 方法关键点
- 几何引导重索引：对每个 codebook 内的编码按 embedding 欧氏距离重排，让索引差成为语义距离的轻量代理，无需修改原 item-code 映射，单 codebook 重排 CPU 耗时<0.85s
- 邻域监督：训练时对目标编码的邻域分配梯度权重，主目标保留原始权重，邻域权重随索引差递减，在不损失精确目标学习的前提下增强相似编码的信息共享
- 自适应邻域解码：推理时 beam 扩展前，根据当前预测的归一化熵动态调整邻域概率扩散强度，不确定性越高扩散越强，既保留高置信预测的准确性，又提升低置信场景的召回率

### 关键实验
在 Games、MicroLens-50K、Instrument 三个公开电商/短视频推荐数据集上对比13个基线（含 SASRec、BERT4Rec、TIGER、LETTER 等主流传统/生成式推荐模型），所有12个指标（Hit@5/10、NDCG@5/10）均排名第一，相对最优基线 NDCG@10 提升6.1%~11.9%；在未见过的 item 转移序列测试集上，相对最优生成式基线 NDCG@10 提升12.7%~25.9%，解码耗时和普通 beam search（宽度20）一致，仅为宽度40 beam search 的50%。

### 核心结论
Semantic ID 的 codebook 本身蕴含丰富的语义关联，无需引入额外模型/特征，仅通过重索引优化训练和推理流程即可低成本提升生成式推荐的泛化性
