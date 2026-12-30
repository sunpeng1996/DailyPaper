---
title: 'FlipBack: Self-Cued Back-and-Forth Reading for Long-Context Understanding'
title_zh: FlipBack：基于自引导回读的大模型长上下文理解优化方法
authors:
- Heng Wang
- Kartik Balasubramaniam
- Sambit Sahu
- William M. Campbell
- Yue Wu
- Jiawei Han
- Heng Ji
affiliations:
- University of Illinois Urbana-Champaign
- Capital One
arxiv_id: '2612.46736'
url: https://arxiv.org/abs/2612.46736
pdf_url: https://arxiv.org/pdf/2612.46736
published: '2026-12-29'
collected: '2026-12-30'
category: Reasoning
direction: LLM长上下文优化 · 免训练回读机制
tags:
- Long-Context-Understanding
- Training-Free
- Retrieval-Head
- Inference-Optimization
- Attention
one_liner: 无需训练的长上下文推理框架，通过模型自生成信息需求引导回读，大幅提升长任务性能
practical_value: '- 处理长上下文业务场景（如用户长会话意图挖掘、商品全量评论分析、商家长资质文档审核）时可直接复用FlipBack的自cue回读逻辑，无需额外训练就能提升信息提取准确率，额外耗时仅67%

  - 优化RAG系统时可借鉴「模型动态生成缺失信息作为检索query」的思路，替换传统固定用原始query检索的逻辑，大幅提升多跳知识问答、售后复杂问题解答的准确率

  - 对于自有部署LLM的业务，可复用基于retrieval head的片段选择方法，省去额外部署embedding、BM25检索模块的运维和调用成本'
score: 9
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM的上下文窗口已扩展到128K及以上，但长上下文下准确率随输入长度增长快速下降，核心瓶颈是无法从海量无关内容中准确定位少数关键证据片段；现有免训练优化方案要么仅调整attention权重分布，要么以原始问题作为固定cue选择回读片段，无法随推理过程动态调整信息需求，效果上限较低。

### 方法关键点
- 完全训练无关，仅在推理阶段生效，上下文仅需prefill一次，所有操作在同一个KV cache内完成，无需外部检索组件
- 每次回读前引导模型生成不超过24个token的短文本，明确当前仍缺失的信息，作为动态检索cue
- 利用预定义的少量retrieval head在生成cue时的注意力权重，对上下文片段相关性打分，选top-n未读过的片段直接追加到解码轨迹
- 支持最多K次回读，可基于注意力分布判断是否无新信息需要读取，提前停止推理降低耗时

### 关键结果
在6个长上下文基准（HotpotQA-128K、2Wiki、小说类多跳问答/事实校验等）上测试，对比vanilla、DySCO、ReContext等免训练baseline：Qwen3-4B平均准确率相对提升40%，Qwen3-8B相对提升43%，比最强baseline高12个点以上，耗时仅为直接回答的1.67倍，性能增益在8K到128K所有上下文长度下都稳定存在；仅当模型自生成cue的证据召回率低于原始query时（如Llama3.1-8B）增益较小。

> 最值得记住的一句话：模型自身对缺失信息的表述，是比原始query更精准的长上下文证据检索cue，无需外部工具就能实现效果更优的动态回读
