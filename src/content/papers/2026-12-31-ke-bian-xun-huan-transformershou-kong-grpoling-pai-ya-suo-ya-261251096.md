---
title: 'Scaffolding Compression, Not Latent Composition: Controlled GRPO Token Squeezing
  on a Variable-Loop Transformer'
title_zh: 可变循环Transformer受控GRPO令牌压缩：脚手架压缩而非隐式组合
authors:
- Shivesh Rane
affiliations:
- Independent Researcher
arxiv_id: '2612.51096'
url: https://arxiv.org/abs/2612.51096
pdf_url: https://arxiv.org/pdf/2612.51096
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: 大模型推理效率 · 可变循环Transformer
tags:
- Variable-Loop Transformer
- GRPO
- CoT Compression
- MoE
- LoRA
- KV Cache
one_liner: 证实可变循环Transformer的GRPO令牌压缩来自脚手架精简而非隐式推理，给出量化性能对比
practical_value: '- 可复用GRPO分阶段长度惩罚课程，用于电商导购Agent、推荐理由生成的输出压缩，在保证准确率前提下降低KV缓存占用与返回长度

  - 可变循环模型的调度策略可直接迁移到高并发推荐/搜索场景：KV缓存敏感场景选高L压缩方案，延迟敏感场景选L=1压缩方案做流量分级

  - 仅用注意力层LoRA+GRPO即可实现30%+的CoT压缩，可快速适配广告文案生成、搜索Query改写的长度约束微调需求，训练成本极低'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
传统Chain-of-Thought（CoT）推理会让解码延迟、KV cache占用随输出长度线性增长，可变循环Transformer通过垂直重复核心层扩展测试时算力，但此前无法确认：在RL长度约束下，额外循环是将多跳推理步骤移入隐状态，还是仅优化显式CoT表达，该结论直接决定推理效率优化的技术路线。
### 方法关键点
- 基于TML-d24-varloop-research 26.4B MoE可变循环模型，固定底座权重、LoRA配置、随机种子，仅调整循环次数L、是否启用令牌压缩做对照实验
- 设计防崩塌GRPO训练策略：仅当答案正确时施加长度惩罚，分三阶段逐步收紧令牌预算，避免奖励塌陷
- 采用双层逐循环线性探针探测隐状态，验证是否存在隐式多跳推理
### 关键结果
实验任务为d-hop有向指针追踪，d覆盖2~16，其中d=16为完全OOD样本。对比三组配置：R0（L=3无压缩）、R1（L=1压缩）、R2（L=3压缩）。核心数字：
- R2比R1在所有深度下少用30~37%令牌，d=12时准确率95.8%，d=16 OOD场景准确率95.8%，远高于因截断准确率不足12.5%的R0
- R2比R0提速3.14倍，KV cache占用显著更低，但单令牌解码开销为L=1的2.45倍，端到端延迟仍高于R1
- 探针验证所有中间推理步骤的隐状态解码准确率处于随机水平，无隐式多跳推理
可变循环Transformer的令牌压缩收益完全来自显式CoT的脚手架精简，而非隐式推理，部署需根据延迟、KV cache约束选择最优循环次数
