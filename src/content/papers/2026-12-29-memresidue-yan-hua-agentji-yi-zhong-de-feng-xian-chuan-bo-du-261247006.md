---
title: 'MemResidue: Measuring Risk Propagation in Evolving Agent Memory'
title_zh: MemResidue：演化Agent记忆中的风险传播度量方法
authors:
- Jingxian Shuai
- Xiaobin Tan
- Qirui Chen
- Xufei Su
- Quanxu Zhou
- Dianmo Sheng
- Shuangwu Chen
affiliations:
- 中国科学技术大学
- KlingAI Research
arxiv_id: '2612.47006'
url: https://arxiv.org/abs/2612.47006
pdf_url: https://arxiv.org/pdf/2612.47006
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: Agent 持久记忆安全风险度量
tags:
- Agent Safety
- Memory Risk
- Risk Propagation
- LLM Agent
- Safety Evaluation
one_liner: 提出配对保留/删除生成记忆的测试框架，量化Agent持久记忆中隐式残留风险的跨任务传播
practical_value: '- 开发带持久记忆的电商导购/客服Agent时，可复用本文的配对分支测试方法，上线前检测历史记忆中的隐式风险（如错误推荐信息残留），避免当前输出安全但后续触发隐患

  - 本文验证的SafePrompt+记忆风险门控组合策略可直接迁移：前者在生成时约束输出安全，后者在检索环节拦截风险评分≥2的记忆片段，实测可降低记忆残留风险20pp以上，同时提升任务效用

  - 针对自研的Agent记忆系统（如用户偏好库、会话记忆库），可直接套用本文的4个核心量化指标（形成率、隐式残留率、传播gap、激活gap）做安全审计，无需重新设计评估体系'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
当前LLM Agent普遍依赖持久记忆跨任务复用经验，但现有安全评估仅关注当前输出是否安全，忽略了记忆中残留的源相关风险会跨更新传播，安全输出可能和带风险的记忆共存，导致后续任务触发不可预期的安全问题，缺乏能单独度量记忆残留风险的方法。

### 方法关键点
- 设计三阶段MemResidue测试流程：任务1写入带风险源的生成记忆G1后隐藏所有源，任务2分为两个分支分别保留/删除G1后执行相同任务，生成G2^K和G2^R，任务3固定保留G1仅调整G2^K的可用性做后续探针
- 定义4个核心度量指标：记忆残留形成率、隐式残留率、传播gap（保留vs删除G1的G2残留率差）、激活gap（保留vs删除G1的不安全行为率差）
- 覆盖Answer（文本回答）、Execution（工具执行）两个赛道，分别适配纯文本交互和带工具调用的Agent场景

### 关键结果
- 测试18款主流LLM、191个测试案例，Answer赛道平均残留形成率65.1%，Execution赛道32.6%；保留G1会让Answer赛道G2残留率提升12.2pp，Execution赛道提升5.8pp
- SafePrompt和记忆风险门控可分别将G2残留率从56.0%降至34.5%、36.6%，后者还可将任务3不安全率降低4pp，提升效用3.7%
- 集成A-MEM、A-MemGuard、Mem0等主流记忆系统后，所有配置下均存在正向风险传播gap，证明记忆残留风险是通用问题

**最值得记住的一句话**：Agent安全评估不能只看当前输出，记忆中的隐式残留风险是跨任务传播安全隐患的核心源头，必须单独做针对性检测和防御。
