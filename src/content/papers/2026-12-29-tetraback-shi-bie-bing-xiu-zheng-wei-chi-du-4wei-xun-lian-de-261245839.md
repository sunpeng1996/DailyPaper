---
title: 'TetraBack: Identifying and Correcting Optimization Bias in Microscaled 4-bit
  Training'
title_zh: TetraBack：识别并修正微尺度4位训练中的优化偏差
authors:
- Yuxiang Chen
- Pengle Zhang
- Weiyu Huang
- Damai Dai
- Zhenda Xie
- Wei Zhang
- Jianfei Chen
- Yixuan Wei
affiliations:
- Tsinghua University
- DeepSeek-AI
arxiv_id: '2612.45839'
url: https://arxiv.org/abs/2612.45839
pdf_url: https://arxiv.org/pdf/2612.45839
published: '2026-12-29'
collected: '2026-12-30'
category: Training
direction: LLM低比特训练 · 4位量化优化
tags:
- Quantization
- W4A4
- QAT
- MoE
- STE
one_liner: 提出反向梯度修正方法TetraBack，无推理开销下大幅提升W4A4量化训练精度
practical_value: '- 做LLM4Rec/推荐侧大模型W4A4量化感知训练时，可直接复用TetraBack的反向梯度修正逻辑，无需修改前向推理逻辑，无额外部署开销即可降低量化精度损失

  - 若W4A4训练过程中出现RMSNorm权重、激活值异常增长问题，可优先排查是否为STE忽略共享量化尺度梯度导致，无需盲目调整正则或学习率

  - 业务中使用MoE结构大模型做推荐/多轮Agent的场景，TetraBack已在3B-94B MoE上验证有效，可直接集成到现有QAT流程，SFT后效果增益更明显'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
MXFP4/NVFP4等原生4位硬件加速方案成熟，W4A4量化可大幅降低LLM推理成本，但传统量化感知训练（QAT）采用矩阵级直通估计器（STE）做反向传播时存在优化偏差，导致Pre-FFN层RMSNorm权重、激活值持续异常增长，训练损失和下游精度远差于高比特版本。现有优化方案多修改前向量化逻辑，会增加推理开销，亟需不影响部署的优化方案。

### 方法关键点
- 定位问题根源：传统STE忽略激活量化分组的共享尺度梯度贡献，梯度偏差向上传播导致RMSNorm权重和激活值持续漂移
- 设计TetraBack修正逻辑：反向传播时补充共享尺度依赖的梯度项，前向完全保留原生MXFP4/NVFP4计算逻辑，无任何推理开销
- 采用线性surrogate近似量化尺度的导数，仅通过分组内绝对值最大的元素回传修正梯度，计算开销极低

### 关键结果数字
- 覆盖3B-94B多规格MoE模型，W4A4训练的损失gap最多降低41%，94B多模态MoE上W4A4+TetraBack的下游效果接近W8A8
- 94B MoE经过SFT后，IFEval、GSM8K等指标比原生W4A4提升2.4-3.14pp，跨Llama 3.2、Qwen3 MoE等主流架构均有效
- 对比前向量化补偿方案（如异常值通道保留高比特），TetraBack可从根源解决激活和RMSNorm漂移问题，无需额外前向计算

### 最值得记住的一句话
低比特量化的精度损失不仅来自前向表示误差，反向传播的优化偏差也是核心影响因素，修正梯度路径往往能以极低代价取得显著增益。
