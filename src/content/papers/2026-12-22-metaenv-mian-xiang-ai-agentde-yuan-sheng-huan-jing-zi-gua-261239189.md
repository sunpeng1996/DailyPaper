---
title: 'MetaEnv: Learning to Build an Agent-Native World'
title_zh: MetaEnv：面向AI Agent的原生环境自适应构建框架
authors:
- Zihao Li
- Sirui Chen
- Xuying Ning
- Tianxin Wei
- Xiyuan Yang
- Jingrui He
affiliations:
- University of Illinois Urbana-Champaign
arxiv_id: '2612.39189'
url: https://arxiv.org/abs/2612.39189
pdf_url: https://arxiv.org/pdf/2612.39189
published: '2026-12-22'
collected: '2027-01-02'
category: Agent
direction: Agent 原生环境适配优化
tags:
- LLM Agent
- Experience Transfer
- Interface Adapter
- Environment Optimization
- Niche Construction
one_liner: 提出结合通用原则与环境经验的Agent侧接口适配框架MetaEnv，在8类任务基准上平均超最优基线15.3%
practical_value: '- 落地LLM Agent无需修改业务后端，可在Agent与现有系统间新增轻量接口适配器，统一信息呈现格式、规范化动作调用、结构化错误反馈，快速提升任务成功率

  - 多场景Agent适配可复用双层级经验迁移思路：先蒸馏跨场景通用适配原则，再检索相似场景的历史适配经验，比从零适配平均降低至少30%的调优成本

  - 电商多端（APP/小程序/PC）导购/客服Agent可给每个端构建专属适配器，经验跨端复用，无需反复迭代Agent backbone，大幅降低大促等场景的适配成本

  - 接口适配器可跨LLM backbone复用，换用不同大模型时适配效果保留度超过80%，适合多模型混合部署的业务场景'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有AI Agent研究均聚焦优化Agent自身能力以适配人类构建的数字环境，但人类与Agent的能力约束存在本质差异：适配人类的交互设计（如GUI拖拽操作、非结构化弹窗提示）会大幅提升Agent的执行错误率，且新环境从零适配的成本极高，缺乏可迁移的适配方案。
### 方法关键点
1. 提出Agentic World Optimization新范式：不修改LLM backbone与业务系统后端，仅通过Agent侧的接口适配降低任务执行风险
2. 双层级经验迁移机制：从历史适配经验中蒸馏跨环境通用原则（如操作反馈需明确无歧义、语义动作需归一化），再根据目标环境的结构与内容相似性检索对应环境的特定适配经验
3. 专属接口适配器设计：每个目标环境生成独立适配器，覆盖信息呈现、动作处理、执行反馈三个交互环节，通过局部探测试跑迭代优化适配器效果
### 关键实验
在8类跨领域基准（Web交互、移动APP、办公流、策略游戏、客服、科学实验、智能家居、具身任务）上，与13个主流基线（ReAct、多智体辩论、SkillOpt、Meta-Harness等）对比：用GPT-6 Luna作为backbone时平均得分64.75，较默认Agent提升26.4%，较最优基线提升15.3%；在StarCraft II任务上所有基线得分均为0，MetaEnv实现33.3%胜率；换用Claude Haiku 5.5作为backbone时仍稳定提升，适配器可跨模型复用。
> 最值得记住的一句话：优化Agent执行效果不一定要卷大模型本身，给Agent做一层适配现有人类环境的"翻译器"，成本更低且增益显著
