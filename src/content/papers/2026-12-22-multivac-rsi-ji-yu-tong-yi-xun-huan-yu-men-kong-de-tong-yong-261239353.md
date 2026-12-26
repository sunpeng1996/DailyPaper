---
title: 'Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop
  and Gate'
title_zh: Multivac-RSI：基于统一循环与门控的通用递归自改进平台
authors:
- Guanxu Chen
- Qihao Lin
- Jingyi Yang
- Xiaoya Lu
- Xuhao Hu
- Bo Zhang
- Xia Hu
- Zhuan Shi
- Jing Shao
affiliations:
- Shanghai Artificial Intelligence Laboratory
- Shanghai Jiao Tong University
- Fudan University
arxiv_id: '2612.39353'
url: https://arxiv.org/abs/2612.39353
pdf_url: https://arxiv.org/pdf/2612.39353
published: '2026-12-22'
collected: '2026-12-26'
category: Agent
direction: Agent 递归自改进通用平台
tags:
- Recursive Self-Improvement
- Agent Platform
- Unified Loop
- Unified Gate
- Self-Evolving Agent
one_liner: 提出通用递归自改进平台，通过统一循环与网关实现跨场景多目标的自主迭代进化
practical_value: '- 可复用「统一循环+统一网关」的解耦架构，搭建推荐/广告Agent自迭代框架，将排序策略、Prompt、召回规则作为可进化对象，网关层管控资源、隔离测试环境，避免线上事故

  - 递归嵌套循环的设计可直接迁移到Agent调优场景：上层Agent负责优化下层推荐Agent的改进流程（如特征工程逻辑、A/B测试分配规则），解决单Agent迭代局部最优问题

  - 可复用其可插拔评估器设计，对接现有推荐/广告的离线评估、在线小流量实验链路，统一不同迭代目标（模型权重、召回逻辑、运营文案）的评估口径，降低对接成本

  - 参考其效率瓶颈结论，自迭代系统的核心开销在训练与评估环节，优先优化评估链路、引入轻量proxy评估器，比加速Agent推理能获得更高的整体效率收益'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有递归自改进（RSI）系统多适配单一场景（如代码生成、模型后训练），已有的RSI平台要么不支持统一的外部环境访问，要么无法动态改写进化算法，缺乏能同时支持灵活算法进化与受控环境访问的通用RSI基础设施。

### 方法关键点
- 统一循环架构：将每轮迭代拆分为Observe/Change/Experiment三个阶段+三个可编程转换节点，支持粗细粒度算法编排，原生支持递归嵌套，上层循环可直接修改下层循环的进化逻辑、算子代码，支持多层监督与协同进化
- 统一网关架构：管控所有外部交互，支持托管/租赁两种执行模式，对接多模态观测通道、异构设备、可插拔评估器，内置权限、预算管控与测试集隔离机制，保障执行安全与评估可靠
- 已适配40+主流扩展，包括13种训练框架、10种推理引擎、14种评估套件，无需修改核心代码即可对接现有工具链

### 关键结果
- ROADEF 2026路由优化任务中，三层嵌套循环引导GPT-6.2-Sol在73支人类队伍中排名第11
- AISLE颜色匹配任务中，双层架构将测试误差最高降低24.1%；化学pKa预测任务中，切换为harness编辑将有效预测率从25.0%提升至100.0%
- OSWorld桌面任务成功率从0提升至20.0%，RoboCasa365机器人任务成功率从0提升至8.3%
- LABS序列优化任务中，求解器与评估器协同进化比静态评估模式将得分提升8.1%

### 核心结论
递归自改进系统95%以上的效率开销集中在训练与评估环节，而非Agent推理决策环节，优化优先级应向资源调度与轻量评估器倾斜。
