---
title: OMNIVIA Technical Report
title_zh: OMNIVIA：开源俄语全双工多模态实时对话系统技术报告
authors:
- Maxim Smolyakov
- Maxim Metalnikov
- Artemiy Tarazanov
- Ilya Borovik
- Ruslan Kalimullin
- Dmitry Vasiliev
- Yulia Korovina
- Danilo Malbashich
- Vitalii Farkhitdinov
- Vyacheslav Ivinsky
affiliations:
- DAIMLD
- ai-forever
arxiv_id: '2612.45296'
url: https://arxiv.org/abs/2612.45296
pdf_url: https://arxiv.org/pdf/2612.45296
published: '2026-12-27'
collected: '2026-12-30'
category: Agent
direction: 多模态对话Agent 全双工交互优化
tags:
- Full-Duplex
- Dialogue Agent
- GRPO
- Real-Time Inference
- Multimodal
one_liner: 提出Thinker-Talker异步拆分架构，实现可在RTX3080运行的3B参数量全双工多模态对话系统
practical_value: '- 可复用Thinker-Talker异步解耦架构，将复杂推理/商品召回/工具调用模块与实时交互模块拆分，迭代内容策略无需重训语音交互层，适合电商语音导购、智能客服场景，大幅降低迭代成本

  - 帧级GRPO奖励设计方法可直接迁移到实时交互类Agent的时机优化场景，比如客服插话时机、直播带货话术响应节奏、推荐结果的播报时机等，仅微调轻量控制头即可实现，不影响主模型效果

  - 可直接借鉴INT8量化+CUDA Graphs的工程优化方案，在消费级GPU实现大参数量语音交互模型的实时推理，降低端侧/门店边缘设备的部署成本

  - 合成+自然对话结合的标注pipeline可复用，特别是中断、backchannel等交互场景的样本生成方法，快速提升对话类Agent的真实交互体验'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
传统半双工语音助手采用轮流发言机制，响应等待延迟高，无法区分用户插话和backchannel（比如「嗯、对」这类反馈音），在多模态对话、工具调用场景下，内容生成的等待期会严重破坏对话自然度；现有全双工系统普遍存在语音与语言模型耦合度高、迭代成本高、部署门槛高的问题，难以规模化落地。

### 方法关键点
- 架构层面异步拆分Thinker与Talker：Thinker为通用LLM/VLM，负责响应内容生成、多模态信息处理、工具调用；Talker为3B参数量语音模型，以80ms为步长处理语音识别、合成、对话状态控制，二者通过文本接口交互，替换Thinker无需重训Talker
- 训练采用三阶流程：先联合训练Talker的语音合成与基础对话控制能力，冻结33层共享backbone后独立微调两个输出头，最后基于帧级GRPO强化学习优化控制头的响应时机、中断识别、backchannel生成，不影响语音合成效果
- 数据搭建双处理pipeline：自然对话pipeline保留双声道时序信息，细粒度标注backchannel、中断等交互场景；合成对话pipeline可控生成10k小时全双工样本，将中断响应对齐到识别点（而非重叠语音起始点），大幅降低误判率
- 工程层面做INT8量化+CUDA Graphs优化，支持本地、混合、云三种部署方案

### 关键结果
在俄语版Full-Duplex-Bench-v2上平均得分4.48/5，INT8量化后Talker可在单张10G显存RTX3080上实时运行，80ms控制步长下中断响应速度远优于同类系统。

### 核心启示
将实时交互控制与复杂内容生成解耦，是兼顾对话流畅性和智能能力的低成本工程化路径。
