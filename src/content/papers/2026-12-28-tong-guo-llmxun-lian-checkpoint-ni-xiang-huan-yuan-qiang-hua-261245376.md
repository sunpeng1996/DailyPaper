---
title: 'RL Can Be Unscrambled: LLM Checkpoints Show What Was Really Rewarded'
title_zh: 通过LLM训练 checkpoint 逆向还原强化学习真实奖励信号
authors:
- Ely Sheikh
affiliations:
- Aix-Marseille University
- University College London
arxiv_id: '2612.45376'
url: https://arxiv.org/abs/2612.45376
pdf_url: https://arxiv.org/pdf/2612.45376
published: '2026-12-28'
collected: '2026-12-29'
category: Training
direction: LLM训练审计 · RL奖励信号还原
tags:
- Reinforcement Learning
- Checkpoint
- Training Audit
- LoRA
- Reward Modeling
one_liner: 比对RL训练前后的LLM checkpoint权重变化，还原真实奖励、验证训练日志真实性
practical_value: '- 做LLM微调/RLHF优化的业务（如电商文案生成、Agent决策优化），可用该方法校验实际训练奖励和预期是否一致，避免日志错误、掩码错误导致的训练效果偏离预期

  - 用LoRA做业务微调的场景，可通过监控低秩适配器权重变化，反向定位训练数据中哪些样本有效驱动了效果提升，降低调参成本

  - Agent训练的合规审计场景，可通过权重变化还原是否有违规奖励信号被注入，比如电商推荐Agent有没有被违规植入特定商品的偏好奖励'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
RL训练LLM的过程通常仅依赖开发者提供的日志，但日志可能丢失、篡改、不完整，外部审计方无法验证训练过程真实性，比如是否存在未公开的奖励规则、是否遗漏训练步骤，此前无可靠方法从训练产物反向还原真实训练过程。

### 方法关键点
- 利用LLM输入嵌入层权重变化判断token是否出现在训练数据中，输出层/深层网络权重的升降判断对应token所属样本是否获得高于平均的奖励
- 全量微调场景下，通过输入输出嵌入层权重变化建立线性方程组，解出每个训练样本的真实奖励
- LoRA微调场景下，通过低秩适配器的权重变化反向拟合样本奖励，支持单步日志校验
- 无需训练代码、评分器，仅需训练前后的checkpoint、生成文本及采样概率即可完成审计

### 关键实验
实验覆盖8B~120B不同规模模型，包含全量微调、LoRA、PPO、GRPO等多种训练范式：
- 伪造日志校验：120B模型场景下识别194/200份伪造日志，30B模型48份奖励规则声明全部识别正确
- 奖励还原准确率：配对样本奖励识别准确率94%，远高于仅通过文本判断的87.3%
- LoRA场景下，保留一个中间checkpoint可将伪造日志识别准确率从146/200提升至197/200

### 核心结论
权重可以反驳日志的真实性，但无法证明日志是真的
