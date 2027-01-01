---
title: 'Forecasting Short-Budget Reasoning Accuracy: Grid Artifacts, Extrapolation
  Limits, and Readout Sensitivity'
title_zh: 短预算LLM推理准确率预测：网格伪影、外推极限与读出灵敏度
authors:
- Haitian Zhong
- Ziyang Xu
affiliations:
- Zhongguancun Academy
- Institute of Automation, Chinese Academy of Sciences
- The Chinese University of Hong Kong
arxiv_id: '2612.50924'
url: https://arxiv.org/abs/2612.50924
pdf_url: https://arxiv.org/pdf/2612.50924
published: '2026-12-31'
collected: '2027-01-01'
category: Reasoning
direction: LLM推理优化 · 准确率预测与预算配置
tags:
- Reasoning
- LLM
- Budget Optimization
- Accuracy Forecasting
- Inference Efficiency
one_liner: 对比三类LLM推理准确率预测方法，量化预算、读出规则对推理效果的影响
practical_value: '- Agent推理链路（如电商导购、智能客服、Query意图理解）优化时，当token预算耗尽在<think>块内，强制结束思考并引导输出答案，可提升33.5~65pp的准确率，远高于翻倍推理预算的收益（翻倍仅提升22.3~29.8pp），适合时延敏感的线上场景

  - 预估不同推理预算下的效果做成本收益权衡时，MATH类复杂逻辑推理任务优先用sigmoid拟合准确率曲线，GSM8K类短链推理任务优先用logit拟合，可最小化外推误差

  - 做LLM任务效果评估时，避免仅用固定token cap下的原生输出做评测，统一使用强制引导输出的读出规则，可大幅降低prompt-parser mismatch导致的效果误判

  - 推理成本敏感场景下，不要直接基于最后一个观测锚点的准确率做预算决策，需在锚点间隔补充采样点，避免误判性能plateau造成成本浪费或效果不足'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
LLM推理的token预算是成本、时延和效果的核心tradeoff点，现有方案多凭经验设置固定预算，或简单拟合预测长预算下的准确率，存在网格采样伪影、外推误差大、忽略读出规则影响等问题，无法准确指导业务侧的推理预算配置。
### 方法关键点
- 基于Completion-Threshold假设建模，假设每个问题存在最小推理长度阈值，推理准确率为阈值分布的累计函数，可分解为基础准确率+阈值覆盖率×增益系数
- 对比三类主流预测方案：logit拟合（带0/1渐近线的sigmoid）、正则化log预算sigmoid、flat tail（端点固定外推），跨任务验证预测误差
- 设计控制变量实验：固定推理前缀，仅调整读出规则（原生输出/强制结束<think>块引导输出）、token cap，分离预算和读出策略的独立贡献
### 关键结果
- 实验覆盖MATH、GSM8K、MBPP三类推理数据集，7款主流开源模型（Qwen3.5、Gemma4、MiniCPM5等），累计48000条原生推理输出
- 无干预条件下token cap从4096翻倍到8192，推理准确率仅提升22.3~29.8pp；4096 cap下强制结束未完成的<think>块并引导输出答案，准确率提升33.5~65pp，收益远高于预算翻倍
- 预测误差对比：MATH类复杂逻辑推理任务sigmoid拟合MAE最低达1.52pp，GSM8K类初等数学任务logit拟合MAE最低达2.62pp，均显著优于flat tail外推方案
### 最值得记住的话
推理预算配置的收益中，读出规则的影响远大于单纯增加token预算，业务优化优先调整读出策略，再调整推理预算
