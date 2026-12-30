---
title: 'PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents'
title_zh: PodeRUA：基于指向与编码将小型VLM改造为机器人专用Agent
authors:
- Chongyu Fan
- Gaowen Liu
- Ramana Rao Kompella
- Sijia Liu
affiliations:
- Michigan State University
- Cisco
- IBM Research
arxiv_id: '2612.45377'
url: https://arxiv.org/abs/2612.45377
pdf_url: https://arxiv.org/pdf/2612.45377
published: '2026-12-27'
collected: '2026-12-30'
category: Agent
direction: 具身Agent · 小型VLM落地优化
tags:
- VLM
- Embodied Agent
- Code Generation
- Inference Acceleration
- Robot Manipulation
one_liner: 全链路基于代码实现小型VLM机器人Agent，无需外部检测器与大模型，低延迟高鲁棒
practical_value: '- 全链路代码化Agent设计思路可复用：将核心推理逻辑拆分为调用预置原语的代码生成任务，降低小模型落地复杂度，避免端到端模型黑盒鲁棒性问题

  - 低成本训练数据构造方法可借鉴：用分任务代码引擎将离线行为数据直接转化为多轮训练样本，无需调用大模型打标，大幅降低训练成本

  - 代码模板驱动的推理加速trick可落地：结合小词表、8-bit量化、模板化投机解码，在不损失效果的前提下将单轮延迟压至原1/5，适配低延迟业务场景'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
现有机器人长时序操控方案存在三类缺陷：端到端VLA/WAM模型隐式融合几何与运动信息，空间扰动下效果衰减严重；大模型Agent API成本高、延迟大；小型VLM Agent依赖外部SAM检测器、辅助VLA，或输出颗粒度粗。

### 方法关键点
提出全链路代码化的PodeRUA机器人Agent，仅用2B参数VLM无需外部组件：每轮生成Python代码调用预置的状态管理、3D视觉求解、运动控制三类共9个原语，预测2D坐标与3D偏移量完成操控；用分任务代码引擎将离线仿真数据直接转成多轮代码训练样本，无需大模型打标；通过小词表、8-bit量化、代码模板投机解码加速推理。

### 关键结果
单GPU单轮推理延迟从1.17s降至0.22s，单任务推理总耗时0.6s仅为同类VLA的1/7；LIBERO基准82项任务成功率90.2%，扰动场景下成功率58.7%，优于端到端模型最高50%的水平；真实机械臂任务成功率84.4%。
