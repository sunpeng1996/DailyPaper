---
title: 'Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting
  on Evolving User Intent'
title_zh: 面向动态用户意图的交互Agent基准与SHINE多角色执行框架
authors:
- Geyi Fan
- Yuji Wang
- Yi Su
- Tong Zhang
- Shilin Ma
- Mu Lin
- Peilang Zou
- Yansong Tang
affiliations:
- Tsinghua Shenzhen International Graduate School, Tsinghua University
arxiv_id: '2612.37610'
url: https://arxiv.org/abs/2612.37610
pdf_url: https://arxiv.org/pdf/2612.37610
published: '2026-12-22'
collected: '2026-12-28'
category: Agent
direction: Agent 动态意图非重置任务交互
tags:
- Interactive Agent
- Evolving Intent
- Task Switching
- VLA
- Time-indexed Memory
- Benchmark
one_liner: 提出非重置任务切换基准Talk2Switch与多角色共享时序记忆的交互式Agent框架SHINE
practical_value: '- 会话推荐、直播间实时交互等动态用户意图场景可复用多角色Agent（意图理解/规划/校验/恢复）+时序记忆架构，解决长上下文推理混乱问题

  - 非重置任务双评估指标（目标完成率+约束满足率）可迁移到用户中途改偏好的满意度评估，覆盖用户过程类要求（如“先退刚加购的A再推B”）

  - 递归自优化（RSI）数据采集pipeline可复用在冷启动任务样本生成，通过失败反馈迭代修正采集逻辑，大幅降低标注成本

  - 时间索引记忆模块可迁移到会话推荐的历史状态回溯，解决用户指代历史交互内容的语义grounding问题'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有视觉-语言-动作（VLA）机器人系统默认用户意图固定，无法处理执行过程中用户的语音修改、查询、暂停等交互；现有任务切换方案仅支持文本输入，未结合语音交互、历史上下文与物理约束，也缺乏统一的评估基准，无法覆盖真实交互中的动态意图需求。

### 方法关键点
- 提出Talk2Switch基准：包含1540个非重置任务切换案例的LIBERO-Goal-Switch，以及370个语音交互案例的Audio-Switch，定义三类评估指标：Target SR（目标完成率）、Instr. SR（指令完全满足率，含约束校验）、Inter. SR（交互成功率）
- 提出SHINE多角色Agent框架：拆分意图理解、规划、校验、恢复4个专用Agent，共享时间索引的场景记忆，内置版本化任务管理器区分当前/待办任务，支持约束校验与错误恢复
- 设计递归自优化（RSI）数据采集pipeline：通过失败反馈迭代修正采集逻辑，自动生成非重置任务的标注样本，用于VLA执行器微调

### 关键结果
- 在LIBERO-Goal-Switch上，基于微调π0.5执行器的SHINE较原始π0.5的Instr. SR绝对提升63.83%
- 在Audio-Switch上，SHINE较ASR+Agent基线的Inter. SR绝对提升41.19%
-  ablation实验显示，多角色分工较单Agent架构Instr. SR提升11.36%，时序记忆较原始历史检索提升9.16%

处理动态用户意图时，除了最终目标完成度，必须显式建模用户提出的过程约束与历史指代，才能显著提升交互满意度。
