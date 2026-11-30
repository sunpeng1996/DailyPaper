---
title: 'When Popularity Fails: Fair and Equitable Long-Tail Recommendation with Fairness-Constrained
  Learning'
title_zh: 融合公平约束学习的公平长尾商品推荐方法
authors:
- Subham Raj
- Prateek
- Sriparna Saha
- Brijraj Singh
- Niranjan Pedanekar
affiliations:
- Indian Institute of Technology Patna
- Sony Research India
arxiv_id: '2611.35573'
url: https://arxiv.org/abs/2611.35573
pdf_url: https://arxiv.org/pdf/2611.35573
published: '2026-11-26'
collected: '2026-11-30'
category: RecSys
direction: 推荐系统 · 长尾公平性优化
tags:
- long-tail recommendation
- fairness
- user history synthesis
- adversarial debiasing
- two-tower model
one_liner: 在用户历史合成上游引入公平约束，同时提升长尾推荐效果与群体公平性无精度损失
practical_value: '- 优先做上游公平干预：无需修改现有排序链路，在用户历史数据增强阶段加入带公平权重的采样策略，工程改动量远小于下游重排/表征纠偏，且精度损失更低，适合电商扶持新商家、小众品类的业务场景

  - 复用条件对抗去偏trick：做对抗去偏时将真实交互标签作为判别器的条件输入，避免将用户真实偏好与敏感属性一同擦除，有效平衡公平性与个性化效果

  - 可直接复用公平性监控指标：采用位置加权的Gini指数动态监控不同品类/商家的曝光公平性，无需将其加入优化目标避免梯度不稳定问题，适配业务侧的公平性巡检需求

  - 直接复用公平约束采样公式：将商品的品类/商家归属作为分组维度，代入论文提出的采样权重公式，可同时解决流行度偏差与少数群体曝光不足的问题'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有推荐系统普遍存在严重流行度偏差，占 catalog 80%的长尾商品仅能获得20%的曝光，尤其是少数创作者、小众品类的商品更容易被淹没，而现有方法要么仅做长尾推荐不考虑群体公平，要么在下游表征学习/重排阶段纠偏，此时模型已经被偏斜的交互日志污染，纠偏效果差且容易损失推荐精度。

### 方法关键点
- 基于BUHS长尾用户历史合成框架，设计带公平约束的采样策略：为少数群体的长尾商品分配更高采样权重，合成更均衡的用户交互历史，从训练数据源头避免偏差形成
- 新增条件对抗去偏模块：对抗学习擦除敏感属性时以真实交互标签为条件，仅擦除与用户偏好无关的敏感属性泄露，保留有用的协同过滤信号
- 支持Mean/Attention/GRU三种历史合成方式，分别适配无序列、带权重、带时序的用户交互数据场景

### 关键实验结果
在MovieLens-1M和BookCrossing两个公开数据集上，对比NeuMF、NGCF、MGL等长尾基线，IPS、CausE等因果去偏基线，FA*IR、CPFair等公平重排基线：
- MovieLens-1M上FA-BUHS-Attn变体尾商品NDCG@10提升69.8%，人口统计公平性提升101.5%，整体NDCG@10提升30.2%
- 稀疏数据集BookCrossing上尾商品NDCG@100提升156.3%，无明显精度损失

### 核心结论
公平性干预越早切入推荐Pipeline上游，越容易在不损失推荐精度的前提下实现长尾覆盖与群体公平的双赢
