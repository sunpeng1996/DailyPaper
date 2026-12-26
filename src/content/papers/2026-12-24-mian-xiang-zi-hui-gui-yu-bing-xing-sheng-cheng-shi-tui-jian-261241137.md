---
title: Shared Sparse Semantic IDs for Autoregressive and Parallel Generative Recommendation
title_zh: 面向自回归与并行生成式推荐的共享稀疏语义ID框架
authors:
- Fengshi Zhang
- Cong Xu
- Xiyan Ding
- Wei Zhang
affiliations:
- East China Normal University
- Anhui Normal University
arxiv_id: '2612.41137'
url: https://arxiv.org/abs/2612.41137
pdf_url: https://arxiv.org/pdf/2612.41137
published: '2026-12-24'
collected: '2026-12-26'
category: GenRec
direction: 生成式推荐 · 共享语义ID构建
tags:
- Semantic-ID
- Generative-Recommendation
- Sparse-Coding
- Item-Tokenization
- RecSys
one_liner: 提出Lasso稀疏编码+前缀负载均衡的共享语义ID框架，同时适配自回归与并行生成式推荐
practical_value: '- 语义ID构建优化：替换传统分位置残差量化为全局共享codebook的Lasso稀疏编码，可减少ID内语义冗余，实现token跨位置复用，长尾商品可共享热门商品的特征token，直接提升长尾推荐效果

  - 零成本ID顺序优化：固定首token保证主语义不变，仅对系数接近的后两位token做交换以均衡前缀负载，完全离线计算无在线开销，可在不改变ID语义的前提下提升自回归生成的推荐准确率

  - 多范式适配方案：该ID构建方法同时兼容自回归（如TIGER）、并行（如RPG）两类主流生成式推荐范式，无需针对不同范式单独设计ID规则，降低多场景落地的维护成本

  - 离线ID质量评估：可通过属性覆盖率、跨位置类别映射准确率两个指标离线评估语义ID质量，无需依赖线上AB实验即可快速筛选劣质ID方案'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有生成式推荐的Semantic ID多基于残差量化实现，分位置独立codebook存在两类核心缺陷：一是ID内多个token语义冗余，浪费有限的token预算；二是相同语义无法跨位置复用token，长尾item难以共享热门item的特征监督，同时ID顺序固化导致自回归生成时前缀负载集中，解码效率与准确率均受影响。

### 方法关键点
- 全局稀疏编码：用球形K-means构建全局共享codebook，通过Lasso回归联合估计item embedding的稀疏系数，筛选系数最大的3个原子作为ID token，自动过滤高相关冗余原子，token语义与位置无关
- 前缀负载均衡：固定ID首token保证主语义不变，仅当后两位token的系数比值≥阈值ρ时才允许交换，以最小化前缀负载平方和为目标优化，完全离线计算，不改变ID语义重构效果
- 范式兼容：生成的ID可直接适配自回归、并行两类主流生成式推荐范式，无需修改ID结构

### 关键结果
在Beauty、Toys、MicroLens50K三个公开数据集上：
- 自回归推荐场景：对比最优基线NDCG@10提升5.08%~7.91%
- 并行推荐场景：各数据集NDCG@10均为最优，Beauty数据集相对最优基线提升22.08%
- 语义冗余度比RQ-VAE-STE降低13.83个百分点，长尾item可跨位置共享热门item的token

### 核心结论
语义ID的价值不只是编码item语义，还可以通过无成本的顺序优化适配生成范式的解码特性，用最小代价获得全场景效果增益
