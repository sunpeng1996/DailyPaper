---
title: Experience-Driven Online Learning for Agentic Recommender Systems
title_zh: 面向智能体推荐系统的经验驱动在线学习框架OEAR
authors:
- Xin Xia
- Junliang Yu
- Min Gao
- Hongzhi Yin
- Shane Culpepper
affiliations:
- Griffith University
- Chongqing University
- The University of Queensland
arxiv_id: '2611.36008'
url: https://arxiv.org/abs/2611.36008
pdf_url: https://arxiv.org/pdf/2611.36008
published: '2026-11-26'
collected: '2026-11-30'
category: Agent
direction: Agent 智能体推荐系统在线迭代优化
tags:
- Agentic_RecSys
- Online_Learning
- Experience_Distillation
- LLM4Rec
- LoRA
one_liner: 提出基于经验抽取蒸馏的在线闭环框架，实现智能体推荐系统的持续迭代优化
practical_value: '- 可复用「交互轨迹→可复用经验抽取→回放验证→蒸馏进模型」的闭环设计，替代传统RL scalar reward信号不足的问题，避免直接SFT过拟合单session噪声

  - 经验抽取器和策略模型采用同尺寸、同参数初始化，能提升经验与目标策略的适配性，减少知识蒸馏的分布偏移，效果优于使用更大尺寸的抽取模型

  - 在线迭代时采用LoRA做轻量参数更新，每个轮次仅需百级优化步即可完成模型升级，遗忘率低于5%，适合生产环境高频迭代需求

  - 双Agent（RecAgent+UserAgent）联合迭代的设计可同时优化推荐策略和用户反馈理解能力，二者互相提升整体效果'
score: 10
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有智能体推荐系统要么依赖离线历史数据训练，要么靠RL的标量reward优化，无法将部署后的多轮交互轨迹转化为可复用的持续优化信号；在用户偏好动态变化的场景下，标量reward无法保留交互中的细粒度偏好反馈，直接用原始轨迹SFT又容易过拟合单session的局部噪声，无法学习到可迁移的推荐规则。

### 方法关键点
- 设计双Agent交互范式：RecAgent生成带理由的推荐结果，UserAgent输出带偏好说明的反馈，沉淀多轮交互轨迹
- 从轨迹中抽取不涉及具体用户/物品ID的普适性决策经验，覆盖推荐侧决策规则和用户侧判断规则两类
- 新增经验回放验证环节：将抽取的经验回灌到原决策上下文，对比有无经验时的决策效果，仅保留能提升推荐效率/用户判断准确率的有效经验
- 采用on-policy经验蒸馏：将经验作为特权信息输入Teacher模型，Student模型仅接收常规推理输入，通过反向KL散度对齐Teacher的输出分布，把经验内化到模型参数，无需推理时外挂经验库
- 构建交互-学习闭环：更新后的模型生成更高质量的交互轨迹，作为下一轮经验抽取的输入，实现持续迭代

### 关键实验
在LastFM、MovieLens、Instruments三个公开数据集上对比SASRec、AFL、iAgent、RecoWorld四类基线，OEAR的HitRatio@1分别比次优的RecoWorld高52.2%、46.8%、46.3%，用户模拟F1最高提升66%；6轮在线迭代后推荐性能持续提升，平均遗忘率仅4%左右，无明显灾难性遗忘。

### 核心结论
对于交互驱动的智能体推荐系统，将交互轨迹转化为可验证的结构化经验进行蒸馏，比依赖标量reward的RL或直接SFT更适合持续在线迭代
