---
title: 'The Scalpel Edit: Targeted Weight Editing for LLM Rankers in Tencent Yuanbao
  Search'
title_zh: Scalpel Edit：腾讯元宝搜索LLM排序器的定向权重编辑方法
authors:
- Ganglin Bao
- Dezhi Ye
- Jiahao Cao
- Aiting Liu
- Chao Deng
- Jie Liu
- Haijin Liang
- Haibo Shi
- Jin Ma
affiliations:
- Tencent Yuanbao Team
arxiv_id: '2612.40698'
url: https://arxiv.org/abs/2612.40698
pdf_url: https://arxiv.org/pdf/2612.40698
published: '2026-12-24'
collected: '2026-12-26'
category: RecSys
direction: LLM4Rec 排序器定向权重编辑优化
tags:
- LLM Ranker
- Weight Editing
- Search Ranking
- Vertical Adaptation
- Efficient Fine-tuning
one_liner: 定向修改LLM排序器极小部分权重，实现垂直域适配且几乎不损失通用搜索性能，大幅降低训练成本
practical_value: '- 垂类场景适配可优先用极小参数修改方案：优先仅调整排序头+最后一层Transformer的少量参数，无需修改推理链路，电商大促、垂类个性化需求等短期迭代场景可直接复用，算力成本比全量微调低80%以上

  - 优化目标可直接复用：将垂类pairwise排序增益、通用域相对排序保留、权重更新幅度限制三项做加权正则化拟合，严格控制通用流量的效果负向，完全适配多场景共享排序器的工业架构

  - 上线前可新增replay校验机制：要求更新后模型在通用域的PNR保留率不低于99.5%，过滤不符合要求的候选版本，大幅降低线上负向风险，适合搜索、推荐等高流量业务迭代

  - 权重求解用闭式解替代梯度下降：不需要多轮迭代训练，适合高频小步的业务需求，比如电商新品排序规则调整、热点事件下的搜索排序快速适配'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
工业级搜索/推荐系统普遍采用共享排序器覆盖通用+垂类场景，全量微调适配垂类容易导致通用域效果大幅下滑，维护多套垂类排序器又会带来额外的路由、运维、资源成本，亟需低成本、低侵入的垂类适配方案。
### 方法关键点
- 仅修改极小范围参数：优先调整scoring head，可扩展到最后一层Transformer的少数FFN单元、attention value投影矩阵，1.32B模型总修改参数占比仅0.158%，推理链路完全不变，无额外耗时
- 优化目标为三部分正则化最小二乘：拟合垂类query的pairwise排序margin要求，加通用域reference query的相对排序差约束，同时限制权重更新幅度，三者加权平衡
- 前置校验机制：新增多组replay panel，要求更新后模型的通用域PNR保留率不低于99.5%，不符合要求的候选直接淘汰
### 关键实验结果
在腾讯元宝搜索两个垂类场景验证，对比base模型、全量微调、掩码微调三类baseline：
1. 垂类1：垂类随机query PNR提升4.90%，通用随机query PNR仅下降0.36%，GPU训练耗时比历史全量微调低87.5%
2. 垂类2：仅修改scoring head，垂类核心集合PNR提升1.62%，通用随机query PNR反而上升0.19%，线上A/B测专家GSB评分提升14.4%，bad case率下降18.2%
### 核心结论
共享排序器的垂类适配不需要全量微调，定向修改极小范围参数就能在几乎不损失通用效果的前提下实现目标增益，同时大幅降低迭代成本
