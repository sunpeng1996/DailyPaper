---
title: 'SMARTool: Structured Memory-Augmented Retrieval for Realistic Multi-Turn Tool
  Selection'
title_zh: 面向真实多轮工具选择的结构化记忆增强检索框架SMARTool
authors:
- Guancen Li
- Kailong Wang
- Ling Shi
- Yongxin Zhao
affiliations:
- East China Normal University
- National University of Singapore
- Nanyang Technological University
arxiv_id: '2612.42692'
url: https://arxiv.org/abs/2612.42692
pdf_url: https://arxiv.org/pdf/2612.42692
published: '2026-12-26'
collected: '2026-12-29'
category: Agent
direction: 多轮Agent 结构化记忆工具检索优化
tags:
- Tool-Selection
- Multi-Turn Agent
- Memory-Augmented Retrieval
- Counterfactual Learning
- LLM Agent
one_liner: 提出结构化记忆单元与反事实效用学习框架，大幅提升多轮场景工具检索准确率
practical_value: '- 多轮对话场景下上下文选择放弃纯语义相似度/最近轮规则，可复用反事实效用学习思路，以对下游召回的实际贡献为监督信号训练轻量选择器，尤其适配大工具库、高相似工具的工业场景

  - 可借鉴结构化记忆拆分方法，将多轮交互拆分为用户utterance、API调用、API返回三类独立可选的带类型记录单元，保留结构信息的同时降低上下文冗余，效率优于整段截断/整轮选择

  - 工具检索压力测试可复用混淆工具生成方案，为现有工具生成语义相似但功能不可替代的兄弟工具，更真实模拟工业界大工具库竞争场景，提前暴露模型短板

  - 工业落地优先选K=1的小上下文预算方案，该框架在单条记忆下效果远超语义排序方案，无需修改下游现有检索pipeline，可直接作为前置模块零成本迁移'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
多轮工具调用场景下用户当前请求常省略历史已有的约束信息，工具检索需依赖全上下文，但现有方法要么用query改写带来额外latency，要么粗粒度选择整轮上下文冗余度高；且语义相似度排序的假设在长噪声历史+大量相似工具的真实场景下失效，和query语义接近的历史记录反而可能将检索引向错误工具，现有基准的短历史、易区分工具设置又掩盖了这一缺陷。

### 方法关键点
- 结构化样本构建：将多轮交互拆分为用户 utterance、API 调用、API 返回三类独立可选的带类型记录单元，避免上下文冗余和结构信息破坏
- 压力测试语料构建：为原有16427个工具生成6929个语义相似但功能不可替代的兄弟工具，组成23356个工具的混淆库，放大历史记录的效用信号
- 反事实效用学习（CUL）：用冻结教师模型对比加入单条记录前后的金标工具召回变化，为每条记录打正负效用标签，蒸馏到轻量选择器；训练结合点wise回归和pairwise排序损失，优化有限预算下的记录排序

### 关键实验
在Mem2ActBench、BFCL、MTU-Bench、T1数据集上对比纯query、最近轮、BM25、语义重排器等baseline，用BGE、E5两个冻结检索器验证：域内Recall@10从纯query的44.46提升到49.58，仅用2.55条记录，比最近3轮的42.22高7.36点；T1数据集单条记录预算下，平均Recall@10达40.74，比最强语义重排器高20.56点；无需重训练即可直接迁移到SkillRouter、MFTR两类下游检索pipeline，单条记录可把T1场景下金标工具的平均排名从2349.4提升到1115.7。

### 核心结论
多轮工具检索场景下「语义相关」不等于「检索有用」，对下游金标召回的实际贡献才是上下文选择的核心标准，有限预算下选对1条有用历史远好于加入一堆冗余历史。
