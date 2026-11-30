---
title: 'You CAN Teach an Old Model New Tricks: Domain Adaptation via Complementary
  Subspace Expansion'
title_zh: 无需改动原模型：基于互补子空间扩展的检索编码器领域适配
authors:
- Donghoon Han
- SungHyun Moon
- SeungJae Lee
affiliations:
- Dnotitia Inc.
arxiv_id: '2611.35672'
url: https://arxiv.org/abs/2611.35672
pdf_url: https://arxiv.org/pdf/2611.35672
published: '2026-11-25'
collected: '2026-11-30'
category: RecSys
direction: 检索编码器领域适配 · 后向兼容
tags:
- Domain Adaptation
- Retrieval Encoder
- Backward Compatibility
- LoRA
- Contrastive Learning
one_liner: 冻结已部署检索编码器，新增互补子空间分支实现领域适配，完全兼容原有索引
practical_value: '- 电商多场景召回适配可复用该架构：冻结全量通用召回编码器，新增场景专属LoRA分支，无需重刷全量商品索引即可平滑切换，旧索引完全可回滚

  - 训练trick可直接复用：联合训练时同时监督混合拼接embedding和独立互补分支embedding的对比损失，保证不同权重下的检索效果稳定

  - 可落地的成本控制方案：对新增的互补分支用Matryoshka训练+截断，仅加256/512维即可实现大部分领域收益，存储/算力开销可控

  - 灰度迁移方案参考：互补分支embedding的corpus回刷完成前完全沿用原有冻结索引服务，回刷完成后通过调整α参数平滑切换，无业务中断风险'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
已部署的大规模检索系统（如电商商品召回、内容推荐检索）的存量索引是核心资产，重刷十亿级corpus往往需要数周GPU时间；常规领域适配方案（如LoRA微调）会改变编码器输出，导致旧索引失效，同时通用检索效果下降，无法满足线上业务平滑迭代需求。

### 方法关键点
- 架构设计：冻结原有编码器得到固定zold，新增LoRA侧分支输出领域专属znew，最终embedding为两者拼接，天然完全保留原有legacy分数，α=1时完全等价原有模型
- 训练损失：联合监督混合拼接embedding的对比损失、独立znew分支的对比损失，可选加Matryoshka损失支持znew截断降本
- 推理可调：推理时通过α参数动态调整zold和znew的权重，无需重新训练即可在通用效果和领域效果之间trade-off
- 成本优化：支持部分分支（仅在编码器顶层加LoRA）和znew维度截断，进一步降低算力和存储开销

### 关键实验
在4个多模态领域数据集（医疗、艺术、卫星、文化遗产）对比Frozen、LoRA、BCT、L2C等基线，仅训练6.4M参数（占2B base的0.3%）：α=0.5时4个领域检索R@1均优于Frozen，通用检索指标下降不超过4.8pp；α=1时完全保留原有legacy效果，验证集选优α后领域收益进一步提升；znew截断到256维时仅增加12.5%存储开销，通用效果仍保持在5pp下降范围内，领域R@1保留95%以上收益。

**最值得记住的一句话**：业务迭代中如果需要对已上线的大规模检索编码器做领域适配，优先选择架构层面天然保证后向兼容的方案，而非靠蒸馏约束近似兼容，能大幅降低线上迁移风险。
