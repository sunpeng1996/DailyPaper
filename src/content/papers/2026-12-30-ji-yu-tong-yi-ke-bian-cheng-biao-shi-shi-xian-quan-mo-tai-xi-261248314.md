---
title: Compiling Omni-Modality via Unified Programmatic Representation
title_zh: 基于统一可编程表示实现全模态信息编译
authors:
- Yanlin Li
- Hongzhan Lin
- Meng Luo
- Mong-Li Lee
- Wynne Hsu
affiliations:
- National University of Singapore
arxiv_id: '2612.48314'
url: https://arxiv.org/abs/2612.48314
pdf_url: https://arxiv.org/pdf/2612.48314
published: '2026-12-30'
collected: '2026-12-31'
category: Multimodal
direction: 全模态大模型 · 统一可编程表示
tags:
- Multimodal LLM
- Unified Representation
- Omni-modality
- Programmatic Representation
- Training-free
one_liner: 提出训练免的统一可编程表示UniPR，解决全模态理解与生成的语义对齐难题
practical_value: '- 电商全模态商品生成场景可复用UniPR双层架构：先抽象商品属性、关联关系的声明层，再通过代码渲染为图文/短视频/3D展示，保障多模态内容语义完全一致

  - 多轮多模态Agent交互场景可直接复用「输入反编译为统一表示→编辑修订→编译为目标模态输出」的训练免流程，大幅降低多模态协同开发成本

  - 电商内容合规校验场景可基于统一可编程表示做规则化校验，相比直接校验多模态原始内容效率更高、可控性更强'
score: 7
source: arxiv-cs.MM
depth: abstract
---

### 动机
现有全模态大模型的理解与生成模块语义对齐度低：传统端到端统一模型存在语义错位问题，基于prompt调度的Agent式多模态系统生成内容一致性不可控，无法满足跨模态输出需严格对齐的业务需求。
### 方法关键点
提出UniPR统一可编程表示，采用双层架构：1）声明层：结构化存储事实、实体、关系、时序事件等核心语义要素；2）实现层：通过代码将声明层内容渲染为任意模态输出。整体系统无需训练，仅调用单个预训练多模态大模型即可完成「输入反编译为UniPR → 编译为全模态输出 → 多轮交互下UniPR迭代修订」全流程。
### 关键结果
语义生成质量与配置专属生成模型的对标系统持平，跨模态语义协同能力优于现有通用统一模型，可100%保留跨模态、交互轮次、输入源的核心内容一致性。
