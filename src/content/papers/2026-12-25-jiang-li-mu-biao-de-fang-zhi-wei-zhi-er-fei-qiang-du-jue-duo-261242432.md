---
title: Where Rewards Lie
title_zh: 奖励目标的放置位置而非强度决定多智能体合作行为
authors:
- Samridh Aggarwal
affiliations:
- London School of Economics
- Paris School of Economics
arxiv_id: '2612.42432'
url: https://arxiv.org/abs/2612.42432
pdf_url: https://arxiv.org/pdf/2612.42432
published: '2026-12-25'
collected: '2026-12-29'
category: MultiAgent
direction: 多智体协作 · 奖励设计优化
tags:
- Multi-Agent Learning
- Reward Design
- Cooperation
- Reinforcement Learning
- Transformer
one_liner: 揭示多智能体中公平偏好的放置位置比强度更能决定合作水平
practical_value: '- 做多Agent协同的推荐/广告系统时，公平、效率等约束优先放在动作选择层，不要直接修改RL训练的reward信号，避免学习到错误的动作价值

  - 训练带社会偏好的Agent时，可先通过payoff结构计算reservation dominance阈值，提前预判目标放置的失效点，减少训练试错成本

  - 做LLM Agent的RLHF对齐时，涉及多Agent交互的场景（如多智能体客服、内容分发协作），优先保留原生reward的真实性，对齐约束放在推理侧的action
  sampling阶段'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
多智能体系统设计中通常将公平、合作等社会偏好直接写入奖励信号，目标放置位置的影响长期被视为无足轻重：单智能体场景下偏好放在学习环节或选择环节效果一致，但多智能体交互时该假设不成立，甚至会出现带公平偏好的智能体合作率远低于纯自利智能体的反转现象，亟需明确目标放置的底层规则。
### 方法关键点
- 将公平偏好的放置分为两类：学习层（直接修改用于价值更新的payoff）、选择层（仅在动作采样时融合偏好，不修改学习用的原始payoff）
- 提出**reservation dominance**判定规则：进入学习的信号是否始终将盈利动作的排序高于安全选项，是保证合作行为不崩坏的核心条件
- 覆盖四类验证场景：加权平均更新类学习者的理论证明、多类型博弈仿真、decoder-only Transformer训练实验、预注册真人对照实验
### 关键结果
双人阈值公共品博弈中，纯自利基准合作率为63.8%；选择层放置公平偏好将合作率提升至72.4%，学习层放置则降至52.5%，二者差距达19.9个百分点。Transformer实验中，选择层合作率保持0.74，学习层合作率几乎坍缩为0。真人实验中选择层模型的拟合度显著优于学习层，符合人类实际合作行为模式。
### 核心结论
涉及多智能体交互的目标设计，优先保证学习用的奖励信号真实反映动作的实际价值，对齐约束尽可能放在动作选择阶段，避免训练信号被篡改导致预期行为反转。
