---
title: 'B2B-Parts-Rec: A Novel Dataset to Study Business-to-Business Recommendation
  Problems'
title_zh: B2B-Parts-Rec：面向企业间推荐问题的新型公开数据集
authors:
- Francesca Stefano
- Francesco Zanichelli
- Dietmar Jannach
affiliations:
- University of Parma
- Universität Klagenfurt
arxiv_id: '2612.36801'
url: https://arxiv.org/abs/2612.36801
pdf_url: https://arxiv.org/pdf/2612.36801
published: '2026-12-21'
collected: '2026-12-27'
category: RecSys
direction: B2B工业采购推荐 · 公开数据集与基准
tags:
- B2B-Recommendation
- Sequential-Recommendation
- Dataset
- Re-ranking
- Industrial-E-commerce
one_liner: 发布首个公开大规模B2B工业采购交易数据集，配套评估框架与基线模型
practical_value: '- 做ToB工业品/耗材推荐业务时，优先引入机器兼容性、采购复购周期等B2B专属特征，可获得明确性能收益

  - 高复购B2B推荐场景可复用FASER两阶段混合重排架构：SASRec做序列召回，LightGBM融合特征重排，落地门槛低

  - B2B推荐离线评估可参考论文的复购感知评估协议，避免传统指标高估探索类推荐的实际效果'
score: 6
source: huggingface-daily
depth: abstract
---

### 动机
现有推荐系统研究几乎全部基于B2C场景公开基准数据集，B2B领域因企业交易数据私密性极强，长期无公开大规模基准数据集，相关算法研究与业务落地缺乏统一验证基础。
### 方法关键点
1. 发布首个公开大规模B2B工业采购数据集B2B-Parts-Rec，覆盖6年食品饮料制造行业企业采购行为，含24512笔订单、28.59万条订单行，经过严格匿名化处理
2. 配套开源B2B场景统计特征分析pipeline、复购感知的序列推荐评估框架与双评估协议
3. 提出两阶段混合重排基线FASER，将SASRec序列建模输出与LightGBM融合机器兼容性、采购近因等B2B专属特征做重排
### 关键结果
FASER对比通用序列推荐基线获得显著性能提升，验证了B2B专属特征对推荐效果的增益价值。
