---
title: 'What Survives the Reset: Induction Circuits in Natural-Language Pre-Pretraining'
title_zh: 预预训练阶段的归纳回路：跨训练阶段可迁移机制研究
authors:
- Elisabeth Fittschen
- Craig Messner
- Leshem Choshen
- Tom Lippincott
affiliations:
- Johns Hopkins University
- Weizmann Institute of Science
arxiv_id: '2611.35333'
url: https://arxiv.org/abs/2611.35333
pdf_url: https://arxiv.org/pdf/2611.35333
published: '2026-11-25'
collected: '2026-11-30'
category: Training
direction: 大模型预预训练 · 可迁移机制
tags:
- Pre-pretraining
- Induction Circuit
- Transformer Mechanism
- Training Efficiency
- Inductive Bias
one_liner: 揭示预预训练增益源于可迁移归纳回路，增益随主预训练时长消退且可手动植入实现同等效果
practical_value: '- 垂域小样本LLM训练（如电商品类垂域模型）可跳过预预训练，直接手动植入归纳回路，能节省45%左右的早期训练数据，降低冷启动成本

  - 若主预训练语料规模小于30M词，优先选择自然语言/词性序列做预预训练，增益是形式语言Shuffle-Dyck的4倍以上；若主预训练语料超300M词，无需投入资源做预预训练

  - 小参数推荐/Agent垂域LLM可复用文中归纳回路的构造方法，在初始化时直接注入，提升序列模式匹配、短序列生成等任务的冷启动效果

  - 预预训练语料效果排序仅在特定训练预算下有效，无需盲目跟进SOTA预预训练语料，需结合自身主训练数据规模选择'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
预预训练（在标准预训练前用小体量/合成语料先训练）可提升大模型后续训练效率，但具体迁移的机制、增益持续时长、不同语料的效果差异根源均不明确，现有结论稳定性差，无法指导训练落地。
### 方法关键点
- 采用127M参数Llama架构，两阶段训练范式：阶段A（预预训练）用英语/德语/土耳其语/POS序列/Shuffle-Dyck 5类语料，阶段B（主预训练）用英语FineWeb语料，两阶段间重置embedding、LM head、tokenizer，排除词汇相关迁移干扰
- 定位归纳回路（由前序token注意力头、归纳头、Layer0的自头与MLP常量组件构成）为核心迁移候选，通过权重嫁接、组件消融、手动构造回路三类实验验证因果性
### 关键结果
- 阶段B训练10M词时，自然语言预预训练可降低45%困惑度，POS序列降20%，Shuffle-Dyck仅降11%；阶段B训练到300M词时，自然语言预预训练的增益几乎消失，Shuffle-Dyck效果反超
- 仅将归纳回路嫁接到随机初始化模型，可恢复~80%的全预预训练增益，消融该回路则仅剩6%增益
- 完全手动构造的归纳回路初始化，可实现102%的全预预训练增益，效果与经过完整预预训练的捐赠模型持平
### 核心结论
预预训练的增益本质是为模型植入后续会从数据中自然学到的归纳偏置，仅在主预训练数据量不足的阶段有效；已知的有效偏置可直接手动初始化，无需额外投入资源做预预训练
