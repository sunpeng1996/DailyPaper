---
title: 'Return to the Rules: Black-Box LLMs Synthesizing Self-Evolving White-Box Decision
  Strategies on AI-Esport Bench'
title_zh: 回归规则：黑盒LLM在AI电竞基准上生成可自演进的白盒决策策略
authors:
- Chuyu Ma
- Shangzhe Ning
- Weiyu Ma
- Zikang Li
- Xinyu Cui
- Jian Zhao
affiliations:
- Beijing Zhongguancun Academy
- Tianjin University
- University of Science and Technology of China
- Beijing University of Posts and Telecommunications
- Institute of Automation, Chinese Academy of Sciences
arxiv_id: '2612.49047'
url: https://arxiv.org/abs/2612.49047
pdf_url: https://arxiv.org/pdf/2612.49047
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 代码空间策略生成与评估
tags:
- LLM Agent
- Code Generation
- Policy Optimization
- White-box Policy
- Benchmark
one_liner: 提出离线代码空间优化范式，用LLM生成可审计白盒规则策略，上线零LLM调用，在7类电竞游戏中性能领先
practical_value: '- 可借鉴「离线LLM代码生成+运行时零LLM调用」架构，将LLM生成的排序/召回/广告投放规则固化为可执行代码，大幅降低线上推理成本，同时满足合规审计要求

  - 可复用白盒策略审计方法，联合代码+运行日志定位策略缺陷，排查推荐规则的优先级冲突、跨规则耦合问题，比黑盒模型bad case归因效率提升数倍

  - 可借鉴Base-H固定锚点校准方法，在电商/推荐AB测试中引入固定基线组，消除不同批次实验的流量波动、对照组差异导致的结果偏差

  - 策略迭代时优先采用多seed对照测试而非盲目大改，避免小样本反馈导致的规则过拟合，提升迭代稳定性'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
DRL生成的黑盒决策策略难审计、难修复，手写规则受限于人工复杂度上限，实时调用LLM做决策的延迟和成本过高，三者都无法同时满足工业场景对高性能、可审计、低线上开销的核心需求。

### 方法关键点
- 提出Return to the Rules范式：黑盒LLM编码Agent离线基于任务规则、SDK、练习对手反馈，迭代生成可执行的规则策略代码，开发完成后冻结代码，上线零LLM调用
- 构建AI-Esport Bench：覆盖4大类7款电竞游戏，通过124,568场直接对抗赛评估策略性能，解决静态基准的天花板饱和问题
- 提出Base-H校准方法：用固定参考对手池评估不同批次策略，消除对手池差异对排名的影响，减少90%的评估所需对局数
- 白盒审计框架：联合代码+运行日志定位零异常静默缺陷，总结出语义对齐、优先级排序、跨规则耦合、证据驱动迭代四类通用失效模式

### 关键结果
- GPT-6.3 Astra在参与的全部7款游戏中排名第一，Dota 2、星际争霸II、魔兽争霸3实现全胜，生成的353行王者荣耀规则完成600场比赛零线上LLM调用
- 联合审计定位到80,640场空棋盘对局的根因是代码缺失放牌步骤，2,886场空对局由层级锁提前返回bug导致
- Base-H校准后保留了98%的组内排序，同时反转了12/64的跨组对比结果，包括两个组别冠军的排名互换

**最值得记住的一句话**：用黑盒LLM离线探索最优策略、用白盒代码上线运行的架构，既保留了大模型的泛化探索能力，又满足了工业场景对可解释、低成本、低延迟的核心要求。
