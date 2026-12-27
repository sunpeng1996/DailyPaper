---
title: 'Rethinking Scene Graphs in the Foundation Model Era: From Visual Relations
  to World-State Abstractions'
title_zh: 大模型时代重新思考场景图：从视觉关系到世界状态抽象
authors:
- Shengqiong Wu
- Michael Ying Yang
- Long Chen
- Angela Dai
- Ranjay Krishna
- Hao Fei
affiliations:
- University of Oxford
- University of Bath
- The Hong Kong University of Science and Technology
- Technical University of Munich
- University of Washington
arxiv_id: '2612.41457'
url: https://arxiv.org/abs/2612.41457
pdf_url: https://arxiv.org/pdf/2612.41457
published: '2026-12-24'
collected: '2026-12-27'
category: Multimodal
direction: 多模态世界建模 · 场景图抽象
tags:
- Scene Graph
- Multimodal Foundation Model
- Embodied Agent
- World Abstraction
- Knowledge Representation
one_liner: 系统调研大模型时代显式场景图的适用场景、构建范式与下游任务价值
practical_value: '- 电商多模态检索/商品问答场景可引入显式场景图作为中间抽象，提升跨模态召回的可解释性，也支持人工干预修正结果

  - 具身导购Agent的环境感知模块可参考场景图的状态充足性原则设计，只保留决策必要的实体、属性、关系信息降低推理开销

  - 多轮会话推荐的用户状态建模可复用场景图跨观测实体关联、状态更新的思路，解决上下文信息冗余问题'
score: 7
source: arxiv-cs.CV
depth: abstract
---

### 动机
多模态大模型无需显式场景图即可完成对象属性、关系推理，显式场景图的构建价值、适用场景缺乏系统性梳理。
### 方法关键点
覆盖图像、文本、视频、3D、4D序列全模态场景图，针对测试时推理、训练两类使用场景，提出「状态充足性」评估框架判断场景图是否保留任务所需全部信息，从构建、下游使用、评估三个维度系统综述现有研究。
### 关键结果
1. 受控对比验证场景图对检索、问答、生成、模拟导航任务均有正向增益；
2. 仅输入场景图的模型效果普遍低于输入原始多模态数据的模型；
3. 当前暂无通用系统可自主预测动作触发的场景图状态变化，也无跨视角一致性、更新正确性的标准评估协议。
