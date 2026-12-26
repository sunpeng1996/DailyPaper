---
title: 'ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM'
title_zh: ReSink：修复混合LLM中循环状态导致的注意力池失效问题
authors:
- Mingfei Lu
- Xixuan Hao
- Zinuo Li
- Xichong Zhang
- Zhuo Cai
affiliations:
- University of Technology Sydney
- The Hong Kong University of Science and Technology (Guangzhou)
- The University of Western Australia
- The Hong Kong University of Science and Technology
arxiv_id: '2612.32186'
url: https://arxiv.org/abs/2612.32186
pdf_url: https://arxiv.org/pdf/2612.32186
published: '2026-12-18'
collected: '2026-12-26'
category: LLM
direction: 混合LLM · KV cache长上下文推理优化
tags:
- Hybrid LLM
- KV cache
- Attention Sink
- Long Context
- Inference Optimization
one_liner: 提出无需训练和额外KV槽的ReSink方法，修复混合LLM KV驱逐后的注意力池失效与重复生成问题
practical_value: '- 电商客服Agent、长商品摘要等流式长上下文场景，可直接将ReSink集成到vLLM/SGLang，无需额外KV槽即可消除重复生成，latency
  overhead<0.7%，性价比极高

  - 多模态商品内容理解/审核场景，0-Vis-KV下ReSink可保留84%以上全KV精度，大幅降低高并发场景下的显存占用

  - 电商运营Agent长CoT推理场景，mid-CoT滑动窗口KV驱逐时不会丢失注意力池，可避免推理中断或重复，提升长链推理稳定性'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
混合LLM（交错线性循环与注意力层）是当前长上下文模型的主流架构，仅占25%的注意力层贡献了90%以上的长上下文KV显存占用，KV驱逐时保留循环状态会导致模型出现严重重复循环，现有注意力池修复方案（StreamingLLM、零值虚拟池等）要么占用额外KV槽、存在RoPE漂移，要么引发循环状态漂移，无法适配混合LLM。
### 方法关键点
- 机制诊断：零初始线性状态会将边界token映射为共享注意力池key与非零value，保留前缀循环/卷积状态会消除该触发条件，导致注意力池失效；零值虚拟池因缺少非零value偏置，无法修复混合LLM的状态漂移
- ReSink核心规则：KV驱逐边界仅对首个token用零线性状态计算以重建注意力池，前缀状态直接传递给后续token；无需训练、额外KV槽或特殊token，延迟 overhead<0.7%
### 关键结果
- 1M token长上下文测试：滚动4K窗口下PG-19困惑度低至11.40，比最优基线低2.65，1M token下重复率为0%，状态压缩比达911.2×，唤醒速度提升964.9×
- LongBench QA测试：在7种KV驱逐策略、3种稀疏路由架构下均优于基线，vLLM/SGLang上goodput提升4~5×，精度持平或超过全KV方案
### 最值得记住的一句话
混合LLM的注意力池失效根源是循环状态与注意力边界的不同步，仅需在KV驱逐边界隔离首个token的循环状态即可无成本修复，无需改动模型架构或训练
