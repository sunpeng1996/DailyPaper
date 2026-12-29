---
title: 'Separating Deterministic and Probabilistic Tool Calls: Enforced Controls for
  Agentic Systems in Model-Risk-Regulated Environments'
title_zh: 受模型风险监管环境下Agent系统确定性/概率工具调用分离的强制控制架构
authors:
- Gopi Balasingam
affiliations:
- Manulife
arxiv_id: '2612.45209'
url: https://arxiv.org/abs/2612.45209
pdf_url: https://arxiv.org/pdf/2612.45209
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Agent系统合规管控 · 工具调用隔离
tags:
- Agent_Control
- Tool_Calling
- Model_Risk
- Taint_Tracking
- Regulated_AI
one_liner: 提出D/E/P三类工具调用分离架构，代码层强制管控Agent操作，无需依赖LLM指令依从性
practical_value: '- 对于电商营销Agent、智能客服等涉及资金计算、券发放等确定性逻辑的场景，可直接复用D/P工具拆分思路：把满减计算、库存校验等逻辑封装为哈希固定的D工具，LLM仅能调用不能修改，避免幻觉导致资损

  - 可直接借鉴污点传播机制：所有LLM生成内容、概率排序/召回结果标记为污点，必须经过确定性敏感词检测、合规校验等D规则清洗后才能流入下游业务链路

  - 高风险业务场景不要仅依赖prompt约束LLM行为，必须在代码层做网关校验：仅允许LLM调用已注册工具，拒绝未授权操作，可规避prompt注入、模型版本迭代导致的合规风险

  - 可复用无模型回放机制：全链路留痕工具调用请求、参数、结果，出现问题时跳过LLM直接复现执行路径，降低排查成本，满足审计要求'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
当前Agent框架多由LLM直接生成、选择、执行代码，概率性模型输出无法满足受监管场景下结果可复现、可验证的要求；仅靠prompt指令约束LLM行为的方案不稳定，容易被prompt注入、模型版本变化等因素突破，无法满足模型风险监管要求。

### 方法关键点
- 将工具调用分为三类：D（确定性，仅依赖入参和固定代码，结果可复现）、E（外部调用，依赖外部系统返回，需快照留存才可复现）、P（概率性，涉及LLM、排序模型等输出，结果不可控）
- LLM仅能输出由已注册工具ID和可信字段引用组成的执行计划，不能直接传递字面量参数到业务链路；所有计划由代码网关校验，仅允许调用哈希固定、已审批的D/P/E工具
- 引入污点追踪机制：所有P工具输出默认带污点，必须经过注册的D校验器校验通过后才能进入确定性业务逻辑，网关直接拒绝带污点的最终输出
- 全链路生成HMAC认证的决策记录，所有D类调用可跳过LLM直接回放复现，满足审计要求

### 关键结果
- 任务评测：60个episode，基线方案准确率100%，所提方案准确率85%，所有成功案例的决策记录都可无模型回放，失败案例均为路由错误直接进入人工队列，无错误输出
- 变更控制实验：128个episode，无管控时违规率37.5%，仅靠指令管控时违规率15.6%，加强制管控后所有23次违规尝试全部被阻断，违规率为0
- 大模型对比：1920个episode，小模型仅靠指令管控时违规率11.5%，大模型仅靠指令管控时违规率为0；加强制管控后所有223次违规尝试全部被阻断，违规率<0.8%

### 核心结论
受监管场景下的Agent管控要「强制，不要 instruct」，代码层的强制管控永远比依赖LLM的指令依从性可靠。
