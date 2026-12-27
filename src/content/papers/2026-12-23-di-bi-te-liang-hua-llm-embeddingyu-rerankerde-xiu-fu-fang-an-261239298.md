---
title: 'Quantize, Repair, Check: How Far LLM Embedders and Rerankers Can Go Below
  16 Bits'
title_zh: 低比特量化LLM embedding与reranker的修复方案及无标注校验方法
authors:
- Lorenz Wendlinger
- Wissal Messikh
- Michael Dinzinger
- Florian Wahl
affiliations:
- TH Deggendorf
- Universität Passau
arxiv_id: '2612.39298'
url: https://arxiv.org/abs/2612.39298
pdf_url: https://arxiv.org/pdf/2612.39298
published: '2026-12-23'
collected: '2026-12-27'
category: RAG
direction: RAG组件效率优化 · 低比特量化
tags:
- quantization
- reranker
- embedding
- RAG
- efficiency
- label-free-evaluation
one_liner: 测试16款LLM检索模型低比特量化极限，给出免标注校验与损失修复方案
practical_value: '- 部署LLM reranker/embedding时优先搭配llama.cpp的MS MARCO预训练imatrix修复量化损失，无额外显存开销，最高可消除Q3_K_M下90%的nDCG损失，性价比远高于LoRA修复

  - 无业务标注时可直接计算量化模型与16bit基准模型的top-10结果重叠率判断量化有效性，同域下AUC可达0.96、准确率89%，避免低精度带来的检索效果隐性下降

  - 常用的Q4_K_M量化并非所有模型的安全默认值，Qwen3系列reranker在该精度下nDCG@10损失达0.013，需针对具体模型验证最低安全量化位宽，最大可实现66%的显存缩减'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
RAG管道中LLM reranker、embedding常与生成模型同端部署，现有生成模型低比特量化经验无法直接复用：检索效果依赖候选间细微分差，生成场景的PPL指标、稀疏标注基准都无法检测到量化导致的排序损失，业务部署易出现效果下降但不可感知的问题。

### 方法关键点
- 覆盖16款主流开源reranker、embedding模型，测试GGUF全量化等级（Q8_0至Q2_K），以与16bit基准nDCG@10差值≤±0.01为等效阈值
- 对比两类修复方案：无额外显存开销的llama.cpp imatrix（基于MS MARCO文本校准）、低秩LoRA适配器（拟合量化误差）
- 提出无标注校验逻辑：计算量化模型与16bit基准的top-10结果重叠率，直接判断量化是否等效

### 关键结果
在深度标注的TREC DL 2019-2023数据集测试，16款模型最低安全量化等级从Q8_0到Q3_K_M不等，中位数显存较16bit缩减61%；加imatrix+必要LoRA修复后，12款模型可降至Q3_K_M，中位数显存缩减66%；无标注校验在同域未见过的配置上AUC达0.96，准确率89%。

最值得记住的结论：不存在通用的安全低比特量化等级，检索模型量化验证优先用深度标注数据集，无标注时可复用top-10重叠率校验方法。
