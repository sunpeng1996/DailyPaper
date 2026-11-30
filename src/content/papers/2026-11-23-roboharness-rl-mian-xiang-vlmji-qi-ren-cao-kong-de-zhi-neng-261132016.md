---
title: 'RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation'
title_zh: RoboHarness-RL：面向VLM机器人操控的智能体强化学习框架
authors:
- Liyang Li
- Mingyu Liu
- Xiaoman Li
- Zhiyue Zhao
- Jin-Chuan Shi
- Canyu Zhao
- Haokai Zhang
- Jinyuan Tian
- Linhao Zhong
- Hao Chen
affiliations:
- Zhejiang University, State Key Lab of CAD & CG
arxiv_id: '2611.32016'
url: https://arxiv.org/abs/2611.32016
pdf_url: https://arxiv.org/pdf/2611.32016
published: '2026-11-23'
collected: '2026-11-30'
category: Agent
direction: VLM智能体 · 工具调用强化学习
tags:
- VLM
- RL
- GRPO
- Agentic RL
- Tool Calling
one_liner: 基于GRPO的Agentic RL框架优化VLM机器人工具调用，无需VLA/WAM，性能大幅超越SFT基线
practical_value: '- 分层记忆设计可直接迁移至多轮对话Agent、电商导购Agent的上下文管理，「历史摘要+失败记录+最近窗口」的结构可砍半prompt
  token量，同时提升任务成功率，降低推理成本

  - 自适应任务调度策略可用于推荐系统RL微调、搜索Query改写Agent训练，优先为中等难度、有学习信号的任务分配采样权重，跳过全对/全错任务，大幅提升训练效率

  - GRPO做多轮工具调用微调的范式可迁移至电商智能客服、广告投放Agent优化，仅用任务成败稀疏奖励即可降低重复调用率，提升错误恢复能力，减少无效交互'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有Agentic Harness可让VLM通过工具调用操控机器人，但小参数量开源VLM性能远低于闭源大模型，仅靠SFT蒸馏上限低；传统VLA/WAM依赖特定动作模型，灵活性差，多轮交互的上下文膨胀、低效任务采样也推高了RL训练成本。

### 方法关键点
- 两阶段训练：先基于GPT-6 Astra的成功示范做LoRA SFT，让小模型掌握基础工具调用逻辑，再用GRPO做多轮Agentic RL微调，仅用任务成败+无效调用惩罚的稀疏奖励，无需VLA/WAM生成动作
- 设计LiteHarness分层记忆：上下文由历史动作摘要、失败调用记录、最近K轮交互三部分组成，旧交互仅保留关键信息，图像仅保留最近3帧，prompt token量比压缩全历史砍半，同时提升性能
- 自适应任务调度：连续全对的任务暂时跳过采样，连续全错的任务直接移除，难任务分配2倍采样权重，把算力集中在有学习信号的样本上

### 关键实验
采用Qwen3.5-9B作为backbone，在RoboTwin 2.0、LIBERO-Pro两个机器人操控基准测试：相比SFT基线，RL后清洁场景成功率从31.2%升至44.0%，随机场景从26.4%升至38.0%，LIBERO-Pro平均成功率从57.8%升至73.3%；重复工具调用率最多降4倍，成功交互的模型调用量降1/3，错误反馈后恢复成功率提升近10pct。

最值得记住的一句话：多轮工具调用型Agent的RL优化，上下文管理效率和训练样本调度优先级的收益，远高于单纯堆模型参数量。
