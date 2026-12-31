---
title: 'Reasoning-Privileged Answer-First Tuning: Zero-Decode Language Models for
  Efficient Decision Tasks'
title_zh: 面向高效决策任务的推理特权先答微调与零解码语言模型
authors:
- Longchao Da
- Yuying Wang
- Peiyang Hong
- Abhishek Tiwari
- Mengnan Zhao
- Juan Carlos Angeles Ceron
- Nandhini Kohareswaran
- Ritwik Saxena
affiliations:
- Microsoft
arxiv_id: '2612.48121'
url: https://arxiv.org/abs/2612.48121
pdf_url: https://arxiv.org/pdf/2612.48121
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM高效推理 · 决策任务优化
tags:
- SLM
- Knowledge Distillation
- Inference Optimization
- Autoregressive Decoding
- Zero Decode
- Decision Task
one_liner: 通过先答后理输出重构+推理特权蒸馏，实现零解码高吞吐决策，质量接近常规推理模型
practical_value: '- 电商商品匹配、Query意图识别、广告相关性排序等固定输出类别的高吞吐决策场景，可直接套用RPAF+PSI框架，将输出顺序改为先答后理，保留推理质量的同时完全砍掉自回归解码开销，小流量（batch=1）场景吞吐量最高提升50倍，p95延迟控制在30ms以内

  - 可复用正确性门控蒸馏trick：仅蒸馏教师模型经推理后的类别分布，无需蒸馏完整推理文本，既降低训练复杂度，又过滤错误推理的噪声，效果优于全序列蒸馏

  - Agent决策模块可复用PSI思路：将固定决策选项映射为单Semantic ID，单前向传播读对应logits直接输出结果，无需解码；同时保留后置推理生成能力，用于结果解释和badcase排查'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
SLM大量落地匹配、相关性排序、意图识别等高吞吐决策场景时，常规先推理后输出答案的范式需要先生成完整推理序列，自回归解码开销随推理长度线性增长，无法满足线上延迟和吞吐量要求；直接将输出改为先答后理的 naive SFT 会损失决策质量，因为前置推理能提供关键的决策监督信号，需要在保留推理质量的前提下消除解码开销。
### 方法关键点
- 输出结构重构：将常规「推理→答案」的输出顺序改为「答案→推理」，让决策结果出现在输出序列第一个位置，为零解码创造前提
- RPAF微调框架：用冻结的推理优先教师模型（训练时可访问gold推理上下文）输出的类别分布做监督，通过正确性门控（仅当教师预测与ground truth一致时才蒸馏），将推理感知的决策信号传递给先答后理的学生模型，学生推理时无需生成前置推理
- PSI推理方法：仅执行一次预填充前向传播，直接读取答案位置对应任务类别的logits，做限制域softmax输出决策结果，完全砍掉自回归解码步骤；需要解释时可继续生成后置推理
### 关键结果
在8个实体匹配数据集上验证：RPAF PSI模式相比常规自回归解码的RPAF，F1仅下降0.047个百分点，batch=1时吞吐量提升50.38倍，中位数延迟从1307.52ms降至27.5ms；batch=32时吞吐量提升16.83倍，质量超过所有本地部署基线模型，仅比GPT-5.6低0.54个百分点F1。
最值得记住的一句话：推理不需要出现在推理的关键路径上，仅作为训练时的特权信息就能传递决策增益，同时通过输出结构重构可完全消除解码开销。
