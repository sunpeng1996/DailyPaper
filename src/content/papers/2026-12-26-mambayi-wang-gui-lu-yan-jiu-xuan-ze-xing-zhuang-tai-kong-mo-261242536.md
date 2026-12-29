---
title: What Does Mamba Forget, and When? Per-Concept Memory Half-Lives in the State
  of Selective State Space Models
title_zh: Mamba遗忘规律研究：选择性状态空间模型的逐概念记忆半衰期
authors:
- Nuraj Rimal
- Pratyush Acharya
- Abin Timilsina
- Habish Dhakal
- Piyush Mohan Bhattarai
affiliations:
- Southern Illinois University Edwardsville
- SecurityPal AI
- Saint Louis University
arxiv_id: '2612.42536'
url: https://arxiv.org/abs/2612.42536
pdf_url: https://arxiv.org/pdf/2612.42536
published: '2026-12-26'
collected: '2026-12-29'
category: LLM
direction: 大模型记忆 · Mamba/SSM 遗忘规律
tags:
- Mamba
- State Space Model
- Memory Half-Life
- Probing
- Model Interpretability
one_liner: 量化Mamba不同语义概念的记忆半衰期，明确探针可读、模型可用、实际依赖的三层记忆差异
practical_value: '- 选型参考：用Mamba做长上下文Agent/推荐时，优先用其保存事实类信息（2.8B参数下数字记忆半衰期可达2600token），不适合强依赖实体绑定的场景（绑定半衰期仅250-330token）

  - 工程优化：Mamba长时记忆集中在少数窄层，做模型蒸馏、状态缓存优化时可针对性保留这些层参数，降低推理成本

  - 评估方法：验证长上下文LLM效果时，不能仅靠探针测试，必须结合校准后模型回答、因果干预两种方式，避免高估/低估记忆能力

  - 架构选型：涉及多实体关联的推荐/广告场景（如用户历史行为实体关联召回），优先选Transformer而非纯Mamba架构，前者绑定记忆可达1750token'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
Mamba等选择性SSM因固定大小循环状态的高效性被广泛用于生产混合模型，但现有研究仅关注记忆长度衰减，未明确不同语义内容的遗忘优先级，这对长上下文Agent、推荐系统的架构选型和效果优化至关重要。

### 方法关键点
- 定义**记忆半衰期t1/2**：无关插入token数量达到该值时，概念读取准确率下降到初始值的一半
- 测试6类概念：3类事实（城市、关系绑定、数字）、情感、用户观点、主题
- 三种读取方式：SSM状态探针、模型校准后回答、单一层状态交换的因果干预
- 覆盖Mamba-1（130M~2.8B）、Mamba-2（130M~2.7B）全尺寸，对照基线为同尺寸Pythia Transformer

### 关键结果
- 探针可读层面：主题记忆半衰期最长（130M模型最佳层达1220token），事实类最短（46~251token）；2.8B模型在配对训练数据下所有概念记忆均超过4096token，事实只是被噪声掩盖而非丢失
- 模型回答层面：事实类记忆半衰期更长（2.8B模型数字达2597token、城市1395token），情感/观点仅400~1100token，主题无法被正确输出
- 因果干预：事实类记忆依赖单个深层（2.8B模型层44、130M模型层20），探针探测到的中层长记忆层并未被模型实际使用；实体关系绑定记忆Mamba仅250~330token，远低于同尺寸Transformer的1750token

### 核心结论
Mamba的探针可读记忆、模型可用记忆、实际依赖的记忆分属不同层级，评估SSM记忆能力必须结合多层读取方式，不能仅依赖探针结果
