---
title: 'Learning From Its Own Critique: Dynamic Rich-Feedback Alignment in Multi-Turn
  Dialog'
title_zh: 多轮对话动态富反馈对齐：利用模型自身批判完成自训练
authors:
- Siddharth Sabata
- Sanjana Ravi
- Bogdan Salyp
- Callum Ward
- Miguel Neves Fonseca
- William Baker
- Mohd Sadiq
- Rajath Rao
- Vincent Wilmet
- Prasad Vellanki
affiliations:
- Inflection AI
arxiv_id: '2612.45732'
url: https://arxiv.org/abs/2612.45732
pdf_url: https://arxiv.org/pdf/2612.45732
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: 多轮对话Agent 自蒸馏对齐训练
tags:
- RLHF
- Self-Distillation
- GRPO
- Multi-Turn Dialog
- Alignment
one_liner: 发现多轮对话自批判蒸馏的能力门槛，仅32B及以上规模模型可实现性能收益
practical_value: '- 电商客服/导购Agent做多轮对齐时，可先做离线批判有效性筛查，提前判断当前模型规模是否适合引入自批判蒸馏，避免负向收益

  - 可复用失败路由的混合训练范式：成功轨迹用GRPO做标量奖励优化，失败轨迹补充自批判蒸馏，平衡训练效率和效果稳定性

  - 做用户模拟器时，可参考其带隐藏状态的多轮仿真设计，用于电商导购、客服场景的Agent预训练，降低真实用户侧的试错成本'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
多轮对话RLHF仅依赖终端标量奖励，单轮回复的信用分配能力差，文本批判虽能给出具体失败原因，但现有研究未明确多大规模的模型能有效利用自批判信号完成对齐，盲目引入反而可能导致性能退化、模型走样。

### 方法关键点
- 构建英文多轮情感支持环境RLVER-EN，含500个训练用户人设、100个验证人设，冻结的同系列LLM用户模拟器会输出隐藏情感状态、终端标量奖励以及轨迹文本批判，策略模型仅可见对话内容
- 采用失败路由的混合训练范式：成功轨迹（奖励≥0.75）仅用GRPO优化，失败轨迹额外引入自蒸馏损失：将批判文本拼接到对话上下文作为特权信息，同参数模型作为教师，用JS散度将教师分布蒸馏给无批判输入的学生策略
- 实验覆盖Qwen3四个规模：8B、14B、30B-A3B（MoE，活跃参数3B）、32B，所有训练配置固定，单种子控制变量

### 关键实验结果
- 离线预筛查显示，8B模型加入批判后回复得分下降2.21分，32B模型提升2.13分，增益随规模单调提升
- 在线训练阶段，8B模型加自蒸馏后平均收益为-2.4个百分点，32B模型平均收益+1.8个百分点，达到0.70准确率的步数比GRPO少33%，最佳 checkpoint 得分比GRPO高0.02
- 30B-A3B MoE模型无显著收益，说明仅总参数规模不决定自批判蒸馏效果，活跃参数能力更关键

### 核心结论
富反馈本身不自动产生训练收益，其效果完全取决于学习者是否具备解读反馈的能力门槛。
