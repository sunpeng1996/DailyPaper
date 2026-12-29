---
title: 'Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention'
title_zh: Retrieval Layers：基于稀疏注意力的端到端快速检索框架
authors:
- Rohun Agrawal
- Hongfei Zhang
- Venkata Anoop Suhas Kumar Morisetty
- Kuan Heng Lin
- Mihir Agarwal
- Aleksander Holynski
- Davis Wertheimer
- Naigang Wang
- Pavel Izmailov
- Micah Goldblum
affiliations:
- Columbia University
- IBM
- New York University
arxiv_id: '2612.44477'
url: https://arxiv.org/abs/2612.44477
pdf_url: https://arxiv.org/pdf/2612.44477
published: '2026-12-28'
collected: '2026-12-29'
category: RAG
direction: RAG优化 · 端到端稀疏注意力检索层
tags:
- RAG
- Sparse-Attention
- End-to-End-Training
- TTFT-Optimization
- Long-Context
one_liner: 为现有LLM插入可端到端训练的稀疏检索层，无需预填充检索文本，大幅降低首包时延并提升准确率
practical_value: '- 电商大模型RAG场景可复用该架构，将商品库、用户历史行为离线编码为KV银行，避免每查询预填充长文本，可将TTFT降低3倍左右，适合客服、商品咨询等对响应速度要求高的场景

  - 可借鉴其端到端训练范式，用文档访问损失+RL联合优化检索器和LLM，解决传统RAG检索生成不兼容的问题，提升多轮推荐理由生成、多跳商品属性查询的准确率

  - Agent记忆模块可直接复用ReLay Harness设计，将长会话历史离线存入KV银行，替代传统上下文压缩方案，记忆更新时间可降低50%以上，适合电商导购长会话场景'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
传统RAG需将检索到的文本预填充进LLM上下文，存在prefill成本高、KV cache占用大、检索器与LLM独立训练兼容性差、无法端到端优化的问题，在多跳QA、长会话、大语料检索场景下效率与准确率的tradeoff尤为突出。

### 方法关键点
- 架构设计：将全量文档离线编码为token级KV银行，在现有LLM中间插入1层稀疏跨注意力检索层，解码时每步直接对KV银行做top-k ANN检索（基于CAGRA GPU加速），无需将检索文本插入上下文
- 训练范式：分两阶段post-training，SFT阶段用LM损失+文档访问对比损失引导模型关注正样本文档；RL阶段用答案正确性奖励联合优化编码器、检索层与LLM，无需额外检索标注
- 适配性：仅需少量训练即可接入任意现有LLM，无需改动原有模型架构，KV银行可跨查询复用

### 关键实验结果
- 多跳QA（HotpotQA、MuSiQue、2WikiMultihopQA）：对比同参数Qwen3-4B RAG，准确率提升7.08pct（70.49% vs 63.41%），TTFT降低3.29倍
- 长上下文任务：1M token BEAM-IE任务准确率领先最优基线11.43pct，端到端latency降低34%；NIAH任务支持到32M token，准确率仍保持92%以上
- 会话记忆：对比Claude Code上下文压缩方案，记忆更新时间降低57%，每轮NLL更低

### 核心结论
将检索逻辑嵌入LLM内部的稀疏注意力层，无需预填充检索文本即可实现端到端优化，彻底打破了传统RAG的效率与准确率tradeoff。
