---
title: 'Faster Is Not Always Greener: Energy of Token Pruning in Omni-Modal LLMs'
title_zh: 速度快≠能耗低：全模态大模型Token剪枝的能耗特性研究
authors:
- Kyeongyoon Lee
- Soohwan So
- Sungeun Hong
affiliations:
- Sungkyunkwan University
arxiv_id: '2612.42553'
url: https://arxiv.org/abs/2612.42553
pdf_url: https://arxiv.org/pdf/2612.42553
published: '2026-12-26'
collected: '2026-12-29'
category: LLM
direction: 全模态LLM · 推理能耗优化
tags:
- Token Pruning
- Omni-modal LLM
- Energy Efficiency
- Model Quantization
- Inference Optimization
one_liner: 实测全模态LLM剪枝与量化组合的能耗效率，验证最快推理配置不一定能耗最优
practical_value: '- 多模态LLM服务（商品视频问答、直播内容理解等）选型时新增「单位正确请求能耗」指标，不要仅以推理速度为核心优化目标，高并发场景下两阶段剪枝比单阶段剪枝省近40%能耗。

  - 若业务对准确率要求≥60%，不要盲目上4-bit量化，实测纯4-bit AWQ/NF4相比BF16不仅没有降低单请求能耗，还会损失准确率，仅适合内存紧张的边缘端场景。

  - 多并发服务可分目标选方案：要最高吞吐量选仅Decoder前剪枝，要最低单位请求能耗选两阶段剪枝，适配不同业务的成本/性能诉求。'
score: 8
source: arxiv-cs.MM
depth: full_pdf
---

### 动机
全模态LLM处理长视频、多模态输入时Token剪枝是主流提速手段，但过往优化仅关注速度、内存指标，忽略能耗与准确率的tradeoff：推理速度提升不一定对应能耗下降，剪枝导致的准确率损失还会拉高单位正确答案的实际能耗，亟需系统性实测不同剪枝+量化组合的真实能耗效率。

### 方法关键点
- 基于无训练的两阶段Token剪枝方案A-PACK：Stage1在Decoder前仅剪冗余视频Token，保留全部音频Token，目标保留35%音视频Token；Stage2在Decoder后14层内按最后一个Query Token的注意力得分，逐层剪15%低权重音视频Token，保留全部文本Token
- 两类核心评估指标：单请求场景用「单位正确答案能耗=总能耗/正确答案数」，多并发场景用「单位请求能耗=总能耗/完成请求数」
- 测试三种权重格式：BF16、4-bit AWQ、4-bit NF4，对比无剪枝、仅Stage1剪枝、两阶段全剪枝三类配置

### 关键实验结果
基于H100 GPU测试，数据集为Daily-Omni视频问答数据集（1196道多选问题）、vLLM并发测试用120个多模态请求：
1. 单请求场景下，同权重格式内两阶段剪枝相比无剪枝，单位正确答案能耗下降34.5%~37.7%；纯4-bit量化相比BF16，内存降40%但单请求能耗上升8%左右
2. 16并发场景下，仅Stage1剪枝吞吐量提升43%，两阶段剪枝相比无剪枝单位请求能耗下降39.3%
3. 视频字幕生成场景下，两阶段剪枝能耗下降43.9%~47.7%，但字幕与标注事件的语义相似度出现明显下降

### 核心结论
速度、内存、能耗三类优化目标的最优配置互不重叠，不能用推理速度代替能耗做选型，满足业务准确率要求的单位正确答案能耗才是剪枝/量化方案的合理评估指标。
