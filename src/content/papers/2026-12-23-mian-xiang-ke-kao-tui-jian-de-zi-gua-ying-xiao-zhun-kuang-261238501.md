---
title: Adaptive Calibration for Reliable Recommendations
title_zh: 面向可靠推荐的自适应校准框架CARE
authors:
- Nitin Bisht
- Huan Huo
- Xiuwen Gong
- Guandong Xu
affiliations:
- University of Technology Sydney
- The Education University of Hong Kong
- Wuhan University
arxiv_id: '2612.38501'
url: https://arxiv.org/abs/2612.38501
pdf_url: https://arxiv.org/pdf/2612.38501
published: '2026-12-23'
collected: '2026-12-27'
category: RecSys
direction: 推荐系统鲁棒性 · 漂移自适应校准
tags:
- Recommendation System
- Distribution Shift
- Conformal Prediction
- Online Calibration
- Risk Control
one_liner: 提出模型无关的自适应校准框架CARE，在用户偏好漂移下为推荐系统提供有限样本性能保证
practical_value: '- 可直接作为现有推荐模型的plug-and-play wrapper，无需修改backbone结构与参数，仅新增轻量校准逻辑即可降低偏好漂移下的性能衰减，适配电商大促、换季、用户生命周期跃迁等偏好突变场景

  - 可复用损失驱动的偏好漂移检测逻辑替换现有固定窗口漂移检测方案，无需预设滑动窗口大小，自动识别偏好变化节点触发更新，降低无效重训成本

  - 若业务需要推荐效果兜底保证（如合规要求、服务SLA），可直接复用其有限样本风险控制逻辑，为推荐效果提供可量化的置信度承诺'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有推荐系统通常离线训练、定期更新参数，部署期间用户偏好漂移会导致排序性能持续衰减，且无法提供推荐质量的量化统计保证；现有自适应校准方法依赖固定滑动窗口，在偏好变化速率不均、反馈噪声大的场景下容易生成过于保守的推荐集，难以兼顾性能保证和推荐集紧凑性。

### 方法关键点
- 作为模型无关的校准层包裹任意backbone推荐模型，基于动态阈值生成可变大小的推荐集，兼顾风险控制与集合紧凑性
- 设计损失驱动的非平稳度量，结合贝叶斯变点检测自动定位偏好漂移节点，动态选择校准窗口更新阈值，无需预设固定滑动窗口
- 集成多个base模型的候选推荐集，通过带集合大小正则的乘性权重在线更新聚合权重，优先选择生成更紧凑集合的模型，避免推荐集过度膨胀

### 关键实验
在Book-Crossing、Last.fm、Taobao等5个公开数据集上适配NeuMF、SASRec、FMLP-Rec等4种主流backbone，相比原始backbone，NDCG/Recall/MRR平均提升3%~8%，额外计算开销仅占backbone训练时间的2%~5%；对比Split Conformal、EnbPI、Online Conformal等校准基线，在α=0.1的设置下，覆盖率比最优基线高0.01~0.03，平均推荐集大小比同类方法小1~2个item。

最值得记住的一句话：模型无关的轻量校准层，是用极低工程成本解决部署期推荐性能漂移、同时提供效果兜底保证的高性价比方案。
