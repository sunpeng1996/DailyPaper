---
title: 'RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for
  Robot-Use Agents'
title_zh: 《RUA-R1：跨异构模拟器规模化强化学习的通用机器人Agent》
authors:
- Zhexuan Xu
- Yuchen Yan
- Zuojun Li
- Ke Cheng
- Changwei Peng
- Hao Lin
- Chunyang Zhu
- Zhen Guo
- Zhanpeng Huang
- Ranwen Jia
affiliations:
- Tsinghua University
- Infinigence-AI
- Striding AI
- Sichuan University
- Xi'an Jiaotong University
arxiv_id: '2612.41437'
url: https://arxiv.org/abs/2612.41437
pdf_url: https://arxiv.org/pdf/2612.41437
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: 具身Agent · 跨异构域RL规模化训练
tags:
- Reinforcement Learning
- Embodied Agent
- Cross-Domain Generalization
- Zero-Shot Transfer
- Training Infrastructure
one_liner: 基于Qwen3.8-27B通过跨7个异构模拟器无示范在线RL训练，实现零样本跨实体机器人迁移的通用具身Agent
practical_value: '- 跨异构域训练的多样性增益可直接复用：搜索/推荐场景跨流量池、用户群训练时，提升域多样性比单一域加训练步数更能提升OOD泛化，避免观测shortcut

  - 异构任务调度架构可迁移：多场景异步训练时，可借鉴RUA-Infra的配额平衡、快慢池限速机制，避免快场景主导梯度，保障长尾场景效果

  - 双决策空间RL优化方法可复用：构建交互式搜索/推荐Agent时，可借鉴DAGPO的跨感知、行动双空间联合信用分配机制，解决多步决策credit assignment问题

  - 统一接口抽象思路可复用：多端/多形态Agent落地时，可参考RUA-Harness的坐标、动作统一抽象方案，降低跨端适配成本，提升策略复用率'
score: 9
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有机器人用Agent（RUA）的强化学习训练多局限于单一模拟器，极易学到和模拟器特性绑定的观测shortcut（如仅通过2D图像坐标映射动作），跨未知环境、机器人形态的泛化能力极差；跨异构模拟器训练存在环境差异大、冷启动探索难、训练不稳定、单episode时长差异达20倍等瓶颈，此前没有规模化落地的可行方案。
### 方法关键点
- 基座基于Qwen3.8-27B，无任何示范数据，仅通过在线RL跨7个模拟器、5个物理引擎、10种机器人形态、13890个交互场景训练
- RUA-Harness：统一跨模拟器的坐标、动作、感知接口，提供3D几何感知工具、多步动作分块能力，冷启动成功率提升8倍
- DAGPO算法：解耦异步组策略优化，结合三策略离轨校正、双阶段前沿课程学习，解决跨异构域训练的信用分配和稳定性问题
- RUA-Infra：异构训练基础设施，支持混合GPU部署、配额平衡批处理、快池限速，解决20倍时长差下的调度偏差问题
### 关键结果
对比Qwen3.8-27B基线、PEAR-27B、Lento 1.0等基线：4个机器人操作基准平均成功率80.0%，较基线提升60.1pp；LIBERO基准成功率89.0%，零样本OOD测试LIBERO-PRO成功率88.3%，性能下降仅0.7pp；零样本迁移到4种实体机器人平台，成功率与GPT-6 Astra相当，端到端执行速度提升3.1倍，同时保留原基座的多模态、数学、编码能力。
最值得记住的结论：跨异构域的训练多样性不仅能大幅提升OOD泛化能力，还能突破单一域训练的性能天花板，同等更新预算下比增加单一域训练步数的样本效率高2.3倍
