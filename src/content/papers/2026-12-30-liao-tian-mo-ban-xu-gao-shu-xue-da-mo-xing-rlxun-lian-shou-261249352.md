---
title: 'Derail, Then Repair: How a Chat Template Inflates Reported RL Gains in Math
  Language Models'
title_zh: 聊天模板虚高数学大模型RL训练收益的机制与修正方法
authors:
- Tusher Bhomik
- Soumik Bhattacharjee
affiliations:
- Bangladesh University of Engineering and Technology (BUET)
arxiv_id: '2612.49352'
url: https://arxiv.org/abs/2612.49352
pdf_url: https://arxiv.org/pdf/2612.49352
published: '2026-12-30'
collected: '2027-01-01'
category: Training
direction: 大模型RL训练 · 评估偏差修正
tags:
- RLVR
- Chat Template
- LLM Training
- Evaluation Bias
- Math LLM
one_liner: 揭示数学大模型RL训练中聊天模板导致的收益虚高问题，提出公平收益拆分方案
practical_value: '- 做LLM微调/RL训练效果评估时，必须同时在训练prompt和统一中性prompt下测试，避免把prompt适配的收益当成核心能力提升，可直接复用文中的收益拆分公式计算真实增益，适用于电商文案生成、query理解、Agent工具调用等微调场景

  - 从基座模型启动RL训练时，可提前测试不同prompt格式对基座的性能损耗，优先选择损伤小的prompt，降低用于修复prompt适配问题的无效训练开销

  - 观察训练早期熵下降趋势时，不要直接归为模型能力提升，可先排查是否是模型停止输出无关内容、适配prompt格式导致的，帮助更快定位训练真实效果'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前基于可验证奖励的RL（RLVR）是提升数学大模型能力的标准方案，多数开源方案从无聊天能力的基座模型启动训练时，会将问题套入聊天模板，且在同模板下评估收益。这种对比存在隐性偏差：基座模型未经过聊天格式训练，陌生的模板会直接拉低其原始性能，导致RL的收益被严重虚高，行业此前缺乏对该偏差的量化拆解方法和修正规范。
### 方法关键点
- 提出收益拆分恒等式：报告收益 = 基座prompt损失（同基座在中性prompt与训练prompt下的性能差） + 公平收益（训练后与基座在同中性prompt下的性能差） + 剩余效应（训练后模型在两个prompt下的性能差），可精准拆分真实能力提升与prompt适配收益
- 设计单变量对照实验：仅改变训练prompt格式，其余训练参数（rank32 LoRA、GRPO/Dr.GRPO/RLOO算法、仅正确答案给1的二元奖励）完全一致，对比两组的熵变化、脱轨率
- 提出脱轨自动检测规则：连续30个token的平均熵>2nats判定为脱轨（输出无关内容），经人工校验准确率达标
### 关键实验
测试数据集为MATH-500数学推理基准，覆盖6个1.5B-8B参数的Qwen基座模型，以及5个公开RL checkpoint。核心量化结果：聊天模板会使基座模型准确率下降11-26个百分点，76%的高熵输出经人工判定为脱轨；Oat-Zero-1.5B公开 checkpoint的38.8个百分点报告收益中，69%是修复聊天模板的损伤，真实公平收益仅12个百分点；Chat格式训练的早期熵下降速度是Plain格式的4倍，其中77%-78%的熵下降来自脱轨内容的消失。
### 核心结论
大模型训练的报告收益很大程度上可能是prompt适配的结果，而非核心能力提升，公平评估必须使用统一的中性prompt作为基准
