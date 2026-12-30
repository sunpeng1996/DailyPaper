---
title: A Comparative Study of Recommendation Algorithms for E-commerce Under Data
  Sparsity
title_zh: 数据稀疏场景下电商推荐算法的对比研究
authors:
- Phuong-Giang Vu
- Hieu T. Nguyen
- Phuong Le-Hong
affiliations:
- Vietnam National University
- Foreign Trade University
arxiv_id: '2612.46741'
url: https://arxiv.org/abs/2612.46741
pdf_url: https://arxiv.org/pdf/2612.46741
published: '2026-12-29'
collected: '2026-12-30'
category: RecSys
direction: 电商推荐 · 稀疏场景算法选型基准
tags:
- Data Sparsity
- E-commerce Recommendation
- Top-K Recommendation
- Implicit Feedback
- Benchmark
one_liner: 通过控制变量对比实验，给出不同数据稀疏度下电商推荐算法的选型依据
practical_value: '- 按稀疏度选型：平均用户交互数(AIU)<=5的稀疏/冷启动占比高的场景，优先选择NeuMF、MostPop或VSM；AIU>=9的稠密场景优先选择SASRec、LightGCN，SASRec在全稀疏区间表现均高于平均水平，是兼顾性最优选择

  - 按业务目标选型：核心目标是提升长尾商品渗透率的场景，优先采用VSM、ItemKNN，不要迷信全局精度最高的SASRec/LightGCN，二者在长尾商品上的表现远低于前者

  - 指标解读避坑：整体nDCG/Recall提升不代表全量用户/商品表现提升，交互分布基尼系数升高时的整体指标上涨多由热门商品表现拉高，长尾商品表现反而会下降，需拆分用户活跃度、商品流行度组做细粒度评估

  - 冷启动用户优化：针对仅1~2条交互的新用户，优先选用NeuMF或SASRec，推荐精度比VSM、LightGCN高10%以上'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
数据稀疏是电商推荐的核心痛点，冷启动用户、长尾商品占比高的场景下，现有研究多未控制用户/物品/测试集变量，不同算法的性能表现结论不一致，从业者缺乏明确的选型参考。
### 方法关键点
- 固定用户、物品、测试集完全一致，仅通过裁剪训练集交互数调整平均用户交互数(AIU)，精准隔离稀疏度的影响
- 覆盖7类主流推荐算法：VSM、ItemKNN、BPR-MF、NeuMF、LightGCN、SASRec、双塔，对比Random、MostPop基线
- 分整体、用户活跃度组、商品流行度组、交互分布基尼系数多维度评估Recall@K、nDCG@K指标
### 关键结果
实验基于Amazon Reviews'23、H&M两个公开电商数据集：
1. 极稀疏场景（AIU=2~4）：NeuMF、MostPop、VSM表现最优，NeuMF的nDCG@20比SASRec高12%~18%
2. 稠密场景（AIU>=9）：SASRec、LightGCN表现最优，SASRec的nDCG@20比NeuMF高50%以上
3. 长尾商品（训练交互数<=20）场景：VSM、ItemKNN表现最优，VSM的nDCG@20比SASRec高25%~35%
4. 交互分布越不均衡（基尼系数越高），整体nDCG平均提升10%，但长尾商品nDCG下降20%以上
### 核心结论
没有全能的最优推荐算法，选型必须结合业务的数据稀疏度、核心优化目标（流量效率/长尾渗透/冷启动体验）综合判断。
