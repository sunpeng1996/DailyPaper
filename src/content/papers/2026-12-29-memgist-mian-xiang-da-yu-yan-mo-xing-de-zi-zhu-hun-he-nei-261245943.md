---
title: 'MemGist: Towards Autonomous Hybrid Memory for Large Language Models'
title_zh: MemGist：面向大语言模型的自主混合内存架构
authors:
- Kaining Liu
- Wuqiang Zheng
- Xiang Yu
- Wenjie Wang
- Sunhao Dai
- Xinyu Lin
- Siqi Wu
- Yang Zhang
- Fuli Feng
- Xiangnan He
affiliations:
- University of Science and Technology of China
- Nanyang Technological University
- National University of Singapore
- University of Missouri–Columbia
arxiv_id: '2612.45943'
url: https://arxiv.org/abs/2612.45943
pdf_url: https://arxiv.org/pdf/2612.45943
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: LLM长上下文 · 原生混合内存
tags:
- LLM-Memory
- Long-Context
- KV-Cache
- Native-Memory
- Autonomous-Memory
one_liner: 提出隐向量+原文混合原生内存架构，128K上下文下解码速度达全KV缓存基线的3.66倍，性能接近全上下文
practical_value: '- 电商个性化Agent/客服对话系统可复用混合内存设计：用隐向量存用户历史交互摘要降低GPU占用，需要精准信息时召回对应原文片段，平衡长会话性能和细粒度信息准确率

  - 生成式推荐的用户长周期偏好建模可借鉴自主记忆管理逻辑：通过模型原生概率判断哪些用户行为值得存储，推理阶段按需召回相关偏好记忆，避免固定召回策略的适配性问题

  - 长上下文RAG系统可复用多层记忆索引融合思路：融合LLM不同层的隐向量表征做召回，相比传统单段embedding索引能大幅提升低lexical overlap场景的检索准确率

  - 工程实现上可参考其CUDA graph优化思路：为普通解码和全内存召回分别捕获静态执行图，降低内核启动开销，实现长上下文下近恒定的解码吞吐量'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有LLM原生内存架构存在两大缺陷：隐向量压缩易丢失精准数值、时间等细粒度信息，预定义内存管理策略无法适配推理过程中的动态信息需求；外部RAG系统则存在表征错位、检索成本随上下文长度线性上涨的问题，难以支撑长周期Agent任务、长会话交互等场景的高效推理需求。

### 方法关键点
- 混合内存银行：将历史信息编码为<store>特殊token的隐向量，同时关联对应原文片段，隐向量做摘要索引存GPU，原文存GPU外存储，平衡效率和信息保真度
- 自主内存管理：Prefill阶段模型自主计算每个<store>token的保留概率，超过阈值才存入内存银行；解码阶段自主生成<recall>token召回隐向量，信息不足时主动触发原文召回，无需外部检索器
- 四阶段渐进训练：依次训练隐向量编码利用、自适应存储召回、原文召回能力，最后用RL优化内存管理策略，解决无明确内存操作标注的问题
- 工程优化：分段Prefill降低自注意力复杂度，为普通解码和全内存召回分别捕获CUDA图，降低内核启动开销

### 关键结果
在LoCoMo、LongMemEval-S等5个长内存基准测试，对比9个基线：平均准确率44.44%，接近全上下文基线的44.49%，较最优原生内存基线MemOnce高7.4个百分点；128K上下文下，端到端延迟比全上下文基线低38%，解码速度94.1 tokens/s，是全KV缓存基线的3.66倍，与vLLM加速的全上下文性能相当；低lexical overlap场景下检索准确率68.33%，较最优外部检索基线高19.6个百分点。

> 核心结论：LLM原生上下文表征本身即可作为高效记忆索引，混合隐向量摘要+原文的内存设计可在几乎不损失性能的前提下大幅降低长上下文推理成本
