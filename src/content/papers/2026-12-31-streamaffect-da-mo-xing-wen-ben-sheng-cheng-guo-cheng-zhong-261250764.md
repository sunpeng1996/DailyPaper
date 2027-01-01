---
title: 'StreamAffect: Reading Emotion from a Language Model While It Writes'
title_zh: StreamAffect：大模型文本生成过程中的流式情感动态识别
authors:
- Wentao Liu
- Siyu Song
- Biao Yuan
- Yu Zhang
- Youjia Li
- Xiaokun Wang
- Min Ji
- Ji Wang
affiliations:
- Shanghai Institute of Innovation
- East China Normal University
- Anhui University
- Shanghai Jiao Tong University
- Shanghai Tianyou Software Co., Ltd.
arxiv_id: '2612.50764'
url: https://arxiv.org/abs/2612.50764
pdf_url: https://arxiv.org/pdf/2612.50764
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM 流式情感识别 · 隐状态复用
tags:
- StreamingEmotionAnalysis
- HiddenStateReuse
- LowLatencyInference
- LightweightModule
- LLMApplication
one_liner: 提出8M参数轻量因果读出模块DH-MCR，复用LLM隐状态实现生成时流式情感轨迹识别
practical_value: '- 电商客服Agent可复用生成过程的LLM隐状态做实时情感识别，无需额外运行前缀编码器，大幅降低端到端延迟

  - 生成式推荐/对话场景的用户回复情绪感知，可直接在生成侧叠加DH-MCR类轻量模块，仅增加3%左右生成耗时即可拿到实时情感轨迹

  - 细粒度用户评论/客服对话的情感标注可参考本文字符级对齐情感跨度标注范式，提升下游任务训练效果'
score: 7
source: arxiv-cs.CL
depth: abstract
---

### 动机
传统情感分析仅给完整文本打单一标签，76.8%的回复包含至少2种情绪，单标签方案对31%的字符识别错误，无法捕捉生成过程中的情绪动态变化，且逐前缀重编码的流式方案延迟过高。
### 方法关键点
标注1000条中文主导回复的3088个字符对齐情感跨度数据集StreamAffect-1000；提出仅8M参数的因果读出模块DH-MCR，复用冻结LLM的生成隐状态，实时输出每个token对应的情感效价、唤醒度、强度，同时支持完整文本情感判断。
### 关键结果
在Qwen3.8-27B上字符级macro-F1达53.34，比最优逐前缀重编码方案高6.4；生成耗时仅增加3.0%-4.1%，比重编码方案端到端速度快9.2%-10.5%（27B）、23.7%-26.3%（2B）。
