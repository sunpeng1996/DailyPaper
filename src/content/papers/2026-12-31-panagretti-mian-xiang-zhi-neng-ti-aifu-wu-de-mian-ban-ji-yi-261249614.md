---
title: 'PanAgretti: A Panel-Scale Computing Substrate for Agentic AI Serving'
title_zh: PanAgretti：面向智能体AI服务的面板级异构计算基座
authors:
- Tianqi Zhang
- Jason Kong
- Ryan Baum
- Benjamin Scott
- Yuyang Wang
- Yue Pan
- Junda Chen
- Chien-Yi Yang
- Mingu Kang
- Alex Meng
affiliations:
- University of California, San Diego
- Columbia University
- University of Connecticut
arxiv_id: '2612.49614'
url: https://arxiv.org/abs/2612.49614
pdf_url: https://arxiv.org/pdf/2612.49614
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 服务计算架构与互联优化
tags:
- Agent_Serving
- LLM_Inference
- KV_Cache
- Photonic_Interconnect
- Heterogeneous_Computing
- MoE
one_liner: 提出玻璃面板级无交换机全光互联异构架构，最高实现7.7倍Agent LLM解码速度提升
practical_value: '- Agent服务调度可直接复用细粒度会话重平衡策略，按KV上下文长度做负载迁移，降低解码长尾延迟，适配电商导购Agent、多轮对话推荐等频繁工具调用的场景

  - KV cache跨节点传输可借鉴辅助节点转发设计，分散突发KV传输负载，提升TTFT SLO满足率，适合大上下文长会话的推荐类Agent部署

  - 预计算、解码资源分离的架构可落地复用，为计算密集的prefill配置通用算力、为内存密集的decode配置近存计算单元，降低MoE大模型服务的整体成本'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
Agent LLM服务需承载万亿参数MoE大模型与持久化会话KV cache，现有NVLink集群、晶圆级硅中介系统的跨节点通信瓶颈突出，MoE专家交互与KV传输占解码延迟最高达84%，传统架构的带宽与延迟性能无法匹配Agent服务多轮交互、低响应延迟的要求。
### 方法关键点
- 异构硬件架构：600mm×600mm玻璃面板集成8个prefill xPU节点、56个近存计算（NMP）decode节点，分别适配计算密集的prefill、内存密集的decode任务
- 全光互联设计：无交换机被动全光互联实现节点全互通，单节点双向总带宽达31.5TB/s；搭配路径感知功率配置，根据光通路损耗动态分配激光功率，降低激光功耗2.3倍
- 服务调度优化：辅助节点协助的会话恢复机制，条带化KV传输到多路径提升突发恢复带宽；细粒度解码迁移策略，每步解码按上下文长度重平衡会话负载，降低节点倾斜
### 关键实验
基于TraceLab Codex编码Agent trace评测，对比NVLink GPU集群、同算力NMP+NVSwitch集群、晶圆级硅中介系统3个基线：相同TTFT SLO下可承载2.1~4.0倍并发会话；解码TPOT最高比NVLink系统快7.7倍、比晶圆级系统快2.3倍；动态重平衡比基线调度策略降低平均注意力延迟最高63%。
最值得记住的结论：Agent LLM服务的性能瓶颈已从计算转向互联，面板级全光互联是突破跨节点KV传输、MoE专家交互延迟瓶颈的可行技术路径。
