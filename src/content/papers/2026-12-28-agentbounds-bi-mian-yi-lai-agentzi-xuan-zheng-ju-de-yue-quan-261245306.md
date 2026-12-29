---
title: 'Don''t Let the Agent Choose the Evidence: AgentBounds for Preventing Out-of-Scope
  Actions'
title_zh: AgentBounds：避免依赖Agent自选证据的越权操作防护框架
authors:
- Sabrine Ennaji
- Daria Smirnova
- Maddie Gibbons
- Peter Garraghan
affiliations:
- Lancaster University, UK
arxiv_id: '2612.45306'
url: https://arxiv.org/abs/2612.45306
pdf_url: https://arxiv.org/pdf/2612.45306
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Agent运行时安全 · 越权操作防护
tags:
- LLM-Agent
- Runtime-Security
- Access-Control
- Authorization-Observability
- Out-of-Scope-Action
one_liner: 提出模型无关、无需LLM的运行时防护框架AgentBounds，通过独立取证消除Agent自选证据带来的安全漏洞
practical_value: '- 电商客服、订单操作类Agent的敏感工具调用（退款、退换货、优惠券发放等），不要依赖Agent检索的证据，必须由防护模块独立从后端拉取全量相关记录校验，避免因Agent漏取、选择性提取证据导致的越权

  - 敏感操作授权校验可采用三级裁决逻辑：明确授权则放行、明确违规则拦截、证据不足则转人工审核，在保证安全的前提下降低误拦截率，平衡用户体验

  - 敏感操作校验逻辑无需额外调用LLM，纯规则引擎即可实现，延迟在毫秒级，完全适配电商等高并发业务场景的性能要求

  - Agent安全防护优先从证据侧优化，比行为异常检测、语义对齐校验的准确率更高，本文中现有行为监测方案完全无法识别授权类违规'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
LLM Agent越权操作（如客服Agent违规退款、业务Agent误删生产数据）是当前落地的核心安全风险，现有防护方案要么依赖行为异常检测（无法识别流程合规但实际未授权的操作），要么依赖Agent自行选取的证据做策略校验，若Agent漏取、选择性提取有利证据，校验逻辑再准确也会放过违规操作，该证据选择漏洞此前未被量化研究。

### 方法关键点
- 定义「授权可观测性」与「证据选择缺口」：前者指监控端基于现有证据能否准确判定操作授权状态，后者指依赖Agent自选证据的校验结果与基于全量真实证据的校验结果的差异
- AgentBounds分三个核心模块：① 独立取证：拦截敏感工具调用后，直接从后端拉取该操作相关的全量属性、记录索引、原始记录，完全不依赖Agent上下文的证据；② 任务条件授权：依次做属性校验、证据完整性校验、不确定性感知裁决，输出明确通过、明确拒绝、证据不足三类结果；③ 运行时执行：通过则放行、拒绝则拦截、证据不足则转人工，支持快照校验、重复请求拦截，避免时间差攻击
- 框架模型无关，无额外LLM调用，纯规则实现

### 关键结果
在电商客服退款场景、τ2-bench航空退票场景测试，对比依赖Agent自选证据的ToolGuard风格防护、行为监测基线：诚实用户会话中36%的退款调用实际未授权，现有行为监测完全无法识别这类违规；ToolGuard风格防护的不安全放行率比AgentBounds高13.3个百分点；live测试中ToolGuard有9/144次未授权退款被放行，AgentBounds主策略下未授权放行率为0/144，延迟在毫秒级，合法请求通过率满足非劣效要求。

**最值得记住的一句话**：LLM Agent敏感操作防护的核心瓶颈往往不是校验逻辑的正确性，而是校验所依赖的证据是否完整、可信，不要让被监管的Agent自己决定校验用什么证据。
