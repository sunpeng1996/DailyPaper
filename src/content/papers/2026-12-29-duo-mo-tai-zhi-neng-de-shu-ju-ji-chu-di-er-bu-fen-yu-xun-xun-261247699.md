---
title: 'The Data Foundations of Multimodal Intelligence: Part 2 Constructing Speech,
  Audio-Visual, and Embodied Data for Pretraining and Mid-training'
title_zh: 多模态智能的数据基础（第二部分）：预训练/中训练语音、视听、具身数据构建
authors:
- Di Yin
- Junru Lu
- Xinyi Dai
- Lingfeng Qiao
- Yunjia Xi
- Qinglong Zhang
- Yun Liu
- Haoyu Cao
- Zhijun Chen
affiliations:
- Tencent
- Independent Researcher
arxiv_id: '2612.47699'
url: https://arxiv.org/abs/2612.47699
pdf_url: https://arxiv.org/pdf/2612.47699
published: '2026-12-29'
collected: '2027-01-02'
category: Multimodal
direction: 多模态大模型 · 训练数据集构建调研
tags:
- Multimodal LLM
- Dataset Construction
- Pretraining
- Mid-training
- Embodied AI
- Speech Data
one_liner: 系统性梳理对比287个语音、视听、具身多模态训练数据集资源，给出数据构建与评估优化指导
practical_value: '- 做电商多模态内容生成（商品语音介绍、短视频文案匹配）时，可直接参考文中梳理的287个公开数据集，筛选适配的多模态训练资源

  - 构建多模态推荐模型的训练/测试集时，可复用文中提出的数据集重叠校验方法，避免训练测试泄露导致的效果虚高

  - 开发具身电商导购Agent时，可参考文中的具身数据标注框架，优化空间动作、语音交互样本的标注质量'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
多模态训练数据普遍存在标注信息缺失（如语音无说话人标识、具身动作无坐标框架）、跨数据集重叠未被有效校验等问题，易导致模型训练效果评估失真、资源复用效率低。
### 方法关键点
针对语音、视听、具身三类多模态训练数据，从样本保留信息、模型预测目标、真值校验方式三个维度展开系统性对比，追踪不同数据集之间的录制内容、标注流转关系。
### 关键结果
汇总输出15张分类对比表，覆盖287个公开多模态资源条目；提出的数据集拆分规则、版权条款解读方法、训练数据暴露度对比框架，可直接指导多模态模型预训练/中训练的数据构建流程。
