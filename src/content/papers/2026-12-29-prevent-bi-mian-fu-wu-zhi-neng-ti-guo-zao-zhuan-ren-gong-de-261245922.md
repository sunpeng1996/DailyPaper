---
title: 'PREVENT: Preventing Premature Handoff in Service Agents'
title_zh: PREVENT：避免服务智能体过早转人工的评估与训练框架
authors:
- Minseong Hwang
- Soyoung Yoon
- Donghyun Kim
- Seung-won Hwang
affiliations:
- Seoul National University
- Twelve Labs
arxiv_id: '2612.45922'
url: https://arxiv.org/abs/2612.45922
pdf_url: https://arxiv.org/pdf/2612.45922
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: 服务Agent · 避免过早转人工优化
tags:
- LLM Agents
- Customer Service
- Reinforcement Learning
- Tool Use
- Evaluation Benchmark
one_liner: 提出面向服务Agent过早转人工的评估基准与hint引导训练方法
practical_value: '- 电商客服Agent场景可复用PREVENT-Bench构造思路，隐去用户输入中的fallback方案，评估现有Agent的过早转人工率，定位自动化率低的根因

  - 训练多轮对话Agent时，可借鉴决策点分支训练思路：识别转人工、不可逆回复等动作的决策轮次，插入轻量hint生成正向轨迹，基于正负轨迹奖励差蒸馏，无需额外标注即可提升决策质量

  - 对话Agent评估可新增pass^k、过早动作率两个指标，避免原有评估只看最终结果、忽略中间决策合理性的问题，更贴合业务自动化效率要求'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
当前LLM服务Agent广泛应用于客服场景，但常未充分收集用户信息就过早转人工，浪费人力且降低自动化率。现有基准（如τ2-bench）默认用户主动提供fallback方案相关信息，无法评估Agent主动挖掘信息避免过早转人工的能力，约1/3的航空、零售任务无法衡量该类问题。

### 方法关键点
- 构造PREVENT-Bench：改写τ2-bench的用户指令，仅当Agent主动询问时才提供解决问题必需的隐藏信息（Oreq），标注不可逆动作（转人工、数据库写操作）的决策点，新增pass^k（k次运行全通过的比例）和过早动作率两个评估指标。
- 提出PREVENT-Hint训练方法：识别失败对话中执行不可逆动作的决策轮次，在该轮插入仅提示「先收集信息」的hint生成正向分支对话；仅当分支对话奖励高于原对话时，基于两轮的奖励差做token级蒸馏，让Agent推理时无需hint也能主动收集信息。

### 关键结果
以Qwen3.5-9B为基座，对比GRPO、Tree-GRPO、PSP等基线：未训练模型在PREVENT-Bench上的avg pass^k从τ2-bench的80.9暴跌到0.8，过早动作率达60%；经PREVENT-Hint训练后avg pass^k提升到41.8，较GRPO高14.6，过早动作率降至17.3，同时保留原有τ2-bench性能，在SOP-Bench、BFCL两个跨域基准上也优于基线。

**最值得记住的一句话**：服务Agent的高任务成功率可能隐藏了大量可避免的过早转人工，评估和训练时必须关注不可逆动作前的信息收集完整性。
