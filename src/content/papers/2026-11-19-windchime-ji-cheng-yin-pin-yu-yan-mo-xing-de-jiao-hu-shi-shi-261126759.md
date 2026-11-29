---
title: 'Windchime: an Audiovisual Installation with Audio-Language Model implementations'
title_zh: 《Windchime：集成音频语言模型的交互式视听装置》
authors:
- Trent Eriksen
- Celeste Betancur Gutierrez
affiliations:
- Independent Researcher
- CCRMA, Stanford University
arxiv_id: '2611.26759'
url: https://arxiv.org/abs/2611.26759
pdf_url: https://arxiv.org/pdf/2611.26759
published: '2026-11-19'
collected: '2026-11-29'
category: Multimodal
direction: 多模态交互 · 音频语言模型落地
tags:
- Audio-Language Model
- ASR
- Multimodal Retrieval
- Embodied Interaction
- Interactive System
one_liner: 搭建融合ASR、音频语言模型的多模态视听装置，支持语音触发音视频检索与实体交互
practical_value: '- 轻量多模态检索链路可复用：语音转文本+跨模态embedding召回的端侧链路，可迁移到语音导购、直播内容检索等电商场景

  - 多角色权限分配逻辑可参考：创作者/模型/用户三级权责分配机制，可用于生成式广告的内容合规、可控输出设计

  - 公共场景交互流程可借鉴：单用户交互时长限制、自动重置的流程设计，可复用在线下无人导购终端、互动广告屏产品设计'
score: 4
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有多模态交互装置多依赖固定触发规则，难以平衡开放语义交互的灵活性与创作者内容可控性，无法适配公共场馆的多用户流转需求。

### 方法关键点
1. 端侧部署ASR模型转写用户15秒以内的语音prompt，通过Audio-Language Model（ALM）生成语义embedding，在406条预存音频素材库做检索，拼接生成音景输出；
2. 同步检索匹配的Three.js动画场景，支持通过monome硬件实现触觉交互控制；
3. 采用三级权责分配机制：创作者定义内容库、ALM控制检索范围、用户输入决定最终交互结果，兼顾可控性与随机性。

### 关键结果数字
单用户交互包含4次语音输入窗口，交互完成后自动重置，适配公共场馆高流转多用户使用需求。
