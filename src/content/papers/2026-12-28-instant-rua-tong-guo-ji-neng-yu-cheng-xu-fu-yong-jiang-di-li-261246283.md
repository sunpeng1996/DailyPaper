---
title: 'Instant-RUA: Less Reasoning through Skill and Program Reuse'
title_zh: Instant-RUA：通过技能与程序复用降低推理开销的机器人Agent
authors:
- Kangjie Chen
- Xiangyu Li
- Boyi Sun
- Wenxuan Zeng
- Choo Sin Wai
- Dake Zhong
- Puyi Wang
- Jinlong Wang
- Dongbin Zhang
- Yu Zhang
affiliations:
- XPENG
- UCAS
- THU
- CUHK
- PKU
arxiv_id: '2612.46283'
url: https://arxiv.org/abs/2612.46283
pdf_url: https://arxiv.org/pdf/2612.46283
published: '2026-12-28'
collected: '2026-12-31'
category: Agent
direction: Agent 技能与程序复用优化
tags:
- Agent
- ProgramReuse
- SkillLibrary
- LLMAgent
- LatencyReduction
one_liner: 提出技能与程序复用的机器人Agent框架，推理速度最高提19倍，成功率从82.6%升至95.9%
practical_value: '- 可复用技能/程序库设计可迁移到电商导购Agent、客服Agent场景，将高频标准化任务（如订单查询、退换货流程）沉淀为可直接调用的模板，大幅降低LLM调用次数、延迟和成本

  - 独立局部对齐+按需调用LLM的调度策略可用于Agent化推荐系统，生成个性化搭配方案时先复用历史成功匹配的模板，仅当特征偏差超过阈值时才调用LLM生成新方案，兼顾效率和准确率

  - 在线增量更新程序库的机制可直接复用，业务系统无需重新训练模型，仅沉淀成功执行的流程片段即可逐步提升性能，适配搜索推荐系统的高频迭代需求'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有机器人Agent（RUA）通过投机解码、推理与动作并行等方式降低单轮推理延迟，但每次遇到同类任务都要从零开始规划，重复推理浪费大量算力和时间，高频重复场景下开销矛盾突出。

### 方法关键点
- 可执行记忆库：将成功执行的任务流程（包括故障恢复动作）编译为可复用程序，分为固定预训练技能库和在线增量更新库两种模式，更新库时无需修改LLM权重
- 独立接触点对齐：拆分接触点（抓取、释放、推送等关键动作）与非接触动作的空间偏移，每个接触点单独匹配新场景下的空间位置，仅调整附近关联动作，保留整体动作时序不变
- 选择性推理闭环：执行前通过特征匹配+效用预测判断是否可直接复用程序，执行中监控动作误差，仅当匹配失败或动作故障无法本地修复时才调用LLM接管

### 关键实验
在6个机器人仿真测试集共368个任务上对比Fast-RUA⋆基线：成功率从82.6%提升至95.9%，共享成功任务的推理速度平均提升8.44×，最高达19.02×；在线复用模式下（初始库为空）含首次访问总速度提升3.70×，成功率仅从95.8%微降至95.1%。

### 核心结论
熟悉的场景任务不需要全新规划，减少推理比加速推理的收益更高。
