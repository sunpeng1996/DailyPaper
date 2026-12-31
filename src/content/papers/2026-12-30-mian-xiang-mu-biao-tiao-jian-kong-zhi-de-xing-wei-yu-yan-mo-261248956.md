---
title: Pretraining and Fine-Tuning Behaviour Language Models for Goal-Conditioned
  Control
title_zh: 面向目标条件控制的行为语言模型预训练与微调
authors:
- Piotr Bednarski
- Maciej Pająk
- Przemek Witaszczyk
affiliations:
- Jagiellonian University, Kraków, Poland
arxiv_id: '2612.48956'
url: https://arxiv.org/abs/2612.48956
pdf_url: https://arxiv.org/pdf/2612.48956
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 行为建模 · LLM 范式迁移
tags:
- Behaviour Language Model
- Goal-Conditioned Control
- GRPO
- Open-loop Agent
- Decoder Transformer
one_liner: 将LLM训练范式迁移到智能体行为序列建模，实现无显式状态输入的目标条件控制
practical_value: '- 做任务型Agent（如电商导购Agent、用户运营Agent）时，可参考将行为序列全部token化的思路，把用户交互、动作、目标都映射到统一token空间，直接复用LLM的预训练+微调
  pipeline

  - 长序列任务RL微调可复用GRPO的credit分配trick：仅给关键决策token（如推荐动作、话术生成token）分配梯度，无关中间token（如页面跳转路径token）不参与policy梯度计算，大幅提升微调效率

  - 长任务的模型评估不要只看单试次成功率，要统计k次尝试内的成功率，更贴合业务中可重试的场景（如推荐召回链路的多次补召、Agent的多轮重试）

  - 离线训练的序列模型如果长序列尾部效果差，可在预训练后期补充完整序列的训练样本，无需RL就能获得明显效果提升，成本远低于RL微调'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
LLM的预训练+RL微调范式仅在文本、代码等语言类数据上被验证有效，尚未被证明可直接迁移到智能体行为控制场景；传统决策序列模型（如Decision Transformer）依赖状态、奖励等额外输入，无法复用纯decoder LLM的成熟训练链路。
### 方法关键点
- 数据：构建合成 crafting 网格世界，将智能体移动、动作、目标全部映射为255个离散token，用规划器生成200万条合法的目标条件行为episode作为预训练语料，所有序列可被replay checker精确校验合法性
- 预训练：290M参数纯decoder Transformer从头训练，仅做next token预测，输入仅含目标prompt+已生成的行为序列，不输入智能体位置、库存等显式状态
- 微调：采用GRPO做RL微调，reward由replay checker自动计算，仅给动作token分配policy梯度，移动token不参与梯度计算，仅用KL正则约束分布偏移
### 关键结果
在34个目标的测试集上，预训练模型单试次无违规成功率19.5%，64次尝试内成功率99%；GRPO微调后单试次成功率提升到50%，增益达30.5pp；在5个独立生成的世界上微调平均提升8.9pp。约一半的性能增益可通过补充完整序列的继续预训练获得，无需RL。
> 最值得记住的结论：LLM的训练范式可直接迁移到智能体行为控制，RL微调的核心作用是提升预训练已覆盖能力的可靠性，而非扩展能力边界
