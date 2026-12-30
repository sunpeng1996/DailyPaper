---
title: 'ChangeJEPA: Learning and Planning in the Space of Changes'
title_zh: ChangeJEPA：面向几何变化空间的世界模型学习与规划
authors:
- Liang Yao
- Fan Liu
- Hongbo Lu
- Xiang Gu
- Yijun Shen
- Chuanyi Zhang
- Pai Peng
affiliations:
- Hohai University
- Key Laboratory of Water Big Data Technology of the Ministry of Water Resources
- Shanghai Jiao Tong University
- COWARobot
- East China Normal University
arxiv_id: '2612.32781'
url: https://arxiv.org/abs/2612.32781
pdf_url: https://arxiv.org/pdf/2612.32781
published: '2026-12-28'
collected: '2026-12-30'
category: Agent
direction: Agent 世界模型视觉规划优化
tags:
- WorldModel
- JEPA
- VisualPlanning
- EmbodiedAgent
- EfficientLearning
one_liner: 提出仅预测任务相关几何变化的JEPA世界模型，大幅提升视觉规划的效率与泛化性
practical_value: '- 做用户/商品状态变化建模时，可复用「仅预测任务相关变化而非全状态」的思路，大幅降低模型参数量与推理延迟，比如电商动态调价/库存预测只需关注价格、库存等关键变化量而非全商品属性

  - 序列决策类业务（比如大促智能投放、智能客服路径规划）可借鉴change matching代替全特征匹配的思路，提升动作排序的准确率，避免无关静态特征干扰决策

  - 小样本场景下的序列预测任务可复用多horizon监督+执行后反馈修正的训练范式，降低数据依赖，比如新品冷启动的销量预测仅需10%的历史数据就能达到不错效果'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有JEPA类世界模型预测全状态/全嵌入，会浪费算力在静态无关特征上，导致规划效率低、数据需求量大，且易被无关视觉信息干扰，几何类规划任务中其实仅需关注动作带来的任务相关变化就能得到最优决策。

### 方法关键点
- 理论证明几何规划任务中，仅预测任务相关的位置、角度、尺度变化即可保留全状态预测的方案排序与最优决策
- 训练阶段：仅以RGB轨迹提取的累计几何变化为预测目标，用多horizon的smooth L1 loss监督，编码器复用预训练LeWM的权重仅训练轻量变化预测头
- 规划阶段：先提取当前与目标状态的期望变化，用CEM搜索动作序列使得预测变化匹配期望变化，每步执行后重新测量剩余变化修正规划，避免误差累积

### 关键实验
在TwoRoom、PushT、Reacher、Cube四个视觉规划任务上测试，对比LeWM、Res-JEPA等7个基线：平均规划成功率达97.81%，比SOTA Res-JEPA高5.61个百分点；仅用10%训练数据时成功率仍达95.69%，超过用全量数据训练的LeWM（83.72%）；预测头参数量仅为LeWM的1%，首规划速度提升3.95倍，抗视觉干扰能力显著优于基线。

最值得记住的一句话：世界模型无需预测全状态，仅聚焦动作带来的任务相关变化，就能实现更高效率、更高鲁棒性的规划。
