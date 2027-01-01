---
title: An Empirical Study of Hybrid Retrieval Gains under Conformal Filtering
title_zh: 保形过滤场景下混合检索性能增益的实证研究
authors:
- Muhammad Aimal Rehman Chi-Kuang Yeh
affiliations:
- Georgia State University
arxiv_id: '2612.49484'
url: https://arxiv.org/abs/2612.49484
pdf_url: https://arxiv.org/pdf/2612.49484
published: '2026-12-30'
collected: '2027-01-01'
category: RAG
direction: RAG系统 · 混合检索+保形过滤性能评估
tags:
- hybrid-retrieval
- conformal-filtering
- RAG
- question-answering
- BM25
one_liner: 实证验证保形过滤下混合检索的性能留存规律，证实BM25仍具强竞争力
practical_value: '- 电商RAG客服、商品问答场景需做全链路评估：不能仅看检索召回率，需结合LLM生成+事实过滤的最终可用答案率，避免高估混合检索的实际收益

  - 高事实性要求（95%以上）的业务优先选BM25：同等事实约束下BM25的答案返回率更高，资源消耗远低于混合/稠密检索方案

  - 保形过滤上线前需做多组校准测试：校准集划分对最终性能影响大，单组划分易出现性能误判，需多次随机划分验证鲁棒性

  - 混合检索深度无需盲目调高：超过3篇后新增检索片段易引入更多错误答案，反而会降低最终可用答案率'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有RAG优化通常只关注检索阶段的性能提升，混合检索相比稠密检索的召回优势已被广泛证实，但上线系统普遍会加事实性过滤模块，检索侧的增益是否能转化为用户实际收到的可用答案，此前无系统实证，容易出现实验室指标好看但上线效果不及预期的错配。

### 方法关键点
- 对比三类检索方案：BM25、all-MiniLM-L6-v2稠密检索、RRF融合的混合检索，检索深度取k=3/5
- 生成端分别测试GPT-6 Luna、Claude Haiku 5.5，要求无足够证据时返回UNKNOWN作为初始弃权
- 保形过滤逻辑：基于query、回答、检索片段的语义相似度计算事实得分，按80%-95%的目标事实率分别校准阈值，过滤不合格答案
- 指标拆分：区分初始生成答案率、过滤后答案率、精确匹配率，量化初始检索增益和过滤损失

### 关键实验
在SQuAD、NewsQA、HotpotQA三个问答基准测试，90%事实率目标下：
- 过滤前混合检索比稠密检索答案率高11.44pp（k=3），过滤后差距收窄到8.33pp；k=5时初始差10.78pp，过滤后收窄到5.33pp
- BM25过滤后答案率始终最高，比混合检索高4.45pp（k=3）、4.44pp（k=5），精确匹配率也最优
- 仅NewsQA数据集k=5的特定校准划分下出现反超：混合检索初始答案多36个，过滤后反而少13个，无普适性

最值得记住的一句话：检索阶段的性能优势不代表最终用户体验，必须全链路评估生成、过滤后的实际可用答案率
