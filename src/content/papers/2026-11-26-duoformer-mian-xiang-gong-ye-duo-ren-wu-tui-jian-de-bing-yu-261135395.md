---
title: 'DuoFormer: Parallel Shared and Task-Specific Modeling for Industrial Multi-Task
  Recommendation'
title_zh: DuoFormer：面向工业多任务推荐的并行共享与任务专属建模架构
authors:
- Xiangming Li
- Shijie Zhu
- Kai Zhang
- Bencheng Yan
- Chuan Yu
- Jian Xu
affiliations:
- Alibaba Group
arxiv_id: '2611.35395'
url: https://arxiv.org/abs/2611.35395
pdf_url: https://arxiv.org/pdf/2611.35395
published: '2026-11-26'
collected: '2026-11-30'
category: RecSys
direction: 工业多任务推荐 · 模型架构设计
tags:
- Multi-Task-Learning
- Recommender-System
- Dual-Channel-Architecture
- Gradient-Routing
- Industrial-Deployment
one_liner: 提出双并行通道多任务推荐架构DuoFormer，在淘宝搜索广告获CVR+1.40%、GMV+1.41%增益
practical_value: '- 架构可直接复用：将传统「先共享编码后任务建模」的串行范式替换为并行双通道架构，通过hub-facet多视角任务token+轻量低秩特征适配实现细粒度任务定制，额外计算开销仅相当于常规大模型排序架构的5%以内，适合电商广告多转化目标场景

  - 优化技巧可直接迁移：共识-分歧感知梯度路由（CDGR）无需修改推理逻辑，仅在训练阶段根据多任务梯度方向一致性动态调整共享层、任务专属层的梯度权重，可直接加入现有多目标训练流程缓解梯度冲突

  - 落地方案已验证：在淘宝搜索广告超大规模工业场景下，参数量低于主流SOTA排序模型的前提下实现核心业务指标提升，可直接作为排序层迭代的候选方案'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前工业多任务推荐的模型缩放普遍采用串行范式：输入特征先经过全局共享编码，再进入任务专属模块建模，导致早期特征交互完全任务无关，任务表征粗粒度，无法随着模型容量提升同步增强任务专属建模能力，同时多任务梯度冲突问题进一步限制效果天花板。

### 方法关键点
- 并行双范式架构：共享通道+任务专属通道从特征交互最早期就并行演进，共享通道复用跨任务特征计算，任务专属通道用低秩变换做轻量特征适配，额外开销可控
- hub-facet层级任务token设计：每个任务的hub token负责跨任务信息交互与全局整合，多个facet token从不同视角提取任务相关细粒度特征，仅hub token参与跨任务通信，避免任务私有信息互相干扰
- 共识-分歧感知梯度路由（CDGR）：训练时根据不同任务梯度的方向相似度动态调整权重，梯度一致时强化共享层更新，梯度冲突时弱化共享层梯度、强化任务专属低秩层的梯度，无推理额外开销

### 关键实验
基于淘宝搜索广告170亿样本数据集，对比MMoE、PLE、OneRank、UniFormer等10个SOTA基线，4个核心转化任务平均AUC提升0.13pct，参数量48.84M低于多数大参数量基线；7天5%流量A/B测试，CVR提升1.40%、GMV提升1.41%，加购、加收藏率分别提升1.87%、2.62%。

### 核心结论
多任务推荐的模型缩放不能仅堆叠共享层容量，让细粒度任务专属建模与共享特征学习从早期就并行演进，能以极低额外开销实现显著业务增益。
