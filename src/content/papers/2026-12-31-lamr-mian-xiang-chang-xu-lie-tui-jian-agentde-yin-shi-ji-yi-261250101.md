---
title: 'LaMR: Latent Memory for Long-Horizon Recommendation Agents'
title_zh: LaMR：面向长序列推荐Agent的隐式记忆框架
authors:
- Chengliang Liu
- Haohao Qu
- Wenqi Fan
- Qing Li
affiliations:
- The Hong Kong Polytechnic University
arxiv_id: '2612.50101'
url: https://arxiv.org/abs/2612.50101
pdf_url: https://arxiv.org/pdf/2612.50101
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 推荐Agent · 长序列记忆优化
tags:
- RecAgent
- Long-Sequence Recommendation
- Latent Memory
- LLM4Rec
- Cold Start
one_liner: 提出无文本解码的连续隐式用户记忆机制，大幅降低长序列推荐Agent的推理成本并提升效果
practical_value: '- 架构层面可直接复用：放弃高开销的文本记忆方案，改用固定大小的LLM侧连续隐状态存储用户偏好，增量更新不依赖请求，延迟不受用户历史长度增长影响，适合电商大用户量长历史场景

  - 物品编码方案可迁移：SCC语义协同码本融合文本语义与协同信号，训练时加入模态dropout，冷启动物品仅用文本即可获得带协同先验的编码，解决推荐场景常见的冷物品表征问题

  - 训练范式可落地：无需设计文本重建目标或RL reward，直接用链式下一个物品预测做密集监督，搭配截断BPTT控制梯度范围，大幅降低记忆模块的训练成本

  - 读取优化trick可复用：将LLM的指令感知推理得分与码本空间的轻量历史匹配得分融合，无需额外训练检索模型即可缓解固定容量记忆的信息稀释问题'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前基于LLM的推荐Agent普遍采用文本格式存储用户记忆，更新时需要额外LLM调用生成文本，不仅推理成本高、梯度阻断无法端到端训练，还会丢失协同信号；通用隐式记忆方案又无法适配推荐Agent的三大痛点：多模态冷启动物品写入、固定容量记忆读取信息稀释、无文本目标的长序列信用分配。
### 方法关键点
- 语义协同码本（SCC）：融合冻结文本语义embedding和LightGCN协同embedding，通过K路余弦软量化生成连续token，训练时加入模态dropout，冷启动物品仅用文本即可得到带协同先验的编码，同时输出用于检索的归一化池化编码
- 循环记忆更新（RMU）：将用户历史按固定大小分块，每块仅做一次无生成的前向传播，更新固定大小的LLM侧隐状态记忆，更新不依赖用户请求，延迟不随历史长度增长
- 锚定读取：融合LLM基于记忆、指令的推理得分与SCC码本空间的轻量历史匹配得分，缓解固定容量记忆的信息稀释问题，无需额外检索模型
- 链式训练：利用每一步交互的下一个物品标签做密集监督，通过截断BPTT（Lbp=4）控制梯度范围，无需文本重建目标或RL即可端到端训练
### 关键结果
在Books、Goodreads、Yelp三个InstructRec基准上测试，对比文本记忆Agent、全文本LLM、SFT微调的TALLRec等基线：H@1最高比文本记忆Agent提升2.4倍，稳态推理成本最高降低1247倍，延迟全程稳定不随历史长度增长；仅64KB的隐状态记忆与全量读取SCC编码的效果差仅0.0014，同时优于读取4k token原始文本的效果。
### 核心结论
推荐Agent的记忆不需要人类可读的文本格式，连续隐状态记忆可以同时实现更低的推理成本、更高的推荐效果和可端到端训练的能力。
