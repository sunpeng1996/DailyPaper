---
title: 'LGMem: Lightweight Graph Memory for Long-Term Conversational Agents'
title_zh: LGMem：面向长会话Agent的轻量级图内存框架
authors:
- Zhipeng Zhang
- Haoran Xiong
- Yang Yang
- Junbo Wang
- Yipeng Yu
- Guoqing Chao
- Liang Yao
affiliations:
- Sun Yat-sen University
- Northwestern Polytechnical University
- Taobao & Tmall Group, Alibaba
- Harbin Institute of Technology
arxiv_id: '2612.48131'
url: https://arxiv.org/abs/2612.48131
pdf_url: https://arxiv.org/pdf/2612.48131
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 长会话Agent · 轻量图内存优化
tags:
- Conversational Agent
- Graph Memory
- Long Context
- Iterative Retrieval
- Efficiency
one_liner: 无需LLM参与构建轻量图内存，搭配反射引导迭代检索，兼顾长会话QA效果与token效率
practical_value: '- 电商客服/导购Agent落地长会话记忆时，可复用「NER+TextRank提取锚点关联原始对话」的无LLM构建方案，大幅降低离线内存构建成本，同时保留原始对话细节避免关键信息丢失

  - 长时序用户行为/对话检索场景可引入状态化反射机制，每次检索后自动判断证据缺口生成定向子查询迭代召回，相比固定top-K的RAG方案跨会话推理准确率提升明显

  - 流式用户对话/行为数据的内存更新可直接复用增量构建逻辑，新会话仅追加节点和匹配现有锚点，无需重建全量图，更新 latency 极低

  - 业务落地时反射轮次默认设为3即可达到最优精度成本比，继续增加轮次仅提升token消耗不涨精度，可直接复用该参数阈值'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
长会话Agent需要从持续增长的对话历史中召回分散、动态更新的事实，现有结构化内存方案要么依赖LLM做事实提取/摘要，构建成本高还容易丢失细粒度证据；要么单次检索无法覆盖跨会话的关联证据，准确率不足，同时直接投喂全量长上下文给LLM的成本随历史长度线性增长，且无法保证远场信息的有效利用。

### 方法关键点
- 构建阶段无LLM调用：用spaCy NER+TextRank提取实体、关键词作为锚点，关联原始对话句子、所属会话段，增量构建锚点-句子-会话段三层无关系图，保留原始文本、发言者、时间戳等全量信息
- 查询阶段分两步：先基于查询锚点激活做局部图传播，跨会话召回候选证据；再用状态化反射模块维护当前已获事实、时间信息、证据缺口，自动生成定向子query迭代检索补全缺口，直到证据足够或达到最大轮次
- 排序逻辑融合图传播得分、query-段语义相似度、时序新鲜度三个维度，平衡关联度、相关性和信息时效性

### 关键实验
在LongMemEval-S、BEAM两个长对话QA基准上测试，BEAM覆盖100K~1M token长历史：
1. LongMemEval-S搭配GPT-5.6-Luna时，比最强基线REMem-I准确率高2.5%，内存构建+访问的生成token消耗降低97.95%
2. BEAM 100K/500K/1M token场景下，比各尺度最强基线QA得分相对提升8.4%~13.3%，token消耗降低28.2%~84.5%；历史从100K涨到1M时，单query token消耗仅从16K涨到19.29K，几乎不随历史长度线性增长
3. 消融实验显示移除反射机制准确率降5.2%，移除图检索降1.5%，反射轮次3轮时达到最优精度-成本trade-off

### 核心结论
长会话内存系统可以通过「离线轻量结构化存储原始证据+在线反射引导迭代召回」的架构，同时实现效果提升和成本的数量级下降，无需依赖LLM做离线内存压缩/构建
