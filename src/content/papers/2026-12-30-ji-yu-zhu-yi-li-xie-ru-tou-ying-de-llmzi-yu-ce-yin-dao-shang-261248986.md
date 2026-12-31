---
title: Letting LLMs' Own Predictions Guide Context Compression through Attention Write
  Projections
title_zh: 基于注意力写入投影的LLM自预测引导上下文压缩方法
authors:
- Yong Zhang
- Zhuochun Li
- Kainan Liu
- Zhigen Li
- Ning Cheng
- Yun Zhu
- Yanmeng Wang
- Shaojun Wang
- Jing Xiao
affiliations:
- Ping An Technology (Shenzhen) Co., Ltd.
- University of Pittsburgh
arxiv_id: '2612.48986'
url: https://arxiv.org/abs/2612.48986
pdf_url: https://arxiv.org/pdf/2612.48986
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM推理优化 · 上下文压缩
tags:
- Context Compression
- Attention Mechanism
- LLM Inference
- Training-Free
- Prompt Optimization
one_liner: 提出训练无关的WriteAlign上下文压缩方法，通过注意力写入与预测方向对齐筛选内容，兼顾精度与推理效率
practical_value: '- 电商RAG类Agent（如智能客服、商品咨询助手）、用LLM做用户长行为序列建模的场景，可直接复用WriteAlign做上下文压缩，无需额外训练，16K以上长输入可降低21.6%的TTFT，多文档场景精度甚至高于全上下文

  - 上下文筛选逻辑可借鉴「注意力写入+预测方向对齐」的思路，替代传统语义相似度匹配，更精准识别和当前任务强相关的内容片段，尤其适合证据分散的多检索结果场景

  - 工程实现可复用其仅保留最后预测位置注意力权重的优化，将注意力存储开销从O(n²)降至O(n)，大幅降低长上下文处理的GPU显存占用'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
LLM处理长上下文（如RAG多文档召回结果、长用户行为序列）时计算成本高，冗余内容还会干扰预测；现有压缩方法要么依赖额外训练，要么仅用注意力权重无法准确判断内容与任务的相关性，难以同时满足无训练、高精度、低延迟的要求。

### 方法关键点
- 定义句子级注意力写入向量：融合注意力权重、value向量、输出投影，捕捉句子对残差流的实际贡献，替代单一注意力权重信号
- 推导预测方向闭式解：基于LLM单轮prefill后输出的最高概率首token，计算其log概率对LM head输入的梯度，无需反向传播即可获取
- 对齐打分规则：将每个句子的多头注意力写入向量投影到预测方向，取绝对值后跨层跨头求和，避免正负投影抵消
- 预算感知筛选：按得分贪心选择句子，保留原顺序输出，全流程仅需一次prefill，无额外训练、解码需求

### 关键结果
在LongBench 12个中英文任务（单/多文档QA、摘要）上对比Sentinel、LLMLingua系列、CPC等6个基线：
1. 1500token预算下，WriteAlign-4B在2个测试reader上取得LongBench最高得分，搭配Qwen2.5-7B-Instruct时得分37.23，优于全上下文的36.61
2. 4K-32K输入的平均端到端TTFT降低15%，16K-32K长输入场景TTFT降低21.6%
3. 500token紧预算下，WriteAlign-4B比8B参数的有监督方法Sentinel-8B得分高3.0个点，多文档QA场景最高比全上下文提升7.13分

### 核心结论
无需训练的上下文压缩可通过挖掘LLM自身内部计算信号，达到甚至超过有监督压缩方法的效果，尤其适合长输入、证据分散的场景
