---
title: 'Generalization Under Imperfect Geometry: An Empirical Study of LLM-Based Robot
  Coding Agents'
title_zh: 不完美几何下的泛化：基于LLM的机器人编码代理实证研究
authors:
- Qingxiang Zhu
- Junjie Lu
- Chuheng Zhang
- Yaowei Zheng
- Chonghan Liu
- Ge Zhang
affiliations:
- RobotX-Team
- MSRA
- LlamaFactory
- University of California, Los Angeles
- Tokenwave.AI
arxiv_id: '2612.51095'
url: https://arxiv.org/abs/2612.51095
pdf_url: https://arxiv.org/pdf/2612.51095
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: LLM机器人编码代理空间鲁棒性研究
tags:
- LLM-based Agent
- Robot Coding Agent
- Geometric Robustness
- Visual Feedback
- Empirical Study
one_liner: 实证发现GPT驱动的机器人编码代理可通过增量移动与视觉反馈抵抗空间信息误差
practical_value: '- 做电商AR导购、线下服务类端侧Agent时，可设计增量动作+实时视觉反馈的闭环策略，降低对传感器绝对精度的硬件要求

  - Agent在干净无噪场景下的基础任务成功率与噪声场景鲁棒性正相关，优化基础性能可同步提升抗干扰能力

  - 依赖视觉输入的多模态Agent（如直播选品、内容理解Agent）可适当降低输入分辨率，兼顾推理成本与性能'
score: 6
source: arxiv-cs.CL
depth: abstract
---

### 动机
现有代码驱动的机器人操作Agent（RUA）高度依赖深度测量、相机校准生成的抓取点，真实场景下传感器误差、低质视觉输入极易导致任务失败，其空间信息鲁棒性尚未被系统验证。
### 方法关键点
在仿真操作任务中测试GPT驱动RUA对不可靠空间信息的抗干扰能力，设置4档相机平移偏差、多梯度图像分辨率的测试场景，对比不同基线模型的性能差异。
### 关键结果
1. 即使目标坐标缺失或存在系统性偏差，Agent仍可顺利完成任务；
2. 干净场景下成功率越高的模型，4类偏差场景下成功率也更高，Astra系列模型在最大偏移场景下表现显著优于SOL基线；
3. GPT 6.2 Astra在图像分辨率降低时仍能保留大部分性能，鲁棒性来自短步长增量移动+高频观察夹爪、通过视觉反馈修正轨迹的策略。
