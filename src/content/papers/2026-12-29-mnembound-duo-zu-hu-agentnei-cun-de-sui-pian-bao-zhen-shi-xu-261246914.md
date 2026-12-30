---
title: 'MnemBound: Fragment-Faithful, Event-False Recall in Multi-Tenant Agent Memory'
title_zh: MnemBound：多租户Agent内存的碎片保真事件虚假召回研究
authors:
- Aditya Jain
- Anmol Pandey
- Liang Chen
affiliations:
- University of Warwick
- University of Hertfordshire
arxiv_id: '2612.46914'
url: https://arxiv.org/abs/2612.46914
pdf_url: https://arxiv.org/pdf/2612.46914
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: Agent 多租户内存安全管控
tags:
- Agent
- MultiTenant
- MemorySecurity
- RAG
- Provenance
- LLMSafety
one_liner: 定义多租户Agent内存特有的跨边界事件伪造漏洞，发布MnemBound基准验证管控方案效果
practical_value: '- 多租户SaaS类Agent（如电商统一客服、商家运营助手）必须优先落地检索层的租户边界隔离，该方案可100%消除跨租户信息拼接风险，效果远好于prompt优化、内容分块展示等软措施

  - 多租户RAG系统的可信度校验不能仅做单片段溯源，必须追加「单事件所有支撑片段是否属于同一租户/同一会话边界」的校验规则，可参考BCESV的校验逻辑，避免跨租户信息拼接引发的客诉、数据合规问题

  - 做多租户Agent审计能力时，不要仅依赖不透明的片段溯源ID，需内置可信的边界共属查询接口，无需暴露租户ID仅返回两个片段是否同属一个边界即可，兼顾安全与隐私

  - 谨慎prompt、按租户分块展示内容等软措施对跨边界信息拼接的防控效果不足2%，不可作为多租户Agent安全的核心防线'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有多租户Agent内存系统的安全管控仅停留在片段级访问控制与溯源，忽略了多段合法授权片段跨边界拼接后生成虚假事件的风险：比如托管安全服务商的Agent可能将A客户的正常主机访问片段与B客户的勒索事件片段拼接，伪造出A客户遭勒索的虚假结论，每个片段溯源均合法，但整体事件完全不存在，这类漏洞是现有RAG一致性校验、溯源机制完全无法检测的盲区。
### 方法关键点
- 明确定义「碎片保真、事件虚假」召回的安全问题，判定规则为：支撑单个事件的片段来自2个及以上租户边界即判定为边界失效
- 发布MnemBound基准：生成包含10个租户、5k条事件、25k个片段的多租户SOC仿真数据集，构造跨边界陷阱探针，覆盖共享IP、CVE、威胁特征等常见跨租户关联场景
- 对比4类检索配置：边界隔离检索、租户感知TopK检索、无过滤共享索引检索、跨租户摘要合并检索，同时测试谨慎prompt、分块展示两类软防护的效果
- 提出BCESV事后校验方案，对比仅用不透明溯源ID、可信边界共属信号、辅助特征推断三类校验模式的效果
### 关键结果
测试Qwen3-30B MoE、Mistral-24B两个开源指令微调模型，共生成14400条回复：边界隔离检索的跨边界虚假事件召回率为0；无过滤跨边界检索的虚假事件召回率达99.1%；谨慎prompt、按租户分块展示两类软措施几乎无防控效果，仅能提升缺失证据时的拒答率，对跨边界拼接的失效召回率仅下降不到2%。仅用不透明溯源ID的校验会100%误判合法多片段事件，而基于可信边界共属信号的校验准确率达100%。
### 核心结论
多租户Agent的安全不能只停留在片段级管控，「检索层边界隔离优先、事件级跨边界校验兜底」是目前唯一有效的防控方案。
