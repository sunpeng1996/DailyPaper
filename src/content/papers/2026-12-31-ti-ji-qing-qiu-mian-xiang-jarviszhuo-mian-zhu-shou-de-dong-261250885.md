---
title: 'Mentioned Is Not Requested: An Action Gate for the JARVIS Desktop Assistant'
title_zh: 提及≠请求：面向JARVIS桌面助手的动作执行门控模块
authors:
- Ch ASV Raghavendra Rao
- Yashwanth Devavarapu
- Rakshitha Ireddi
affiliations:
- VIT-AP University
- Independent Researcher
- Amazon
arxiv_id: '2612.50885'
url: https://arxiv.org/abs/2612.50885
pdf_url: https://arxiv.org/pdf/2612.50885
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent安全 · 工具调用风险控制
tags:
- Tool Calling
- Agent Safety
- Intent Recognition
- Guardrail
- LLM Agent
one_liner: 给Agent加独立于路由层的轻量动作门控，将非请求指令误执行率从2.8%-25.4%降至1.6%-2.7%
practical_value: '- 做Agent工具调用防护可直接复用该轻量架构：在路由层与执行层之间加独立门控，无需修改原有路由逻辑，仅需给每个工具标注风险等级，额外让路由返回「用户是否当前请求执行该工具」的布尔值即可，单请求开销仅0.12ms，完全不影响线上性能

  - Agent评估必须补充负向测试集：除了正向请求准确率，还要覆盖否定、撤回、假设、陈述、操作咨询、比喻6类非请求指令，避免自有benchmark满分但上线误操作率极高的问题

  - 高风险工具（如电商自动下单、自动发券、自动改价）无论路由判断结果如何，门控必须从代码层面强制二次确认，不能仅靠prompt约束大模型，从底层避免幻觉或prompt注入导致的资损'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM Agent已落地到设备控制、业务操作等场景，现有意图识别、工具调用方案仅解决「匹配到什么工具」的问题，未区分「用户是否真的要立即执行」：比如用户问“怎么关蓝牙”助手直接关蓝牙、用户说“锁屏等下别”仍执行锁屏，这类误操作在桌面场景可能导致文档丢失、误发消息，在电商/广告场景可能引发资损，现有方案误执行率最高可达25.4%，风险极高。

### 方法关键点
- 新增独立动作门控层，位于路由层与工具执行层之间，不侵入原有路由逻辑，输入包含原始query、路由匹配工具、工具风险等级，以及两类信号：① LLM路由的self-report（在原有prompt中加一行判断规则，输出「用户是否当前请求执行」的布尔值，规则型路由无该信号）；② 手写规则匹配的5类非请求措辞特征（否定、撤回、假设、咨询、陈述）
- 决策逻辑：低风险工具直接执行；所有信号均判定为非请求则仅返回对话回复不执行；高/ critical风险工具或信号存在冲突时，强制向用户二次确认

### 关键实验结果
- 数据集：1088条未见测试集，其中563条为非请求指令，覆盖人写和LLM生成的6类非请求场景
- 对比基线：原生JARVIS规则路由、Claude Haiku、Claude Sonnet、Gemini Flash三款LLM路由的原生工具调用效果
- 核心数字：加门控后，三款LLM的误执行率从2.8%/6.2%/25.4%分别降至1.6%/2.7%/2.5%，正确请求率无显著下降，高风险工具100%触发确认无漏网

> 最值得记住的一句话：工具匹配正确≠需要执行，Agent的安全规则必须有代码层面的硬逻辑兜底，不能完全依赖大模型的prompt约束
