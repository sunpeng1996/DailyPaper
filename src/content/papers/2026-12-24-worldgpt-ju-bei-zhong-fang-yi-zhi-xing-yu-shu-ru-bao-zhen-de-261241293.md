---
title: 'WorldGPT: Geometry-Grounded Video Synthesis with Revisit Consistency and Input
  Fidelity'
title_zh: WorldGPT：具备重访一致性与输入保真的几何锚定视频合成框架
authors:
- Man Jiang
- Zhenshan Tan
- Jialin Guan
- Deyi Ji
- Qi Zhu
- Tianrun Chen
- Lanyun Zhu
- Xingyu Zhu
- Xianyi Chen
- Qi Cui
affiliations:
- Hefei University of Technology
- Nanjing University of Information Science and Technology
- Nanyang Technological University
- Moxin Technology
- National University of Singapore
arxiv_id: '2612.41293'
url: https://arxiv.org/abs/2612.41293
pdf_url: https://arxiv.org/pdf/2612.41293
published: '2026-12-24'
collected: '2026-12-28'
category: Other
direction: 视频生成 · 3D几何锚定一致性
tags:
- VideoSynthesis
- 3DGeometry
- AppearanceConsistency
- StructurePreservation
- GenerativeAI
one_liner: 提出几何锚定的视频合成框架WorldGPT，解决场景重访外观一致、细粒度输入结构保留问题
practical_value: '- 电商商品展示短视频生成可复用「区域感知流匹配监督」trick，重点保留商品logo、卖点文字、手部操作等核心区域的结构准确性，避免生成变形

  - 多视角/多片段商品内容生成可借鉴「几何寻址外观记忆+有效性过滤」方案，保证同一场景跨片段商品外观、环境风格的一致性，无需重复估计几何信息

  - 可迁移一致性评估思路，在生成式推荐的内容生成环节新增跨片段/重访场景的外观一致性指标，降低生成内容的违和感'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有基于3D场景程序的视频生成存在两个核心痛点：一是手部、文字等细粒度关键结构易变形丢失，二是同一场景跨片段重访时外观一致性差，严重影响生成视频的真实感与可用性。
### 方法关键点
1. 构建含24K+样本的专用数据集套件，覆盖文字保留、手部保留、外观一致性三类任务，提供配对引导视频、区域标注、文本编辑对、轨迹对标注；
2. 引入区域感知流匹配监督，强化手部、文字等小尺寸关键结构的保留效果；
3. 设计几何寻址外观记忆模块，结合已知几何与表面对应关系对齐历史外观，搭配有效性过滤实现可靠的外观复用，无需从生成图重新估计几何；
4. 支持基于场景控制与外观记忆的局部文本、对象编辑。
### 关键结果
相比基线Wan控制模型，手部关键点PCK提升21.27pp，文本精确匹配准确率提升10.35pp，静态场景跨片段RGB平均绝对误差降低64.9%，动态场景降低62.0%
