---
title: 'DuplexBridge: Enabling Full-Duplex GUI Interaction with Turn-Based Large Multimodal
  Models'
title_zh: 'DuplexBridge: 为回合制多模态大模型实现全双工GUI交互'
authors:
- Caoyuan Ma
- Zhimin Zhang
- Ji Zhao
- Taiqiang Wu
- Wenzheng Chang
- Haiyuan Wan
- Shuai Dong
- Xuehui Wang
- Yongfu Zhu
- Wenqi Shao
affiliations:
- UTokyo
- JD.COM
- PKU
- HKU
- THU
arxiv_id: '2612.50494'
url: https://arxiv.org/abs/2612.50494
pdf_url: https://arxiv.org/pdf/2612.50494
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: Agent 全双工GUI交互优化
tags:
- Full-duplex Interaction
- GUI Agent
- LMM
- LoRA
- Turn-based API
one_liner: 在客户端与云侧回合制规划器间新增轻量全双工交互层，大幅降低API开销并提升响应速度
practical_value: '- 当业务用云侧黑盒LLM/LMM做Agent规划时，可复用本架构的本地轻量交互层设计，仅用LoRA微调小模型做触发决策，大幅降低API调用成本，同时支持用户中途修改需求不打断流程

  - 版本化执行门的设计可直接复用在需要支持用户中途修正指令的推荐/导购Agent场景，避免旧指令的结果误触达用户，保证零错误输出

  - 小模型仅做有限控制空间（5个控制token）的决策方案，用极少训练数据（3k+条流数据）即可收敛，适合快速落地业务场景，不需要复杂的端到端Agent训练'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
主流云侧多模态大模型（LMM）均为回合制API，生成过程中无法接收新输入；开源GUI Agent若采用轮询方式调用云规划器，存在API成本高、上下文窗口膨胀、延迟高三大问题，同时无法支持用户中途修改指令的全双工交互需求。

### 方法关键点
- 架构：在客户端与云侧回合制规划器之间新增全双工交互控制层，本地轻量模型仅做两类决策：LISTEN/CALL的移交决策、KEEP/HOLD/REVOKE的授权决策，不生成具体执行动作
- 工程：新增版本化执行门，用户每修改一次指令即升级版本号，仅匹配最新版本的规划结果可执行，避免旧指令结果误触达
- 训练：仅用3118条连续交互流数据，对MiniCPM-o 4.5最后16层做rank=16的LoRA微调（仅6.82M可训练参数），用角色加权损失解决样本不均衡问题

### 关键实验
离线在Workday-50数据集测试，交叉编辑撤销准确率98.0%，四元授权重调度准确率92.0%，零无效输出；端到端在AnyDive的92个GUI任务上搭配DeepSeek V4.1 Flash，对比高并发异步轮询基线：任务完成率95.7%（vs 基线87.0%），匹配成功的规划器调用量下降91.5%，中位发布到交付延迟1.87s（vs 基线1.99s），错误交付率为0。

### 核心结论
全双工交互能力可以是Agent架构的固有属性，哪怕底层规划器是纯回合制的黑盒API。
