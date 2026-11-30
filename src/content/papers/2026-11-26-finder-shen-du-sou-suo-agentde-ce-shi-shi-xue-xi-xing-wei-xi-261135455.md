---
title: 'FINDER: Studying and Repairing What Test-Time Learning Changes in Deep-Research
  Agents'
title_zh: FINDER：深度搜索Agent的测试时学习行为分析与修复框架
authors:
- Yinxi Li
- Qingcheng Zeng
- Weihao Xuan
- Heli Qi
- Fuheng Zhao
- Puxuan Yu
- Kaize Ding
- Pengyu Nie
- Tianyu Liu
affiliations:
- University of Waterloo
- Northwestern University
- The University of Tokyo
- RIKEN AIP
- University of Utah
arxiv_id: '2611.35455'
url: https://arxiv.org/abs/2611.35455
pdf_url: https://arxiv.org/pdf/2611.35455
published: '2026-11-26'
collected: '2026-11-30'
category: Agent
direction: 搜索Agent · 测试时学习优化
tags:
- Test-Time Learning
- Search Agent
- Deep Research Agent
- Contextual Memory
- Agent Optimization
one_liner: 提出阶段结构化测试时学习框架FINDER，针对性修复搜索Agent故障，最高提升准确率19.2个百分点
practical_value: '- 测试时学习优化技巧：不要仅做泛化经验总结，按业务Agent的工作流阶段（如搜索召回、验真、停步决策）拆分经验存储，针对性修复对应阶段故障，避免经验覆盖与效果不匹配的问题

  - 经验蒸馏落地技巧：生成的经验要绑定实际工具行为（如电商场景的召回引擎效果），基于成功/失败轨迹对比输出可直接执行的动作指导，而非仅描述故障类型

  - 工程实现优化：对经验库做增删改预算控制，避免上下文无限膨胀，优先合并重复经验，保障推理时的上下文效率

  - 效果归因技巧：不要仅看整体准确率提升，要分故障类型统计修复率和回归率，避免泛化经验修复旧故障的同时引入新故障'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有上下文级测试时学习（TTL）仅关注搜索Agent的最终准确率提升，未研究经验学习实际改变了哪些搜索行为，普遍存在经验覆盖了故障类型但实际未修复的「覆盖率-效果 mismatch」问题，且不同模型的故障瓶颈差异较大，通用TTL无法针对性修复。

### 方法关键点
- 将搜索Agent工作流拆分为Find（源检索）、Verify（信息验真）、Decide（答案决策）三个阶段，经验库按阶段存储，每个经验绑定对应决策状态和可执行动作
- 学习循环分三步：对比同一问题的成功/失败轨迹，定位故障所属阶段；对查询类故障用实际召回引擎验证优化后的查询模式，决策类故障直接提炼规则；经验库支持增删改操作，按预算控制各阶段经验数量和总长度，避免上下文膨胀

### 关键实验
在BrowseComp-Plus数据集上，对比Vanilla ReAct、ACE、HiExp三个基线，覆盖4个不同量级的冻结LLM backbone，FINDER将准确率相对基线提升3.7~19.2个百分点，修复率是基线的2倍以上，回归率仅为基线的1/3~1/2（FINDER回归修复比0.14~0.48，基线为0.54~0.85），且无需增加额外搜索次数。

### 核心结论
搜索Agent测试时学习的核心不是泛化的故障识别，而是要学习适配自身部署的检索工具的具体执行动作，绑定决策状态的可落地经验远重于覆盖率高的泛化描述
