---
title: 'SuperMem: Omni-Native Super-Hypergraph Memory for LLM Agents'
title_zh: SuperMem：面向LLM Agent的全模态原生超超图记忆框架
authors:
- Haoran Luo
- Yifan Zhu
- Mohan Zhu
- Kaiwen Xue
- Fangyu Hao
- Yu Feng
- Luu Anh Tuan
affiliations:
- Nanyang Technological University
- Beijing University of Posts and Telecommunications
- VinUniversity
- China Mobile Research Institute
arxiv_id: '2612.51000'
url: https://arxiv.org/abs/2612.51000
pdf_url: https://arxiv.org/pdf/2612.51000
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 长时全模态记忆优化
tags:
- LLM Agent
- Long-term Memory
- Multimodal
- Hypergraph
- Memory Consolidation
one_liner: 提出全模态原生双层超超图Agent记忆架构，无额外LLM调用，平均领先最强基线9.5分
practical_value: '- 跨模态召回可直接复用「分模态独立中位数阈值+高于阈值加分」策略，解决多模态RAG、短视频/图文推荐中模态gap导致的优质多媒体内容排序靠后问题

  - 无额外LLM调用的保守合并更新规则，可用于电商用户行为记忆库、商品内容库更新，仅标记过时内容不删除，既避免冗余存储又支持历史数据回溯

  - 双层超图存储结构可迁移至多模态用户兴趣建模、直播/商品专辑内容组织：单条内容（文本+关联多媒体）为一级超边，同场景/同会话内容为二级超边，召回时先匹配场景再匹配单条内容提升效率'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有LLM Agent长时记忆存在三类核心痛点：存储层面模态坍缩，超结构记忆仅保留多媒体的文本摘要丢失原生信息；召回层面模态gap，文本查询与多媒体的相似度普遍低于无关文本，导致优质多媒体内容排名靠后；更新层面冗余与误删并存，重复内容占用大量存储，删除过时内容易丢失有效证据，重复写入还会大幅拉低召回精度。

### 方法关键点
- 存储层：设计双层全模态原生超超图，一级超边绑定单条记忆单元的文本与所有原生多媒体节点，二级超边将同一会话/流的所有一级超边嵌套为episode，写操作无需额外LLM调用
- 召回层：联合跨模态打分机制，每个模态单独计算与查询的相似度，仅对高于该模态当次查询中位数的得分给予额外加权，同时设置充足度门限，得分低于阈值时不返回任何结果避免误导LLM，召回时返回整个超边的所有原生内容而非仅文本
- 更新层：保守合并策略，重复内容直接合并计数，修订内容仅标记旧版本过时不删除，查询含时间线索时仍可召回历史版本

### 关键结果
在9个文本、多模态、全模态基准数据集上，对比Mem0、MemGPT、V-Mem等13个主流记忆基线，在GPT-OSS 20B、Qwen3.7 Flash、Gemini 2.5 Flash Lite三个冻结backbone上均取得最优性能，平均领先最强基线9.5分（p<1e-8）；8次重复写入场景下，无合并的存储R@5下降26.4，SuperMem召回精度无损失且存储大小不变。

最值得记住的一句话：原生多模态信息绑定+模态独立阈值召回+无LLM的保守合并，是全模态Agent记忆兼顾性能、成本、鲁棒性的核心路径
