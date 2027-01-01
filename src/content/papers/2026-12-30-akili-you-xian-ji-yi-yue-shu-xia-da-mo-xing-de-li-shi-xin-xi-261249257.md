---
title: 'Akili: Recognition of Prior Exposure Under Bounded Language Model Memory'
title_zh: Akili：有限记忆约束下大模型的历史信息暴露识别
authors:
- Eden Gilbert Kiseka
- John Paul Rugaba
- Rogers Mukiibi
affiliations:
- Sangyin AI
- Victoria University, Kampala
arxiv_id: '2612.49257'
url: https://arxiv.org/abs/2612.49257
pdf_url: https://arxiv.org/pdf/2612.49257
published: '2026-12-30'
collected: '2027-01-01'
category: LLM
direction: 大模型记忆 · 历史暴露检测
tags:
- LLM_memory
- exposure_detection
- linear_probe
- Mamba
- Qwen
- memory_optimization
one_liner: 拆分事实暴露识别与精确召回，证明大模型无法复述内容时仍可检测是否见过对应事实
practical_value: '- Agent对话记忆优化：长会话导购/客服Agent中，可在RAG检索前加轻量化线性探针，检测用户是否提过对应信息，避免不必要的全量历史检索，降低开销提升响应速度

  - 用户画像存储优化：电商高基数用户行为历史，可参考Bloom filter思路仅存事实地址的membership信息，比存全量value节省大量内存，同时支持快速判断是否有对应行为

  - 长上下文模型选型：长会话Agent优先选Mamba类SSM架构模型，8k token下暴露识别AUROC仍达0.956，长程记忆保留能力远优于受限注意力的Transformer模型

  - 召回兜底逻辑优化：大模型无法给出精确答案时，不要直接返回「不知道」，先触发暴露检测，确认见过则走RAG召回，没见过再返回缺失提示，减少信息遗漏错误'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
长上下文/长会话场景中，大模型无法精确召回事实时，要么盲目检索历史浪费算力，要么直接返回信息未提供导致体验错误，缺少区分「见过但遗忘」和「从未见过」的决策依据，既提升系统开销又增加错误率。

### 方法关键点
- 定义三类记忆状态：REMEMBERED（见过可召回）、FORGOTTEN（见过不可召回）、NEVER TOLD（从未见过），暴露识别核心是区分后两类状态
- 构造配对对照数据集，仅替换目标事实的关联关系，控制实体、属性等变量一致，排除简单实体匹配的捷径
- 用线性探针检测模型隐层状态判断目标事实是否出现，和答案置信度、实体匹配等baseline对比效果

### 关键实验结果
- 受限注意力Qwen3.5-0.8B：500填充token时探针AUROC达0.944，2000token时降到0.802，答案置信度baseline始终接近0.5随机水平
- Mamba-370M：8000填充token时精确召回率仅1%，但探针AUROC仍达0.956，答案置信度baseline也有0.952

大模型记忆中「是否见过某事实」和「能否复述该事实」是两个独立能力，前者的存储成本远低于后者，可通过轻量化检测大幅优化长上下文系统效率。
