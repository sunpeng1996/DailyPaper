---
title: 'Human-Venus: A Vision-Language Model for Human-Centric Image and Video Understanding'
title_zh: Human-Venus：面向以人为中心的图像与视频理解的视觉语言模型
authors:
- Xiaoyang Yi
- Wei Zhang
- Qi Guo
- Xiang Zeng
- Tong Niu
- Yuge Huang
- Jian Liu
- Weiqiang Wang
affiliations:
- Ant Research
arxiv_id: '2612.32047'
url: https://arxiv.org/abs/2612.32047
pdf_url: https://arxiv.org/pdf/2612.32047
published: '2026-12-18'
collected: '2026-12-27'
category: Multimodal
direction: 多模态大模型 · 以人为中心的图像视频理解
tags:
- Multimodal-LLM
- Vision-Language-Model
- Human-Understanding
- LoRA
- Sparse-Expert-Routing
- Benchmark
one_liner: 提出身份感知人类理解框架，构建SOTA的以人为中心的多模态大模型Human-Venus
practical_value: '- 电商直播/短视频场景可复用身份感知理解框架，精准识别主播动作、观众表情意图，优化直播商品推荐、弹窗推送的时机与选品策略

  - 多任务SFT阶段的共享LoRA+多模态条件稀疏专家路由方案，可直接迁移至多模态垂域模型微调，降低训练成本同时提升跨任务泛化能力

  - 多源标注拼接为个体证据链的数据集构建方法，可复用至垂域多模态数据集建设，减少重复标注成本'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
现有多模态大模型可实现事件级的细粒度描述，但难以连贯拆解场景中每个参与者的动作、身份关联与潜在意图，无法满足以人为中心的细粒度理解需求。
### 方法
提出身份感知人类理解框架，以个体为分析单元，从5个关联维度同步刻画人的实时状态、动作轨迹、人际/环境交互、场景上下文与行为意图；拼接多源标注为个体证据链，构建62万+多粒度训练样本；多任务SFT阶段采用共享LoRA+多模态条件稀疏专家路由，实现5个维度的联合学习；推出包含18个子任务、5000个问题的Individua benchmark用于能力验证。
### 结果
在Individua及8个公开以人为中心基准中的7个上排名第一，优于14个开源模型及GPT-5.6-Sol、Gemini-3.7-Flash、Qwen3.8-Max等头部闭源模型，同时在3个通用视频基准上性能超过基座模型，跨任务泛化性优异
