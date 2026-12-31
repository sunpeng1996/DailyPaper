---
title: Uncertainty-Guided Geo-Evidence Agentic Reranking for Ground-to-Satellite Geo-Localization
  with Limited Field of View
title_zh: 面向有限视场地空跨视角定位的不确定性引导地理证据Agent重排序
authors:
- Hongyang Zhang
- Hongrui Yin
- Maonan Wang
- Ziyi Wang
- Man On Pun
affiliations:
- The Chinese University of Hong Kong (Shenzhen)
- The Chinese University of Hong Kong
arxiv_id: '2612.48975'
url: https://arxiv.org/abs/2612.48975
pdf_url: https://arxiv.org/pdf/2612.48975
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 检索重排序优化
tags:
- Agentic Reranking
- Uncertainty Estimation
- VLM
- Cross-view Retrieval
- Training-free
one_liner: 提出免训练GEAR框架，结合VLM地理证据与不确定性路由提升有限视场地空定位重排序性能
practical_value: '- 可复用免训练重排架构：先粗筛top-k候选再结合不确定性路由触发大模型细排，显著降低调用成本，适配搜索推荐低算力重排场景

  - 双维度不确定性量化思路可迁移：融合证据冲突/缺失的认知不确定性、排序模糊的随机不确定性做流量分发，提升短Query、低质行为等极端场景下的推荐鲁棒性

  - 多源证据自反思决策逻辑可复用：调用VLM提取跨模态证据后做候选交叉验证，适合多模态商品检索、同款识别等场景的干扰项过滤'
score: 7
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有有限视场跨视角地空定位（CVGL）方法随视场缩小鲁棒性骤降，粗排结果top-k通常包含真值，但难以区分视觉相似干扰项，传统表示学习方法优化空间有限。
### 方法关键点
提出免训练的GEAR重排序框架：1）融合VLM输出的视觉感知、地理上下文证据生成统一置信度；2）量化两类不确定性：证据不足/冲突带来的认知不确定性、排序模糊带来的随机不确定性；3）基于不确定性路由：低不确定性query直接用置信度重排，高不确定性query走证据引导的Agent重排，验证候选后做自反思决策，仅在有强证据支撑时修正结果。
### 关键结果
在University-1652、CVUSA、CVACT三个公开数据集上取得SOTA性能，在不同视场设置下均获得稳定的效果增益。
