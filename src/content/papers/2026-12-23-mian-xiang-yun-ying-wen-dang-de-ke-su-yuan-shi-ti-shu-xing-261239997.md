---
title: Grounded Entity-Attribute-Value Extraction from Operational Documents
title_zh: 面向运营文档的可溯源实体-属性-值（EAV）抽取
authors:
- Yasmin Salehi
- Neda Kordjazi
- Mariam Dundua
- Vishaal Kapoor
- Evren Yortucboylu
- Sarthak Ahuja
- Rebecca Steinert
affiliations:
- McGill University
- Amazon
arxiv_id: '2612.39997'
url: https://arxiv.org/abs/2612.39997
pdf_url: https://arxiv.org/pdf/2612.39997
published: '2026-12-23'
collected: '2026-12-27'
category: Other
direction: 运营文档信息抽取 · EAV结构化提取
tags:
- EAV Extraction
- Span Highlighter
- Encoder Pipeline
- Document IE
- Claim Extraction
one_liner: 提出含span高亮、分组、非声明过滤的编码器EAV抽取流水线，性能优于零样本LLM基线
practical_value: '- 电商商品详情页、运营规则、商家公告等文档的属性结构化抽取可直接复用该pipeline：先做span高亮，再做EAV字段分组，最后加非声明段落过滤模块，可在召回损失可控前提下大幅提升抽取精度

  - 标注资源有限时，可先跑零样本LLM基线快速落地，再用少量标注数据微调Encoder模块迭代性能，性价比优于直接全量训练大模型

  - 构建电商商品/商家知识库时，可保留抽取结果的原文偏移量，支持抽取结果溯源校验，降低下游应用的错误率'
score: 6
source: arxiv-cs.IR
depth: abstract
---

### 动机
运营文档包含大量可复用的实体-属性-值（EAV）结构化信息，但现有抽取方案需同时解决关键片段定位、EAV字段关联、非声明段落误抽取三大痛点，零样本LLM基线的抽取精度无法满足业务要求。
### 方法关键点
搭建编码器驱动的端到端抽取pipeline：1）微调span高亮模块定位实体、属性、值的文本片段；2）提供4种EAV字段分组策略匹配不同业务场景；3）可选非声明段落分类器过滤无有效信息的段落；所有抽取结果保留原文偏移量，支持全链路溯源。
### 关键结果
在标注的云服务技术文档测试集上，最优配置precision达$71.02 \pm 3.93$%，recall达$58.68 \pm 1.83$%，exact-EAV F1达$64.19 \pm 1.46$%，较零样本LLM基线（57.14 F1）提升7个百分点；加入非声明段落过滤可平均提升precision，仅产生可接受的recall损失。
