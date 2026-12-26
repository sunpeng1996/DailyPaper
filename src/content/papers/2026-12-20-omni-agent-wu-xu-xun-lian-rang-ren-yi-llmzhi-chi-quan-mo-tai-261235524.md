---
title: 'Omni-Agent: Harnessing Agents for Any Modality'
title_zh: Omni-Agent：无需训练让任意LLM支持全模态感知的Agent框架
authors:
- Hao Fei
- Mingyang Hao
- Tianjie Ju
- Bobo Li
- Shengqiong Wu
affiliations:
- University of Oxford
- National University of Singapore
arxiv_id: '2612.35524'
url: https://arxiv.org/abs/2612.35524
pdf_url: https://arxiv.org/pdf/2612.35524
published: '2026-12-20'
collected: '2026-12-26'
category: Agent
direction: 多模态Agent 任意模态无训练感知
tags:
- Omni-modality
- LLM Agent
- Tool Use
- Multimodal Perception
- No Training Adaptation
one_liner: 通过形式级感知算子和分歧校验机制，为任意LLM赋予无训练的全模态感知推理能力
practical_value: '- 电商多模态商品内容治理可复用形式级算子设计思路：无需为3D商品模型、工业规格文档、传感类商品参数等长尾模态单独训练多模态模型，按数据结构归类复用感知算子，大幅降低模态适配成本

  - 推荐系统的用户多模态反馈处理可套用粗到细感知逻辑：语音评论、长晒单视频、直播切片等大文件先输出缩略特征定位关键片段，再拉取高分辨率信息识别，既减少token消耗又提升识别准确率

  - 多模态Agent的容错设计可借鉴分歧校验机制：多副本独立求解后仅对不一致的子问题启动重测，无需全链路重跑，在错误成本高的场景（比如广告素材合规审核）可兼顾准确率和推理成本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
原生多模态大模型最多仅支持15种常见多媒体模态，仅覆盖实际存在的126种数字模态的12%，绝大多数专业/长尾模态需要额外训练适配；通用工具型Agent虽能打开任意格式文件，但经常出现静默解码错误，内容感知准确率低，无法满足多模态复杂任务需求。

### 方法关键点
- 模态分层抽象：拆分模态（测量对象/原理）、数据形式（轴结构，共11种封闭集合）、存储格式三层，基于稳定的形式层复用感知能力，无需为新模态训练
- Sense感知层：为11种数据形式绑定专属算子，支持字节级解码校验、长信号句柄托管（避免大文件占上下文）、粗到细分层感知、预训练感知专家（音频事件、OCR、目标追踪等）调用
- Mind校验层：多副本独立求解任务，仅对答案不一致的子问题启动法官角色重测文件，兼顾校验效果和token成本

### 关键结果
- 测试集：自研OmniSense-Bench，覆盖71种模态、150个测试任务，单独统计感知准确率和推理准确率
- 核心收益：相比纯工具Agent，平均硬感知任务准确率提升10.1pp，整体回答准确率提升8.8pp，增益覆盖从9B到552B的所有测试backbone
- SOTA效果：搭配GPT-6.2-sol时硬任务感知准确率达96.9%，超Claude Code with Claude Opus 5 12.5pp，token消耗仅为后者的1/3

### 核心结论
模态是开放集合，但承载模态的数据形式是有限的，基于数据形式复用感知能力，是比为每个新模态单独训练模型性价比高得多的多模态适配路径
