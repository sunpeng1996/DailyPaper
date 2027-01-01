---
title: 'LoopDive: Cross-Depth Coupling for Speculative Decoding in Looped Transformers'
title_zh: LoopDive：循环Transformer跨深度耦合推测解码方法
authors:
- Muhan Xiao
- Shijian Li
affiliations:
- Zhejiang University
arxiv_id: '2612.50820'
url: https://arxiv.org/abs/2612.50820
pdf_url: https://arxiv.org/pdf/2612.50820
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM推理优化 · 推测解码加速
tags:
- Speculative Decoding
- Looped Transformer
- LLM Inference
- Lossless Acceleration
- Sampling
one_liner: 基于跨深度边界耦合实现循环Transformer无损推测解码，速度较LoopMax最高提升39.5%
practical_value: '- 电商/搜索推荐场景下若采用循环Transformer做生成类任务（如商品文案、query推荐），可直接复用该方法，无需修改模型权重即可实现无损解码加速，降低端到端响应延迟

  - 跨深度边界预览+并行生成的思路可迁移到RAG+LLM的生成链路，在检索结果验证的半程提前生成候选输出，适合实时性要求高的推荐Agent场景

  - 动态选择单候选耦合/多候选并行的调度策略，可复用到LLM多意图召回、多候选文案生成场景，根据业务延迟要求平衡计算资源分配

  - 该优化无额外参数开销，可直接集成到端侧部署的轻量化循环Transformer模型中，提升端侧Agent的实时交互性能'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
循环Transformer通过复用相同Transformer层实现深度扩展，参数量不随深度增长，但每轮迭代仍产生计算开销；现有推测解码方案要么等待验证阶段完全结束再启动下一轮候选生成，浪费闲置算力，要么提前预测边界容易出错，导致已生成的候选全部作废，同时必须保证输出分布与原生自回归完全一致，不能出现精度损失。
### 方法关键点
- 定义边界为（已接受候选长度+下一个输出token），在验证阶段中途预览当前块的边界，用剩余算力并行生成下一个块的候选，最大化算力利用率
- 采样阶段保留概率高于均匀随机高度的边界，最大化多轮连续检查的边界一致性，严格证明输出完全符合原生自回归分布，无精度损失
- 根据不同模型的边界分布偏移程度，动态选择单候选耦合（适合分布稳定的深循环模型）或多候选并行生成（适合分布波动大的浅循环模型），适配不同架构的算力特点
### 关键实验
在Ouro-1.4B/2.6B、Recurrent-Llama-3.2、Huginn-3.5B四个主流循环Transformer模型上测试，数据集覆盖GSM8K、MATH、HumanEval、MT-Bench等多类任务，对比相同drafter权重的基线LoopMax：贪心解码跨模型几何平均加速提升18.6%，nucleus采样提升16.7%，其中Recurrent-Llama上加速最高提升39.5%，Huginn上采样加速从7.32×提升到8.80×。
**最值得记住的一句话**：提前启动生成的核心收益来源于让中间有用的计算结果保留到最终输出，而非单纯增加并行度。
