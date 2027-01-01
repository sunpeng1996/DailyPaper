---
title: 'DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech
  Models'
title_zh: DuplexKV：全双工语音模型KV缓存驱逐机制研究与实现
authors:
- Jungwon Choi
- Saehoon Kim
- Byungseok Roh
- Juho Lee
affiliations:
- KAIST AI
- Kakao
arxiv_id: '2612.29415'
url: https://arxiv.org/abs/2612.29415
pdf_url: https://arxiv.org/pdf/2612.29415
published: '2026-12-16'
collected: '2027-01-01'
category: LLM
direction: LLM推理优化 · KV cache 驱逐
tags:
- KV cache
- LLM Inference
- Full-Duplex Speech
- L0 Regularization
- LLM Judge
one_liner: 提出轻量L0-Gate与JET调优方法，在固定KV缓存预算下提升全双工语音模型长会话性能
practical_value: '- 业务侧对话/推荐Agent的KV缓存优化不要直接套用滑动窗口、注意力排序的通用策略，需对用户指令、核心商品/订单信息、轮次控制类token设置更高保留优先级，避免关键上下文丢失

  - 可复用JET的弱监督调优思路，用LLM judge对生成结果的质量评估作为训练信号，仅对驱逐决策边界的token做标注，即可低成本调优缓存策略，无需大量人工标注

  - 轻量L0-Gate结构仅新增不足1万参数，几乎不增加推理开销，可快速迁移到任意生成式推荐、多轮对话LLM的KV缓存优化场景，无需改动主干模型结构'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
全双工语音对话模型需同时接收、播放音频，每帧无论是否有有效语音都会向KV缓存写入token，缓存占用随会话时长线性增长，传统滑动窗口、注意力加权的通用KV缓存驱逐策略未考虑token内容类型、所属speaker属性，易导致轮次控制失效、回复内容丢失等问题，且next-token loss无法有效衡量驱逐对实际生成回复的质量影响，亟需适配全双工场景的专用KV缓存优化方案。

### 方法关键点
- 轻量L0-Gate由RMSNorm+单线性层组成，新增参数不足1万，共享给所有Transformer层与KV头，基于token最后一层隐层表征输出保留得分
- 训练采用双pass机制：第一遍全缓存运行得到token表征并计算保留得分，第二遍在固定缓存预算下用top-M规则筛选保留token，通过直通估计器回传梯度，结合L0正则化优化目标
- 推理阶段融合门控得分、注意力累积值、近期性三个维度的百分位排名，每个KV头独立选择保留token
- 提出Judged Eviction Tuning（JET）调优流程，用LLM judge评估驱逐后的生成回复质量，仅对各KV头保留决策存在分歧的边界token标注，低成本微调门控参数

### 关键结果
在Full-Duplex-Bench v1.0用户打断任务上，M=32/64的小缓存预算下，DuplexKV+JET在MiniCPM-o 4.5、Raon-SpeechChat两个骨干模型上均取得最高LLM法官得分，Takeover Rate（TOR）接近1，几乎响应所有用户打断；24分钟长会话场景下，相比最优基线最大得分提升0.85，运行20分钟显存增长仅0.042GB，远低于全缓存的3.5GB，始终满足实时延迟要求。

### 核心结论
KV缓存驱逐的核心是保留对生成结果有实际影响的token，而非仅依赖统计规律，用生成效果的弱监督信号调优策略的性价比远高于人工设计规则
