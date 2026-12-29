---
title: 'Reelvolve: Recursively Self-Evolving Code-Video Agents'
title_zh: Reelvolve：递归自进化的代码驱动视频生成Agent框架
authors:
- Merrick Lei
- Yujia Zhang
- Longbin Ji
- Kaifei Wang
- Xiaodi Li
- Le Wang
- Quande Liu
- Xi Chen
affiliations:
- Tencent Online Video BU
arxiv_id: '2612.45391'
url: https://arxiv.org/abs/2612.45391
pdf_url: https://arxiv.org/pdf/2612.45391
published: '2026-12-28'
collected: '2026-12-29'
category: Agent
direction: Agent自进化 · 多模块协同优化
tags:
- Self-Evolving Agent
- Code-Video Generation
- Recursive Self-Improvement
- Dual Inheritance
- Cross-Stage Coevolution
one_liner: 提出递归自进化代码视频Agent框架，通过双继承机制协同优化代码与视频模型的控制边界
practical_value: '- 电商短视频/广告生成场景可直接复用该框架的离线自进化逻辑，基于业务数据迭代通用生产策略，推理阶段仅需1次视频生成调用，相比单任务反复调优的方案可降低90%左右的推理成本

  - 多模块级联的Agent系统（如推荐全链路、搜索Query理解+召回+排序链路）可借鉴跨阶段协同进化思路，避免单模块局部最优导致的全局效果劣化

  - Agent迭代过程可复用双继承机制，除保留最优策略外，留存所有失败实验的假设、证据与分析工具，大幅降低后续探索的重复试错成本

  - 分层进化空间的设计可迁移到业务策略迭代场景，支持从规则指令、工具库到工作流的多层级优化，无需每次重构全链路即可完成策略升级'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有代码驱动视频Agent依赖手工设定的控制策略，普遍存在两种缺陷：要么生成结果偏离代码指定的时空约束（欠跟随），要么过度复刻Proxy视频的粗糙外观（过跟随），手工调参无法适配不同任务、风格和底层视频模型，需要让Agent自主迭代控制策略边界。

### 方法关键点
- 构建分层程序进化空间，支持指令级、工具库级、工作流级三个粒度的自主修订，协同优化场景构造（Fcode）和视频条件化（Fvideo）两个核心模块
- 基于轨迹回放的可控实验机制，可固定其他变量单独修改某一条件输入，隔离单次变更对最终结果的影响
- 双继承机制：程序继承保留跨任务验证的最优生产程序，知识继承留存所有实验的假设、证据和分析工具，失败探索也能指导后续迭代
- 多维度评估筛选逻辑，兼顾时空可控性、动作自然度、外观还原度、视频质量四个维度，设置单维度下降阈值避免单指标优化的全局劣化

### 关键实验
在自建CVRSI-Bench（122个复杂时空控制视频生成任务，含1653条细粒度约束）上测试，对比Proxy-free、VideoCoCo、Coda-DaVinci等基线：基于MiniMax H3时整体得分超初始Agent 7.1%，基于Seedance 2.5时超初始Agent 6.0%；相比最优基线Coda-DaVinci，单任务推理成本降低88.8%~96%，单任务仅需1次视频生成调用。

### 最值得记住的一句话
多模块级联的Agent系统优化要优先做跨阶段协同进化，而非孤立优化单个模块，同时要留存失败探索的知识，避免重复踩坑
