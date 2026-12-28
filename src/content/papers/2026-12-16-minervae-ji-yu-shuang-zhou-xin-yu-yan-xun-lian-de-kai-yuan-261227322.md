---
title: 'MinervaE: Training an Open-Source Multilingual MoE with Two Pivot Languages'
title_zh: MinervaE：基于双轴心语言训练的开源多语言MoE大模型
authors:
- Luca Moroni
- Raffaele Pisano
- Bruno Francesco Nocera
- Luca Gioffré
- Marina Iuliana Aur
- Elena Marafatto
- Alberte Fernández-Castro
- Francesco Ortame
- Roberto Navigli
affiliations:
- Sapienza NLP Group
- Babelscape
arxiv_id: '2612.27322'
url: https://arxiv.org/abs/2612.27322
pdf_url: https://arxiv.org/pdf/2612.27322
published: '2026-12-16'
collected: '2026-12-28'
category: LLM
direction: 多语言大模型 · MoE 预训练
tags:
- MoE
- Multilingual-LLM
- Pretraining
- Open-Source
- Tokenizer
one_liner: 开源总参数20B/激活3B的英意双轴心多语言MoE，基于8.3T token预训练覆盖24种欧洲语言
practical_value: '- 针对小语种电商/本地化推荐场景，可复用双轴心语言训练策略：将目标小语种与英语设为双轴心，各占30%左右训练数据占比，同步优化tokenizer，可低成本提升小语种生成、理解能力，适配本地用户需求

  - Tokenizer优化trick可直接复用：针对目标语言的特殊形态（如小语种缩写、省音、黏着变化）新增自定义pretokenization正则规则，可降低token生育率，减少推理时的token消耗，提升吞吐

  - 三阶段预训练课程可迁移到垂直领域LLM训练：第一阶段广覆盖低质量数据打基础，第二阶段切换高质量数据提性能，第三阶段聚焦目标领域/语种数据做能力对齐，平衡训练效率和下游效果

  - MoE训练的路由调度策略可复用：前期用带容量限制的token dropping路由降低显存开销，训练中后期切换dropless路由加负载均衡损失，可在训练成本降低30%左右的前提下保证MoE专家负载均衡和最终效果'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有开源LLM普遍英语中心化，非英语语种的tokenization效率、文化知识适配、下游任务性能均存在明显短板；纯双语模型语种覆盖范围过窄，全语种平等的多语言训练数据成本过高，亟需平衡多语种覆盖与重点语种性能的训练范式。
### 方法关键点
- 模型架构：总参数20B/单token激活参数3B的MoE结构，24层Decoder-only Transformer，采用top-4-of-32专家路由，交替使用局部与全局注意力
- Tokenizer：128K词表，针对英意形态优化，新增意大利语省音匹配规则，意语生育率低至1.28，为同规模模型最低
- 预训练流程：三阶段课程式训练，总数据量8.3T Token，英意各占约33%，剩余22种欧洲语言+代码+数学数据占34%；数据质量逐阶段提升，路由策略从前期带容量限制的token dropping切换为后期dropless路由+动态负载均衡损失
- 后训练：SFT+DPO两阶段微调，英意指令数据各占47.6%，针对性优化意语指令跟随与文化适配能力
### 关键结果
对比10+同规模意语聚焦、开源多语言、公开权重LLM：MinervaE在意语文化知识基准得分45.5，为所有参测模型最高；在意语聚焦模型中平均得分58.5排名第一，指令跟随、代码、翻译指标领先；上下文扩展到65536 Token后，意语长文档QA得分位列所有模型第一。
### 核心结论
将非英语语种提升到与英语平等的轴心地位，仅需调整数据配比与Tokenizer设计，即可在不损失通用性能的前提下大幅提升该语种的下游表现与文化适配性。
