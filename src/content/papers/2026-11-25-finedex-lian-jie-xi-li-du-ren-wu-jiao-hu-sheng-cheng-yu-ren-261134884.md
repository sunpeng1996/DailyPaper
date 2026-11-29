---
title: 'FineDex: Bridging Fine-Grained Human-Object Interaction Generation to Dexterous
  Humanoid Manipulation'
title_zh: FineDex：连接细粒度人物交互生成与人形机器人灵巧操作
authors:
- Yujia Zeng
- Yuxin Chen
- Yuzhen Song
- Runhan Huang
- Chensheng Peng
- Yiyang Shao
- Koushil Sreenath
- Masayoshi Tomizuka
- Yilun Du
affiliations:
- University of California, Berkeley
- Harvard University
arxiv_id: '2611.34884'
url: https://arxiv.org/abs/2611.34884
pdf_url: https://arxiv.org/pdf/2611.34884
published: '2026-11-25'
collected: '2026-11-29'
category: Agent
direction: Agent 人形机器人灵巧操作优化
tags:
- HOI Generation
- Fine-grained Control
- Dexterous Manipulation
- Humanoid Robot
- Digital Twin
one_liner: 提出支持细粒度手指级指令的HOI生成框架FineDex，实现人形机器人可落地的灵巧操作控制
practical_value: '- 细粒度指令到结构化可执行动作的映射范式，可迁移到电商导购Agent的细粒度用户意图拆解、实体匹配链路，提升复杂需求满足率

  - 生成式先验+数字孪生仿真试错的架构，可复用在电商仓储拣货/分拣机器人的操作优化，减少真实场景调试成本

  - 测试时自适应无需单实例重训的设计思路，可借鉴到推荐系统冷启动场景，降低新用户/新物品的适配成本'
score: 4
source: arxiv-cs.CV
depth: abstract
---

### 动机
现有灵巧操作与人物交互（HOI）生成方法不支持细粒度手指级操作意图指定，要么将五指简化为夹爪，要么只能照搬人类演示的手指动作，无法适配自定义指令与多变场景。

### 方法关键点
1. 提出FineDex框架，学习对齐手选择、单根手指、关节物体接触三类细粒度指令的人体、手部、物体协同运动生成能力；
2. 以生成的HOI作为可执行先验，结合物理数字孪生中Agent的自主试错，探索物理可行的接触策略；
3. 支持测试时自适应，无需针对单实例重训即可跨指令、跨物体配置泛化。

### 关键结果
HOI生成质量与细粒度可控性达SOTA，灵巧操作成功率大幅提升，已在真实人形机器人上成功部署。
