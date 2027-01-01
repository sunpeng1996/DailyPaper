---
title: 'Same Procedure, Different Rules: Continuous Error-Driven Adaptation Across
  Contexts'
title_zh: 跨上下文通用流程差异化规则适配的错误驱动持续学习框架
authors:
- Haozheng Du
- Emily Lu
- Hangfeng He
affiliations:
- Enmesh AI
- University of Rochester
arxiv_id: '2612.51092'
url: https://arxiv.org/abs/2612.51092
pdf_url: https://arxiv.org/pdf/2612.51092
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 跨上下文流程规则适配 · 外部记忆
tags:
- LLM Agent
- Continual Learning
- Knowledge Graph
- Workflow Adaptation
- Benchmark
one_liner: 提出无需更新模型权重的双知识图修正层SERG，解决多组织通用流程的本地规则适配问题
practical_value: '- 电商/广告多商家/多客户的差异化规则适配可直接复用SERG双KG架构：用Workflow KG存储通用运营/对账流程，Error-Fix
  KG存储分商家的错误修复方案，无需微调模型即可实现多租户个性化规则适配，避免跨商家规则冲突

  - Agent上线后的持续迭代可借鉴其错误驱动修复机制：将历史错误、验证通过的修复方案和对应上下文绑定存储，新任务执行前先匹配适用的历史修复经验，大幅降低重复错误率，减少人工干预成本

  - 多租户场景的效果评估可参考ORGWORLD的构建思路：固定通用流程，生成多套差异化本地规则的测试用例，专门验证Agent在规则冲突场景下的合规性，避免通用测试用例覆盖不全的问题'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
LLM Agent在多组织/多租户场景执行通用流程时面临经典的稳定性-可塑性困境：通用流程可跨场景复用，但不同组织的本地规则差异大，单个场景下的修复方案迁移到其他场景易违反规则；且大量规则为隐性，仅在出错时暴露，现有经验积累类Agent未明确记录经验的适用上下文，易出现跨场景误用。

### 方法关键点
- 提出训练无关的修正层SERG，无需更新模型权重即可实现自适应：包含两个互补知识图，Workflow KG存储可执行步骤、跳转逻辑、通用政策规则；Error-Fix KG存储分类错误、验证通过的修复方案及对应上下文，用于判断修复方案的适用范围。
- 设计Stage Guard执行校验组件，结合机械检查与LLM校验，逐步骤验证输出合规性，触发错误时执行有限度的重生成、回溯或重规划。
- 发布企业级基准ORGWORLD，覆盖广告运营（ORGWORLD-ADOPS，20个广告主）和会计（ORGWORLD-LEDGER，10个公司）两个场景，固定通用流程，每个组织配置差异化本地规则，可精准评估跨组织规则适配效果。

### 关键结果
对比plain、few-shot基线，在Gemma 4 26B、GPT-5.6 Luna、Claude Sonnet 5三个LLM backbone上，SERG在ORGWORLD-ADOPS领先强基线5.7~15.0pp，ORGWORLD-LEDGER领先4.2~11.7pp；规则冲突场景下，Claude Sonnet 5的合规率从8.7%提升至73.9%；在AppWorld、SpreadsheetBench 2外部基准上也有稳定提升，且修复经验积累越多，泛化效果越好。

> 最值得记住的一句话：无需微调模型的上下文感知外部记忆修正层，是解决多租户场景通用流程差异化规则适配、实现Agent低成本持续迭代的高性价比路径
