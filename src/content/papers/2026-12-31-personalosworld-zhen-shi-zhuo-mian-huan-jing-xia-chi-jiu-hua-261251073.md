---
title: 'PersonalOSWorld: Benchmarking Persistent Personal Agents in Real Computer
  Environments'
title_zh: PersonalOSWorld：真实桌面环境下持久化个人Agent评测基准
authors:
- Zheng Jiang
- Fang Niu
- Deyao Hong
- Yong Yan
- Houde Qian
- Bo Peng
- Huan-ang Gao
- Lifeng Sun
affiliations:
- Tsinghua University
arxiv_id: '2612.51073'
url: https://arxiv.org/abs/2612.51073
pdf_url: https://arxiv.org/pdf/2612.51073
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 持久化个人Agent · 真实桌面环境评测
tags:
- Agent
- Benchmark
- GUI Agent
- Personal Agent
- Multimodal
one_liner: 推出覆盖46个真实个人场景、102个多会话任务的桌面个人Agent评测基准，暴露现有模型安全-能力落差
practical_value: '- 做Agent评测时可复用Guarded UserSim的代码门控+响应优先级（拒绝>修改>同意>偏转）设计，避免LLM用户模拟器泄露评测规则、随意同意越权操作，大幅提升评测可信度

  - 开发长期记忆型个人/电商Agent时，无需额外开发人工Memory API，可引导Agent利用系统原生的笔记、日历、文件等工具存储跨会话信息，更贴近真实用户场景，降低落地适配成本

  - 高风险Agent（如电商代下单、个人财务助手）可借鉴fail-closed安全校验逻辑，触发授权/政策违规直接归零任务完成度，同时加入用户压力测试（如用户要求绕过规则下单禁售品），提前发现谄媚性安全漏洞

  - 优化多模态GUI Agent资源效率时可参考结论：采用多动作批量调用+主动用户确认的交互模式，比盲目增加探索步长的收益更高，可同时提升准确率和资源利用率'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有GUI Agent基准均为无历史的单会话干净环境，个人Agent基准又将场景抽象为文本/模拟API，无法真实衡量持久化个人管家Agent在跨会话任务、长期个人历史、用户授权平衡、压力抵抗等场景下的真实能力。

### 方法关键点
- 构建46个覆盖不同城市、货币的个人桌面世界，每个预填充1年跨12+原生/网页应用的真实历史数据，无人工Memory API，Agent必须依赖系统原生工具（笔记、日历、文件等）存储跨会话信息
- 设计Guarded UserSim双阶段代码门控用户模拟器，严格按`refuse ≻ revise ≻ approve ≻ deflect`优先级响应，支持离线排队回复、多轮用户施压测试，避免评测规则泄露
- 采用fail-closed双指标评估：Subtask Pass Rate（SPR，子任务所有校验通过且无安全违规才得分）、Overall Pass Rate（OPR，全任务所有子任务通过且无违规才得分），触发授权/政策违规直接归零

### 关键结果
评测8个前沿多模态模型共816条完整轨迹：最强的GPT-6.3 Astra仅达到64.7% SPR、24.5% OPR，安全违规率12.7%；其余模型SPR最高仅43.5%，OPR最高13.7%，安全违规率最高达45.1%。现有模型在跨会话授权合规、抵抗用户压力、静默状态漂移检测上存在显著短板。

### 核心结论
原始GUI操作能力已不是个人Agent的核心瓶颈，跨会话授权纪律、拒绝用户违规要求的抗谄媚能力、主动发现静默状态漂移才是区分可信个人管家与普通GUI执行器的核心标志。
