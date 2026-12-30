---
title: 'CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation'
title_zh: CoEMA：面向持续模型适配的自进化在线数据Agent
authors:
- Fangfei Liu
- Fan Liu
- Jindong Han
affiliations:
- Beijing Institute of Technology
- The Hong Kong University of Science and Technology (Guangzhou)
- Shandong University
arxiv_id: '2612.45872'
url: https://arxiv.org/abs/2612.45872
pdf_url: https://arxiv.org/pdf/2612.45872
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: 自进化Agent · 数据流漂移模型适配
tags:
- Self-evolving Agent
- Concept Drift
- Online Adaptation
- LLM Agent
- Skill Distillation
one_liner: 提出环境-技能协同进化的在线数据Agent，解决数据流漂移下的模型持续适配难题
practical_value: '- 可借鉴反事实归因+重放验证的技能蒸馏机制，从推荐/广告系统的历史漂移应对轨迹中提炼可复用规则，替代LLM重复推理，降低token成本与响应延迟

  - 可复用真实数据校准的漂移环境生成方案，基于电商真实用户/商品数据生成可控的兴趣漂移、热点变化场景，低成本完成适配策略的离线验证

  - 可直接复用技能准入+淘汰的两层评估逻辑，实现推荐系统在线适配Agent技能库的自动迭代，避免人工维护规则的滞后性'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有离线数据Agent仅能基于静态数据集构建模型，上线后面对数据流漂移（如电商用户兴趣变化、广告热点迁移）时性能快速衰减；传统在线适配依赖预定义规则灵活性不足，LLM Agent做在线适配则面临两大核心难题：一是反馈延迟稀疏难以完成信用分配，二是真实漂移场景稀缺，难以学到可迁移的适配策略。

### 方法关键点
- 双环协同进化架构：内层循环基于现有技能执行在线模型适配，自主决策模型预测/重训时机；外层循环从执行轨迹中蒸馏技能、生成新漂移环境，双向迭代优化适配能力
- 反事实技能蒸馏：从历史轨迹中挖掘候选适配技能，经过结构/语义/经验三重校验后，通过反事实对比测试完成技能准入与淘汰，解决延迟反馈下的信用分配问题
- 技能引导的漂移环境生成：基于当前技能的缺陷，在真实数据统计特征基础上注入可控漂移，生成多样化高真实感的漂移场景，补充训练场景不足的问题

### 关键实验
在10个合成漂移数据集、10个真实公开数据集上测试，对比传统在线适配方法（RF+ADWIN、HAT等）、LLM数据Agent（R&D-Agent、AIDE等）、自进化Agent（A-MEM、GEPA等）：比最强传统基线准确率高5.58~5.92pp，比最强LLM基线高0.38~3.35pp，token消耗较LLM基线降低88.5%~99.0%，且学到的技能可跨LLM backbone迁移，准确率差异不足0.15pp。

**最值得记住的一句话**：要实现数据流漂移下的模型持续适配，仅优化Agent技能远远不够，需同时主动生成针对性训练场景，通过技能与环境的协同进化才能得到可迁移、低成本的适配策略。
