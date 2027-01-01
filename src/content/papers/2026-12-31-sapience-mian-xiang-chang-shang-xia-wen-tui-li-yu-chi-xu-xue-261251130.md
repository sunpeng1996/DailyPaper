---
title: 'Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning'
title_zh: Sapience：面向长上下文推理与持续学习的混合架构
authors:
- Oliver Zahn
affiliations:
- Sapience Labs
arxiv_id: '2612.51130'
url: https://arxiv.org/abs/2612.51130
pdf_url: https://arxiv.org/pdf/2612.51130
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM混合架构 · 长上下文+持续学习
tags:
- Long-Context Reasoning
- Continual Learning
- Hybrid LLM Architecture
- Versioned Knowledge Store
- RAG Optimization
one_liner: 借鉴互补学习系统理论，提出Transformer+版本化存储的混合架构，提升长上下文推理与持续学习表现
practical_value: '- 电商/客服Agent的RAG系统可引入版本化事实存储设计，对商品价格、库存、活动规则等动态知识标记新旧状态，检索时仅返回当前有效事实，避免返回过期信息导致用户投诉

  - 长会话个性化推荐、全店多轮导购等长上下文场景，不要盲目扩大模型窗口，可在数据摄入阶段先抽取结构化知识单元，按需检索少量相关知识喂给LLM，既能降低推理成本，又能避免长上下文信息遗漏

  - 商家私域用户偏好模型等需要定期迭代的场景，做LoRA持续微调时可从版本化存储中抽取当前有效事实构造回放数据集，能降低47pp的旧知识遗忘率，同时不影响新知识学习

  - 推荐/搜索的query理解模块可借鉴查询路由设计，不要对所有query启用全套记忆增强功能，按query类型选择匹配的处理路径，可避免不必要的性能损失'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
当前大模型依赖扩大上下文窗口支撑长输入，但实际有效上下文远低于标称值，会话结束后学到的知识会完全丢失，微调新知识时还存在严重的灾难性遗忘问题，单一Transformer架构无法同时满足快速 episodic 召回和慢速泛化的双重需求。
### 方法关键点
- 借鉴互补学习系统（CLS）理论，设计混合架构：可替换Transformer reader + 持久化版本化知识存储，存储负责全生命周期的事实管理，reader仅负责基于筛选后的事实做推理
- 写入时抽取(s,r,v)结构化事实单元，新旧事实冲突时给旧事实标记失效状态，保留溯源信息的同时维护全局当前有效事实集合
- 检索时默认仅从当前有效事实中筛选，经BM25+稠密向量+边传播信号混合排序后取约700token相关事实喂给reader，多跳查询支持迭代桥接实体扩展检索
- 持续LoRA微调时从当前有效事实中抽取回放数据集，动态匹配新旧知识学习剂量，平衡旧知识保留与新知识学习
### 关键结果
- 1M token输入的3-hop长上下文任务：相同reader下准确率从34.4%（原始全窗口输入）提升至66.7%，超80%增益来自摄入阶段的事实抽取
- 存储历史长度从2M拓展到1B token时，准确率稳定保持82%左右，reader输入始终低于700token
- 维基百科动态修订事实查询：比朴素RAG准确率高40.4pp
- 两阶段LoRA微调：回放当前有效事实可降低遗忘率47.0pp，同时新知识学习效果提升6.7pp
- 128K窗口内检索类任务：效果与全上下文推理持平，推理成本降低29倍

**最值得记住的一句话**：单一Transformer架构无法兼顾长上下文召回、动态事实更新、持续学习的需求，结合结构化版本化存储的混合架构是性价比更高的落地路径
