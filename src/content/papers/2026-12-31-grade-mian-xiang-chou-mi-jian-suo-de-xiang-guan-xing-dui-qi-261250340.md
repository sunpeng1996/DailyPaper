---
title: 'GRADE: Relevance-Aligned Grassmannian Subspace Compression for Dense Retrieval'
title_zh: GRADE：面向稠密检索的相关性对齐格拉斯曼子空间压缩方法
authors:
- Jing Miao
- Yuren Mao
- Yunjun Gao
- Yaobo Liang
- Ying Zhang
affiliations:
- 浙江大学
- 微软亚洲研究院
- 浙江工商大学
arxiv_id: '2612.50340'
url: https://arxiv.org/abs/2612.50340
pdf_url: https://arxiv.org/pdf/2612.50340
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 稠密检索 · 嵌入后处理降维优化
tags:
- Dense Retrieval
- Dimensionality Reduction
- Embedding Compression
- Grassmann Manifold
- Post-hoc Optimization
one_liner: 提出无需重训编码器的格拉斯曼子空间降维框架，大幅降低稠密检索的内存与延迟开销
practical_value: '- 针对无法重训的黑盒嵌入API场景，可直接复用GRADE后处理降维管线，无需修改现有编码器，即可将嵌入压缩到64/128维，内存开销降低70%以上，检索精度损失控制在5%以内

  - 电商/搜索向量召回场景可替换现有PCA/前缀截断降维方案，GRADE用相关性对齐的对比损失优化子空间，k=64时nDCG@10较PCA平均提升0.07以上，低维度下收益更明显

  - 格拉斯曼流形的优化trick可复用：PCA初始化+水平切线梯度更新+带符号QR回带的方案，适配所有需要正交投影约束的线性层训练场景，比如多模态特征对齐、语义ID映射投影层

  - 低维嵌入场景优先选择GRADE-cos版本，k<=128时较dot版本nDCG@10高出0.02~0.05，维度越小优势越显著，仅需额外增加离线和在线的归一化步骤'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
工业级稠密检索/向量召回系统普遍采用768/1024维高维嵌入，亿级候选池下内存开销大、查询吞吐量低、延迟高。现有降维方案要么非线性变换破坏原始语义方向的可解释性，要么线性方法保留大量噪声维度，低维下检索精度损失严重；需重训编码器的方案又无法适配黑盒嵌入API的场景。
### 方法关键点
- 将固定维度的后处理降维建模为格拉斯曼流形上的子空间学习问题，仅优化正交投影矩阵，全程冻结编码器无需重训
- 采用多正例InfoNCE损失优化子空间的相关性对齐能力，通过水平切线投影更新梯度，搭配带符号QR分解保证投影矩阵的正交性
- 同时支持内积（GRADE-dot）和余弦相似度（GRADE-cos）两种检索范式，离线仅需一次投影生成k维共享索引，在线查询仅增加一次小规模矩阵乘法开销
### 关键结果
覆盖5个BEIR公开数据集、MS MARCO通用检索数据集、阿里SSPR电商同款检索数据集、腾讯T2Ranking中文检索数据集，对比PCA、AdaWidth、Matryoshka-Adaptor等10种基线：
- k=64实现12~16倍降维，GRADE-cos平均nDCG@10超出最强基线0.035~0.12，7组实验效果超过全维检索精度
- MS MARCO上实现98%精度保留仅需256维，是同类方案的一半，内存开销降低72%，IVFFlat索引QPS提升3.8倍，P95延迟降低74%，索引构建速度提升3.2倍
### 核心结论
无需重训编码器的后处理降维方案效果完全可以追平甚至超过全维检索，同时大幅降低系统开销，是工业级稠密检索系统升级的高性价比选项
