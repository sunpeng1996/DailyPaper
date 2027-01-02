---
title: 'Paidex: Dense Interaction Caption is All You Need'
title_zh: Paidex：基于密集交互字幕的视觉-语言-动作预训练模型
authors:
- Primotion Team
- Shiyi Liang
- Xinpan Meng
- Tong Lin
- Haisen He
- Yifan Bai
- Zihao Liu
- Siyi Lang
- Yiming Mao
- Zhijie Kang
affiliations:
- Primotion Team
arxiv_id: '2612.44304'
url: https://arxiv.org/abs/2612.44304
pdf_url: https://arxiv.org/pdf/2612.44304
published: '2026-12-27'
collected: '2027-01-02'
category: Other
direction: 多模态预训练 · 机器人灵巧操作
tags:
- Multimodal Pretraining
- Vision-Language-Action Model
- Dense Caption
- Robot Manipulation
- Flow Matching
one_liner: 基于20万小时第一人称人类演示数据+密集交互字幕预训练，实现灵巧操作任务SOTA表现
practical_value: '- 细粒度标注借鉴：可对用户电商交互序列的每一步动作（点击、滑动、加购）生成对应密集语义标签，替代粗粒度的任务/Query标签，减少模型学习到数据捷径的概率，提升泛化性

  - 多任务训练范式：LLM4Rec落地时可将离散行为（点击、收藏）、连续行为（停留时长、滑动速度）作为不同预测头联合训练，同时保留基座通用能力，降低迁移成本

  - 进度模块复用：可在搜索推荐链路中增加任务进度评分模块，实时判断当前推荐内容对用户购物/查询目标的推进程度，动态调整后续召回排序策略'
score: 4
source: huggingface-daily
depth: abstract
---

### 动机
现有基于第一人称人类演示的灵巧操作预训练仅用单个粗粒度任务描述覆盖多步动作，易让模型学到仅依赖视觉线索的捷径，泛化性差、可扩展性受限。

### 方法关键点
1. 引入自动生成的Dense Interaction Caption，对齐手部轨迹，区分同场景下不同动作、关联跨场景相似技能；
2. 将next-token预测扩展到离散动作，同时用flow matching联合训练连续动作专家，保留基座视觉-语言能力；
3. 新增Yuheng进度模型，为强化学习提供动作段任务推进度评分，优化训练效率。

### 关键结果
HandsOn Core-50成功率50.3%，超基线TouchWAM 7.3pct；DexJoCo-X Training v1七类手部操作平均成功率70.67%，是基线Being-H0.5的1.7倍；Bench2Dex Full场景成功率61.62%，与GPT-6 Astra 10倍执行预算下的表现相当；真实世界6类任务仅用10个样例成功率达28.3%，是基线π_0.5的2.83倍，微调+RL后达66.7%，超基线56.7pct。
