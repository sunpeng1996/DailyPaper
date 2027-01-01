---
title: 'What Top-10 Checks Miss: Calibrating Retriever Upgrades Across Context Budgets'
title_zh: Top-10评估的盲区：跨上下文预算的检索器升级校准方法
authors:
- Muhammad Aimal Rehman
- Chi-Kuang Yeh
affiliations:
- Georgia State University
arxiv_id: '2612.49490'
url: https://arxiv.org/abs/2612.49490
pdf_url: https://arxiv.org/pdf/2612.49490
published: '2026-12-30'
collected: '2027-01-01'
category: RAG
direction: RAG检索器升级·共形风险控制
tags:
- Retriever
- Conformal Risk Control
- RAG
- Model Upgrade
- Retrieval Evaluation
one_liner: 基于共形风险控制实现跨上下文预算的检索器升级校准，减少查询级性能回退
practical_value: '- 升级检索/召回/排序模块时，不要只看最长截断深度的整体指标，要覆盖下游所有常用截断深度的业务场景（如电商搜索首屏Top3、下拉推荐Top10、RAG
  Agent用Top3/5切片），避免短深度下的性能回退被长深度的平均指标掩盖

  - 可复用共形风险控制校准框架，在新老模型上线前做query级路由决策，预设可接受的回退风险阈值，平衡升级收益和业务稳定性

  - 论文提出的22个无标注检索特征可直接复用，不需要人工标注就能训练query级切换分类器，上线成本极低

  - 电商搜索/推荐的灰度发布阶段，可参考该方法做动态流量切分，对新模型可能产生回退的query切给老模型，降低全量上线的故障风险'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

#### 动机
检索器/召回模型升级时，行业通用的Top-10整体效果评估会严重掩盖短上下文预算场景下的单query性能回退：比如老模型在Top2命中的相关结果，新模型可能将其移到Top8，Top-10评估下仍视为有效，但下游RAG取Top3切片、电商搜索首屏仅展示Top5的场景会完全丢失该相关结果，给多场景复用同一排序结果的服务带来不可控的稳定性风险。

#### 方法关键点
- 定义跨深度回退规则：只要新检索器在老模型首次命中相关文档的最短深度下未命中，即记为一次回退，覆盖{1,3,5,10}所有常用截断深度
- 无标注特征训练切换模型：用22个无需人工标注的检索排序特征（如Top1/Top10得分、相邻位次得分差、新老排序重叠文档数等）训练L2正则逻辑回归，输出单query是否适合切换到新模型的得分
- 共形风险控制校准阈值：基于校准集回退样本和预设的可接受风险阈值α，计算得分切换阈值，从统计上保证回退概率不超过α

#### 关键实验
在Natural Questions（NQ）、HotpotQA、MS MARCO数据集上对比全量切新模型、固定Top10评估校准、随机切换、RRF排序融合等基线：Top10评估仅能识别20.5%的跨深度回退，近80%回退被遗漏；联合校准方法在预设5%回退风险下，实际回退率为5.06%，比全量升级的14.36%回退率下降9.3pp，同时保留了全量升级80%以上的准确率收益；下游QA实验中，该方法比全量升级降低7~12pp的正确答案丢失率。

#### 核心结论
只看最长截断深度的整体检索指标，会遗漏近80%的短深度场景下的单query性能回退。
