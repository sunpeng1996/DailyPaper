---
title: Learning Transferable Interaction Capabilities in Omni-modal LLMs
title_zh: 全模态大模型可迁移交互能力学习框架OmniStream
authors:
- Xingrui Wang
- Nilesh Kulkarni
- Varun Nagaraja
- Alan Yuille
affiliations:
- Meta
- Johns Hopkins University
arxiv_id: '2612.31986'
url: https://arxiv.org/abs/2612.31986
pdf_url: https://arxiv.org/pdf/2612.31986
published: '2026-12-18'
collected: '2026-12-29'
category: Training
direction: 全模态LLM · 多轮语音交互微调
tags:
- Omni-LLM
- VSFT
- Multi-turn Interaction
- Synthetic Data
- Fine-tuning
one_liner: 提出OmniStream框架与VSFT微调策略，让全模态大模型适配多轮语音交互场景
practical_value: '- 可复用VSFT微调策略：SFT时优先采样预训练模型自身的正确回复作为监督信号，仅当采样失败时 fallback 到标注答案，避免微调导致原有多模态理解能力退化，适合电商直播/短视频导购Agent等垂直场景微调

  - 可复用6步多模态交互数据合成pipeline：尤其是口语化改写、场景匹配音色、语音混入原场景音频三个步骤，可快速生成大规模音视频交互训练数据，解决真实多轮交互标注稀缺的问题

  - 可复用时序交错输入架构：按时间顺序拼接音视频片段、历史对话回复作为输入，适配多轮交互的上下文依赖需求，适合搭建直播场景实时导购Agent，承接用户多轮口语化提问'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有全模态大模型（Omni-LLM）虽具备较强的多模态理解能力，但无法直接适配真实交互场景：相同问题从文本换成语音提问会带来最高15pp的准确率下降，且模型缺乏多轮对话的上下文依赖理解能力；同时真实多轮音视频交互标注数据极度稀缺，常规SFT微调还会导致模型原有能力退化。
### 方法关键点
- 数据层：6步合成pipeline生成OmniStream-Instruct数据集（94.6K轮、63.4K对话），覆盖多视角音视频、口语化提问改写、语音混入原场景音频、多轮依赖构造，配套OmniStream-Bench评估基准
- 架构层：采用时序交错输入格式，按时间顺序拼接音视频片段、历史对话回复，适配多轮交互的上下文关联需求
- 训练层：提出Verified Sampling Fine-Tuning（VSFT）策略，先从冻结的预训练模型采样回复，验证正确则作为训练目标，失败则加入参考事实引导重采样，仍失败才用标注答案，兼顾新能力学习与原有能力保留
### 关键结果
在Qwen3-Omni、Nemotron、Gemma三个backbone上验证，对比基准为原生预训练模型、常规参考答案SFT：Qwen3-Omni多轮交互准确率从20.1%提升至42.6%，外部基准QIVD涨10.7pp、EgoConv涨7.5pp、OmniMMI涨2.5pp，迁移效果显著优于常规SFT，同时保留原有音频对话能力。
> 最值得记住：垂直场景微调优先采用模型原生分布内的正确回复作为监督信号，比直接用外部标注答案更能兼顾新能力学习与原有能力保留，迁移效果更好
