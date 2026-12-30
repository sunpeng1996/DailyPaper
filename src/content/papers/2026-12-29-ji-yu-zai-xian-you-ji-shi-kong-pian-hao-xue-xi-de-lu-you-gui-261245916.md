---
title: Learning spatiotemporal preferences from online travelogues for tourist itinerary
  planning
title_zh: 基于在线游记时空偏好学习的旅游行程规划框架
authors:
- Xinxi Yang
- Lei Qin
- Zhan Zhao
- Chengxiang Peng
- Yamin Wang
affiliations:
- The Hong Kong University of Science and Technology (Guangzhou)
- The University of Hong Kong
arxiv_id: '2612.45916'
url: https://arxiv.org/abs/2612.45916
pdf_url: https://arxiv.org/pdf/2612.45916
published: '2026-12-29'
collected: '2026-12-30'
category: RecSys
direction: 旅游行程推荐 · 时空偏好建模
tags:
- LLM
- Inverse Reinforcement Learning
- Spatiotemporal Preference
- POI Recommendation
- Itinerary Planning
one_liner: 利用LLM从游记提取多日行程数据，结合空间感知逆强化学习模型生成高合理性旅游行程
practical_value: '- 针对UGC非结构化内容的结构化提取场景，可复用LLM从游记/攻略类文本中抽取多时间维度用户行为序列数据的思路，降低标注成本

  - 本地生活/到店POI推荐可引入路线形态特征平衡POI偏好与出行合理性，早时段优先匹配高偏好POI、晚时段优先考虑路线连贯性的规律可直接复用

  - 多日行程类推荐需弱化单日就近约束、强化整体空间聚合度的结论，可直接迁移到跨天出行规划类产品的推荐逻辑优化'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
现有旅游行程推荐多聚焦单日程、单POI偏好建模，忽略跨天依赖与路线连贯性约束，同时高质量结构化行程数据稀缺，难以支撑细粒度时空偏好学习。

### 方法关键点
1. 用LLM从非结构化在线游记中提取多日行程序列数据，解决标注数据不足问题；2. 提出空间感知最大熵逆强化学习模型SA-MEIRL，引入路线形态特征，建模POI偏好与路线组织的权衡；3. 区分单/多日行程、日内不同时段的偏好差异。

### 关键结果
在粤港澳大湾区小红书游记数据集上，SA-MEIRL的POI-F1与最优基线持平，转向角、路径长度、总行程时间的偏差为5个对比模型中最低。同时发现日内早段POI偏好优先级高于路线偏好，晚段反之；单日程偏好近起点POI，多日程允许远离起点但约束整体空间分散度。
