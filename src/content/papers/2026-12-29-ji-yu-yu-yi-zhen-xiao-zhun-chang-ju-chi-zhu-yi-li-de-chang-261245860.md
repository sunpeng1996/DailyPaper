---
title: Calibrating Long-Range Attention with Semantic Needles for Long-Context Pretraining
  Data Selection
title_zh: 基于语义针校准长距离注意力的长上下文预训练数据选择方法
authors:
- Junhao Feng
- Pengtao Ma
- Suyu Zhang
- Jinlin Yu
- Yakun Hu
- Wanru Zhang
- Runlong Li
- Yi Liu
- Weichong Yin
- Dianhai Yu
affiliations:
- Baidu Inc. ERNIE Team
arxiv_id: '2612.45860'
url: https://arxiv.org/abs/2612.45860
pdf_url: https://arxiv.org/pdf/2612.45860
published: '2026-12-29'
collected: '2026-12-30'
category: Training
direction: 长上下文LLM · 预训练数据选择
tags:
- Long-Context-LLM
- Data-Selection
- Attention-Head
- Pre-Training
- Semantic-Needle
one_liner: 用小语料校准的长距离依赖注意力头，单轮前向实现高效高质量长上下文数据选择
practical_value: '- 做长上下文RAG/Agent推理优化时，可借鉴语义针校准思路，筛选出模型中仅负责长距离依赖的注意力头，推理时仅保留这些头的KV
  cache，可大幅降低显存占用且不损失长上下文召回、推理准确率

  - 做长文本排序（如电商长详情页、长用户评价、多轮对话历史的召回排序）时，可复用SNAS的双信号打分逻辑：远上下文注意力分配+注意力加权检索内容价值，比纯注意力权重打分的排序效果更准

  - 做业务领域大模型二次预训练时，若需筛选长上下文训练数据，可直接复用SNAS流程：仅需一次小语料头校准，后续全语料单轮前向打分即可，相比最优基线省44% GPU成本，3B
  token以上即可覆盖校准成本'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
长上下文LLM的能力核心来自预训练数据中的有效长距离语义依赖，而非单纯的文本长度；现有长上下文数据选择方案分为两类：预测对比类精度高但需多轮前向，语料级打分成本极高；注意力类效率高但全头聚合引入大量噪声，且仅统计注意力权重不关注实际检索内容，精度不足。
### 方法关键点
- 定义自然语义针：在小批量校准语料上通过长短上下文预测对比，筛选出预测收益显著来自远距离上下文的目标token，自动定位对应的远距离证据区间，无需合成探针或人工标注
- 校准模型专属长距离依赖头：统计各注意力头在证据区间的注意力富集度，筛选跨32K/64K/128K长度均稳定有效的头，仅保留全量头的3%不到
- 单轮前向高效打分：仅用校准后的头对稀疏采样的查询位置计算双信号：远上下文注意力分配、注意力加权的检索内容价值，秩融合得到文档长距离质量分
### 关键实验
在Common Crawl、arXiv、Books三个域，用Llama-3.1-8B、Qwen3-8B作为打分模型，对比LongFilter、LongAttn等主流基线，6组实验设置下效果均持平或超过最优基线；打分吞吐量是LongFilter的1.8倍，GPU小时数减少44%，一次性校准成本仅49 GPU小时，3B token以上规模即可覆盖校准成本。
### 最值得记住的一句话
长上下文数据的核心价值是自然存在的语义长距离依赖，而非长度本身，仅用不到3%的专用注意力头即可实现高效精准的长文档筛选
