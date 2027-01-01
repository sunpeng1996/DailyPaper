---
title: 'LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World
  Models'
title_zh: LaFree世界模型：面向动作条件JEPA世界模型的无标注预训练
authors:
- Ciem Cornelissen
- Sam Leroux
- Pieter Simoens
affiliations:
- IDLab, Department of Information Technology, Ghent University
- imec, Belgium
arxiv_id: '2612.51122'
url: https://arxiv.org/abs/2612.51122
pdf_url: https://arxiv.org/pdf/2612.51122
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 世界模型无标注预训练优化
tags:
- World Model
- JEPA
- Label-free Pretraining
- Agent Planning
- Latent Dynamics
one_liner: 仅需1%标注训练动作条件JEPA世界模型，性能超全标注基线，规划速度较DINO-WM快70倍以上
practical_value: '- 无标注预训练范式可迁移至用户行为序列建模场景，仅需少量标注即可拟合用户行为动态，大幅降低行为标注成本

  - 两帧差离散编码替代显式动作标签的方法，可用于隐式用户行为表征，解决用户行为标签缺失/定义模糊问题

  - 帧间可见变化辅助目标的trick可复用至推荐建模，过滤运营活动、页面改版等背景噪声，提升用户兴趣建模鲁棒性'
score: 7
source: arxiv-cs.LG
depth: abstract
---

### 动机
现有基于图像规划的JEPA世界模型需全量逐帧动作标注，标注成本极高，易获取的无标注视频数据无法直接利用，同时背景干扰易导致模型学习偏差失效。
### 方法
1. 采用逆模型生成两帧间变化的离散编码替代动作标签，端到端训练紧凑编码器与隐式动力学模型，后续仅需少量标注对齐真实动作
2. 新增帧间可见变化作为无标注辅助训练目标，解决背景干扰导致的模型学偏问题
### 结果
仅用1%标注量，4个基准测试平均规划任务成功率达75%，优于全标注LeWM基线（64%~66%）；小Agent场景PushT下成功率翻倍；规划速度较DINO-WM快70倍以上，背景干扰场景下性能恢复至无干扰场景相近水平。
