---
title: 'Spatial Coding First Exam: Evaluating Native Spatial Coding of VLMs in Metric
  Space'
title_zh: 首个空间编码评测基准：度量空间下VLM原生空间编码能力评估
authors:
- Wanshui Gan
- Jinghao Yan
- Kaixu Chen
- Xinyu Lian
- Qiao Yu
- Junjie Liu
- Jinlong Jiang
- Yingxiang Xu
- Xueyuan Wei
- Yixuan Yang
arxiv_id: '2612.39846'
url: https://arxiv.org/abs/2612.39846
pdf_url: https://arxiv.org/pdf/2612.39846
published: '2026-12-22'
collected: '2026-12-28'
category: Eval
direction: 多模态大模型 · 空间编码能力评测
tags:
- VLM
- SpatialCoding
- Benchmark
- EmbodiedAI
- 3DReconstruction
one_liner: 推出度量空间VLM原生空间编码评测基准，验证GPT-6.3 Astra单RGB图深度预测能力超专用深度模型
practical_value: '- 电商3D商品重建、AR试穿/试摆场景可优先测试GPT-6.3 Astra这类强原生空间编码能力VLM，替代传统专用深度模型降低管线复杂度

  - 具身Agent（如电商仓储拣货机器人、线下导购机器人）的场景重建环节，可引入深度辅助3D重建方案，相比纯RGB方案降低几何误差，提升下游任务成功率

  - 多模态内容理解相关推荐场景，可复用该基准几何+语义+视觉多维度保真度评估框架，优化3D内容推荐的效果评测逻辑'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有VLM空间理解能力缺乏统一度量空间级评测标准，无法验证原生空间编码是否可支撑具身智能、3D重建等下游落地需求

### 方法关键点
推出Spatial Coding First Exam基准，覆盖驾驶、室内、桌面三类场景共120个真实场景，从几何、语义、视觉保真度三维度，评测VLM将单张RGB图重建为可执行3D程序的能力；同步增设Sim2Sim2Sim、Real2Sim2Real实验验证空间编码落地价值

### 关键结果数字
1. GPT-6.3 Astra在6个数据集的宏平均AbsRel、δ₁指标上均优于5款专用深度模型，12组VLM配置中整体重建得分79.51排名第一
2. 深度辅助重建相比纯RGB方案平均几何误差降低，下游任务成功率提升
3. 重建场景内规划的轨迹可直接迁移到实体机器人操作任务
