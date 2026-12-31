---
title: 'DesignX: Coding and Generation for Recommendation-Based Visual Design'
title_zh: DesignX：基于推荐的视觉设计编码与生成框架
authors:
- Bin Xia
- Jian Wang
- Jiehui Huang
- Wenhu Zhang
- Chengyao Wang
- Sitong Wu
- Mingkang Zhu
- Meng Chu
- Zhao Wang
- Yitong Wang
affiliations:
- CUHK
- HKUST
- ByteDance Inc
arxiv_id: '2612.43775'
url: https://arxiv.org/abs/2612.43775
pdf_url: https://arxiv.org/pdf/2612.43775
published: '2026-12-26'
collected: '2026-12-31'
category: Agent
direction: Agent 视觉设计推荐与可编辑生成
tags:
- Visual Design Agent
- Template Retrieval
- Preference Memory
- Raster Decomposition
- Multimodal Generation
one_liner: 构建带偏好记忆的视觉设计推荐Agent，提出栅格图转可编辑元素的统一分解框架
practical_value: '- 电商海报/商详页模板推荐场景可复用7维结构化标签体系做模板库编目，搭配粗到精的检索策略，召回效率远高于全库语义检索

  - 个性化推荐可复用偏好记忆设计：按请求匹配度+时间衰减给历史选择加权，预留60%纯请求匹配的探索位，平衡个性化与新鲜度

  - 多属性识别/多目标预估场景可复用共享骨干+多任务头的架构，利用属性间关联提升精度，相比单属性独立预测参数更少、效果更好

  - 训练数据可采用真实业务数据+合成数据混合方案，合成数据补足长尾分布缺口，提升模型对异常/新颖case的鲁棒性'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有AI视觉生成分为代码生成、栅格图生成两类，前者视觉效果差，后者输出不可编辑，无法适配PPT、电商设计等专业场景的编辑需求；同时非专业用户难以清晰表达设计偏好，公开模板库质量参差不齐、检索效率低，很难快速获得符合需求的专业设计。

### 方法关键点
- 设计推荐Agent：搭建3.3万+覆盖多场景的高质量模板库，用7维结构化标签编目，采用粗到精的检索策略；引入偏好记忆模块，40%推荐结果结合用户历史选择，60%仅匹配当前请求平衡探索，内置编目、检索、生成三类核心技能。
- 栅格分解框架：设计6类元素的结构化分解协议，整合VLM做全局层规划+简单矢量元素代码生成，RGBA DiT做图层提取与遮挡补全，多头Transformer联合预测文本的字体、字号等全量属性；混合2.2M真实分层设计+2.1M合成拼贴数据训练，提升鲁棒性。

### 关键结果
- 设计Agent人类偏好评估：比纯GPT-Image-2生成的设计偏好度高49.9%，比GPT-Astra代码生成的矢量设计偏好度高79.2%。
- 栅格分解任务：有效可编辑元素总数达8096，比SOTA商用方案MagicLayer、GPT6-Astra Ultra分别高109%、84%，推理速度快5倍以上；多头文本属性预测比VLM直接预测字体家族准确率提升35.8个百分点，字号相对误差降低9.3个百分点。

> 专业领域生成任务中，高质量结构化知识库+粗到精检索+偏好记忆的组合，比纯端到端生成更能兼顾效果、效率与用户可控性。
