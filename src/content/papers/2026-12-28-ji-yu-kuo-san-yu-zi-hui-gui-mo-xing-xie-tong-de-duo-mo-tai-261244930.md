---
title: 'When Images Speak with Titles: Cooperative Diffusion and Autoregressive Models
  for Multimodal Advertisement Generation'
title_zh: 基于扩散与自回归模型协同的多模态电商广告生成方法
authors:
- Wenhong Huang
- Shen Zhang
- Jiahao Fan
- Weizhen Wang
- Ke Cao
- Haohan Wang
- Yexing Xu
- Wei Feng
- Yuxin Qin
- Ao Ma
affiliations:
- Sun Yat-sen University
- JD.COM
- Guangdong Provincial Key Laboratory of Information Security Technology
arxiv_id: '2612.44930'
url: https://arxiv.org/abs/2612.44930
pdf_url: https://arxiv.org/pdf/2612.44930
published: '2026-12-28'
collected: '2026-12-29'
category: GenRec
direction: 生成式推荐 · 多模态广告生成
tags:
- Multimodal Generation
- Diffusion Model
- Autoregressive Model
- CTR Optimization
- RLHF
- E-commerce Advertising
one_liner: 提出CoDiA协同框架，联合生成高CTR广告图文对，解决图文协同差与单模态奖励偏置问题
practical_value: '- 多模态生成可采用「先语义规划后渲染」两段式架构，复用SEC机制在语义空间先做图文对齐，低于预设阈值直接重生成语义内容，避免渲染后修正的高昂算力成本，重试次数可根据业务算力预算调整（原文设为5次）

  - 多模态生成的RLHF优化不要用单模态平均CTR作为奖励，参考MGRPO将完整图文对作为最小奖励单元，奖励模型做相对CTR排名比回归绝对CTR更鲁棒，京东实测线上CTR比分开优化图文的方案高4.6%

  - 工程落地时，AR规划器、扩散模型、CTR奖励模型均可采用LoRA微调，无需全量参数训练，单张NVIDIA B200即可完成全流程训练，中小团队可低成本复用

  - 多模态广告数据集构建可参考MAd设计，同一产品收集多组图文对配套真实曝光点击数据，同时支持SFT与偏好优化任务'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有多模态广告生成普遍采用图文分开生成再拼接的解耦范式，存在两大痛点：一是图文协同性差，易出现语义冲突、信息冗余、上下文 mismatch 问题，误导用户；二是优化时采用单模态平均CTR作为奖励，49%的真实图文对CTR与单模态平均CTR偏差超过20%，导致奖励偏置，严重限制广告效果。

### 方法关键点
- 两段式CoDiA架构：上层为基于VLM的自回归语义规划器，输入产品图、描述、卖点，联合生成广告标题与视觉先验（背景提示、图内文字）；下层为扩散视觉渲染器，将规划器输出的语义特征投影为扩散模型条件，生成高保真广告图，保留产品原貌与图内文字准确性。
- Self-Evaluation Coordination（SEC）机制：渲染前复用规划器对图文语义对打分，低于接受阈值则重生成，最多重试5次，从源头避免渲染后修正的高成本。
- Multimodal Group Relative Policy Optimization（MGRPO）：先训练基于VLM的图文对CTR奖励模型，预测同一产品下多组图文对的CTR相对排名，再用组相对优势同时更新规划器与渲染器，彻底解决单模态奖励偏置问题。
- 开源MAd数据集：覆盖9万+商品、327万+广告图文对、3.51亿+真实用户交互，支持多模态广告生成与偏好优化任务。

### 关键结果
离线指标：FID低至31.84优于所有基线，图文协同BPR达0.412，是最强解耦基线的2.25倍，CTR奖励模型nDCG@4达0.796；线上京东真实流量测试，CTR达1.441%，比CTOP+AutoPP解耦方案高4.6%，比GPT-5.2+Gemini 3 Pro Image方案高26.8%。

**最值得记住的一句话**：多模态生成对齐业务效果的核心是在语义层先完成跨模态对齐，优化时以完整多模态对作为最小奖励单元，而非分开优化单模态。
