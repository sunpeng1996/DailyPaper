---
title: Activation Probe-Guided Soft-Tokens for CBRNE Safety and Scientific Utility
title_zh: 激活探针引导软令牌的大语言模型CBRNE领域安全管控方法
authors:
- Shaona Ghosh
- Jatin Nainani
- Neehar Kondapaneni
- Michael Pearce
- Siddharth Boppana
- Archa Jain
- Kunal Rambhia
- Barnaby Simkin
- Iain Cunningham
affiliations:
- NVIDIA
- Goodfire
arxiv_id: '2612.49577'
url: https://arxiv.org/abs/2612.49577
pdf_url: https://arxiv.org/pdf/2612.49577
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM推理时安全管控 · 软令牌引导
tags:
- Safety Alignment
- Activation Probe
- Soft Token
- Inference Steering
- Jailbreak Defense
one_liner: 在冻结大模型上通过激活探针分级+软令牌引导，实现低开销高鲁棒性的安全管控
practical_value: '- 可复用「激活探针初筛+LLM二级校验」的级联分类架构，用于电商/Agent场景的高并发用户query合规校验、风险识别，相比全量调用LLM分类，成本降低19.2倍、latency降低7.3倍，同时准确率损失极小

  - 分策略软令牌蒸馏方法可直接迁移到业务场景的多响应需求：将不同合规要求、用户等级、场景的响应策略蒸馏为单个软令牌，无需微调基座，几乎无推理开销，且抗用户冲突指令攻击的能力远优于直接拼接prompt

  - 推理时轻量管控的技术路径可落地于生成式推荐、AI导购Agent的合规管控：无需反复微调基座即可快速迭代安全策略，同时仅损失不到1%的通用能力，兼顾业务效果和合规要求'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
大模型在科学领域赋能研究的同时存在双用风险，传统权重微调的安全方案迭代慢、应对新攻击成本高，runtime prompt引导则易被越狱、易被用户指令覆盖，亟需兼顾安全合规、科学效用、低推理开销的管控方案，适配CBRNE等高风险领域的分级响应需求。
### 方法关键点
- 分级响应策略：将请求分为3类，有害请求直接拒绝，双用请求提供带风险警告的合法帮助，良性请求直接回答；
- 监测级联：基于冻结Nemotron 3.5第36层激活训练协方差探针做初分类，仅熵高于阈值的低置信度请求升级到DeepSeek 4.1 Flash做二级校验，平衡准确率和成本；
- 软令牌引导：为3类策略分别蒸馏单个连续软令牌，插入用户输入末尾，冻结基座所有参数，将teacher模型的合规响应行为蒸馏到软令牌中；
- 鲁棒性优化：加入对抗训练样本提升软令牌抗用户冲突指令攻击的能力。
### 关键实验结果
在SOSBench、NVIDIA Eval等6个安全数据集共4881条请求上验证，对比Jev分类器、prompt引导、激活方向引导等baseline：
- 探针级联相比Jev级联成本降低19.2×、latency降低7.3×，90%有害召回下的假阳性率低11个百分点；
- 整套系统策略合规率从60.6%提升至76.0%，越狱请求拒绝率从63.5%提升至99.5%，GPQA Diamond通用科学能力仅下降0.51个百分点；
- 对抗训练后软令牌的冲突指令攻击失败率从prompt方案的70.6%降至9.8%，软令牌插入无 measurable推理开销。

推理时轻量管控方案可以在几乎不损失基座通用能力的前提下，实现远高于权重微调的策略迭代效率和抗攻击能力，是业务场景合规管控的高性价比选择
