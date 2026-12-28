---
title: 'Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring
  Daily Experiences'
title_zh: 面向日常第一人称智能助手的重复日常经验记忆评测基准
authors:
- Juhyun Park
- Hyunjun Jang
- Seungwon Lim
- Sunghwan Kim
- Junhee Cho
- Dongwook Choi
- Minseok Kang
- Dongha Lee
- Jinyoung Yeo
affiliations:
- School of Electrical and Electronic Engineering, Yonsei University
- Department of Artificial Intelligence, Yonsei University
arxiv_id: '2612.32646'
url: https://arxiv.org/abs/2612.32646
pdf_url: https://arxiv.org/pdf/2612.32646
published: '2026-12-18'
collected: '2026-12-28'
category: Agent
direction: Agent 个人助手长时记忆评测
tags:
- Egocentric AI
- Memory Benchmark
- Multimodal LLM
- Long-term Memory
- AI Assistant
one_liner: 提出可配置多日第一人称视频生成框架EGOSANDBOX及EGODAYS基准，评测日常记忆系统性能
practical_value: '- 构建个人助手、电商购物记忆Agent时，不要将用户重复的周期性行为（如每周买牛奶）作为冗余压缩存储，需保留不同周期的行为细节，避免丢失异常行为信号（如某次改买特殊奶粉对应需求变化）

  - EGOSANDBOX的可控生成思路可迁移到长序列推荐系统评测：自定义用户profile、行为重复度、异常率，生成可控的长时序用户行为数据集，测试模型对常规偏好和突发需求的区分能力

  - 做长时序RAG时不要仅看召回率：实验显示即使保留了相关证据，模型也仅有42%-50%的概率正确利用，可给片段增加时间维度（周几/时段/周期）标签，提升相似场景下的证据定位精度'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前搭载MLLM的智能眼镜等第一人称AI助手需同时记住用户日常routine和单日异常行为，但现有记忆评测基准均采用固定录制的视频，无法控制routine重复度与异常出现概率，无法系统评估记忆系统在多轮相似日常场景下的性能。
### 方法关键点
- 提出EGOSANDBOX可配置框架：输入用户profile与目标天数，基于美国时间使用调查生成带高斯噪声和可控异常的每日日程，从公开第一人称视频库匹配满足时空一致性的片段，自动生成多日视频流与配套QA对
- 构建EGODAYS基准：覆盖5种职业用户各28天的第一人称视频，共498.8小时，1000道4分类QA，分为日内记忆、跨日记忆、routine识别、异常检测4类任务
- 采用流式评测范式：要求记忆系统逐帧接收1fps视频，在指定时间点仅使用已观测内容回答问题，排除未来信息干扰
### 关键结果
对比10种主流离线/在线记忆方法，离线最优的AKS方法整体准确率仅43.4%，远低于给出GT证据时的77.7%；异常检测类任务最优准确率仅31.7%，接近无视频输入的20.2%基线；即使记忆系统保留了对应证据片段，证据利用率也仅42%~50%。
### 核心结论
面向日常场景的记忆系统不能将相似重复行为作为冗余消除，需将相似天的经验作为需区分的独立样本，同时优化存储阶段的细节保留能力与检索阶段的证据定位能力。
