---
title: 'Evaluating Domain-Specific Language Models for Medical Report-Trial Linkage
  on a Large Expert-Curated Dataset: A Case Study on Schizophrenia Trials'
title_zh: 大规模专家标注数据集下医疗报告-试验关联领域大模型评估：精神分裂症试验案例
authors:
- Joshua Oehms
- Alessandro Rodolico
- Juraj Vladika
- Alexandre Mercier
- Irene Bighelli
- Johannes Schneider-Thoma
- Farhad Shokraneh
- Stefan Leucht
- Florian Matthes
affiliations:
- Technical University of Munich
- Systematic Review Consultants LTD
arxiv_id: '2612.39258'
url: https://arxiv.org/abs/2612.39258
pdf_url: https://arxiv.org/pdf/2612.39258
published: '2026-12-23'
collected: '2026-12-28'
category: Eval
direction: 领域嵌入模型 · 检索任务效果评估
tags:
- Embedding
- Contrastive Fine-tuning
- Domain LLM
- Retrieval Evaluation
- Medical NLP
one_liner: 构建2.3万+医疗报告-临床试验关联基准，验证对比微调小模型性能超7B领域及通用大模型
practical_value: '- 垂直领域检索匹配任务优先选择小参数量领域模型做对比微调，性价比远高于直接调用大通用Embedding模型或大参数量领域模型，可大幅降本提效，适配电商商品匹配、query改写等场景

  - 核心匹配任务优化优先用领域内真实噪声数据做对比微调，额外引入人工标注非核心概念的训练对核心任务增益有限，可减少不必要的标注成本投入

  - 构建垂直领域检索评估基准时，可基于现有公开领域标注数据集二次加工，无需从零做全量人工标注，大幅降低基准构建成本'
score: 6
source: arxiv-cs.IR
depth: abstract
---

### 动机
循证医学场景下临床研究报告与对应试验的关联缺失，严重降低系统综述、元分析的构建效率，且此前无适配该任务的公开基准数据集。
### 方法关键点
1. 基于Cochrane精神分裂症研究登记库，构建含23696份报告、16125项试验的专家标注基准，覆盖真实噪声、部分多语言的实际检索场景；
2. 对比测试通用、生物医学领域嵌入模型的表现，验证对比微调、人工标注概念训练两种优化方案的增益。
### 关键结果数字
- 对比微调可将7B参数领域专用模型的R@1从78.8提升至84.8，且微调后模型参数量仅为原7B模型的1/60；
- 微调小模型性能优于参数规模大得多的OpenAI text-embedding-3-large通用嵌入模型；
- 加入人工标注医疗概念训练仅提升概念提取能力，对关联任务本身增益十分有限。
