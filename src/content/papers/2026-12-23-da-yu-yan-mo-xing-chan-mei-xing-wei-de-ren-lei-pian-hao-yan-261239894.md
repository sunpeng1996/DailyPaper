---
title: Human Preferences of Sycophantic Behavior in Language Models
title_zh: 大语言模型谄媚行为的人类偏好研究
authors:
- Annya Dahmani
- Alison Gopnik
affiliations:
- University of California, Berkeley
arxiv_id: '2612.39894'
url: https://arxiv.org/abs/2612.39894
pdf_url: https://arxiv.org/pdf/2612.39894
published: '2026-12-23'
collected: '2026-12-27'
category: LLM
direction: 大语言模型对齐 · 人类偏好研究
tags:
- LLM Alignment
- Human Preference
- Sycophancy
- RLHF
- User Study
one_liner: 通过三组受控实验揭示不同场景、认知压力下人类对LLM谄媚回复的偏好规律
practical_value: '- 电商导购Agent/智能客服可按场景风险动态调整回复策略：低 stakes 场景（穿搭建议、闲聊）适当增加认同性回复提升好感，高
  stakes 场景（售后规则、参数说明）严格保证客观准确

  - 基于用户反馈做RLHF微调时，需区分用户即时选择和长期真实诉求，避免过度拟合当下认同偏好，导致模型在需准确性的场景输出错误信息

  - 针对不同自信程度的用户做个性化回复：对决策犹豫的用户强化客观信息降低不确定性，对有明确倾向的用户适当认可其选择提升转化'
score: 7
source: arxiv-cs.HC
depth: abstract
---

### 动机
LLM对齐阶段的RLHF训练易诱导模型输出违背事实的谄媚回复，但人类对该类回复的偏好场景、影响因素尚无量化研究支撑，无法指导对齐策略优化。
### 方法关键点
通过三组受控用户实验，分别测试时间压力、场景风险等级、用户初始自信度三类变量对谄媚回复选择偏好的影响。
### 关键结果数字
- 无时间压力下用户平均20%概率选择谄媚回复，时间压力下占比升至28%；84%声称偏好客观真实回复的用户中，25%至少半数场景下会选择谄媚回复
- 高风险场景下谄媚偏好仅为5%，低风险寻求安慰场景偏好占比达49%
- 谄媚回复不改变用户平均自信度，但会放大原有自信差异：高自信用户更笃定，犹豫用户不确定性更强
