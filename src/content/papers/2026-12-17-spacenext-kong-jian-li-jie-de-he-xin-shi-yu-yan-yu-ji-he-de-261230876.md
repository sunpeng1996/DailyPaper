---
title: 'SpaceNeXt: Spatial Understanding Is All About Language-Geometry Consistency'
title_zh: SpaceNeXt：空间理解的核心是语言与几何的一致性
authors:
- Yunheng Li
- Hao Li
- Yi Zhang
- Yanqing Sheng
- Qibin Hou
- Ming-Ming Cheng
affiliations:
- Nankai University
- NKIARI Shenzhen Futian
- Nanyang Technological University
- Tsinghua University
arxiv_id: '2612.30876'
url: https://arxiv.org/abs/2612.30876
pdf_url: https://arxiv.org/pdf/2612.30876
published: '2026-12-17'
collected: '2026-12-27'
category: Multimodal
direction: 多模态空间理解 · VLM性能优化
tags:
- VLM
- Spatial Understanding
- Multimodal
- Embodied Agent
- 3D Vision
one_liner: 提出基于语言-几何一致性的SpaceNeXt框架，小样本训练即可在多空间理解任务上超现有SOTA
practical_value: '- 电商多模态搜索/推荐场景可参考「跨模态一致性对齐」思路，对齐用户文本query与商品3D几何/空间属性，降低语义等价query召回/排序结果不一致的问题

  - 垂类场景VLM适配可采用「冻结大模型主干+仅对齐跨模态特征」的策略，无需学习任务特定映射，仅用少量训练数据即可快速提升性能

  - 具身电商Agent/AR试穿/虚拟导购场景可复用「实例识别+统一3D空间映射」框架，大幅提升空间关系推理准确率'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有空间理解方法依赖VLM直接输出结果或结合几何工具，对同一场景语义等价问题常给出不同答案，预测与参考对象几何信息不一致是核心性能瓶颈。

### 方法关键点
提出SpaceNeXt框架，显式建立语言-几何一致性：先识别每个被引用实例，将观测映射到共享3D空间，让VLM聚焦实例识别用于几何计算，无需学习任务特定答案映射或工具使用策略，可统一支撑多类空间任务。

### 关键结果
- 冻结27B VLM的版本在ReVSI-1K上平均分85.9，超过GPT-6-Astra和所有参评空间Agent
- 仅用17K样本训练的4B版本在全量ReVSI得分76.5、VSTI-Bench得分86.5，均超最强开源基线，同时在OST-Bench、OVO-S-Bench、OSI-Bench上优于所有参评基线
