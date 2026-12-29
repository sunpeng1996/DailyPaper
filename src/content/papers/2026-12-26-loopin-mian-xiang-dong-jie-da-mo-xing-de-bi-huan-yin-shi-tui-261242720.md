---
title: 'LoopIn: Closed-Loop Latent Reasoning with Frozen Large Language Models'
title_zh: LoopIn：面向冻结大模型的闭环隐式推理框架
authors:
- Qing-Yuan Shi
- Zhi-Hui Zhan
- Jun Zhang
affiliations:
- 南开大学
- 汉阳大学
arxiv_id: '2612.42720'
url: https://arxiv.org/abs/2612.42720
pdf_url: https://arxiv.org/pdf/2612.42720
published: '2026-12-26'
collected: '2026-12-29'
category: Reasoning
direction: 大模型高效推理 · 隐式CoT优化
tags:
- Latent Reasoning
- Chain-of-Thought
- Frozen LLM
- Closed-Loop
- GRPO
one_liner: 配对轻量外部推理器与冻结LLM做多轮隐态交互，无需修改LLM权重即可提升推理效率与精度
practical_value: '- 业务侧做Agent推理优化时，可复用「轻量外挂模块+冻结基座」的架构，无需微调大模型即可快速适配不同推理任务，避免基座原生能力退化

  - 闭环隐态反馈设计无需输出显式CoT token，可降低推理延迟与token成本，适合电商智能客服、推荐理由生成等高并发场景

  - 仅训练外挂模块、梯度通过冻结LLM回传的两阶段（SFT+GRPO）训练技巧，可复用在自定义推理模块的训练流程中，降低训练成本'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有隐式推理方法存在明显瓶颈：修改LLM权重的方案适配新基座成本高，还会破坏原生CoT能力；开环外挂的方案全程不调用冻结LLM的推理能力，仅靠小外挂拟合训练数据，跨域泛化性差，同时显式CoT的token开销大，推理延迟高，难以落地高并发场景。
### 方法关键点
- 架构层面：配对冻结LLM与0.48B参数量的轻量双向推理器，LLM仅首次编码prompt并缓存KV，后续多轮迭代仅读取隐式草稿返回隐态反馈，不扩展KV缓存
- 稳定性设计：加入有界残差更新约束，每轮输出的隐向量保持与普通token embedding同尺度，避免训练不稳定与推理发散
- 训练流程：仅训练外挂推理器，先通过SFT拟合标注答案，再用GRPO做强化学习优化，梯度通过冻结LLM回传，无需中间隐态的监督信号
### 关键结果
在5个推理benchmark（数学、逻辑、科学类）、3个冻结基座（1.5B~8B）上测试，对比原生CoT、开环隐式推理LRT等baseline：Pass@1最高提升3.5，Pass@4最高提升7.7（跨域任务提升达11.2）；推理延迟和输出token数比LRT降低27%以上，KV缓存内存保持恒定。
### 核心结论
冻结LLM不是只能充当最终解码器，通过隐态交互可在不修改权重的前提下全程参与推理过程，同时兼顾精度、效率与泛化性
