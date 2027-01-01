---
title: What Aggregate Accuracy Hides in Multimodal Agent Memory
title_zh: 多模态Agent记忆评估中聚合准确率掩盖的问题
authors:
- Congwen Liang
- Quan Zhou
- Yaoyu Jiang
- Zijun Long
affiliations:
- Hunan University
arxiv_id: '2612.50504'
url: https://arxiv.org/abs/2612.50504
pdf_url: https://arxiv.org/pdf/2612.50504
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 多模态Agent 记忆审计框架
tags:
- Multimodal Agent
- Memory Audit
- Evaluation Framework
- RAG
- LLM Agent
one_liner: 提出干预式多模态记忆审计框架MM-MEMAUDIT，拆解全链路误差替代单一聚合准确率评估
practical_value: '- 多模态RAG/Agent系统优先保留原始记录而非写入时压缩：8B级摘要Agent花费3~4倍写入token，20次对比全输于原始记录保留方案，成本效率更低

  - 多模态检索可采用「文本优先+弃权门控」策略：仅纯文本回答判定证据不足时调用图像检索，仅触发21.2%的图像请求，精度比纯文本高2.8pp，比全量图像检索高1.7pp，读token成本仅0.68倍

  - 业务系统评估避免只看平均准确率：需拆解子任务答案翻转率，避免正负收益抵消掩盖真实效果，如实验中加图像检索平均精度仅涨0.6pp，却翻转20.8%的答案

  - 系统误差排查可复用C4-DIAG归因方法：通过黄金历史注入、逐级反事实干预，无需解析存储内容就能定位误差来自存储/检索/推理哪个环节，适配异构/黑盒系统'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前多模态Agent记忆评估普遍采用单一端到端平均准确率，会混淆不同实验设置偏差、抵消同条件下的正负答案变化，掩盖存储、检索、推理全链路的真实误差；现有阶段审计无法适配图存储、分层摘要、视觉指针等异构存储架构，也无法捕捉有限预算下图文检索的交互影响。

### 方法关键点
- 设计MM-MEMAUDIT干预式审计框架，通过三类干预定位误差：对齐截断阈值、预算，用归一化净记忆增益(NMG)和单位增益边际成本(MCG)评估存储效率；子任务答案翻转分解+受控图像加载测试，分析检索阶段图文交互影响；C4-DIAG反事实级联归因，注入黄金历史无需解析存储内容即可定位误差环节
- 提出零参数弃权门控图像检索策略，仅当纯文本检索输出证据不足时才调用图像检索，平衡精度和成本

### 关键结果
在Mem-Gallery、MemEye、MemLens、WorldMemArena四个基准测试11个记忆系统+3个开源VLM：存储阶段对齐设置后，5个8B级摘要Agent花费3~4倍写入token，20次对比全输给保留原始记录的LITEREOPEN，8K在线容量下原始指针方案仍有竞争力；检索阶段全量加图像检索平均精度仅涨0.6pp，却翻转20.8%的答案，76.5%的翻转在子任务内抵消；推理阶段即使直接注入完整黄金状态转移历史，仍有69%~83%的误差持续存在，状态推理是核心瓶颈。

**最值得记住的一句话**：单一聚合准确率无法反映多模态记忆系统的真实性能，干预式全链路审计才能精准定位瓶颈，指导系统优化。
