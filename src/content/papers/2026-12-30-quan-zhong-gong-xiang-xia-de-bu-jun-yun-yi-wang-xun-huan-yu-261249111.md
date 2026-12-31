---
title: 'Shared Weights, Uneven Forgetting: Unlearning in Looped Language Models'
title_zh: 权重共享下的不均匀遗忘：循环语言模型去学习研究
authors:
- Tongyao Zhu
- Wai Hong Teh
- Timothy Baldwin
- Min-Yen Kan
affiliations:
- National University of Singapore
- Mohamed bin Zayed University of Artificial Intelligence
arxiv_id: '2612.49111'
url: https://arxiv.org/abs/2612.49111
pdf_url: https://arxiv.org/pdf/2612.49111
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: 循环语言模型 · 知识去学习
tags:
- Looped LM
- Machine Unlearning
- NPO
- Weight Sharing
- Knowledge Forgetting
one_liner: 提出LoopNPO解决循环语言模型跨轮次遗忘不一致问题，仅监督少量轮次即可覆盖全循环并节省算力
practical_value: '- 业务中使用多轮迭代推理的Looped LM做Agent思考、生成式推荐时，做敏感知识擦除/合规去学习不能仅监督最后一轮输出，否则浅层轮次残留的知识会导致召回/生成违规内容，引发合规风险

  - 可复用LoopNPO的高效去学习策略：仅监督前2-3个浅层轮次+1个较深层轮次，无需覆盖所有推理轮次，针对64轮的Looped LM可节省62%的去学习GPU时间，兼顾效果和成本

  - 自研共享权重的循环结构轻量化LLM时，可适当提升输入重注入权重、降低历史隐态依赖，减少跨轮次行为不一致性，降低后续微调、对齐、去学习的落地成本'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
Looped LM通过重复调用共享权重的Transformer块扩展推理计算，是当前LLM降本提效的主流架构方向之一，但传统去学习方法仅监督单轮输出时，用户仅需调整推理轮次即可恢复已被擦除的知识，存在严重的合规、安全隐患，业界缺乏针对这类模型的低成本高覆盖率去学习方案。
### 方法关键点
- 提出跨轮次遗忘转移矩阵评估框架，定义residual knowledge指标量化单轮去学习后其他轮次的知识残留程度，阈值<=0.1即判定该轮次知识被清除
- 提出LoopNPO方法，对选定的多个轮次分别计算NPO损失后平均更新参数，无需监督全量轮次
- 基于遗忘跨轮次传递的特性，制定监督轮次选择策略：仅需覆盖少量浅层轮次+1个较深层轮次，即可覆盖所有推理轮次的遗忘效果
### 关键实验结果
在TOFU虚构作者去学习基准测试：针对4轮的Ouro-2.6B，LoopNPO可将所有轮次最大residual knowledge从单轮NPO的0.38降至0.04，保留集ROUGE-L从0.84提升至0.90；针对64轮的Huginn-3.5B，仅监督1、2、4、8四个轮次即可覆盖全部64轮，GPU时间仅为监督32轮NPO的38%，节省62%算力。

**最值得记住的一句话**：共享权重不代表共享行为，循环语言模型的不同推理轮次可能存在完全独立的知识表征，任何微调、对齐、去学习操作都需验证全轮次的输出一致性。
