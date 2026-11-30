---
title: Large Language Model Failures from Hallucination to Homogenization Are Different
  Facets of Miscalibration
title_zh: 大模型幻觉、同质化等失败本质是不同维度的校准偏差
authors:
- Tiancheng Hu
- Caiqi Zhang
- Dirk Hovy
- Nigel Collier
affiliations:
- University of Cambridge
- Bocconi University
arxiv_id: '2611.35167'
url: https://arxiv.org/abs/2611.35167
pdf_url: https://arxiv.org/pdf/2611.35167
published: '2026-11-25'
collected: '2026-11-30'
category: LLM
direction: 大语言模型校准 · 失败模式统一框架
tags:
- Calibration
- Hallucination
- LLM Reliability
- Agent Safety
- Alignment
one_liner: 将大模型幻觉、同质化、过拒答等分散失败统一归为四类校准偏差，提出校准需成为核心优化评估目标
practical_value: '- 电商Agent工具调用决策可基于四类校准偏差设计校验逻辑：用语义校准校验商品信息幻觉，用元认知校准判断是否需要调用RAG/人工审核，降低无效工具调用开销

  - 生成式推荐场景下，可在SFT/RLHF阶段加入calibration-aware优化目标，避免对齐后输出多样性坍缩，解决商品推荐千人一面问题

  - 大模型落地高风险电商场景（如医疗/金融类商品咨询）时，可将校准指标（ECE、Brier分数、输出多样性）与准确率并列作为上线评估指标，降低过自信错误导致的客诉'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前大模型的各类典型失败（幻觉、输出同质化、过拒答、过度推理）长期被分散研究，缺乏统一归因框架，传统分类场景下的校准指标（如ECE）无法覆盖生成式大模型、Agent场景的复杂失败模式。而大模型在高 stakes 场景落地时，可靠性优先级甚至高于能力，校准是可靠性的核心支撑，亟需统一的校准偏差分析框架指导评估、训练与落地。

### 方法关键点
- 构建四类大模型校准偏差统一框架：①概率校准偏差：输出分布不匹配指定分布（如生成随机数偏好数字7）；②语义校准偏差：置信度与事实正确性不匹配（如幻觉伴随高自信）；③分布校准偏差：有效输出范围坍缩为刻板模式（如推荐同质化、刻板印象）；④元认知校准偏差：自我能力评估与实际能力不匹配（如Agent不必要工具调用、过拒答、过度推理）
- 明确每类偏差的校准对象与匹配目标，统一诊断逻辑为对比模型实际输出分布与应匹配的目标分布
- 提出全链路优化路径：评估阶段将校准指标与准确率并列报告，训练阶段优化对齐-校准帕累托边界，部署阶段基于置信度设计分层交互逻辑

### 关键结果
- 对齐流程（SFT/RLHF）会持续降低模型输出多样性，SOTA大模型在NoveltyBench上的新奇输出占比远低于人类创作者
- 医疗场景下大模型23.4%的推理输出存在幻觉，且所有错误输出均伴随高置信度
- Agent场景下选择低过度推理的解决方案可提升30%任务成功率，降低43%计算开销
- 模型规模提升不会自然改善校准：0.5B到70B参数模型的校准误差无显著下降

**最值得记住的一句话**：我们不需要从零发明校准，只需要停止在对齐过程中毁掉它。
