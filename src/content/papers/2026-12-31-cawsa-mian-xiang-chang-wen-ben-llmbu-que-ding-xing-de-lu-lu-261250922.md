---
title: 'CAWSA: Learning Robust Token-Probability Aggregation for Long-Form LLM Uncertainty'
title_zh: CAWSA：面向长文本LLM不确定性的鲁棒Token概率聚合学习
authors:
- Gaia Shen
- Lihu Chen
- Joe Stacey
affiliations:
- Imperial College London
- Inria Saclay
- University of Sheffield
arxiv_id: '2612.50922'
url: https://arxiv.org/abs/2612.50922
pdf_url: https://arxiv.org/pdf/2612.50922
published: '2026-12-31'
collected: '2027-01-01'
category: LLM
direction: LLM不确定性量化 · 跨任务鲁棒性
tags:
- Uncertainty Quantification
- Long-form Generation
- Out-of-distribution Generalization
- Token Probability Aggregation
- Hybrid UQ
one_liner: 提出约束激活加权惊奇度聚合方法CAWSA，提升长文本LLM不确定性量化的跨任务泛化性能
practical_value: '- 长文本生成类Agent（如电商商品文案生成、智能客服问答）可直接复用CAWSA做生成内容的不确定性打分，高不确定性内容触发人工审核或二次生成，降低幻觉错误率

  - 现有混合UQ方法可直接替换原有固定token概率聚合规则为CAWSA，无需大幅改动架构即可提升OOD场景下的不确定性判断准确率

  - 跨任务场景下的UQ设计可参考「轻量学习聚合权重+锚定无监督信号」的思路，仅训练小MLP做权重适配，避免全监督探针的OOD性能严重衰减'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
长文本LLM生成的不确定性量化（UQ）可用于触发拒答、人工审核等机制降低幻觉风险，是落地LLM应用的核心能力，但现有方案存在明显缺陷：无监督token概率聚合方法依赖固定规则，在不同任务、模型上性能波动大；基于隐状态的全监督探针在分布内（ID）表现好，但跨任务OOD场景下性能骤降，缺乏兼顾效果与泛化性的方案。
### 方法关键点
- 核心思路：锚定token surprisal作为基础不确定性信号，仅通过隐状态训练小MLP学习每个token的聚合权重，不修改token本身的概率值，兼顾信号可靠性与场景适配性
- 约束训练：加入权重偏离均匀分布的惩罚项，避免学到的聚合规则过度拟合训练任务，保障OOD泛化性，训练时仅更新小MLP权重，LLM完全冻结
- 兼容性强：可直接替换现有混合UQ方法中的固定概率聚合组件，也可与隐状态探针结合进一步提升效果
### 关键实验
基于自研ProbeDriftLong基准（覆盖QA、摘要、事实写作3类长文本任务共8个数据集），在Llama-3.1-8B、Qwen2.5-14B、Gemma-2-9B三个模型上验证，对比十余种无监督、全监督、混合UQ基线：CAWSA在ID和平均OOD场景下均超过所有无监督概率基线；与SAPLMA探针结合的Hybrid CAWSA平均OOD PRR达0.333，比最强基线SAPLMA提升8%，跨单任务OOD场景下提升达15%。
### 核心结论
长文本UQ的鲁棒性不仅取决于不确定性信号本身，更取决于信号到响应级得分的转换方式，以及该转换对标注源分布的依赖程度。
