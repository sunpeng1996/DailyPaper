---
title: 'EasyMem: Making Long-Term Conversational Memory Easier for Smaller Language
  Models'
title_zh: EasyMem：面向小语言模型的轻量长时对话记忆框架
authors:
- Beichen Huang
- Zongxi Li
- Haoran Xie
affiliations:
- Division of Artificial Intelligence, Lingnan University, Hong Kong SAR
arxiv_id: '2612.50633'
url: https://arxiv.org/abs/2612.50633
pdf_url: https://arxiv.org/pdf/2612.50633
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 长时对话记忆优化
tags:
- Conversational Memory
- Small LLM
- Hybrid Retrieval
- Symbolic Verification
- Agent Memory
one_liner: 提出神经-确定性模块职责拆分的记忆架构，让1.7B-4B小模型长时记忆效果超越8B基线
practical_value: '- 小模型Agent记忆优化可直接借鉴职责拆分思路：将verbatim存储、检索逻辑、时间/数值校验等确定性任务交给规则模块，小模型仅负责语义锚点生成、单token路由、读取推理，大幅降低小模型能力要求

  - 对话检索场景可复用双索引+Max-RRF融合方案：仅为用户对话生成语义锚点，全量对话存储原始文本，用max而非sum做RRF融合，避免无锚点的客服/助理回复被惩罚，同时减少57.5%的索引构建token成本

  - 电商客服Agent、个性化推荐Agent场景可直接套用路由+符号校验模块：用单token路由识别时间计算、金额求和类query，触发确定性规则校验，可减少小模型日期差、金额计算类错误，准确率提升3~6pp'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有长时对话记忆架构高度依赖强LLM执行历史改写、检索规划、推理校验任务，在隐私、低延迟要求的本地小模型（1.7B-4B）端到端部署场景下出现严重能力错配：跨10组实验的50组对比中，39组现有记忆系统效果劣于原始轮次检索，1.7B-4B尺度下13/15的对比出现效果退化。
### 方法关键点
- 离线双索引构建：全量对话原始文本零开销存入Iraw，仅对用户轮次调用小模型生成语义锚点存入Ianc，相比全轮次锚点构建减少57.5%的token消耗
- 在线双视图检索：提出max-RRF融合规则，避免sum融合对无锚点的助理回复的打分惩罚，搭配弹性截断机制动态调整上下文长度，减少冗余噪声
- 后处理路由校验：用单token路由识别时间计算、数值求和、多发言者类query，触发确定性规则做时间对齐、范围过滤、符号化校验，校验失败直接回退原始上下文，避免错误传播
### 关键结果
跨10个开源模型设置测试，EasyMem相比原始轮次检索准确率提升2.2~13.2pp，在LoCoMo数据集最高达84.6%，LongMemEval-S数据集最高达81.8%；Qwen3-4B搭配EasyMem效果超越所有参评8B基线，端到端延迟仅0.67s。
### 核心结论
小模型长时记忆优化的核心是合理拆分职责：将有限的小模型神经能力集中在语义理解类任务，确定性存储、检索、校验逻辑全部交给规则模块，可同时实现效果提升和成本降低。
