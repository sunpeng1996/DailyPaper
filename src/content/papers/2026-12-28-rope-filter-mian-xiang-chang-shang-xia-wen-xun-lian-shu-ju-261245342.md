---
title: 'RoPE-Filter: Identifying Long-Range Dependencies for Long-Context Data Selection'
title_zh: RoPE-Filter：面向长上下文训练数据筛选的长距离依赖识别方法
authors:
- Suyu Zhang
- Pengtao Ma
- Jinlin Yu
- Junhao Feng
- Yakun Hu
- Wanru Zhang
- Runlong Li
- Yi Liu
- Weichong Yin
- Dianhai Yu
affiliations:
- Baidu Inc. ERNIE Team
arxiv_id: '2612.45342'
url: https://arxiv.org/abs/2612.45342
pdf_url: https://arxiv.org/pdf/2612.45342
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: LLM长上下文训练 · 数据筛选
tags:
- RoPE
- Long-Context LLM
- Data Selection
- Continual Pretraining
- Attention Mechanism
one_liner: 基于RoPE频带特性设计无训练长上下文数据筛选方法，效果优于现有开源方案
practical_value: '- 业务侧做长上下文RAG/垂域LLM持续训练时，可直接复用RoPE-Filter筛选高长依赖的业务语料（如用户长行为序列、商品长详情、多轮客服对话），降低无效长序列训练成本，提升长上下文推理准确率

  - 针对基于RoPE的LLM推理优化，可借鉴FSG指标分析不同距离下的注意力频段贡献，针对性裁剪高频段KV cache，在不损失长依赖效果的前提下降低显存占用

  - 做长序列推荐/搜索的LLM增强方案时，可复用「定向干预核心通路→通过效果衰减度量化依赖强度」的思路，筛选高价值的长用户行为序列用于训练，减少冗余数据对模型的干扰'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM扩展上下文窗口的主流方案是长序列持续预训练，但仅拉长训练序列长度无法稳定提升长上下文能力，核心瓶颈是缺乏带强长距离依赖的高质量训练数据。现有长上下文数据筛选方法多依赖外部文本特征或注意力绝对值，未结合RoPE这一LLM长距离建模的核心机制，筛选准确率低且泛化性差。
### 方法关键点
- 定义Frequency-band Selection Gain（FSG）量化各RoPE频段对不同距离下注意力选择的贡献，发现长距离下注意力贡献集中在低频段，且有效低频段边界可通过RoPE配置与距离直接计算（相位半转规则），无需模型特定探测
- 提出RoPE-Filter无训练筛选方法：仅对长距离交互的RoPE低频段做距离相关衰减，计算衰减前后文档的相对Perplexity提升作为得分，得分越高说明文档长依赖越强
- 保留前m个token与D长度局部窗口的注意力不受干预，避免短依赖干扰长依赖评分
### 关键实验
在ArXiv、Book、CommonCrawl三个域的长文档语料上测试，对比LongAttn、LADM、LongFilter三个开源基线，RoPE-Filter筛选数据训练的模型在6个主流长上下文基准上平均总体得分33.72，较最优基线高0.78，同时完全保留短上下文能力；跨Qwen3-8B、Llama-3.1-8B两个打分模型均稳定生效。
### 核心结论
RoPE低频段是LLM长距离依赖建模的核心通路，通过定向干预该通路的效果衰减度可高效筛选高价值长上下文训练数据
