---
title: 'SHSE: Short-Horizon Planning with Long-Horizon Guidance in Hierarchical World
  Models'
title_zh: 分层世界模型中结合长程引导的短程规划方法SHSE
authors:
- Guojie Wang
- Haitao Wang
- Guowei Zou
- Hejun Wu
affiliations:
- Sun Yat-sen University
arxiv_id: '2612.47561'
url: https://arxiv.org/abs/2612.47561
pdf_url: https://arxiv.org/pdf/2612.47561
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 分层世界模型 · 长短期规划协同
tags:
- Hierarchical Planning
- World Model
- Subgoal
- JEPA
- Long-Horizon Task
one_liner: 无需额外训练，在冻结分层世界模型上实现短程执行与长程目标引导协同，提升导航任务成功率
practical_value: '- 长周期业务任务（如用户全生命周期价值提升、多步转化路径规划）可复用长短分离思路：短程仅优化当前可落地的执行段，长程目标单独更新，避免未执行的后续规划干扰当前决策

  - 基于预训练底座的推荐/Agent系统可直接复用该无训练适配框架：冻结大模型权重，仅调整规划层的目标映射逻辑，无需重训即可获得效果增益

  - 多步转化的路径规划可参考稠密目标投影设计：将每一步执行结果直接映射到高层目标空间做评估，降低中间子目标与最终目标的语义偏差'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
长程任务中高层目标通常保持稳定，但执行路径需要根据实时观测动态调整，传统分层规划会联合优化当前动作与后续未执行的规划段，一旦后续规划被重写，当前动作的预期价值就会失效，导致局部执行偏离长程目标。

### 方法关键点
- 无额外训练开销，直接复用冻结的分层世界模型（如H-JEPA）的编码器、预测器与控制器权重
- 规划长度与目标更新周期完全解耦：短程仅优化下一段可执行的动作，将其预测终点通过稠密投影映射到高层目标空间做评估，无需考虑后续未执行的规划段
- 提供两种目标更新模式：persistent模式在执行窗口内复用固定高层子目标，refreshed模式每次重规划时更新子目标

### 关键实验
在Visual AntMaze、FourRoom两个视觉导航基准上对比原生H-JEPA基线：persistent SHSE在AntMaze提升成功率4.67pp、FourRoom提升4.00pp；refreshed SHSE在AntMaze提升4.00pp、FourRoom提升5.33pp；Push-T操作任务无明显增益。

### 核心结论
长程任务中，将当前可执行段的优化与后续未承诺执行的规划段解耦，同时保留高层目标引导，可在无额外训练的前提下提升执行成功率。
