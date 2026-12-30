---
title: 'GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming
  Interaction'
title_zh: GWM-Elysium-v1：面向实时全流交互的Agent驱动世界模型
authors:
- Dianyi Wang
- Leheyi De
- Shu Yao
- Wenhan Wang
- Wenhao Fan
- Xiangzhao Hao
- Xiaotian Yang
- Zhiyue Zhao
- Zhongyao Wang
- Zongbao Zhang
affiliations:
- SII-OpenGWM Elysium Team
arxiv_id: '2612.45408'
url: https://arxiv.org/abs/2612.45408
pdf_url: https://arxiv.org/pdf/2612.45408
published: '2026-12-27'
collected: '2026-12-30'
category: Agent
direction: Agent 实时多模态交互世界建模
tags:
- Agent
- World Model
- Streaming Rendering
- Real-time Generation
- Multimodal
one_liner: 提出Agent驱动的统一规划-渲染架构，支持7类交互媒体任务，实时生成720p同步音视频
practical_value: '- 复用分段KV cache + 滑动本地RoPE的推理优化方案，可大幅降低流式生成任务（如电商数字人实时交互、直播实时换背景）的推理延迟，满足24fps的实时性能要求

  - 多轮交互场景可借鉴带前置帧上下文的分段对齐打分方法，能将指令切换的接缝断裂率从17.5%降至0.6%，大幅提升内容连续性

  - 采用Stateful Multimodal Reference Sequence作为规划器与生成器的统一交互协议，可解耦上层意图理解与下层生成逻辑，快速扩展多任务支持，降低系统迭代成本

  - 4阶段课程蒸馏方案可直接复用，仅需少量微调就能将预训练双向生成模型转换为少步流式因果模型，节省训练成本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
实时交互世界建模需要同时支持世界演化推理、高保真音视频渲染、跨交互一致性，传统生成模型均为离线设计，无法满足低延迟、多轮交互连续性要求，且规划与生成模块割裂，难以统一支持多类交互任务。

### 方法关键点
- 架构拆分Omni Planner（VLM Agent）和Omni Streaming Renderer（33B因果扩散Transformer），用Stateful Multimodal Reference Sequence作为统一控制协议，打通上层意图与下层生成，支持跨交互的世界状态持久化
- 渲染器改造：将双向基础模型改成块级因果注意力架构，用分段KV cache+滑动本地RoPE优化推理效率，单块仅需4步去噪
- 训练优化：4阶段课程训练，提出分段对齐打分方法，指令切换时带入前置帧上下文做蒸馏，减少接缝断裂
- 工程优化：GPU异构流水线+混合3DGS渲染，支持VR等空间交互场景

### 关键结果
在RefVIE-Bench、WorldDraft、SolarRenderer-Bench通用拆分3个榜单排名第一，全任务性能超过双向基线；238个多轮会话中，接缝断裂率从17.5%降至0.6%，内容执行率从53%提升至68%；双H200节点下，17帧块的median推理延迟为442.3ms，满足24fps下708.3ms的实时预算要求。

**最值得记住的一句话**：Agent驱动的分层规划-渲染流式架构，是实现低延迟、高一致性多轮交互式生成系统的核心可行路径，可直接落地数字人、直播编辑、沉浸式电商等场景
