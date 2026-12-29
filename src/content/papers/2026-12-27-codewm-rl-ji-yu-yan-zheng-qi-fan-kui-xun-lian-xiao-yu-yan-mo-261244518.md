---
title: 'CodeWM-RL: Training a Small Language Model to Write Executable World Models
  from Verifier Feedback'
title_zh: CodeWM-RL：基于验证器反馈训练小语言模型生成可执行世界模型
authors:
- Jiaxin Bai
- Jiaxuan Xiong
- Weizhi Fei
- Hao Shi
- Hongjun Xu
- Yufei Li
- Yisen Gao
- Haoyu Huang
- Zhongwei Xie
- Hong Ting Tsang
affiliations:
- Hong Kong Baptist University
- Tsinghua University
- The Hong Kong University of Science and Technology
- The Hong Kong University of Science and Technology (Guangzhou)
arxiv_id: '2612.44518'
url: https://arxiv.org/abs/2612.44518
pdf_url: https://arxiv.org/pdf/2612.44518
published: '2026-12-27'
collected: '2026-12-29'
category: Agent
direction: Agent 可执行世界模型 RL 优化
tags:
- World Model
- GRPO
- LoRA
- Reinforcement Learning
- LLM Agent
one_liner: 通过分层奖励、阶段解耦、规划感知选择让4B小模型生成的可执行世界模型效果追平零-shot 671B大模型
practical_value: '- 偏态样本RL奖励设计：可复用「按动作+效果分层加权」的奖励函数，替代普通按样本加权，避免模型学习高频无效行为，比如电商推荐RL排序中给稀有高价值转化（如付费）更高权重，避免模型只优化点击

  - 多任务模块解耦训练：相同底座加载不同LoRA适配器处理不同子任务（如状态预测用RL训练的LoRA，奖励预测用SFT的LoRA），避免多任务信号冲突，可直接复用到生成式推荐的多目标生成任务

  - 下游感知的候选选择：生成结果评估不只用单步准确率，增加下游任务（如规划、推荐全链路转化率）的校验环节，解决训练目标和业务目标的错位问题，比如推荐候选排序不仅看点击率预估分，还要加链路GMV预估过滤'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
可执行世界模型是Agent规划的核心依赖，现有方案要么用大模型零-shot生成成本高，要么小模型用SFT/普通RL训练时存在三大痛点：偏态探索日志让模型忽略稀有关键交互、RL优化提升状态预测但损害奖励预测能力、高单步准确率不代表高规划成功率，小模型落地门槛高。

### 方法关键点
- 效果分层reward奖励：将transition按「动作+是否改变状态」分组，每组准确率权重相等，稀有交互和高频动作贡献相同，避免模型学习shortcut
- 阶段解耦训练：世界模型拆分为状态预测、结果（奖励+终止）预测两个独立模块，状态预测用GRPO训练的LoRA，结果预测保留SFT训练的LoRA，解决RL侵蚀奖励先验的问题
- 规划感知选择：候选模型排序不仅看日志拟合准确率，还要加BFS校验是否能触发奖励，避免选择无法引导规划的无效模型

### 关键实验
在33个跨域环境（网格、街机、物理控制等）验证：Qwen3.5-4B版本比纯SFT测试集成功率从36.3%提升到44.2%，全环境成功率从31.8%提升到47.7%；Qwen3.5-9B推理版测试集成功率达64.0%，超过零-shot DeepSeek-V3 671B的61.6%，9个未见过的Extra-Test任务成功率达88.5%。

**最值得记住的一句话**：当基于被动探索轨迹做代码生成RL训练时，奖励和选择逻辑要对齐下游规划目标，而不是单纯拟合轨迹似然
