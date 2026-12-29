---
title: 'Same Text, Different Cache: Characterizing KV Cache Interventions in LLM Agents'
title_zh: 相同文本不同缓存：LLM Agent的KV Cache干预效果量化研究
authors:
- Arya Raeesi
- Isak Olav Sjøberg
- Einar Nævdal
affiliations:
- Norwegian University of Science and Technology
- European Space Agency (ESA)
- Independent Researcher
arxiv_id: '2612.44916'
url: https://arxiv.org/abs/2612.44916
pdf_url: https://arxiv.org/pdf/2612.44916
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: LLM Agent · KV Cache 内存优化
tags:
- LLM Agent
- KV Cache
- Cache Eviction
- Inference Serving
- Context Management
one_liner: 提出LLM Agent KV Cache干预量化方法，验证删除旧工具响应缓存的低开销可行方案
practical_value: '- 电商导购Agent、多轮推荐场景的LLM服务，可直接删除已处理完成的工具返回结果（如商品检索、库存、价格查询结果）的KV Cache，仅保留Agent自身输出的历史消息缓存，能释放最多80%+的GPU内存，对后续动作的影响不足17%

  - 服务遇到内存不足触发KV Cache驱逐时，无需全量上下文重算，仅用保留的Agent历史消息做Prefill恢复，可将首Token时间（TTFT）降低最多12.7倍，动作偏移仅比全量恢复高最多15.1%，完全满足实时推荐、实时导购的低延迟要求

  - 可直接复用论文提出的单步动作相似度对比方法，在业务上线前测试不同KV Cache优化策略对Agent决策一致性的影响，避免盲上性能优化方案导致业务效果下跌

  - 落地时可选择保留最近1-4轮的工具响应缓存，即可抵消77%+的动作偏移，相比全量保留所有工具响应的方案内存开销大幅降低，适合高并发的Agent服务部署'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM Agent多轮交互过程中，工具返回内容会占用绝大多数KV Cache空间，即便Agent已完成对这些内容的处理，对应缓存仍长期占用GPU内存，极大限制了服务并发能力。现有Cache管理策略要么直接删除历史内容导致Agent动作偏移过大，要么全量保留导致内存成本过高，业界缺乏对不同KV Cache干预方式的效果量化方法，无法指导落地时的策略选型。
### 方法关键点
- 设计4组对照干预条件：无历史缓存（No-History）、仅保留Agent消息重算缓存（Recompute）、删除旧工具响应保留剩余缓存（Retain）、全量缓存（Full），分离文本、缓存、旧工具响应三类要素对动作的影响
- 提出基于动作词集合Jaccard相似度的分布距离度量方法，每个条件采样16次动作消弭随机采样误差，精准量化不同干预下的动作偏移程度
- 对比缓存被驱逐后的两种恢复方案：全量上下文重算的精确恢复、仅用可见Token的Prefill恢复，评估二者的速度与动作偏移tradeoff
### 关键实验
在SWE-bench Verified（编码任务）、BrowseComp-Plus（搜索任务）两个基准上测试3款开源Agent模型（gpt-oss-20b、Qwen3-30B、Tongyi-30B）：
- 删除占比最高达81.4%的旧工具响应缓存，动作偏移比丢失全量历史的场景低至少83.7%
- 缓存驱逐后用Prefill方案恢复，首Token时间（TTFT）最高降低12.7倍，动作偏移比全量恢复仅高最多15.1%
- 仅保留最近4轮旧工具响应缓存，即可抵消77%以上的动作偏移
### 核心结论
LLM Agent的KV Cache中仅需保留自身历史消息和最近几轮工具响应，就能以极小的动作偏移代价释放80%以上GPU内存，大幅提升推理服务的吞吐和响应速度
