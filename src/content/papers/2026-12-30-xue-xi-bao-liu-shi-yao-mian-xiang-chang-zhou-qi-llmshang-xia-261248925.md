---
title: 'Learning What to Keep: Online Semantic Retention for Long-Horizon LLM Contexts'
title_zh: 学习保留什么：面向长周期LLM上下文的在线语义留存方法
authors:
- William Watson
- Nicole Cho
affiliations:
- Carnegie Mellon University
- Independent
arxiv_id: '2612.48925'
url: https://arxiv.org/abs/2612.48925
pdf_url: https://arxiv.org/pdf/2612.48925
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 长上下文内存管理优化
tags:
- LLM Agent
- Memory Retention
- Context Compression
- Hindsight Learning
- Slate Optimization
one_liner: 提出SAVOR在线语义留存策略 跨多基准优于启发式与零样本LLM内存评分器
practical_value: '- 电商导购Agent、用户历史兴趣建模场景可复用SAVOR的slate-aware评估逻辑，避免独立打分忽略兴趣点的关联依赖，提升有限上下文下的历史信息留存率

  - 可借鉴单步后见成对偏好学习范式，不需要标注未来任务的显式标签，用会话结束后的回溯数据即可训练内存保留策略，降低标注成本

  - 低算力场景可直接复用8-12ms CPU推理的轻量实现，替代调用大模型做内存筛选的方案，大幅降本提效

  - 长周期用户兴趣召回场景可参考SAVOR的gatekeeping/curation自适应机制，根据用户兴趣密度动态调整信息准入/淘汰策略'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
长周期运行的LLM Agent会持续累积交互历史，但活跃上下文窗口容量有限。现有方案多聚焦已知任务时的RAG召回，无法在未来任务未知的前提下提前决策信息的留存/淘汰；固定启发式规则（FIFO、MMR等）在不同场景下表现波动极大，缺乏通用可靠的上下文留存策略。
### 方法关键点
- 定义在线语义留存范式：固定内存预算下，新记忆到达时仅可基于历史观测决策淘汰旧记忆或拒绝新记忆，目标是最大化最终留存记忆对未来未知任务的全支持覆盖率（任务所需所有记忆都留存才算覆盖）
- 设计SAVOR策略：用排列等变Set Transformer对候选记忆集合做上下文编码，对每个淘汰动作对应的剩余记忆slate整体打分，避免独立打分忽略记忆间的关联依赖
- 采用单步后见偏好训练：会话结束后用未来任务数据回溯构造每个候选淘汰动作的支持率得分，基于Bradley-Terry模型做成对偏好排序学习，推理时无需访问未来信息
- 加入分位数辅助损失捕捉后见得分的分布差异，训练时对所有候选淘汰动作做排序监督，缓解参考状态与实际部署状态的分布偏移
### 关键实验结果
在LoCoMo、PersonaMem-v2、PerLTQA三个长上下文内存基准测试，对比FIFO、LIFO、MMR等启发式规则、零样本Gemini评分器；SAVOR-Joint跨三基准分别填补随机策略到Oracle性能gap的37.8%、39.3%、59.4%，比最优启发式分别高19.3、1.6、23.2个百分点，比最优Gemini评分器分别高14.1、2.9、79.6个百分点，单步决策CPU推理仅需8-12ms。
### 核心结论
长上下文内存保留的核心不是给单条记忆打独立重要性分，而是评估淘汰该记忆后剩余集合对未来未知任务的整体支持能力，离线匹配参考策略的准确率不代表闭环运行的实际效果。
