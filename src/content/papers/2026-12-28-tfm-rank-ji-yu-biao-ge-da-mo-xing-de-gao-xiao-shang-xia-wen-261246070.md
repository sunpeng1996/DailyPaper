---
title: 'TFM-Rank: Efficient In-Context Learning to Rank with Tabular Foundation Models'
title_zh: TFM-Rank：基于表格大模型的高效上下文学习排序框架
authors:
- Maojun Sun
- Yancheng Yuan
- Binyan Jiang
- Ruijian Han
- Jian Huang
affiliations:
- The Hong Kong Polytechnic University
arxiv_id: '2612.46070'
url: https://arxiv.org/abs/2612.46070
pdf_url: https://arxiv.org/pdf/2612.46070
published: '2026-12-28'
collected: '2026-12-30'
category: RecSys
direction: 排序优化 · 表格大模型上下文学习
tags:
- Learning to Rank
- Tabular Foundation Model
- In-Context Learning
- Efficient Inference
- Adapter
one_liner: 融合自适应查询聚类、锚定压缩和共享排序适配器，兼顾排序精度与推理效率
practical_value: '- 上下文构造可复用锚定压缩 trick：小窗口ICL排序场景下，不再均匀采样历史样本，每个查询列表强制保留最高/最低相关度item作为锚点，可大幅保留排序对比度，NDCG@10提升最高可达6个点

  - 工程架构可直接复用聚类+缓存路由逻辑：将历史查询按候选特征聚类，每个簇预构造压缩上下文并缓存，推理时路由到最近簇直接复用上下文，可消除98%以上的重复编码开销

  - 适配器优化可直接复用方案：无需微调TFM主干，仅训练16隐层的极小共享适配器，采用NDCG加权的Pairwise RankNet损失，即可对齐TFM输出与排序目标，适配成本极低

  - 部署选型参考：历史数据更新频繁的场景直接用无训练的TFM-Rank Lite版本，仅靠聚类+锚定压缩即可接近SOTA精度；数据稳定的场景再加适配器进一步提分'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前表格大模型（TFM）支持In-Context Learning（ICL）排序，但有限的上下文窗口限制了其在大规模搜索推荐场景落地：per-query检索会重复编码重叠历史数据，推理效率极低；单全局共享上下文又会丢失查询特异性，排序精度下降；同时TFM原生的单样本预测目标与排序关注相对序的目标存在天然 mismatch。

### 方法关键点
- 自适应查询聚类：按查询对应的候选特征均值对历史查询做k-means聚类，基于验证集NDCG自动选择最优簇数，平衡查询特异性和上下文复用率
- 锚定压缩：每个簇构造上下文时，先给选中的历史查询分配配额，强制保留最高/最低相关度item作为锚点，再填充剩余配额，最大化保留排序所需的相关性对比度
- 共享排序适配器：冻结TFM主干，仅训练16隐层的轻量适配器，采用NDCG加权的Pairwise RankNet损失，对齐TFM输出和排序目标；另有训练-free的Lite版本，直接省略适配器

### 关键结果
在8个搜索推荐基准数据集（MSLR-WEB30K、Yahoo! Set 1、ESCI商品搜索、MovieLens等）上对比28种基线（LightGBM、XGBoost、TabPFN、per-query检索等）：
- TFM-Rank平均NDCG@10达0.7167，为所有配置最高，较per-query检索提升2.63个点，推理速度快7.3×
- 无训练的TFM-Rank Lite平均NDCG@10达0.7082，较per-query检索提升1.78个点，推理速度快48.7×，两者均位于精度-效率帕累托前沿

**最值得记住的一句话**：表格大模型ICL排序场景下，上下文压缩复用+极小适配器微调的组合，可在几乎不损失精度的前提下实现两个数量级的推理效率提升，完全满足工业级落地要求
