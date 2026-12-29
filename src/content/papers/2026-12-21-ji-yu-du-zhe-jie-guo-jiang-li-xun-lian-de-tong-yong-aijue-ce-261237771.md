---
title: Decision Assistants
title_zh: 基于读者结果奖励训练的通用AI决策助手
authors:
- Shashwat Goel
- Shashwat Chandra
- Advay Pal
- Albert Catalan-Tatjer
- Nikhil Chandak
- Jonas Geiping
affiliations:
- ELLIS Institute Tübingen
- Max Planck Institute for Intelligent Systems
- Carnegie Mellon University
- CHOAM Technologies, Inc.
- Tübingen AI Center
arxiv_id: '2612.37771'
url: https://arxiv.org/abs/2612.37771
pdf_url: https://arxiv.org/pdf/2612.37771
published: '2026-12-21'
collected: '2026-12-29'
category: Agent
direction: Agent 决策辅助 · 行动后果预测
tags:
- Decision-Assistant
- Reinforcement-Learning
- Consequence-Prediction
- Calibration
- Reader-Outcome-Reward
one_liner: 用RL结合读者结果奖励训练LLM预测行动后果，效果超前沿模型成本低50倍
practical_value: '- 评估开放生成内容时可复用Reader Outcome Reward（ROR）机制：无需依赖人类偏好打分，用独立reader模型基于生成内容回答可验证的下游问题，将结果作为生成质量的监督信号，适配电商文案效果、推荐理由合理性等难以直接量化的生成任务评估

  - 训练带不确定性的预测类LLM时避免直接SFT：直接用真实结果做SFT会导致模型输出过度自信的错误结论，改用RL结合可验证的下游目标（如ROR）可同时提升预测准确率和校准度，适合电商大促销量预测、用户转化概率预估等不确定性高的场景

  - 决策类Agent架构可参考本范式：不让Agent直接输出决策结论，而是让其生成各可选行动的可能后果与概率，由用户根据自身偏好做最终选择，既降低Agent决策失误的责任风险，也更适配电商选品、广告投放等需要业务方参与决策的场景'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
当前AI Agent执行效率快速提升，但人类决策能力成为瓶颈；现有LLM擅长执行指令，但辅助决策时难以输出带校准不确定性的长文本后果预测，且长文本开放输出缺乏可落地的客观评估方法，无法适配个人、公共、科学等多场景的决策辅助需求。

### 方法关键点
- 数据：从网页、Reddit、学术期刊中爬取19500条（个人/公共/科学各6500）已产生明确结果的历史决策样本，为每个样本生成开放问题+多道可验证的下游多选问题
- 评估：提出Reader Outcome Reward（ROR）机制，用独立reader模型基于待评估的长文本预测回答下游多选问题，以平均Brier Skill Score作为长文本预测的质量得分，避免依赖人类主观偏好打分
- 训练：采用RL优化ROR目标，额外增加书写质量惩罚项避免生成内容晦涩冗长，训练覆盖26B到594B多尺寸模型

### 关键实验
测试集为2026年Q4的1950条分布外样本，对比Claude Opus 5.5、Gemini 4 Neon等10+前沿模型；训练后的Inkling 2 Small模型效果超过Claude Opus 5.5、Gemini 4 Neon，成本低约50倍；35B训练模型在个人决策场景下超过所有前沿模型，仅Astra 6.3在公共决策场景略优于训练后的模型。

最值得记住的一句话：决策辅助类AI的核心价值不是替用户做决策，而是准确预测各行动的可能后果与概率，把最终选择权还给用户。
