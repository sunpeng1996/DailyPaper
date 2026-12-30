---
title: 'LossSlice: Decoupling Context Access from Token Updates in Shared-KV Transformers'
title_zh: LossSlice：共享KV Transformer上下文访问与Token更新解耦方法
authors:
- Zhiyi Hong
- Shilin Li
- Shoukun Han
- Yuyang Ding
- Mingqing Yuan
- Juntao Li
affiliations:
- Soochow University
- Meta-Stone (Pinghu) Co., Ltd.
arxiv_id: '2612.46746'
url: https://arxiv.org/abs/2612.46746
pdf_url: https://arxiv.org/pdf/2612.46746
published: '2026-12-28'
collected: '2026-12-30'
category: Training
direction: 大模型训练优化 · Shared-KV加速
tags:
- Transformer
- Training Optimization
- Shared-KV
- LoRA
- Agent Training
one_liner: 针对多轮Agent训练稀疏监督场景，提出LossSlice方法大幅提升Shared-KV Transformers微调效率
practical_value: '- 多轮电商导购/搜索Agent的LoRA/SFT训练可直接接入LossSlice，在完全对齐下游效果的前提下，训练速度提升1.3~1.5倍，显著降低大模型微调成本

  - 所有采用Shared-KV架构的LLM训练均可复用依赖追溯逻辑，仅更新贡献损失的监督位，跳过无监督的工具返回、长上下文检索结果的上层计算，保证梯度完全无损

  - 带滑动窗口的Shared-KV模型微调时，无需保留全部局部依赖，仅回放监督位前128个Token的局部状态，即可消除94%的预测偏差，兼顾效率和效果'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
多轮Agent训练场景中，短动作与长工具输出交替出现，仅9%~15%的Token位置贡献损失，标准Transformer需要逐层更新所有位置表征，训练成本极高；现有连续切片优化方法仍保留大量无监督的间隔Gap Token，资源浪费严重。

### 方法关键点
- 利用Shared-KV Transformer上层可直接复用下层计算得到的KV的特性，从监督位置反向追溯依赖，仅更新必要Token，完全保留所有参数梯度
- 对带局部滑动窗口写回的Shared-KV架构，支持精确依赖追溯和Bounded Replay，可配置仅保留监督位前B个位置的局部状态
- 采用可微分All-to-All操作将活跃Token均匀分配到各GPU，解决上下文并行的负载不均衡问题，通信开销仅占单步时间的0.2%

### 关键结果
在Gemma-4-E4B上，搜索/编码任务SFT较全量训练提速1.47×/1.37×，GRPO策略更新提速1.2×，下游效果完全对齐；在DeepSeek-V4.1-Flash上，32K长度LoRA更新较全量训练提速1.54×，仅回放128个Token即可消除94%的无回放预测偏差。

### 核心结论
上下文访问与Token更新无需绑定，上层可直接读取共享KV获取长上下文信息，无需更新所有位置的表征。
