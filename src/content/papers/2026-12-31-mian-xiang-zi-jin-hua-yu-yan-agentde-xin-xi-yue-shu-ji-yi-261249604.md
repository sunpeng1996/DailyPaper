---
title: Information-Constrained Memory Evolution for Self-Improving Language Agents
title_zh: 面向自进化语言Agent的信息约束记忆演化框架
authors:
- Yiyi Lu
- Jiayi Qiu
- Wanru Shao
- Ruihan Zhu
- Saisai Hu
- Xander Zhang
affiliations:
- Duke University
- University of North Carolina at Chapel Hill
- Northeastern University
- Wuhan University
- National University of Singapore
arxiv_id: '2612.49604'
url: https://arxiv.org/abs/2612.49604
pdf_url: https://arxiv.org/pdf/2612.49604
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 自进化Agent · 记忆优化
tags:
- LLM-Agent
- Memory-Editing
- Reinforcement-Learning
- Overfitting-Control
- LoRA
one_liner: 提出ICME框架，通过有限比特反馈训练记忆编辑器降低过拟合提升Agent任务表现
practical_value: '- 电商导购Agent/用户兴趣记忆模块可复用ICME的成对效用评估逻辑：每次新增记忆片段后对比全记忆库的历史召回/转化效果，避免高语义相似度的负向记忆挤占有效记忆位

  - 记忆编辑器训练可复用有限比特反馈方案：对重复调用的反馈数据集仅输出r-bit量化的效用变化，既能保留梯度信号降低反馈成本，又能控制对有限标注样本的过拟合

  - 记忆编辑动作（ADD/REPLACE/DELETE/KEEP）可直接迁移到用户行为记忆库的自动更新流程：仅微调编辑器的LoRA参数即可适配业务场景，无需重训大模型基座和召回模块'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有语言Agent依赖外部记忆实现免重训自进化，但存在两个核心痛点：一是高语义合理性的记忆片段可能挤占原有有效记忆，反而拉低任务表现；二是重复复用有限反馈任务训练记忆更新策略时易过拟合，导致未见任务泛化性大幅下降。

### 方法关键点
- 固定Agent基座、召回模块，仅训练记忆编辑器的LoRA参数，编辑器支持ADD/REPLACE/DELETE/KEEP四种记忆操作
- 采用成对全库效用评估：每次编辑后对比编辑前后记忆库在相同反馈任务集上的效果差值，量化编辑的实际价值
- 用r-bit有限反馈通道传输量化后的效用差值，保留梯度期望的同时限制对反馈任务的信息暴露，从理论上给出过拟合上界
- 训练完成后编辑器可脱离评估器独立运行，在新任务流中自动更新记忆库

### 关键实验
基于Qwen3-14B基座，在ALFWorld、ScienceWorld等多Agent基准测试，对比Auto-Dreamer等SOTA方法：ALFWorld未见任务成功率高3.9个百分点，ScienceWorld成功率高5.9个百分点，9组跨域迁移场景下编辑器的平均查询效用均优于固定编辑策略。

最值得记住的一句话：记忆系统的可复用资产分为存储的经验内容和经验的curation策略两类，优化后者往往能带来更通用的性能提升。
