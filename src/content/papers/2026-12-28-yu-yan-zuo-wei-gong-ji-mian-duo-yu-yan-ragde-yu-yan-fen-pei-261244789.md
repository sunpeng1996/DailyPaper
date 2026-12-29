---
title: 'Language as an Attack Surface: Defending Multilingual RAG Against Language-Allocation
  Poisoning'
title_zh: 语言作为攻击面：多语言RAG的语言分配投毒防御方法
authors:
- Hongyi Cen
- Yuchen He
- Hanze Jia
- Tan Tang
- Yingcai Wu
affiliations:
- Zhejiang University
arxiv_id: '2612.44789'
url: https://arxiv.org/abs/2612.44789
pdf_url: https://arxiv.org/pdf/2612.44789
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: 多语言RAG · 投毒防御
tags:
- Multilingual-RAG
- RAG-Poisoning
- Reranking
- Adversarial-Robustness
- Misinformation
one_liner: 发现多语言RAG重排器语言偏好漏洞，提出边界感知重排框架RAMPART防御语言分配投毒
practical_value: '- 多语言跨境电商/搜索的RAG系统可复用RAMPART的边界锚定思路：以无投毒场景下的Top-k结果为锚，训练重排器压制恶意内容，不影响正常排序效果

  - 跨境内容推荐防虚假商品宣传场景，可借鉴攻击逻辑：优先检测与用户查询语言一致的可疑内容，该类投毒攻击成功率比其他语言高17.8~27.5pp

  - 多语言Agent的外部知识召回模块可复用两阶段训练范式：先蒸馏干净数据的排序策略，再加毒数据训练压制规则，平衡鲁棒性和召回准确率'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
多语言RAG的重排器普遍偏好与查询同语言的段落，攻击者无需增加投毒量，仅将相同虚假信息翻译成查询对应语言即可大幅提升攻击成功率，现有多语言RAG防御方案未覆盖该类攻击面。

### 方法关键点
- 提出受控语言分配投毒评估协议：固定投毒预算、虚假信息语义、干净候选池，仅调整投毒内容的语言分布，量化攻击效果
- 两阶段训练RAMPART重排框架：第一阶段用知识蒸馏从干净数据训练基准重排器，缓存每个查询的Top-k结果作为安全锚；第二阶段加入多语言毒数据，强制毒内容得分低于安全锚，同时用KL散度正则约束干净数据的排序分布不变
- 推理无额外开销：训练完成后仅做普通Top-k排序，无需额外毒检测、语言分类模块

### 关键实验
在MKQA（13种语言）、XOR-TyDi（7种语言）上测试，对比BGE、GTE、Jina、LAURA等7种重排器基线：① 同语言投毒比非匹配语言攻击成功率高17.8~27.5pp；② MKQA L4（所有毒内容为查询语言）场景下，RAMPART的QA准确率比最强基线LAURA高12pp，攻击成功率从23.89%降至9.49%，Top-5毒内容占比从0.96降至0.55；③ 无需额外训练直接迁移到XOR-TyDi，QA准确率比LAURA高16.3pp。

### 核心结论
多语言RAG的语言偏好是可被利用的攻击面，防御时优先保护无攻击场景下的Top-k干净结果，可在不损失正常性能的前提下大幅提升鲁棒性。
