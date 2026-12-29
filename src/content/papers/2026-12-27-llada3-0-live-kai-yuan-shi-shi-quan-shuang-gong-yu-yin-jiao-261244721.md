---
title: 'LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex'
title_zh: LLaDA3.0-Live：开源实时全双工语音交互MoE模型
authors:
- Haoxing Chen
- Kun Chen
- Xueyi Chen
- Zhiyu Cui
- Jinjie Gu
- Zhangxuan Gu
- Yuge Huang
- Yilei Jiang
- Zhenzhong Lan
- Hao Li
affiliations:
- Inclusion AI
- Ant Group AntAfu
- Ant Group Venus Team
arxiv_id: '2612.44721'
url: https://arxiv.org/abs/2612.44721
pdf_url: https://arxiv.org/pdf/2612.44721
published: '2026-12-27'
collected: '2026-12-29'
category: Agent
direction: 实时语音Agent · 全双工交互与工具调用
tags:
- LLaDA3.0-Live
- MoE
- Full-Duplex
- Self-Speculative Decoding
- Speech-to-Speech
one_liner: 开源7.9B总参/1.3B激活参全双工语音转语音模型，支持实时交互、工具调用与低延迟合成
practical_value: '- 可复用自投机解码优化思路，共享LLM主干同时训练AR与块扩散目标，无需额外draft模型即可降低实时交互场景下的首token延迟，适配语音导购、实时客服等低延迟需求场景

  - 全双工交互的统一因果时间线设计可直接复用，无需依赖VAD等待用户说完再响应，自动区分回应用户插话/中断，大幅提升语音交互的自然度

  - 异步任务委托架构可迁移到电商语音Agent，调用库存/物流/商品查询等工具时不阻塞当前对话，先返回临时回应，结果生成后再动态补入回复，避免用户等待

  - Talker的10ms首帧流式语音合成方案可复用，支持多地域方言、情感控制，适配下沉市场语音客服、直播实时口播等场景'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有语音交互系统多为半双工架构，依赖VAD等待用户说完再响应，无法适配人类自然对话中的打断、插话、中途改需求等场景；同时LLM自回归解码延迟高、工具调用易阻塞对话、语音合成首帧慢等问题，也限制了实时语音交互的体验。

### 方法关键点
- 采用Thinker-Talker分层架构：7.9B总参/1.3B激活参的MoE大模型Thinker负责理解、推理、工具调用，流式音频编码器处理输入，流式音频解码器Talker负责语音输出
- 自研自投机解码：联合优化自回归(AR)和块扩散(BD)目标，无需额外draft模型，单轮前向即可并行生成多个候选token再校验，大幅降低解码延迟
- 全双工交互设计：用统一因果时间线对齐所有交互事件，支持边听边说，自动区分用户插话是反馈还是中断，可实时调整输出内容
- 异步工具调用：后台执行搜索、工具请求不阻塞当前对话，结果返回后动态融入后续回复

### 关键结果
对比MiniCPM-o 4.5、GPT-Realtime-2等10+基线，AAIndex会话动态基准得分94.3，中断响应延迟600ms，中断后恢复延迟990ms；Full-Duplex-Bench v3得分53，语音合成质量超过GPT-Realtime-2，Talker首帧延迟仅10ms。

**最值得记住的结论**：全双工实时交互的核心不是单纯压低延迟，而是对齐所有交互事件的因果时间线，实现感知、生成、工具调用的并行协同。
