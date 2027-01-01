---
title: 'Encoding Is Not Control: Which System-Prompt Rules Do Hybrid LLMs Read from
  Their Recurrent State?'
title_zh: 编码≠控制：混合大模型会从循环状态读取哪些系统提示规则
authors:
- Ariste Yougbaré
- Eric Kambiré
affiliations:
- University of Padua, Italy
- CentraleSupélec, Université Paris-Saclay, France
- École Centrale Casablanca, Morocco
arxiv_id: '2612.50760'
url: https://arxiv.org/abs/2612.50760
pdf_url: https://arxiv.org/pdf/2612.50760
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: 混合LLM · KV缓存优化
tags:
- Hybrid LLM
- KV Cache
- Recurrent State
- System Prompt
- Cache Optimization
one_liner: 提出因子缓存手术方法，拆分混合LLM系统提示规则的承载通道，指导KV缓存优化
practical_value: '- 部署基于混合LLM的电商Agent/客服系统时，不要依赖循环状态承载系统提示规则，必须把核心规则（回复格式、人设、禁用词等）固定在KV缓存中，避免规则失效

  - 混合LLM的KV缓存优化可复用规则级固定策略：仅固定系统提示中的规则行（占比13%~14%），效果与固定全量系统提示一致，还能多留出预算存储用户上下文/商品信息，提升长对话召回准确率

  - 验证混合LLM规则承载能力不要依赖探针，要用因子缓存冲突测试：分别替换循环状态和KV缓存的规则源，实测规则遵循率，避免出现探针能解码但模型实际不生效的问题

  - 长对话场景下，用户query预填完成后再做KV缓存压缩，此时规则已写入双通道，规则丢失率远低于预填前压缩'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
混合LLM仅在少数注意力层保留KV cache，其余上下文压缩为固定大小循环状态，业界尝试将系统提示从KV cache中驱逐以节省空间，但不清楚哪些规则能从循环状态生效，现有状态交换方法无法区分规则是仅存在于状态、还是需要和KV协同才能生效，也无法区分探针解码的规则是否真的被模型使用。

### 方法关键点
- 提出位置对齐的因子缓存手术：构造仅系统提示规则不同的目标/中性/相反三类等长上下文，预填后拼接不同来源的循环状态和KV cache，通过交互系数拆分四类规则承载模式：循环主导、KV主导、协同、冗余
- 测试7款来自4个厂商的混合LLM（Qwen3.5全系列、OLMo-Hybrid、Granite、Nemotron），覆盖GDN和Mamba-2两种循环架构
- 搭配头消融、线性探针、System-IFEval真实指令集测试，区分规则的可编码性和实际控制能力

### 关键结果
- 语言规则仅在Qwen3.5-4B/9B上为循环主导（状态冲突胜率99.7%~100%），其余模型为协同或KV主导；大小写、固定前缀、人设、格式等所有非语言规则全为KV主导，仅靠循环状态遵循率为0
- 线性探针在所有模型（含KV主导的Granite）的循环状态中解码语言规则准确率达100%，但模型实际不会用这些编码的规则，验证编码≠控制
- 150条System-IFEval真实指令测试中，仅靠循环状态的规则遵循率和中性提示无差异，仅靠KV cache可恢复44%~84%的规则遵循率；仅固定系统提示中的规则行（占13%~14% tokens）效果等同于固定全量系统提示，同时事实召回率从47%~63%提升至96%~100%

### 核心结论
混合LLM的循环状态编码的规则不等于模型会实际使用，所有业务核心规则都必须固定在KV cache中，不要依赖循环状态承载任何规则。
