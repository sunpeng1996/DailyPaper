---
title: 'SARAF: Review-guided Sequence Augmentation with Reasoning and AI Feedback'
title_zh: SARAF：结合推理与AI反馈的评论引导用户序列扩增框架
authors:
- Zixuan Li
- Yunshan Ma
- Lizi Liao
- Tat-Seng Chua
affiliations:
- National University of Singapore
- Singapore Management University
arxiv_id: '2612.40880'
url: https://arxiv.org/abs/2612.40880
pdf_url: https://arxiv.org/pdf/2612.40880
published: '2026-12-24'
collected: '2026-12-26'
category: RecSys
direction: 序列推荐 · 短序列数据扩增
tags:
- Sequential Recommendation
- Data Augmentation
- LLM
- DPO
- LoRA
one_liner: 基于LLM构建带推理和下游任务反馈的短行为序列扩增方案，显著提升序列推荐效果
practical_value: '- 短序列冷启场景可直接复用三阶段扩增思路：先用长序列做SFT学习反向扩增逻辑，再加推理指令调优提升生成一致性，最后用现有线上推荐模型当AI标注者做DPO对齐下游任务，无需额外人工标注

  - 可复用从评论提取用户/物品属性的prompt设计，将非结构化评论转化为结构化偏好信号，除序列扩增外，也可复用在用户画像构建、冷启召回等其他业务场景

  - 工程实现上采用LoRA微调LLM+模糊匹配映射生成内容到item ID的方案，可在控制计算成本的前提下将生成式能力集成到现有推荐pipeline，无需重构原有排序/召回模块

  - 短序列场景下扩增长度并非越长越好，可根据业务数据集特点调优扩增item数量，平衡信号增益和噪声引入风险'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
电商序列推荐高度依赖用户行为序列，但真实场景中超50%用户的交互序列长度不足5次，短序列信号稀疏导致推荐效果显著下降。现有反向扩增方案仅追求生成内容的合理性，未与下游推荐任务效果对齐，生成的伪交互易引入噪声反而损伤推荐效果，且生成过程黑盒不可解释。

### 方法关键点
- 三阶段LLM扩增框架：1）SFT阶段：将长序列截断构造伪训练样本，用LoRA微调基座LLM学习反向生成历史伪交互的能力，输入融合从用户评论中提取的结构化用户偏好、物品属性特征；2）推理感知指令调优：训练LLM生成伪交互前先输出中间推理过程（解释偏好匹配逻辑），提升生成一致性与可解释性；3）AI反馈对齐：用已训练的序列推荐模型作为AI标注者，对同一输入的多个扩增候选构造偏好对（使目标item排名更高的为优胜样本），用DPO优化扩增模型，实现与下游推荐任务的显式对齐。
- 生成的自然语言物品描述通过模糊匹配映射到现有item ID，可直接接入现有推荐pipeline，无需改造原有召回、排序模块。

### 关键结果
在Amazon Beauty、Amazon Toys、Yelp三个公开数据集验证，对比ASReP、BARec、DiffuASR等主流扩增基线，以SASRec为骨干模型时，SARAF在三个数据集的NDCG@10分别相对提升3.4%、2.9%、3.3%，长度≤5的短序列场景下提升幅度超7%，且对长序列无负向影响。

> 值得记住的一句话：序列扩增的核心目标不是生成合理的交互，而是生成能真正提升下游推荐效果的交互，用下游任务模型做AI反馈对齐是性价比极高的优化路径。
