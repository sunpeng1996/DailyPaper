---
title: 'Skydive Duo: Bridge, Don''t Swallow -- Differentiable Latent Bridging for
  Drift-Free Multimodality and Full-Duplex Speech'
title_zh: Skydive Duo：可微潜变量桥接实现无漂移多模态与全双工语音交互
authors:
- Qize Yu
- Ziteng Cui
- Yue Chen
- Hongming Chen
- Haojun Zhang
- Duyu Chen
- Jiarui Lu
- Wenxuan Song
- Yan Qin
- Minghua He
affiliations:
- XPeng Inc.
- Peking University
- The University of Hong Kong
- Chinese Academy of Sciences
- National University of Singapore
arxiv_id: '2612.27098'
url: https://arxiv.org/abs/2612.27098
pdf_url: https://arxiv.org/pdf/2612.27098
published: '2026-12-20'
collected: '2026-12-28'
category: LLM
direction: LLM多模态桥接 · 全双工语音
tags:
- LLM
- Multimodal
- Differentiable Bridging
- Full-Duplex Speech
- MoE
- LoRA
one_liner: 通过可微潜变量桥接冻结LLM与模态专家，以<1%参数更新实现无漂移多模态与160ms全双工语音
practical_value: '- 电商直播导购Agent、语音客服场景的多模态适配可直接复用「桥接而非吞入」思路：冻结大模型主干仅训练<1%的低秩CrossLink桥接参数，既保留大模型的商品知识、推理能力不漂移，又能大幅降低语音/视频/商品图模态的适配成本

  - 实时交互场景可复用「权重共享+多KV缓存隔离」设计：同一个大模型复用给听、思考、回复三条流，各自维护独立KV缓存，可将语音客服、直播实时回复的首响应延迟压到160ms级，同时减少44.7%的可训练参数

  - 多模块推荐系统、多Agent协作可复用可微潜变量桥接方案：无需通过离散文本/ID传递信息，直接在隐层传递语义信号与梯度，可实现召回、排序、多模态生成等多个冻结模型的端到端协同优化，避免离散信息损失'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有多模态LLM存在两类核心缺陷：一是强制主干吞入异源信号，导致推理能力漂移、训练成本极高；二是通过ASR→LLM→TTS离散文本链路串联，丢失副语言特征、梯度断裂、只能轮次交互，在实时语音对话、多模态Agent场景下体验与效率短板明显。

### 方法关键点
- 提出「桥接而非吞入」范式，冻结LLM主干（支持27B/313B MoE等各类骨干），仅通过层级低秩CrossLink投影桥接轻量语音塔与LLM，总更新参数<1%，保证文本路径零漂移。
- 全双工场景复用同一冻结LLM和语音塔，拆分为4个状态隔离的同步流（听/思考/回复规划/说），各自维护独立KV缓存，通过对称潜变量桥接通信，搭配24ms级非破坏性静音门控支持用户插播即时响应。
- 可微潜变量桥接可推广到多模态专家协作，无需视觉LoRA即可实现语音、图像、视频扩散、机器人策略等冻结模型的隐层语义与梯度传递，避开离散文本瓶颈。

### 关键结果
在9个基准上对比130B单块多模态模型Chimera-130B，S2S对话困惑度从5.58降至4.04；全双工场景可训练参数减少44.7%，首包音频延迟低至160ms；冻结视频扩散模型与机器人策略桥接后，LIBERO轨迹误差降低15%；零文本传输场景下离散链路完全失效时，潜变量桥接仍可正确响应语音查询。

### 核心结论
基础模型不需要吞入每一种模态，可微潜变量桥接可以在无漂移锚点周围生长专用专家模块，用远低于单块模型的成本实现更强多模态能力。
