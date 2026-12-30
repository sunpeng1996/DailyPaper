---
title: 'Synthetic Corpus Callosum: Generative Affine Relays Beyond Plato''s Key and
  the Rank of the World Conjecture'
title_zh: 合成胼胝体：超越柏拉图密钥的生成式仿射中继与世界秩猜想
authors:
- Zida Liang
- Wencai Ye
- Wenjin Wu
- Peng Jiang
affiliations:
- Kuaishou Technology
arxiv_id: '2612.47086'
url: https://arxiv.org/abs/2612.47086
pdf_url: https://arxiv.org/pdf/2612.47086
published: '2026-12-29'
collected: '2026-12-30'
category: LLM
direction: LLM跨模型仿射桥接与表示对齐
tags:
- LLMStitching
- AffineRelay
- PlatonicRepresentation
- LowRankCompression
- ModelAlignment
one_liner: 用单个静态仿射映射桥接异源冻结大模型实现近原生生成，提出可证伪的世界秩猜想
practical_value: '- 跨模型对齐避免使用隐状态MSE匹配，改用下游模型全词表输出KL蒸馏，可大幅提升跨架构模型的功能兼容度，适合Agent系统中多LLM模块的低成本适配

  - 可采用「小模型前缀+大模型后缀+轻量仿射桥接」的混合部署架构，在保留大模型推理能力的同时降低推理成本，适合电商个性化文案生成、智能客服等场景

  - 利用任务分层的低秩特性裁剪LLM通信带宽：事实召回类任务仅需64维通信子空间即可覆盖，可针对性压缩LLM中间层传输开销，优化推荐系统中LLM召回模块的latency'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有LLM可解释性方法多依赖局部探针或单行为干预，难以完整刻画模型隐空间的全局计算逻辑；此前跨模型拼接方案仅支持困惑度、选择题等静态评估，无法维持稳定自回归生成，也无法验证跨模型表示的真实功能通用性。

### 方法关键点
- 以单静态仿射映射 `z_t = W x_t + b` 作为桥接层，仅训练W和b，上下游LLM完全冻结，支持跨tokenizer、架构、参数规模的模型拼接
- 采用严格因果的跨分词器对齐规则，避免未来信息泄露，保证训练与推理的因果轨迹完全一致
- 以冻结reader的全词表输出KL散度作为监督信号，替代传统隐状态MSE匹配，大幅提升生成稳定性
- 通过低秩截断、定向特征删除等操作探究跨模型通信子空间结构，提出可证伪的世界秩猜想

### 关键结果
- 31B Gemma4→27B Qwen3.8的仿射中继在GSM8K达82.2%、GPQA Diamond达42.9%，接近原生模型性能
- 仅64维秩瓶颈（占隐层宽度2.5%）即可实现66.4%的SQuAD准确率、58.6%的GSM8K准确率
- 纯文本训练的桥接层可零样本迁移至多语言、多模态任务，甚至将多模态donor的视觉信息传输给纯文本reader，VQA精度接近原生donor

### 核心结论
即使世界的柏拉图表示本质是非线性的，也可以线性嵌入到紧凑的任务分层线性子空间中，且可跨模型迁移
