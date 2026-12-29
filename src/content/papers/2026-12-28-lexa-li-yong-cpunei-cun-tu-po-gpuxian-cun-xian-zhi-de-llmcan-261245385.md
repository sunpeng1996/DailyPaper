---
title: 'LexA: Scaling Language Model Adaptation Beyond GPU Memory'
title_zh: LexA：利用CPU内存突破GPU显存限制的LLM参数高效适配框架
authors:
- Woomin Song
- JB Kim
- Daewon Choi
- Saket Dingliwal
- Jinwoo Shin
- Aram Galstyan
affiliations:
- KAIST
- Together AI
- Amazon AGI
arxiv_id: '2612.45385'
url: https://arxiv.org/abs/2612.45385
pdf_url: https://arxiv.org/pdf/2612.45385
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: 参数高效微调 · CPU-GPU混合存储适配
tags:
- PEFT
- LoRA
- LLM Fine-tuning
- CPU Offloading
- Lexical Embedding
one_liner: 将大参数量词法嵌入银行存储在CPU，仅用少量GPU参数实现更高的LLM适配效果与显存效率
practical_value: '- 垂直领域LLM微调（电商商品文案生成、属性打标、客服应答）时，可复用LexA的CPU词法银行架构，将领域特有n-gram（商品SPU名、品牌词、行业术语）的嵌入存储在CPU，无需堆叠高端GPU显存即可大幅扩大适配容量

  - 可直接复用其TF-IDF词法模式选择逻辑，优先为高频高信息密度的领域特有词汇分配嵌入，对比频率/随机选择法，知识注入准确率提升超20个百分点

  - 做事实类知识库注入微调时，可复用其词法 steering 能力，仅需替换对应实体的词法嵌入即可快速更新模型的事实输出，无需全量重微调，适合电商规则、产品信息的快速迭代'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前PEFT方法提升适配能力需扩大GPU侧参数量，显存成本急剧上升，而CPU内存成本远低于GPU，如何利用闲置CPU内存扩展适配容量、同时控制GPU开销是行业亟需解决的痛点。
### 方法关键点
- 架构拆分：CPU侧存储大参数量词法嵌入银行，GPU侧仅保留轻量门控模块（参数固定约10M）
- 词法选择：用TF-IDF类打分从适配语料筛选高信息价值的unigram/bigram/trigram作为银行key
- 高效训练：基于输入token做可预测预取，仅传输当前batch用到的嵌入到GPU，配合延迟AdamW更新，仅更新本轮激活的嵌入，避免全量银行计算
- 特征融合：通过上下文依赖门控将词法嵌入与冻结 backbone 特征融合
### 关键结果
- 合成传记QA任务：词法银行从4K扩到128K，准确率从26.65%升至88.76%，GPU侧参数固定10.10M，优于LoRA r=128的72.28%准确率（其GPU参数达80.74M）
- WikiDYK知识注入任务：准确率33.63%，比LoRA高7.99个百分点
- 效率表现：词法银行从16K扩到256K，训练吞吐量稳定在25.6K token/s，GPU显存仅增长2.6GiB，比把银行放GPU节省8.2GiB显存
### 核心结论
利用CPU存储高稀疏性的领域特有词法嵌入，是突破GPU显存限制、低成本扩展LLM适配能力的高性价比路径
