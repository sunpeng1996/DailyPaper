---
title: 'TokenDSP: Training-Free Prompt Compression via Spectral Residual and Information-Theoretic
  Analysis of Token Embeddings'
title_zh: 《TokenDSP：基于词嵌入谱残差与信息论分析的免训练Prompt压缩》
authors:
- Muhammad Mohsin Khadim
- Salman Liaquat
- Abeer Nasir Chaudhry
affiliations:
- National University of Sciences and Technology (NUST)
- American University of Sharjah
arxiv_id: '2612.49230'
url: https://arxiv.org/abs/2612.49230
pdf_url: https://arxiv.org/pdf/2612.49230
published: '2026-12-30'
collected: '2027-01-01'
category: LLM
direction: LLM优化 · 免训练Prompt压缩
tags:
- Prompt Compression
- Training-free
- Spectral Residual
- STFT
- LLM Inference Optimization
one_liner: 提出免训练Prompt压缩方法，精度媲美SOTA监督方案，速度快15倍、模型体积仅87MB
practical_value: '- RAG/Agent系统的Prompt压缩环节可直接复用TokenDSP方案，相比LLMLingua-2省掉2GB内存占用，短Prompt压缩速度提15倍，适合CPU/边缘部署场景

  - 可迁移谱残差+规则保护的框架到电商检索Query压缩、用户长行为序列压缩场景，叠加业务自定义保护规则（比如商品ID、价格、优惠信息强制保留）

  -  latency敏感的生成式推荐场景优先选LPC变种的TokenDSP，比STFT再快1.6倍，精度损失小于0.8个百分点，平衡效率和效果'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有监督式Prompt压缩方法（如LLMLingua-2）依赖2.1GB大模型，单调用延迟达数百毫秒，内存占用高，无法适配CPU/边缘部署、高吞吐LLM服务场景，亟需轻量免训练的压缩方案。

### 方法关键点
- 把小冻结编码器（all-MiniLM-L6-v2，仅87MB）输出的词嵌入序列视为多通道离散时间信号，用FFT/STFT/LPC/高斯过程条件方差四种免训练方式计算每个词的重要性得分
- 叠加轻量规则层，强制保留数字、否定词、专有名词、数学上下文等关键语义单元，对句首词、稀有词、数字相邻词做得分加权
- 按得分排序选TopK词，保留原顺序输出压缩后的Prompt

### 关键实验
在SQuAD、GSM8K、HotpotQA三个QA数据集各500样本上，以LLMLingua-2为基线，匹配保留率对比：60%保留率下，TokenDSP精度与基线无统计显著差异（SQuAD 93.2% vs 93.6%、GSM8K 82.8% vs 83.6%、HotpotQA 64.0% vs 65.2%），短Prompt压缩速度快15倍；40%保留率下，GSM8K精度比基线高9.6个百分点，其余任务精度差距在4个百分点以内。

**最值得记住的一句话**：免训练的闭域信号变换加少量业务规则，完全可以在特定场景下达到监督方法的精度，同时获得数量级的成本优势。
