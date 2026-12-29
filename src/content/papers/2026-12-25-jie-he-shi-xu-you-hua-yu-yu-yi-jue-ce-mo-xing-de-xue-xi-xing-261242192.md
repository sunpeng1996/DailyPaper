---
title: Enhancing Learned Relevance Eviction with Temporal Optimization and Semantic
  Decision Models
title_zh: 结合时序优化与语义决策模型的学习型相关性驱逐增强方法
authors:
- Bahadır Tatar
- Cevat Şener
- Selahattin Çamiçi
- Murat Özdemir
- Yasin Çakır
affiliations:
- Recruspace LLC
- Middle East Technical University
arxiv_id: '2612.42192'
url: https://arxiv.org/abs/2612.42192
pdf_url: https://arxiv.org/pdf/2612.42192
published: '2026-12-25'
collected: '2026-12-29'
category: Agent
direction: Agent长时记忆优化 · 记忆驱逐策略
tags:
- AgenticMemory
- MemoryEviction
- LRE
- TemporalOptimization
- SemanticDecisionModel
one_liner: 针对长时Agent固定内存预算约束优化LRE策略，大幅提升有限token下的证据留存与可检索性
practical_value: '- 长时会话Agent（电商导购/客服Agent等）落地可直接复用长度中性化+时序交换的LRE优化方案，仅需推理侧修改无需重训原有模型，20%内存预算下完整证据留存率提升近60%

  - 需保留短证据（用户短指令/短偏好反馈等）的场景，可引入语义决策得分与本地排序加权融合，预设α=0.5时短证据留存率提升183.87%，同时混合检索召回率提升78.13%

  - 内存受限Agent落地可先采用短记录优先策略作为低成本基线，部分数据集上效果远超复杂LRE变种，验证收益后再迭代更复杂的优化方案

  - 记忆驱逐策略效果存在强数据集依赖，落地前必须在自有业务会话数据集上做AB测试，不要直接照搬论文最优配置'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
长时Agent需要留存历史会话、用户偏好、中间结果等记录，但固定内存预算下必须做驱逐决策，原有的LRE策略存在显式长度项干扰排序、未利用时序信号、缺乏语义价值判断的问题，导致关键证据易被误删，下游检索召回率低。

### 方法关键点
- **长度中性化**：推理时冻结原有LRE模型参数，直接减去标准化对数长度项的贡献，避免长度特征在排序和token计费环节重复加权
- **时序预算重分配**：基于时间标记多样性、时间戳重复度计算时序效用，在初始留存集的token slack范围内搜索最多3步的整记录交换组合，最大化时序效用
- **语义决策融合**：引入Jev语义模型从三个维度（持久特异性、时序/数值价值、独特性/丢失风险）评估记录价值，将语义得分与LRE本地排序做加权融合，调整留存优先级

### 关键结果
- 数据集为SubtleMemory（1522个问题）、LoCoMo（1527个问题），基线为适配后的原始LRE
- 20% WordPiece预算下，长度+时序LRE在SubtleMemory上完整证据留存87套，较基线55套提升58.18%；长度中性化在LoCoMo上将历史级完整留存率从34.05%提升到39.14%（+5.09pp）
- 预设α=0.5的Jev融合方案，混合检索完整集从32提升到57（+78.13%），短证据留存从31提升到88（+183.87%）

### 核心结论
内存受限的长时Agent记忆驱逐策略中，记录长度的影响往往超过复杂语义/时序优化，优先对齐业务证据分布特征再做策略迭代性价比最高。
