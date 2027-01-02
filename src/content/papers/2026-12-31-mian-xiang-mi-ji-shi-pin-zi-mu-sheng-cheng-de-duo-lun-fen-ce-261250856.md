---
title: Multi-Turn Hierarchical Policies with Consensus Distillation for Dense Video
  Captioning
title_zh: 面向密集视频字幕生成的多轮分层策略与共识蒸馏方法
authors:
- Vivienne Huiling Wang
- Tinghuai Wang
- Joni Pajarinen
affiliations:
- Aalto University, Finland
- Independent Researcher
arxiv_id: '2612.50856'
url: https://arxiv.org/abs/2612.50856
pdf_url: https://arxiv.org/pdf/2612.50856
published: '2026-12-31'
collected: '2027-01-02'
category: Multimodal
direction: 多模态内容生成 · 视频字幕生成
tags:
- Video Captioning
- Hierarchical Policy
- Reinforcement Learning
- Knowledge Distillation
- Multimodal Generation
one_liner: 提出HiCoD分层架构结合多轮强化学习与共识蒸馏，提升密集视频字幕的生成与定位精度
practical_value: '- 分层规划+执行的架构可迁移到电商短视频自动打标、卖点文案生成场景，先定义语义子目标再生成具体内容，降低生成错误率

  - 跨rollout共识蒸馏方法可复用在大模型生成任务的RL优化环节，解决单条rollout信息不全问题，提升序列生成完整性

  - 多轮分层强化学习的子贡献评估思路，可用于Agent多步决策任务，解决序列级奖励难分配到单步的信用分配问题'
score: 6
source: arxiv-cs.CL
depth: abstract
---

### 动机
密集视频字幕生成需同时完成事件筛选、时间区间定位、内容描述三类决策，现有序列级奖励无法给单步决策提供细粒度反馈，单条rollout采样容易遗漏有效事件，生成效果受限。
### 方法关键点
1. 提出HiCoD分层架构，上层Planner输出语言子目标指定待描述事件，下层Executor负责时间定位和字幕生成
2. 设计多轮分层强化学习算法，评估每个子目标、时间区间、字幕对最终得分的贡献，解决信用分配难题
3. 引入跨层共识蒸馏机制，基于多条rollout中Executor预测的一致性筛选有效步骤进入规划，融合不同rollout的优势信息
### 关键结果
在YouCook2和ViTT两个公开数据集上，搭配两种不同主干网络，HiCoD的字幕生成和事件定位效果均超越现有SOTA方法
