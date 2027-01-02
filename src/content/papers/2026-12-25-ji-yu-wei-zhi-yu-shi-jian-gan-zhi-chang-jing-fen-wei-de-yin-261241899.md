---
title: 'Geo-Scenic Affect Coding: A Music Recommendation Method That Estimates the
  Atmosphere of a Scene from Location and Time'
title_zh: 基于位置与时间感知场景氛围的音乐推荐方法：Geo-Scenic情感编码
authors:
- Riku Hayashi
- Asako Uraki
- Yusuke Takahashi
affiliations:
- Musashino University
arxiv_id: '2612.41899'
url: https://arxiv.org/abs/2612.41899
pdf_url: https://arxiv.org/pdf/2612.41899
published: '2026-12-25'
collected: '2027-01-02'
category: RecSys
direction: 上下文感知推荐 · 场景情感编码
tags:
- music_recommendation
- context_aware_rec
- affective_computing
- scene_encoding
- location_based
one_liner: 仅通过位置和时间推算场景氛围，映射到音乐特征空间实现适配的音乐推荐方法
practical_value: '- 上下文感知推荐场景可直接复用「多源轻量上下文→情感维度映射→物品特征匹配」的三段式架构，适配本地生活、到店服务等场景化推荐需求

  - 仅用时间、位置两个无感知信号做场景编码的方案，适合端侧低算力、无摄像头权限的轻量化推荐场景落地

  - 可复用pleasure-arousal二维情感平面+Hevner情感形容词簇的映射方案，大幅降低情感类推荐的人工标注成本'
score: 6
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有场景化音乐推荐多依赖摄像头输入，易影响用户体验；静态地图仅存储固定属性，无法量化随时间、天气动态变化的场景氛围，难以和音乐特征做联动匹配。

### 方法关键点
提出Geo-Scenic情感编码框架，仅通过位置、时间两个信号完成推荐：1）结合景观地图、气象数据拼接包含景观、天气、时段、季节的场景特征；2）基于场所情感属性将场景映射到pleasure-arousal二维情感平面；3）计算平面上Hevner 8类情感形容词簇的强度，映射生成Hevner音乐元素空间的目标点；4）匹配音频特征与目标点最接近的歌曲。

### 关键结果
12人测评显示，该方法推荐歌曲的场景匹配率达61%，较反向场景推荐的29%高32pct，符合人类感知，但与随机推荐的51%差异不显著，歌曲匹配环节仍待优化。
