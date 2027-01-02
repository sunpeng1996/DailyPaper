---
title: 'CFG-DAgger: Learning from Corrections, Steering Away from Mistakes'
title_zh: CFG-DAgger：利用失败样本和无分类器引导的模仿学习框架
authors:
- Xi Zhang
- Caicheng Wang
- Ziyuan Qin
- Shuo Li
- Zipeng Ye
- Jie Hu
affiliations:
- Meituan
arxiv_id: '2612.51021'
url: https://arxiv.org/abs/2612.51021
pdf_url: https://arxiv.org/pdf/2612.51021
published: '2026-12-31'
collected: '2027-01-02'
category: Training
direction: 模仿学习 · 负样本复用训练优化
tags:
- Imitation Learning
- Classifier-Free Guidance
- DAgger
- Vision-Language-Action
- Sample Efficiency
one_liner: 提出无Critic的CFG-DAgger框架，复用无遥操作失败轨迹，降低专家标注成本并提升VLA策略成功率
practical_value: '- 可复用推荐/搜索系统线上的失败交互样本（如点击后跳失、低转化样本）作为负信号，无需额外标注成本即可优化排序/生成策略，降低对专家标注的依赖

  - 可借鉴无Critic的条件训练+推理时CFG引导的范式，避免Critic训练带来的额外开销和标签噪声问题，适配高失败率的业务冷启动场景

  - 推荐/Agent冷启动阶段，可优先利用大量无标注失败样本做初步优化，再搭配少量人工修正样本做迭代，性价比优于仅用正样本SFT的方案'
score: 6
source: arxiv-cs.CV
depth: abstract
---

### 动机
基于模仿学习微调的VLA策略易漂移到未覆盖状态，现有方案要么丢弃失败自主rollout样本，要么需训练额外Critic带来高开销与标签噪声，专家标注成本高的场景性能受限。
### 方法关键点
1. 设计Rollback协议，为每条失败轨迹标记失败前分支点，提取局部负偏差样本，仅对小比例样本做遥操作标注；2. 训练无Critic的条件流策略，基于二分类正负标签加dropout训练，推理时用CFG引导动作远离失败路径；3. 理论证明无条件引导与负引导流速方向一致，推理增益取决于正策略残留的失败概率。
### 关键结果
固定CFG尺度2.0时，0%遥操作仅用失败样本较SFT提升7.5pp；25%遥操作时平均成功率达78.14%，优于HG-DAgger（71.79%）和RECAP（70.14%）；12.5%遥操作的实体双臂任务中，成功率达66.7%，较HG-DAgger高13.4pp。
