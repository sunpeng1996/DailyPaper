---
title: 'Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use'
title_zh: Youtu-VL-GUI：仅依赖GUI的紧凑型高性能桌面操作Agent
authors:
- Zhixiang Wei
- Yongxiang Hua
- Yunhang Shen
- Zhangquan Chen
- Mingkong Tang
- Haodong Lin
- Zewen Ding
- Zhouyang Jiang
- Kai Wang
- Deqiang Jiang
affiliations:
- Tencent Youtu Lab
- Tencent Cloud ADP Team
arxiv_id: '2612.48633'
url: https://arxiv.org/abs/2612.48633
pdf_url: https://arxiv.org/pdf/2612.48633
published: '2026-12-29'
collected: '2026-12-31'
category: Agent
direction: 单Agent · 多模态GUI桌面操作
tags:
- VL Agent
- Computer Use
- GUI Agent
- MoE
- Reinforcement Learning
- SFT
one_liner: 基于3B激活参数的紧凑型多模态模型，实现跨三大桌面系统的GUI-only操作性能领先
practical_value: '- 训练策略可直接复用：做垂直领域操作类Agent（如电商运营自动化Agent、客服执行Agent）SFT时，仅对有效操作步骤计算损失，错误步骤保留上下文但不参与反向传播，避免模型学习错误操作路径

  - 长序列RL优化Trick：长路径任务用细粒度分阶段奖励替代二元奖励，搭配历史轨迹前缀树定位关键错误步，可解决电商导购、广告投放等长路径操作Agent的信用分配难问题，大幅提升RL训练效率

  - 轻量化部署参考：采用MoE架构仅激活小部分参数，兼顾效果与推理延迟，适合业务端对延迟要求高的操作类Agent部署方案'
score: 9
source: huggingface-daily
depth: full_pdf
---

### 动机
现有GUI桌面操作Agent要么依赖API/CLI接口适配成本高、覆盖场景有限，要么采用超大参数模型部署成本居高不下，开源紧凑型模型的纯GUI操作性能远落后于闭源系统，无法满足用户可观测、可干预的桌面自动化需求。
### 方法关键点
- 数据层：构建可自动化校验的任务库，从沙箱交互录屏中逆向提取动作序列，仅保留验证通过的成功轨迹作为训练数据，大幅降低标注成本
- SFT阶段：仅对轨迹中的有效操作步计算损失，错误步骤保留上下文但不参与训练，分短/长上下文两阶段训练，最长支持256K序列，最后将SFT模型与基座模型权重线性插值融合，恢复通用能力
- RL阶段：采用完全异步的跨平台训练框架，用细粒度奖励替代二元奖励提升信号密度，基于历史轨迹前缀树实现单步信用分配，大幅提升长序列任务的训练效率
### 关键结果
跨macOS/Windows/Ubuntu三大系统测试，对比Qwen、DeepSeek、GLM等开源基线：macOS上MacAgentBench得分75.0%、MacArena得分89.6%，位列开源第一；Ubuntu上OSWorld 2.1长流程任务得分56.1%，为开源GUI-only方案最高；Windows上Windows Agent Arena得分67.5%，性能追平参数大1个数量级的开源模型，仅激活35B总参数中的3B参数。

最值得记住的一句话：对于操作类Agent，训练过程中错误步骤的上下文保留、细粒度奖励和精准信用分配，远比盲目堆参更能提升性能和落地可行性。
