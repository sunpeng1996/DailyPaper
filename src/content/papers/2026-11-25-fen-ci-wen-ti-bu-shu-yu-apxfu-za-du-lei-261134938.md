---
title: Tokenisation is not in APX
title_zh: 分词问题不属于APX复杂度类
authors:
- Violeta Kastreva
- Philip Whittington
- Dennis Komm
- Tiago Pimentel
affiliations:
- Department of Computer Science, ETH Zürich
arxiv_id: '2611.34938'
url: https://arxiv.org/abs/2611.34938
pdf_url: https://arxiv.org/pdf/2611.34938
published: '2026-11-25'
collected: '2026-11-29'
category: LLM
direction: LLM分词 · 复杂度理论分析
tags:
- Tokenisation
- APX-hard
- NP-hard
- BPE
- UnigramLM
- Complexity Theory
one_liner: 证明分词问题不属于APX复杂度类，多项式时间算法无法得到常数近似比的最优解
practical_value: '- 无需投入资源研发通用最优分词器，现有BPE、UnigramLM等启发式方案已是当前可实现的最优选择

  - 业务定制分词（如电商Query分词、商品标题分词）可直接基于现有启发式方案做领域适配，不用追求理论最优

  - 若场景对分词效果/效率有极致要求，只需针对特定业务文本分布做局部优化即可，无需考虑全局最优'
score: 4
source: arxiv-cs.LG
depth: abstract
---

### 动机
当前BPE、UnigramLM等主流分词算法均为启发式实现，无任何解质量的理论保证，学界尚未明确分词优化问题的复杂度边界，无法判断是否存在带近似保证的多项式时间解法。

### 方法关键点
从计算复杂度理论角度对不同范式分词问题做hardness证明，覆盖直接/自底向上两类分词逻辑，压缩/单字对数似然两类优化目标，一元/二元及更大字符集三类场景。

### 关键结果
1. 除非P=NP，任意多项式时间算法都无法得到与最优解误差在任意常数因子内的分词器，即分词问题不属于APX复杂度类；
2. 即使是一元字符集场景下的直接分词也属于APX-hard，不存在多项式时间近似方案；
3. 现有所有启发式分词器的理论最优性无保障，验证了此前BPE压缩效果可能任意差的观测结论。
