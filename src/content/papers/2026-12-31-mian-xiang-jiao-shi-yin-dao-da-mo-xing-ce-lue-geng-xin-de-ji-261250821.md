---
title: 'From Signs to Steps: Three Levels of Auditing Teacher-Guided Policy Updates'
title_zh: 面向教师引导大模型策略更新的三层审计方法
authors:
- Sanjeda Akter
- Ibne Farabi Shihab
- Oishee Debnath
affiliations:
- BRAC University
- North South University
arxiv_id: '2612.50821'
url: https://arxiv.org/abs/2612.50821
pdf_url: https://arxiv.org/pdf/2612.50821
published: '2026-12-31'
collected: '2027-01-01'
category: Training
direction: 大模型对齐训练 · 策略更新审计
tags:
- LLM Alignment
- GRPO
- Policy Optimization
- Training Audit
- LoRA
one_liner: 提出三层审计框架量化教师引导大模型策略更新的符号、梯度与全步骤误差
practical_value: '- 做电商导购Agent、商品文案生成Agent的GRPO/RLHF训练时，不要仅抽检单条响应的reward误差，整组校验centered
  sign一致性可降低6~10pp的组级错误漏判

  - 策略更新前可新增梯度有效性校验：对比带当前梯度与零梯度的更新结果，精准归因新增梯度的实际贡献，过滤无效更新

  - 模型更新上线前的效果校验不要依赖单一held-out面板，建议用独立拆分的双面板验证，降低抽样偏差导致的误判

  - 做训练gating策略选型时，不要仅对比原生loss，需补充temperature scaling后的loss对比，原生loss差异大概率由置信度尺度偏差导致，不影响实际排序效果'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
GRPO等教师引导的策略优化方法是当前大模型对齐的核心技术，但现有校验机制仅抽检单条响应的reward误差，会严重漏判组内中心化优势的符号错误，同时无法区分新增梯度、优化器历史动量对最终更新效果的贡献，容易引入无收益甚至有害的策略更新。

### 方法关键点
- 三层审计框架：第一层校验组内中心化优势符号与真值的一致性，第二层对比带当前梯度、零梯度两种更新的损失差，第三层校验全更新步骤在独立held-out面板的损失变化
- 基于Clopper-Pearson上界选择符合风险要求的gating规则，确保准入训练的样本组错误率低于预设阈值
- 提出基于损失非负性的序贯测试方法，可提前终止有害更新的校验，降低评估资源消耗

### 关键实验结果
实验覆盖MATH（Level3-5）、RACE、CommonsenseQA数据集，采用Qwen、Llama系列模型做LoRA微调，Mistral-7B作为教师模型：
1. 单响应抽检在MATH数据集上分别低估Qwen、Llama的组级错误9.2pp、6.6pp
2. 严格gating降低符号错误的同时，原生loss分别升高0.378、0.800 nats，经temperature scaling后差距缩小到~0.03 nats
3. 单一held-out面板与独立验证面板的有害更新判定不一致比例达15.4%（59/384）

### 核心结论
教师引导的策略更新中，单样本校验、梯度贡献、全步骤效果是三个独立的审计维度，不能互相替代。
