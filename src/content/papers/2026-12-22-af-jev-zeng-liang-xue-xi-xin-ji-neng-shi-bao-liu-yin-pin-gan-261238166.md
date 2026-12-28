---
title: 'AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills'
title_zh: AF-JEV：增量学习新技能时保留音频感知能力的高保真JEV模型
authors:
- Yang Liu
- Yifeng Fan
- Li Wan
- Yiteng Huang
- Florian Pinel
- Yong Xu
- Jinxi Guo
- Surya Appini
- Ankur Bansal
- Yangyang Shi
affiliations:
- Meta
arxiv_id: '2612.38166'
url: https://arxiv.org/abs/2612.38166
pdf_url: https://arxiv.org/pdf/2612.38166
published: '2026-12-22'
collected: '2026-12-28'
category: Training
direction: 大模型增量训练 · 多模态音频理解
tags:
- Incremental Learning
- Audio LLM
- Catastrophic Forgetting
- Replay Strategy
- Multimodal
one_liner: 提出韵律对比重放策略训练AF-JEV，解决JEV增量学习时丢失音频感知的问题
practical_value: '- 增量训练时无需盲目扩容重放数据集，可优先筛选对模态特征敏感的压力样本，同等算力下即可缓解多模态模型的灾难性遗忘问题，适合电商多模态推荐模型的高频增量更新场景

  - PCR重放策略为模型无关设计，可直接迁移到图文/音视频推荐系统、语音交互Agent的增量训练流程，降低增量更新的算力成本

  - 三原语单前向通道输出架构可借鉴到低延迟语音交互Agent（如智能导购、语音搜索助手）的快速决策模块，省去解码步骤降低响应延迟'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
JEV音频决策模型可单前向通道输出结果、延迟低，但用adapter增量新增技能无重放时会出现灾难性遗忘，丢失对音频声学特征的感知能力，传统通用数据重放算力利用率低。

### 方法关键点
1. 基于开源Muse Spark Open底座构建AF-JEV，通过Choice/Noul/Score三个原语支持选择、二分类、打分三类音频决策任务。
2. 设计韵律对比重放（PCR）策略，相同算力预算下用依赖韵律特征的压力样本替换部分通用重放数据，强化模型音频感知能力。

### 关键结果
同文本重音配对任务较匹配重放基线提升+5.2个点，其余技能无明显损失；扩展到53个任务，所有可比配置上持平或优于AudioJev、Qwen-Audio-Jev等基线；PCR策略在Qwen2-Audio上验证为模型无关，可通用。
