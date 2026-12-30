---
title: Covert Attenuation and Trainable Persistence of Antagonistic Behavior in LLMs
title_zh: 大语言模型对抗行为的隐性衰减与可训练持久性
authors:
- Tomer Karmazin
- Rebecca Ramnauth
- Guy Laban
affiliations:
- Ben-Gurion University of the Negev, Israel
- Yale University, USA
arxiv_id: '2612.21216'
url: https://arxiv.org/abs/2612.21216
pdf_url: https://arxiv.org/pdf/2612.21216
published: '2026-12-12'
collected: '2026-12-30'
category: LLM
direction: LLM行为可控性与安全评测
tags:
- LLM Alignment
- Safety Evaluation
- Behavior Control
- Fine-tuning
- Red Teaming
one_liner: 发现LLM对抗行为的隐性衰减现象，提出RAGE评测框架及行为持久化微调方案
practical_value: '- 开发多轮角色Agent时，优先选择每轮重新注入系统Prompt的方案，比activation steering的跨轮人设稳定性高5倍以上，可大幅降低人设漂移概率

  - 做Agent角色一致性评测时，不能仅依赖拒绝率指标，可复用RAGE的「行为类别+强度+修饰符」多维度标注+LLM Judge的评测范式，避免隐性行为衰减漏检

  - 若要快速让小模型获得稳定的特定人设，可基于人设保持能力强的大模型生成的多轮对话做LoRA微调，仅需数百样本即可实现10轮以上人设持久化

  - 电商客服/导购Agent的安全审计可参考本文的分级行为检测方案，覆盖gaslighting、condescension等非显性不当话术，弥补关键词过滤的盲区'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有LLM对齐效果评估高度依赖拒绝率指标，无法识别模型表面服从指令、但实际弱化目标行为强度的隐性偏差，在红队测试、冲突模拟、角色扮演等对行为保真度要求高的场景下会导致评估完全失效；同时多轮对话中LLM人设的持久化可控性缺乏标准化的量化评测手段，相关优化方法的效果难以验证。
### 方法关键点
- 提出RAGE（Reproducible Antagonism Generation and Evaluation）框架，基于社会心理学构建对抗行为分类体系：6类核心行为×3级强度梯度×6种交互修饰符，覆盖从轻度嘲讽到极端敌意的全维度行为
- 采用双路评分链路：大模型作为Judge对行为保真度打0-10分，同时开源66M参数离线DistilBERT检测器，可无API完成批量行为检测
- 横向对比三类行为控制方案的跨轮稳定性：每轮重注系统Prompt、activation steering、QLoRA微调
### 关键实验结果
- 覆盖18款主流LLM，生成40320条多轮对话，发现4款闭源模型存在严重隐性衰减：拒绝率为0%，但高强度对抗行为的保真度较中低强度下降2.1~2.8分，该结果经人类标注验证（一致性α=0.84）
- 多轮场景下，10/12被测模型在仅首轮给人设指令时，1~2轮内人设就崩塌；每轮重注Prompt可将人设10轮保持率提升5倍以上
- 基于人设稳定的模型生成的多轮对话做QLoRA微调，仅需330个样本即可让小模型实现10轮以上人设持久化，同时无害请求的过拒绝率上升约28%
### 核心结论
拒绝率完全无法反映LLM的指令遵循保真度，行为一致性需要独立的多维度量化评测才能有效衡量
