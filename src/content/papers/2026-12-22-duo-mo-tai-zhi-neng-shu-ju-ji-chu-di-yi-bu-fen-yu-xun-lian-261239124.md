---
title: 'The Data Foundations of Multimodal Intelligence: Part 1 Constructing Text
  and Visual Data for Pretraining and Mid-training'
title_zh: 多模态智能数据基础（第一部分）：预训练/中训练的图文数据构建
authors:
- Di Yin
- Junru Lu
- Xinyi Dai
- Lingfeng Qiao
- Yunjia Xi
- Qinglong Zhang
- Yun Liu
- Zhijun Chen
affiliations:
- Tencent
- Independent Researcher
arxiv_id: '2612.39124'
url: https://arxiv.org/abs/2612.39124
pdf_url: https://arxiv.org/pdf/2612.39124
published: '2026-12-22'
collected: '2026-12-31'
category: Multimodal
direction: 多模态大模型 · 训练数据构建
tags:
- Multimodal LLM
- Pretraining Data
- Mid-training
- Data Processing
- Vision-Language
one_liner: 系统梳理多模态大模型预训练、中训练阶段图文数据的构建流程、权衡取舍与验证标准
practical_value: '- 做多模态生成式推荐的预训练/中训练数据处理时，可复用文中梳理的网页、专业文档、图文交错内容的标准化清洗pipeline，减少重复踩坑

  - 构建电商多模态Agent的训练交互轨迹数据集时，可参考文中区分「源材料复用」和「方法复用」的思路，规避数据泄露、版权风险

  - 生成电商商品图文合成训练数据时，可参考文中的验证标准，判断合成数据是否提供独立增量信息，提升训练效率'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
相同来源的训练语料因处理逻辑不同会产生差异极大的监督信号，现有研究缺乏对多模态预训练、中训练（含继续预训练、退火训练）数据构建全流程的系统性梳理，仅靠语料统计无法判断数据质量对模型效果的实际影响。
### 方法关键点
分文本、视觉两大模态梳理数据构建逻辑：文本侧覆盖网页、专业文档、书籍、代码、合成语料等数据源，对比多语种对齐、长上下文、交互轨迹等场景的处理差异；视觉侧覆盖图文交错文档、视频的采集流程，以及字幕、空间标注、多图任务的衍生方法。每个类别区分源材料复用与方法复用，还原通用处理步骤，对比不同数据集的目标与验证流程。
### 关键结果
明确了仅靠语料统计无法识别的4类核心问题：合成文本是否提供独立证据、评估数据是否被泄露、素材是否可二次分发、模型的模态曝光程度
