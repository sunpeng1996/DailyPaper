---
title: 'CompanySim: Beyond Industry Taxonomies with Open Embeddings for Comparable-Company
  Retrieval'
title_zh: CompanySim：突破行业分类限制的开放嵌入可比公司检索模型
authors:
- Sebastian Erhardt
arxiv_id: '2612.46667'
url: https://arxiv.org/abs/2612.46667
pdf_url: https://arxiv.org/pdf/2612.46667
published: '2026-12-29'
collected: '2026-12-30'
category: RecSys
direction: 行业主体匹配 · 嵌入模型优化
tags:
- Embedding
- Retrieval
- Cross-domain Matching
- Multilingual
- Open Model
one_liner: 提出开源8B嵌入模型CompanySim，解决传统行业分类漏判跨行业可比公司的问题
practical_value: '- 做垂类（如电商同款商品、广告主竞品匹配）嵌入模型时，避免仅用分类标签微调陷入「分类陷阱」，需同时加入业务真实关联信号（如用户同购、竞品标注）联合训练，防止跨分类的真实匹配召回下降

  - 多语言跨域匹配场景可复用多信号联合训练范式，同时平衡分类准确率、跨域匹配效果、跨语言迁移能力三类指标

  - 冷启动主体（如新上架商品、新入驻商家）的匹配任务，可借鉴仅用公开文本+历史关联信号训练的范式，不依赖内部专属数据也能获得不错的泛化效果'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
传统静态行业分类（如SIC）漏判大量真实可比公司：美国SEC filings中66.5%的薪酬对标公司、56.4%的并购公允性对标公司均跨4位SIC分类边界，仅用分类标签做匹配召回效果极差。
### 方法关键点
- 开源8B参数嵌入模型CompanySim，仅用公开数据（薪酬对标关系、英/德双语公司长短描述、行业分类标签）训练
- 发现「Taxonomy Trap」现象：仅用行业分类标签微调会提升分类准确率，但跨行业对标检索、跨语言迁移、市场对齐效果甚至低于基础模型，采用多信号联合训练规避该trade-off
### 关键结果数字
- 美国留存企业测试集上，薪酬对标NDCG@10从21.9%提升至35.5%
- 效果优于Hoberg-Phillips ETNIC-3、OpenAI text-embedding-3-large，在并购对标、收益联动、机构共同持仓等指标上均领先
- 泛化性适配2020年后上市的美国IPO企业、德语私募股权portfolio公司的对标检索任务
