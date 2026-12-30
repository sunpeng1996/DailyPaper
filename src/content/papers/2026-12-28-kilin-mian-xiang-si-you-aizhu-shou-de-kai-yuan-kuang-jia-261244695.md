---
title: 'KíLín: An Open Framework for Private AI Assistants'
title_zh: KíLín：面向私有AI助手的开源框架
authors:
- Iok-uí Tiunn
- Anoop C. Patil
- Sreekanth K. Manikandan
- Joana B. Pereira
- Carlo Manzo
- Giovanni Volpe
affiliations:
- Karolinska Institutet, Sweden
- Singapore-MIT Alliance for Research and Technology (SMART), Singapore
- University of Gothenburg, Sweden
- Universitat de Vic – Universitat Central de Catalunya (UVic-UCC), Spain
- IRIS-CC, Spain
arxiv_id: '2612.44695'
url: https://arxiv.org/abs/2612.44695
pdf_url: https://arxiv.org/pdf/2612.44695
published: '2026-12-28'
collected: '2026-12-30'
category: Agent
direction: Agent 本地私有可定制AI助手框架
tags:
- Local-Agent
- RAG
- LLM
- Open-Source
- Privacy-Preserving
- Traceability
one_liner: 开源可全离线运行的私有AI助手框架，支持自定义配置、生成可追溯可复现
practical_value: '- 可复用全离线部署逻辑，搭建电商内部私域数据专用Agent助手，避免用户行为、商品敏感数据泄露给第三方大模型服务商

  - 借鉴JSON配置+Python插件的扩展方式，快速适配推荐场景下用户画像分析、选品策略推演、文案生成等不同专项任务

  - 复用生成溯源+执行日志留痕能力，解决大模型生成推荐文案、选品理由的可解释性、合规审计问题'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
当前AI助手普遍依赖商用云服务部署，存在数据隐私泄露风险、生成过程黑盒不可追溯、结果复现性差、用户对模型和数据控制权弱等痛点。
### 方法关键点
- 支持全离线本地运行，无需接入第三方云服务，完全由用户掌控数据、模型与工作流
- 兼容自主选择LLM，支持通过JSON配置自定义项目类型，配套Python插件扩展专项工具
- 内置RAG能力，回答自动关联用户提供的源数据，同时留存完整执行链路trace，保障生成过程可追溯、结果可复现
### 关键结果
已通过JSON配置+插件快速适配两类科研场景：科技文献分析、代码分析，代码已基于Apache 2.0协议开源
