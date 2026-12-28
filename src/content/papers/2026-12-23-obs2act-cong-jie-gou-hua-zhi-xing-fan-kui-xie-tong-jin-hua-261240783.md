---
title: 'Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution
  Feedback'
title_zh: Obs2Act：从结构化执行反馈协同进化可复用工具与任务经验
authors:
- Weiyao Zhang
- Guojin Zhong
- Yue Han
- Qirong Wen
- Yunbo Tao
- Shikun Yang
- Conghan Yue
- Xingsong Ye
- Zhineng Chen
affiliations:
- Institute of Trustworthy Embodied AI, Fudan University
arxiv_id: '2612.40783'
url: https://arxiv.org/abs/2612.40783
pdf_url: https://arxiv.org/pdf/2612.40783
published: '2026-12-23'
collected: '2026-12-28'
category: Agent
direction: 具身Agent · 工具与经验协同进化
tags:
- EmbodiedAgent
- ToolEvolution
- ExperienceReuse
- Blackboard
- ZeroShotTransfer
one_liner: 提出分离文本策略记忆与可执行感知工具的Agent协同进化框架，无参数更新即可积累泛化技能
practical_value: '- 可将业务Agent的执行经验拆分为**高层文本策略库+低层可执行工具库**两层结构，解决纯文本记忆无法处理精确数值计算、上下文膨胀的问题：例如电商导购Agent可把商品规格核算、券后价计算封装为可复用工具，策略层仅存储促单、售后的话术逻辑

  - 结构化Blackboard机制可直接复用：每个子任务仅传递包含目标、观测、决策、动作、结果的紧凑记录，替代全量历史上下文，实测可压缩80%以上输入tokens，多轮用户交互类推荐/广告Agent可借此大幅降低推理成本

  - 跨子任务回溯归因机制可复用到推荐系统badcase迭代：自动区分失败根因是策略层规则缺陷还是工具层计算错误，分别迭代对应模块，避免无效规则的冗余累加

  - 可落地「大模型生成工具+小模型调用工具」的部署架构：进化后的工具库可零-shot迁移到轻量LLM，平衡业务效果与推理时延，适配电商高并发场景的性能要求'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有具身Agent大多将历史执行轨迹存储为纯文本，感知控制原语固定，无法处理多模态观测下的3D几何计算、接触判定等精确需求；长序列多模态日志不仅会导致上下文膨胀，也无法区分失败根因是上游规划错误还是局部感知缺陷，大幅限制了跨episode的经验复用效率。

### 方法关键点
- 双存储解耦设计：将经验拆分为**可执行感知工具库**（处理3D位姿计算、接触校验等精确任务）和**文本经验记忆库**（存储高层策略、前置条件、失败教训）两类，分别迭代
- 结构化Blackboard机制：每个子任务执行完成后写入包含目标、关键观测、决策、动作、验证结果的紧凑记录，下游子任务仅接收Blackboard记录而非全量历史日志，截断上下文膨胀
- 事后回溯路由机制：每轮任务结束后跨子任务回溯记录，重复感知流程合并为新工具，感知类错误引导工具修复，规划类错误更新文本经验，所有工具更新需通过验证才会生效

### 关键实验结果
在3个真实机器人任务、5个RoboDojo模拟任务上对比纯文本记忆基线RPent：3轮协同进化后整体任务成功率提升40pp，单次成功任务摊销token降低44.3%；冻结工具库后在相机/物体偏移场景下保持100%成功率，上下文输入token压缩超80%；零-shot迁移到未见过的触觉任务，将Qwen3.8 Flash Next的接触类插入任务成功率提升60pp。

**最值得记住的一句话**：将符号化策略记忆与程序化感知工具解耦，是Agent无需参数更新就能高效积累、泛化技能的可行路径。
