---
title: Auditing RAG and Agent-Memory Evaluations with Measured Error Rates
title_zh: RAG与Agent内存系统评测错误率审计工具ProvGauge
authors:
- Jason McInerney
affiliations:
- ProvSight LLC
arxiv_id: '2612.43880'
url: https://arxiv.org/abs/2612.43880
pdf_url: https://arxiv.org/pdf/2612.43880
published: '2026-12-27'
collected: '2026-12-29'
category: Eval
direction: RAG/Agent内存系统评测校准
tags:
- RAG
- Agent
- Evaluation
- LLM Judge
- Memory System
one_liner: 开源带校准错误率的ProvGauge工具，审计RAG与Agent内存评测的三类常见偏误
practical_value: '- 自研RAG/电商导购Agent的评测流程可复用3个诊断逻辑：先过滤不需要检索就能答对的问题，再审计LLM judge和标准答案的错误，最后做等token预算下的基线对比，避免虚假的性能提升结论

  - LLM judge的严格度会显著影响评测结果，优先用多judge majority投票减少单judge偏差，单judge要先通过Grader Audit校准错误率再投产

  - 对比Agent内存系统/检索方案时，必须计入内存构建、query改写等额外token成本，等成本下普通BM25检索可能表现优于复杂的内存架构，避免不必要的架构复杂度

  - 评测样本量建议不低于200题，可保证97%以上概率检测出10个点的准确率提升，假阳性率低于0.5%'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有RAG和Agent内存系统的公开评测结果往往存在误导性，三类常见偏误未被充分考虑：问题无需检索即可被LLM答对、LLM judge或标准答案存在打分错误、对比方案的token预算不匹配，业务团队缺乏可在自有数据集上运行、带已知错误率的标准化评测审计工具。
### 方法关键点
- 开源ProvGauge审计工具，包含三个核心诊断模块：
  1. Regime：测试无文档时LLM的答题准确率，过滤不需要检索就能答对的无效问题
  2. Grader Audit：引入多厂商LLM judge面板对比，同时审计标准答案的错误/歧义，生成人工审核队列
  3. Lift：在与待测系统等token预算下，对比BM25、文档顺序两种平检索基线，还分层计入query改写、内存构建的额外token成本
- 所有诊断都经过错误率校准，判决逻辑明确：样本量不足100题不输出确定结论，待测系统显著优于所有基线判定为性能达标，显著差于基线判定为不达标，否则标记为未定论。
### 关键结果
- 校准实验：200样本量下，10个点的准确率提升检测率达97%~100%，假等价率仅0.5%；标准答案审计可100%召回植入的错误，自然样本下假阳性率约8.7%
- 真实系统审计：等证据token下Mem0内存系统比平检索准确率高14~16个点，但计入内存构建的token成本后，平检索反超6~7个点；严格LLM judge会把Mem0的领先幅度砍掉约一半。
### 核心结论
评测时谁来打分能改变性能差距的大小，怎么统计token成本能逆转性能对比的方向。
