---
title: Will This Answer Survive More Search? Forecasting Evidence Fragility in Generative
  Search
title_zh: 生成式搜索证据脆弱性预测：判断答案是否经得住更多检索
authors:
- Xingfu Zhou
- Pengfei Wang
affiliations:
- National University of Defense Technology
arxiv_id: '2612.44877'
url: https://arxiv.org/abs/2612.44877
pdf_url: https://arxiv.org/pdf/2612.44877
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: RAG稳定性 · 检索迭代资源优化
tags:
- Retrieval-Augmented Generation
- Generative Search
- Factuality
- Provenance
- Resource Allocation
- Survival Analysis
one_liner: 提出基于来源根聚合的Sieve-Root模型与Sieve-Guard控制层，预判生成式搜索答案的反转概率与方向
practical_value: '- RAG/生成式搜索系统做检索迭代决策时，可引入来源根去重逻辑，避免重复衍生内容被重复加权误判证据可靠性，减少无效检索

  - 算力有限的检索场景下，可复用Sieve-Guard的风险排序逻辑，优先给高反转风险的query分配检索资源，实测同等效果下可减少26.7%生成token、19.1%检索次数

  - 电商商品咨询、宣传内容真实性校验场景，可引入证据脆弱性预测框架，优先校验高风险回答，降低虚假商品信息透出风险'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有生成式搜索/RAG系统默认当前top检索结果的证据足够可靠，忽略了大量页面可能是同一来源的重复衍生内容，单纯的页面共识、模型自置信度无法判断答案是否会在后续补充检索后反转，导致要么无效检索浪费算力，要么错误答案透出。
### 方法关键点
- 构建EvidenceSurvivalBench基准：包含1200条新闻/科学claim的5阶段检索轨迹、120条实时网页压力测试集，标注答案反转的时间、方向（矫正/劣化/横向变动）
- Sieve-Root预测器：先将重复/同源衍生页面聚合为独立证据根，按根粒度计算立场分布，结合历史前缀的答案波动特征，用竞争风险生存模型预测反转概率、时间与方向
- Sieve-Guard控制层：融合Sieve-Root预测结果与模型自置信度，对高反转风险的query优先分配后续检索算力，观测到反转后直接abstain避免错误输出
### 关键结果
在180条未见过的claim上测试，对比纯自置信度基线：Sieve-Root的方向macro-AUROC提升0.0387，横向反转AUROC提升0.135；固定60%检索预算时，Sieve-Guard能发现89.6%的未来反转，比基线高8.9个百分点，同等效果下减少26.7%的生成token消耗。
### 核心结论
页面共识不代表证据充分性，10条观点一致的页面可能只是同一来源的10次转发，来源独立性才是证据可靠性的核心判断标准。
