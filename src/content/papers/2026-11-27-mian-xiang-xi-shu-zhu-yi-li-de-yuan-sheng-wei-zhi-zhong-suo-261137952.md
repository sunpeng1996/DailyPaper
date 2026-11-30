---
title: Native Position Reindexing for Sparse Attention
title_zh: 面向稀疏注意力的原生位置重索引方法RiRoPE
authors:
- Lei Zhu
- Zexuan Qiu
- Zhiwei Li
- Zhongwei Wan
- Tong Che
- Huayang Li
- Tian Liang
- Hao Gu
- Zhijiang Guo
- Irwin King
affiliations:
- Tencent HY Team
- The Chinese University of Hong Kong
- Hong Kong University of Science and Technology (Guangzhou)
- Nvidia Inc.
- Hong Kong University of Science and Technology
arxiv_id: '2611.37952'
url: https://arxiv.org/abs/2611.37952
pdf_url: https://arxiv.org/pdf/2611.37952
published: '2026-11-27'
collected: '2026-11-30'
category: LLM
direction: LLM长上下文 · 稀疏注意力位置编码优化
tags:
- Sparse_Attention
- RoPE
- Long_Context
- Position_Encoding
- RiRoPE
one_liner: 训练阶段原生引入query级位置重索引，结合RoPE实现RiRoPE，大幅提升稀疏注意力长上下文外推能力
practical_value: '- 长上下文RAG、用户长会话建模、商品长文档理解等业务，若用到稀疏注意力+RoPE架构，可直接复用RiRoPE的位置重索引逻辑，无需额外做YaRN等位置缩放，即可实现几倍训练长度的上下文外推，节省长序列训练成本

  - 依赖StreamingLLM做无限长对话的智能客服、导购Agent场景，可尝试将位置重索引逻辑加入训练阶段而非仅推理时适配，实测256K上下文下可提升21.24
  RULER点的长上下文表现

  - 工程侧可复用RiRoPE的旋转复用+融合Kernel优化方案，在块稀疏MHA、MQA/GQA架构下，仅增加不到10%的推理开销即可获得长上下文能力提升，性价比高'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有稀疏注意力直接继承为稠密注意力设计的位置编码，选中的远距离token仍保留原始大位置距离，训练时覆盖不足导致长上下文表现差；StreamingLLM等仅推理时做位置重索引的方案存在训练-推理不一致，模型只能容忍而非利用重索引的位置信息，效果受限。

### 方法关键点
- 原生训练阶段引入位置重索引：每个query的选中token按原始顺序分配连续位置ID，忽略未选中token的间隔，将相对位置距离约束在注意力预算B以内，与序列长度无关
- 基于RoPE实现RiRoPE：针对块稀疏MHA设计结构感知旋转复用策略，将位置旋转拆分为块内固定旋转和块间查询侧增量旋转，无需为每个query单独生成旋转后的key，保留Tensor Core矩阵乘法加速，避免稀疏注意力效率损失；同时支持MQA/GQA架构下跨头的旋转复用
- 适配块稀疏注意力训练：结合LogGate机制训练稀疏块选择器，保证重索引逻辑与稀疏选择过程兼容，无额外参数

### 关键实验
基于OLMo-3-7B做持续预训练，对比RoPE+YaRN、NoPE、HoPE等基线：64K训练长度下，RiRoPE比稀疏RoPE+YaRN的RULER得分高6.14（74.10→80.24），HELMET得分高4.40（42.97→47.37）；无需额外训练/位置调优，外推到8倍训练长度512K时，RiRoPE保留90%的64K RULER得分（72.17），远高于RoPE+YaRN的15.21；256K下比仅推理时加位置重索引的方案高21.24 RULER点。

### 最值得记住的一句话
稀疏注意力不仅是计算约束，更可以通过与位置编码的协同设计，成为提升长上下文建模能力的核心抓手
