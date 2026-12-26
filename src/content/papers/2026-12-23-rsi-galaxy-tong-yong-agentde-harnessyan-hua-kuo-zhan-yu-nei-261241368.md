---
title: 'RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents'
title_zh: RSI-Galaxy：通用Agent的Harness演化、扩展与内化框架
authors:
- Yingxin Li
- Mingqiao Liu
- Kaiyu Jiang
- Yiyang Fan
- Muxi Diao
- Lele Yang
- Chunyang Li
- Xikai Liu
- Xiaohui Chen
- Bin Wen
affiliations:
- KlingAI Research
arxiv_id: '2612.41368'
url: https://arxiv.org/abs/2612.41368
pdf_url: https://arxiv.org/pdf/2612.41368
published: '2026-12-23'
collected: '2026-12-26'
category: Agent
direction: 通用Agent · Harness自动化优化
tags:
- Agent
- Harness Optimization
- Self-Improvement
- SFT
- MCP
one_liner: 提出统一演化-扩展-内化三阶段框架，提升通用Agent长序列工具调用性能与可迁移性
practical_value: '- 可复用「固定主循环+可插拔模块演化」架构，针对电商导购Agent、商家运营Agent、推荐调优Agent的prompt、记忆、工具调用模块做任务级优化，避免全链路修改带来的稳定性问题

  - 针对工具调用类Agent的SFT训练，可优先采集演化得到的高优短路径轨迹，既能提升硬任务训练数据覆盖率，又能降低训练token成本

  - 做Agent性能迭代时可参考五级沙箱隔离+仅标量反馈的设计，避免演化过程中出现奖励黑客问题，保证策略可迁移到不同基座模型'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有静态Agent Harness无法兼顾不同任务的冲突需求，跨场景兼容性差，手工调优效率低，孤立的Harness演化、扩展、内化方案存在明显天花板，无法覆盖复杂工具调用场景下的硬任务。
### 方法关键点
- 三阶段统一框架：Evolve阶段固定主执行循环，仅针对Prompt、Plan、Tool、Memory、Compact 5个可插拔模块做任务级迭代优化，配套预检查机制和五级沙箱隔离，仅返回标量奖励避免奖励黑客问题；Scale阶段聚合1000+开源MCP服务生成10000+异构任务，构建组合式Harness Galaxy；Internalize阶段将演化得到的高优执行轨迹通过SFT蒸馏到单个通用模型，移除任务专属脚手架即可部署
- 支持适配ReAct、Codex等主流Agent runtime，无需修改底层逻辑即可实现插件式性能提升
### 关键结果
测试阶段，基于ReAct底座在AutomationBench、MCPMark Verified、SkillsBench三个基准上平均提分5.55pp，Codex底座平均提分4.48pp，演化得到的Harness可零迁移到GLM、Qwen等其他基座模型，平均提分6-7pp；训练阶段，训练池任务覆盖率从初始的52.4%提升到79.5%，中位数交互轮次降低1.67倍，SFT轨迹token长度中位数降低18.8%；蒸馏到Qwen3.6-27B后，三个基准平均得分较静态Pass@4基线提升8.37pp，硬任务性能提升尤为显著。
### 核心洞察
任务定制化的Harness策略可通过蒸馏内化到模型参数，既保留任务级优化的性能增益，又避免推理阶段部署任务专属脚手架的额外成本
