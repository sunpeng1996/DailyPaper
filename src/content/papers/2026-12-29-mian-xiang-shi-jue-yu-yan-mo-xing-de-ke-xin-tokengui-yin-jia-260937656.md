---
title: 'Tracing the Evidence: Faithful Token Attribution Through Vision-Language Reasoning'
title_zh: 面向视觉语言模型的可信Token归因框架VTrace
authors:
- Bowen Yuan
- Danny Wang
- Ruihong Qiu
- Zijian Wang
- Zi Huang
affiliations:
- The University of Queensland
arxiv_id: '2609.37656'
url: https://arxiv.org/abs/2609.37656
pdf_url: https://arxiv.org/pdf/2609.37656
published: '2026-12-29'
collected: '2027-01-02'
category: Multimodal
direction: 多模态大模型 · 可信Token归因
tags:
- LVLM
- Token Attribution
- Multimodal Reasoning
- Faithfulness
- Model Interpretability
one_liner: 提出多模态Token归因框架VTrace，解决LVLM视觉证据低估、归因路径覆盖不全问题
practical_value: '- 多模态商品搜索/理解场景可复用VTrace的跨模态分数校准机制，平衡图文输入的贡献权重，避免商品视觉特征贡献被文本特征覆盖

  - 多模态Agent的推理链路可借鉴全路径归因思路，快速定位推理出错的输入源头，提升Agent执行结果的可解释性与可干预性

  - 生成式商品文案/卖点挖掘场景可通过VTrace定位生成内容对应的商品图像区域/输入prompt字段，大幅降低生成内容幻觉的排查成本'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有Token归因方法主要针对纯文本LLM设计，迁移到LVLM时存在两个核心缺陷：一是跨模态联合归因易低估视觉证据相对于文本的权重，导致输出依赖的图像区域无法被准确定位；二是仅追踪有限的中间推理路径，大量间接视觉贡献被遗漏，归因结果可信度低。
### 方法关键点
提出VTrace多模态归因框架：1）构建两两归因矩阵，量化每个输入Token的专属贡献；2）闭式聚合所有前向归因路径，同时覆盖直接和间接贡献；3）基于输出响应似然变化估计模态整体贡献，对图文归因分数做跨模态校准，实现所有输入Token的统一排序。
### 关键结果
在6个视觉推理基准上与7种现有基线方法对比，归因可信度表现全面优于所有基线。
