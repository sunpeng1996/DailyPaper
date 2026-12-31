---
title: 'VisionCoder: Reinforcing Physical Understanding by Reconstructing the World
  as Executable Code'
title_zh: VisionCoder：通过生成可执行3D仿真代码强化MLLM物理理解
authors:
- Hongcheng Gao
- Zelin Zheng
- Alex Zhou
- Jay Zhu
- Shijia Ge
- Yazhe Wang
- Xiping Li
- Jianshu Zeng
- Di Wu
- Lingyu He
affiliations:
- hexafuture.ai
arxiv_id: '2612.48731'
url: https://arxiv.org/abs/2612.48731
pdf_url: https://arxiv.org/pdf/2612.48731
published: '2026-12-29'
collected: '2026-12-31'
category: Agent
direction: 具身Agent 物理理解零样本迁移
tags:
- MLLM
- Physical Understanding
- Reinforcement Learning
- Robot Agent
- Code Generation
one_liner: 提出Code as Generator范式，无需标注即可提升MLLM物理理解与跨域迁移能力
practical_value: '- 电商3D商品建模场景可复用本范式，用现有3D资产零标注生成可交互仿真代码，大幅降低商品3D数字化的人工成本

  - 具身Agent（如仓库分拣、门店理货机器人）研发可复用物理门控奖励+同任务RLOO优势估计的RL训练流程，在提升操作成功率的同时最多减少43%推理token，降低推理延迟

  - 多模态推荐场景可借鉴冻结视觉编码器、仅用LLM侧仿真反馈强化空间推理的策略，适配家居搭配的尺寸适配校验、商品摆放布局推荐等需求

  - 多模态代码生成类任务可参考跨格式迁移思路，用单一格式的训练数据提升HTML/SVG/Blender等多格式生成的准确率和一致性'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有多模态大模型（MLLM）物理理解的两条主流路径存在明显缺陷：物理QA训练易扩展但缺少物理交互校验，容易产生不符合物理规律的错误输出；机器人Agent训练支持交互但绑定具体硬件、场景和任务，泛化性和可扩展性受限，亟需一种兼顾交互性与扩展性的训练范式。

### 方法关键点
- 提出**Code as Generator**范式：要求MLLM从包含物体轨道拍摄、外力交互的输入视频中，重建可在MuJoCo引擎执行的MJCF格式3D仿真程序，通过物理执行结果校验几何、关节、力学响应的正确性，无需人工标注、参考代码或机器人轨迹数据
- 构建VisionCoder-Sim数据集：包含1309个类别共6311个可交互3D物体，采用物理门控奖励机制：必须通过6项硬物理可行性检查才会计分，其中关节属性和力学响应权重占比达61.1%，避免模型靠视觉 shortcut 拿分
- 两阶段训练流程：先基于基模型零样本生成的高得分轨迹做自举SFT冷启动，再用同物体RLOO优势估计、MoE路由重放策略做on-policy RL，全程冻结视觉编码器和多模态投影层，保证提升来自LLM的物理推理能力而非视觉表征

### 关键结果数字
仅用单物体重建任务训练，零样本跨三类未见过的域迁移效果显著：3DHarnessBench Chamfer距离降低37%，SigLIP2提升至0.922；VSI-Bench空间QA准确率提升3.4个百分点，MMSI-Bench提升2.5个百分点；RoboTwin 2.0等三个机器人操作基准成功率最高提升5.2个百分点，推理token最多减少43%。

**最值得记住的一句话**：物体内在的物理先验可以与机器人硬件完全解耦，仅通过仿真环境的可执行代码重建就能规模化获取，成为机器人在环训练的通用互补基础。
