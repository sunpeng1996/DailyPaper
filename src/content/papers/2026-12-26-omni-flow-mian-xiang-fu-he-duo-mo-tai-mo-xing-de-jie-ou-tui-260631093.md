---
title: 'Omni-Flow: A Decoupled Inference Framework for Compound Multimodal Models'
title_zh: Omni-Flow：面向复合多模态模型的解耦推理框架
authors:
- Bin Xiao
- Jingfu Dong
- Changran Wang
- Yitian Chen
- Xiaoyu Zhao
- Yuqi Peng
- Jianping Lin
- Yuchen Xie
affiliations:
- Meituan, Beijing
- Peking University, Beijing
arxiv_id: '2606.31093'
url: https://arxiv.org/abs/2606.31093
pdf_url: https://arxiv.org/pdf/2606.31093
published: '2026-12-26'
collected: '2026-12-31'
category: Multimodal
direction: 多模态大模型 · 推理框架优化
tags:
- Multimodal-LLM
- Inference-Framework
- KV-Cache
- Decoupled-Architecture
- SGLang
one_liner: 提出控制/数据/计算三平面解耦的多模态推理框架，兼容主流LLM引擎，提升部署效率与模型迭代速度
practical_value: '- 多模态混合业务部署可直接复用三平面解耦架构：将编排、状态、计算拆分，解决现有SGLang/vLLM多模态部署时状态冗余、调度冲突问题，尤其适配电商图文素材生成+理解混合负载、多模态客服Agent、音视频推荐等场景

  - 跨进程GPU显存优化技巧可落地：通过独立MemoryManager统一管理KV cache、模型权重、临时张量，同GPU多进程共享权重可节省最高25.4GiB显存，跨进程KV零拷贝避免重复prefill，降低混合负载的尾延迟

  - 快速迭代的多模态业务可复用声明式工作流DSL：无需修改推理框架核心代码，仅通过声明式工作流、计算钩子、部署配置即可接入新模型，适配生成式广告、多模态推荐等业务的快速模型迭代需求'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前复合多模态模型（融合视觉/音频编码器、LLM主干、diffusion、音视频编解码器等异构组件）迭代速度快，执行链路随输入模态/任务动态变化，现有推理框架受限于固定阶段流水线、引擎私有状态与计算耦合的设计，无法灵活支持动态分支、跨阶段循环，且多组件部署时存在权重/KV冗余、调度阻塞等问题，难以适配业务侧多模态服务快速迭代与混合负载部署的需求。
### 方法关键点
- 采用三平面解耦架构：拆分**Control Flow**（编排层，声明式动态工作流DSL，原生支持动态分支、变长聚合、跨阶段循环、分布式取消，无中心化调度器）、**Data Flow**（状态层，每节点独立MemoryManager统一管理GPU显存中的KV cache、临时张量、共享权重，支持同GPU零拷贝共享、跨节点异构重分片）、**Compute Flow**（计算层，层级复用SGLang等成熟LLM引擎的连续批、调度重叠、算子优化等能力，无需重写核心调度逻辑，统一diffusion、编解码器运行时）
- 新模型接入零框架核心修改：仅需提供声明式工作流图、角色计算钩子、部署配置即可完成适配
### 关键结果
- 已接入20个公开多模态模型，框架核心无任何模型相关分支；与原生SGLang相比，三平面解耦+全局KV管理保留97.3%~99.8%的原生吞吐量，跨节点异构重分片带宽达原生的5.0×~11.4×，TTFT最高降低48.7%
- 端到端对比：Qwen3-Omni上闭环语音吞吐量比SGLang-Omni高22.1%，未缓存图文多模态吞吐量高43.6%，TTFA尾延迟降低38.2%；BAGEL上理解吞吐量比vLLM-Omni高14.2%，同GPU权重共享节省25.4GiB显存，长上下文TTFT尾延迟降低30.8%
### 核心结论
复合多模态推理系统的核心优化方向是将逻辑编排、物理状态、计算调度三者解耦，在复用成熟LLM引擎优化的同时，灵活适配快速迭代的模型架构与混合部署需求
