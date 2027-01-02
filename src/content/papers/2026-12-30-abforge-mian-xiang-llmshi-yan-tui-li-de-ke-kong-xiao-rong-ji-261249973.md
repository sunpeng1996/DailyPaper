---
title: 'ABForge: Advancing Experimental Reasoning in LLMs from Verification Targets
  to Controlled Ablation Design'
title_zh: ABForge：面向LLM实验推理的可控消融设计框架
authors:
- Cai Xu
- Zheyuan Yang
- Yilun Zhao
affiliations:
- Zhejiang University
- Tongji University
- Yale University
arxiv_id: '2612.49973'
url: https://arxiv.org/abs/2612.49973
pdf_url: https://arxiv.org/pdf/2612.49973
published: '2026-12-30'
collected: '2027-01-02'
category: Training
direction: 科研Agent 实验推理能力训练
tags:
- LLM
- Post-Training
- SFT
- GRPO
- Ablation Study
- Reasoning
one_liner: 提出审计闭环+两阶段后训练的ABForge框架，大幅提升LLM的消融实验设计能力
practical_value: '- 审计闭环CoT合成方法可复用：训练业务场景Agent（如推荐策略调优Agent、电商文案生成Agent）时，用生成-审计-多轮修正的流程构建高质量SFT数据，比直接抓取的零散片段效果更优

  - 分权重rubric奖励机制可迁移：电商文案生成、推荐理由生成等垂直场景的GRPO训练中，按业务优先级设置Critical/Major/Minor权重的奖励规则，可大幅提升生成结果的业务契合度

  - 两阶段后训练流程可复用：垂直场景小模型微调时，先通过SFT让模型学习任务范式，再用任务定制化奖励做RL微调，8B级小参数模型也能超过更大参数的通用开源模型

  - 非可验证任务的评估方法可复用：推荐系统消融实验设计、策略效果归因等场景，可复用语义匹配+分维度rubric的评估范式，大幅降低人工评估成本'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
科研Agent已可端到端规划运行实验，但严谨的可控消融实验设计仍高度依赖人工，耗时久、门槛高；现有方案仅覆盖给定目标下的消融设计，无配套训练数据，无法同时解决「该验证什么」和「怎么设计可控实验」两个核心问题。
### 方法关键点
- 任务拆分：将消融设计拆为2个独立任务，Task1从无消融的论文上下文中识别2-6个最需验证的消融目标，Task2基于给定目标输出符合原实验设置的完整可控消融方案
- 数据构建：从8万余篇顶会/高引CS论文中提取无消融上下文，补全消融实验的缺失细节，通过生成-审计-多轮修正的闭环流程合成带CoT的高质量SFT数据，同时为每个实验生成带Critical/Major/Minor权重的奖励rubric
- 两阶段后训练：基于Qwen-3-8B先做SFT冷启动，再用GRPO做RL微调，Task1奖励匹配目标语义+特异性，Task2奖励分权重rubric符合度+规则惩罚
### 关键结果
- 构建1000例专家标注的Ablation-Eval基准，覆盖40个CS子领域。ABForge-8B在该基准上Task1得分从基线45.8提升至59.2，Task2从51.8提升至67.8，优于所有同期开源模型（包括参数更大的DeepSeek-V3.2、Qwen4-35B）
- 消融验证：去掉审计闭环会让Task2得分下降10.3分；外部迁移上，AbGen基准得分3.21与Qwen4-35B-A3B持平，AblationBench上F1@5从0.30提升至0.38
### 核心结论
针对非可验证的推理类任务，审计闭环的CoT合成+分权重rubric奖励的两阶段后训练，可让小参数模型达到甚至超过大得多的通用模型的效果
