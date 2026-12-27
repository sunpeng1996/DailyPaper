---
title: 'Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models'
title_zh: 循环大语言模型KV Cache复用：好的读取策略未必是好的写入策略
authors:
- Mengqi Li
- Xiao Li
affiliations:
- The Chinese University of Hong Kong, Shenzhen
arxiv_id: '2612.41143'
url: https://arxiv.org/abs/2612.41143
pdf_url: https://arxiv.org/pdf/2612.41143
published: '2026-12-24'
collected: '2026-12-27'
category: LLM
direction: 循环大模型 · KV Cache 推理优化
tags:
- KV Cache
- Looped LLM
- vLLM
- Inference Optimization
- Prefix Sharing
one_liner: 揭示循环LLM KV读写耦合效应，提出等价类缓存与跨深度前缀复用方案优化推理性能
practical_value: '- 电商/Agent 应用使用循环 LLM 推理时，不要直接在原生模型预填充的缓存上测试不同 KV 策略，必须在策略自身构建的前缀上评估，避免出现性能排名反转

  - vLLM 部署循环 LLM 服务时，可采用前缀等价类作为缓存 key，兼容同组不同 KV 读取策略，8-token 短回复场景最多可减半服务耗时，适配电商客服、导购等大量短交互场景

  - 多深度循环 LLM 混合部署时，采用 RTR-RO 只读终端复用方案，可跨深度共享 4-pass 预填充前缀，12-pass 场景下 KV 缓存占用从 72GiB
  降到 24GiB，首token延迟提速 2.97x，适配不同复杂度的 Agent 任务混合调度'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
循环Transformer每token需多次复用层，每轮迭代生成新KV，现有KV复用策略常忽略读操作会通过隐藏态修改后续写入的KV，直接在原生预填充缓存上评估会得到错误的策略排名，同时不同迭代深度的请求无法共享前缀缓存，推理资源浪费严重。

### 方法关键点
- 拆分KV策略的写入和读取角色，通过读写分离实验定位「读操作会修改后续KV写入」的耦合效应，推导不同KV策略的前缀等价类划分规则
- 提出按等价类标记缓存块的方案，避免vLLM中错误的缓存命中导致回复损坏
- 提出只读终端复用（RTR-RO）方案，冻结原生深度的终端KV槽，实现不同迭代深度请求的前缀缓存共享
- 推导循环LLM预填充的关键路径长度公式，量化KV策略的并行度和准确率trade-off

### 关键结果
实验基于Ouro-1.4B/2.6B、ARLoop-1.2B模型，在MMLU-Pro、GSM8K、多轮Agent对话等任务上验证：相同内存占用的1133和1222策略，在原生缓存上1133领先4.4分，在自建前缀上反而落后8.0分；vLLM中按等价类共享缓存，8-token回复场景服务耗时减半，256-token回复场景仍有1.04x提速；RTR-RO方案下12-pass推理的KV内存从72GiB降到24GiB，预填充提速2.97x。

### 核心结论
评估KV策略时，读取器必须在它实际会继承的前缀上测试，端到端策略必须在它自己构建的前缀上评估，两者的排名可能完全相反
