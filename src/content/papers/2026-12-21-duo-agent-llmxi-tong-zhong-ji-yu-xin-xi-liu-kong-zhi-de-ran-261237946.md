---
title: 'Beyond a Single Agent: Information-Flow Control Against Prompt Infection in
  Multi-Agent LLM Systems'
title_zh: 多Agent LLM系统中基于信息流控制的Prompt感染防御方法
authors:
- Marlena Flüh
- Tolga Erdönmez
- Johannes Lohmöller
- Soo-Yon Kim
- Sandra Geisler
- Daniel Truhn
- Klaus Wehrle
- Jan Pennekamp
affiliations:
- Communication and Distributed Systems, RWTH Aachen University
- Data Stream Management and Analysis, RWTH Aachen University
- Diagnostic and Interventional Radiology, RWTH Aachen University Hospital
- Center for Computational Life Sciences, RWTH Aachen University
arxiv_id: '2612.37946'
url: https://arxiv.org/abs/2612.37946
pdf_url: https://arxiv.org/pdf/2612.37946
published: '2026-12-21'
collected: '2026-12-26'
category: MultiAgent
direction: 多Agent系统 · Prompt安全防护
tags:
- MultiAgent
- PromptInjection
- InformationFlowControl
- LLM Security
- Benchmark
one_liner: 提出跨Agent信息流控制框架MASIF与多Agent Prompt感染基准Massette，将攻击成功率降至0.6%以下
practical_value: '- 业务搭建多Agent电商导购/智能客服系统时，可复用MASIF的全局变量存储+污点追踪设计，跨Agent传递用户输入、第三方商家内容等不可信数据时用opaque引用而非明文，避免prompt污染从低权限客服Agent扩散到高权限订单、支付Agent

  - 多Agent通信可采用信任分级机制：内部可信Agent之间直接传引用，对接外部第三方Agent、用户输入入口时增加schema强制边界，仅返回布尔、枚举、数值等安全类型，所有自由字符串封装为不可信引用，在保障协作效率的同时阻断注入传播

  - 做多Agent业务系统安全评测时，可复用Massette基准的设计思路，按payload跨Agent跳数设计攻击用例，覆盖从低权限入口到高权限核心Agent的全链路入侵场景，提前规避越权操作、数据泄露风险'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有单Agent Prompt注入防御（如FIDES）无法适配多Agent场景：若默认跨Agent消息可信，注入payload会通过正常协作跨Agent传播（即Prompt感染），触发越权操作、数据泄露；若全部标为不可信，又会完全阻断合法协作，而多Agent系统已在电商、医疗、金融等敏感场景大规模落地，该风险直接影响业务安全。
### 方法关键点
- 全局变量存储：所有不可信内容存为全局唯一opaque引用，仅暴露类型、长度等元数据，跨Agent传递时不解密明文，从架构层面避免payload进入可信Agent的特权上下文
- 全局污点追踪：统一维护全系统的完整性、保密性标签，标签随引用跨Agent同步流转，每次工具调用前统一校验权限，不符合要求的操作直接拦截
- 信任差异化通信：可信Agent之间直接传递引用，保障协作效率；与不可信Agent交互时增加schema强制边界，仅返回布尔、枚举、数值等低容量安全类型，自由字符串全部封装为新的不可信引用
### 关键实验
基于新提出的Massette多Agent Prompt感染基准（覆盖医疗、办公、旅行3个场景，73个合法任务、20个跨1-4跳的攻击用例），在Gemma-4-31B、Qwen3.6-27B、GPT-OSS-120B三个开源LLM上测试：
- 无防御基线攻击成功率最高达61.2%，MASIF将攻击成功率最高压至0.6%，增加工具参数完整性校验规则后可降至0
- 相比将所有跨Agent消息标为不可信的保守FIDES方案，MASIF在医疗场景的合法任务成功率从1.9%提升至62.9%，仅损失3-27个百分点的干净效用
### 核心结论
多Agent系统的Prompt感染防御核心是从架构层面避免不可信payload进入可信Agent的特权上下文，而非依赖LLM自身区分指令与数据
