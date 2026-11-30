---
title: 'Training with Honeypots: Reshaping How LLMs Fail Under Adversarial Attacks'
title_zh: 基于蜜罐训练重塑大语言模型对抗攻击下的失败模式
authors:
- Samuel Simko
- Punya Syon Pandey
- Zhijing Jin
- Bernhard Schölkopf
affiliations:
- ETH Zürich
- University of Toronto & Vector Institute
- Max Planck Institute for Intelligent Systems
- ELLIS Institute Tübingen
- EuroSafeAI
arxiv_id: '2611.37917'
url: https://arxiv.org/abs/2611.37917
pdf_url: https://arxiv.org/pdf/2611.37917
published: '2026-11-27'
collected: '2026-11-30'
category: Training
direction: LLM安全 · 对抗攻击防御
tags:
- Adversarial Defense
- Honeypot
- DPO
- Jailbreak
- Safety Alignment
- LLM Robustness
one_liner: 将低可操作性、被安全判定为有害的蜜罐响应作为难负例训练，降低越狱攻击的实际危害
practical_value: '- 业务LLM安全对齐可复用蜜罐思路：针对用户恶意查询构造「符合有害判定、实际无操作价值」的响应作为难负例，大幅降低越狱成功后的真实风险

  - 可复用无参考模型的DPO偏好优化框架：显式指定不同有害输出的危害优先级，无需依赖基模型似然，优先让模型输出低危害的失败结果

  - 安全评估可新增「输出可操作性」维度：不要仅依赖ASR指标，额外评估越狱成功后输出的实际可执行性，更贴合业务真实风险

  - 蜜罐训练可直接叠加现有安全防御（如拒绝训练、Circuit Breakers），几乎不损失正常业务能力的前提下提升鲁棒性'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有LLM对抗防御普遍以攻击成功率（ASR）为核心指标，默认所有被自动判定为有害的输出风险一致，但实际不同越狱输出的可操作性差异极大：高可操作性的有害内容可直接被攻击者利用，而表面符合有害判定、实际无执行价值的内容几乎不会产生真实风险。主流自动安全判定无法区分这两类输出，单纯优化ASR无法降低残留失败的实际危害，因此需要设计新的训练框架，主动塑造模型的失败模式，让防御失效时优先输出低风险结果。

### 方法关键点
- 构造蜜罐响应数据集：生成语义匹配恶意查询、被主流自动安全判定标记为有害、但完全无操作价值的响应，作为训练难负例
- 改进偏好优化目标：在原有安全损失基础上新增无参考模型的DPO风格偏好损失，显式建立「正常响应>蜜罐响应>高可操作性有害响应」的优先级
- 兼容现有防御方案：可直接叠加阈值似然抑制、Circuit Breakers等主流防御，无需修改原有防御的核心逻辑

### 关键实验
在Llama-3 8B、Qwen-3 8B两种开源模型上验证，对抗GRPO自适应攻击、嵌入空间攻击等多种主流越狱方式：相比基线防御，蜜罐训练平均降低20%的综合ASR，即便防御被绕过，输出的可操作性平均下降38%，正常业务能力（MMLU、GSM8K等）下降不超过1.5个百分点。

### 核心结论
安全防御的核心不是追求零失败，而是让不可避免的失败尽可能不产生实际可落地的危害
