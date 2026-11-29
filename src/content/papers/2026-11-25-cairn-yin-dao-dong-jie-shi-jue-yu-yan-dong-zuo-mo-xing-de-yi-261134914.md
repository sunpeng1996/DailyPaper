---
title: 'Cairn: Object-Centric 3D Trajectory Priors for Steering Frozen VLAs'
title_zh: Cairn：引导冻结视觉语言动作模型的以物体为中心3D轨迹先验
authors:
- Agelos Kratimenos
- Kostas Daniilidis
- Evangelos Chatzipantazis
affiliations:
- University of Pennsylvania
- Robotics Institute, Athena RC
arxiv_id: '2611.34914'
url: https://arxiv.org/abs/2611.34914
pdf_url: https://arxiv.org/pdf/2611.34914
published: '2026-11-25'
collected: '2026-11-29'
category: Agent
direction: 机器人Agent · 冻结大模型推理引导
tags:
- VLA
- Frozen LLM
- 3D Trajectory Prior
- Hierarchical Planning
- Robot Agent
one_liner: 用轻量3D轨迹先验在测试时引导冻结VLA，大幅提升避障与布局泛化能力
practical_value: '- 冻结基座+轻量外接引导模块的架构可直接复用在生成式推荐/Agent业务中，无需微调大模型即可快速适配新约束，避免灾难性遗忘

  - 双向反馈的分层规划范式可迁移到GenRec场景，上层规则先验约束生成结果合规，下层大模型生成效果反哺调整先验约束，兼顾可控性和生成质量

  - 仿真预训练先验、真实场景落地的路径可降低电商数字人、智能导购Agent的训练标注成本，提升落地效率'
score: 4
source: arxiv-cs.CV
depth: abstract
---

### 动机
VLA作为低阶控制器的行为与训练数据的布局强绑定，当物体位移、存在障碍物时易出现碰撞、错放问题；针对新布局微调需要大量专属机器人数据，还会侵蚀模型原有能力。

### 方法关键点
1. 全程冻结VLA权重，测试阶段通过轻量3D轨迹先验引导VLA输出动作
2. 轻量先验输入场景点云、被抓取物体信息、抓取姿态、指令，生成可避障、适配间隙的SE(3)轨迹
3. 采用双向反馈的分层规划架构：VLA的预期运动用于选择和调整轨迹，选中的轨迹引导VLA的去噪过程，将VLA预测动作向轨迹下一个航点对齐

### 关键结果
1941个域外LIBERO场景下，冻结π0.5的成功率从24.5%提升至95.1%，超过在同训练集微调的π0.5，且不损伤原有标准LIBERO任务性能；LIBERO-PRO基准整体成功率从27.3%提升至38.0%，可引导的场景成功率从54.4%提升至81.1%；纯仿真训练的先验可在真实机械臂上引导冻结DROID π0.5完成极限位置放置任务
