---
title: Guaranteed Adaptive-K in Recommendations
title_zh: 带性能保障的推荐系统自适应K值优化框架
authors:
- Nitin Bisht
- Linjiang Guo
- Guandong Xu
affiliations:
- University of Technology Sydney
- The Education University of Hong Kong
arxiv_id: '2612.45122'
url: https://arxiv.org/abs/2612.45122
pdf_url: https://arxiv.org/pdf/2612.45122
published: '2026-12-28'
collected: '2026-12-29'
category: RecSys
direction: 推荐系统 · 自适应Top-K截断优化
tags:
- Adaptive-K
- Conformal Risk Control
- Post-hoc Calibration
- Top-K Recommendation
- RecSys
one_liner: 提出后校准式K-Adapt框架，动态确定个性化推荐长度，兼顾统计性能保障与极高运行效率
practical_value: '- 可直接作为后处理层接入现有推荐pipeline，无需改动召回排序base模型，仅通过校准全局得分阈值λ实现个性化长度截断，落地成本极低

  - 可根据业务场景灵活调整风险阈值α：大促种草场景降低α放大推荐长度保证召回，首页核心坑位场景提高α缩小长度提升点击率

  - 校准与推理计算量极低，实测耗时仅为现有动态K方案PerK的1/50~1/80、AttnCut的1/5~1/10，完全满足线上实时推理要求

  - 针对电商用户异质性高的场景，可按活跃度分群校准λ，在不损失风险控制的前提下额外提升1-3%的Recall/MRR'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有推荐系统普遍采用固定K的Top-K截断，忽略不同用户的偏好差异，要么漏推高相关商品、要么推送无关商品拉低用户体验；现有动态K方案要么推理成本过高无法落地，要么没有统计性能保障，无法满足业务对效果稳定性的要求。

### 方法关键点
- 将自适应K问题转化为基于效用的风险控制问题，定义与Recall、MRR等业务指标对齐的用户级损失函数，约束期望风险低于预设阈值α
- 设计轻量贪心校准算法，在calibration集上迭代优化全局阈值λ：仅保留base模型输出得分≥λ的商品作为最终推荐列表，无需为每个用户单独计算最优K
- 提供严格理论保障：证明校准后的λ可将期望风险控制在α附近，接近全局最优阈值，且对校准集采样扰动鲁棒

### 关键实验
在MovieLens、Last.fm、AmazonOffice三个数据集上，对接DeepFM、LightGCN、NeuMF等5种主流base模型，对比AttnCut、MtCut、PerK等基线方法：
- 性能层面Recall相对基线最优提升2.1%~30.3%，MRR相对提升3.3%~36.8%，效果接近Oracle动态K的理论上限
- 效率层面总耗时仅为PerK的1/50~1/80、AttnCut的1/5~1/10，单用户推理耗时<1ms，可支持千万级用户规模的线上部署

### 核心结论
自适应K优化的核心不是为每个用户单独计算最优K，而是通过全局风险校准的阈值截断，用最低成本平衡推荐覆盖率、相关性和计算效率
