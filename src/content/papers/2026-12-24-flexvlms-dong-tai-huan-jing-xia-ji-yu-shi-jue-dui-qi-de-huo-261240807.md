---
title: 'FlexVLMs: Vision-Grounded Flexible Generation of VLMs in Dynamic Environments'
title_zh: FlexVLMs：动态环境下基于视觉对齐的VLM灵活生成框架
authors:
- Yi Zhao
- MinHao Ling
- Yuqi Huang
- Zhaoyu Fan
- Weiran Guo
- Yuchen Cao
- Junhong Liu
- Jialian Li
- Jing Li
- Yixiao Ge
affiliations:
- The Hong Kong Polytechnic University
- XPENG Robotics
arxiv_id: '2612.40807'
url: https://arxiv.org/abs/2612.40807
pdf_url: https://arxiv.org/pdf/2612.40807
published: '2026-12-24'
collected: '2026-12-27'
category: Multimodal
direction: 具身Agent · 多模态大模型动态生成优化
tags:
- VLM
- Embodied Agent
- Multimodal Generation
- Dynamic Environment
- Benchmark
one_liner: 提出动态环境下VLM灵活生成范式与配套评估基准，大幅提升环境变化响应时效性
practical_value: '- 实时多模态电商导购/客服Agent可复用FlexGen逻辑，生成过程中实时检测用户输入/上下文变化，动态调整输出内容，避免答非所问或输出过时促销/库存信息

  - 评估动态交互类Agent时，可借鉴FlexBench的双维度设计，同时考核「变化及时响应」「无变化保持输出连续性」，避免单一指标导致的评估偏差

  - 训练小参数实时交互模型时可复用「监督预热+特权信息教师On-Policy蒸馏」范式，用训练阶段可获得的事件/动作提示蒸馏小模型，无需外挂控制器，避免能力倒挂问题'
score: 7
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有VLM交互默认单轮内环境静态，动态场景（如具身感知、实时交互）下易输出过时内容；流式VLM依赖外部控制器调度，存在弱模块管控强模型的能力倒挂问题，无法平衡「变化时快速响应」和「无变化时输出连续性」。
### 方法关键点
1. 定义响应灵活性核心指标，提出FlexGen灵活生成范式
2. 构建FlexBench评估基准，覆盖及时重定向、适当延续两个核心评估维度
3. 训练采用两阶段范式：先监督预热，再用仅训练阶段可访问特权动作/事件提示的教师模型做On-Policy蒸馏，产出4B/9B/27B三个参数规模的FlexVLM
### 关键结果
- 现有主流VLM（含Gemini-3.5-Flash）的及时重定向率均低于10%
- FlexVLM在FlexBench-Main上及时重定向率达74.06%-79.81%，无变化场景连续输出准确率93.43%-95.33%
- 跨域测试集FlexBench-EgoBlind上性能达24.55%，远超最优基线的8.98%
