---
title: 'PUCS MinHash: Product-Union Consistent Sampling for Product Jaccard Similarity
  Estimation'
title_zh: PUCS MinHash：面向乘积Jaccard相似度估计的积并一致采样方法
authors:
- Raja Sunkara
- Alima Subedi
- Sankalpa Pokharel
- Sai Yashwanth Rohith Sathinapalli
- Oluwadamilola Durowoju
- Satish Puri
affiliations:
- Missouri University of Science and Technology
arxiv_id: '2612.38366'
url: https://arxiv.org/abs/2612.38366
pdf_url: https://arxiv.org/pdf/2612.38366
published: '2026-12-23'
collected: '2026-12-27'
category: RecSys
direction: 推荐召回 · LSH 相似度估计
tags:
- MinHash
- LSH
- Jaccard Similarity
- Similarity Search
- ANN Search
one_liner: 首个支持乘积Jaccard相似度估计的MinHash类LSH算法，签名更短召回优于FAISS-LSH
practical_value: '- 电商概率类特征（点击概率、语义匹配分）的相似性召回可替换原加权MinHash，用PUCS估计乘积Jaccard相似度，更短签名即可达目标精度，降低存储开销

  - 商品/广告相似款召回场景，可直接将PUCS集成到现有过滤-精排LSH pipeline，召回精度优于传统加权MinHash

  - 可复用PUCS的Poisson race采样思路，适配自定义相似度的LSH sketch设计，无需重新推导整套碰撞概率证明'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
现有加权MinHash仅支持基于元素最值的加权Jaccard相似度计算，无法适配特征值为独立出现概率场景的**Product Jaccard（J_prod）** 相似度估计需求，而J_prod广泛用于概率特征、语义匹配分、软损失计算等场景，暂无对应LSH方案。
### 方法关键点
提出PUCS MinHash，将每个向量元素建模为独立Poisson race，按元素值大小稀疏化到达事件，严格保证两向量哈希碰撞概率等于J_prod；兼容二进制输入下的经典MinHash，且1-J_prod满足三角不等式可直接用于最近邻搜索。
### 关键结果
1. 地理空间向量场景下，相比加权MinHash基线可使用更短签名达到目标精度，存储开销更低；
2. 集成到过滤-精排LSH系统后，形状相似度查询召回率高于FAISS-LSH；
3. 地理空间、化学信息学指纹数据集上J_prod估计误差显著低于基线。
