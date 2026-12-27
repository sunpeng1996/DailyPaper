---
title: A Progressively Compensated Linear Indexer for Sparse Attention
title_zh: 面向稀疏注意力的渐进补偿线性索引器PCLI
authors:
- Gramsci Li
- Heng Xu
- Lele Yang
- Zhu Meng
- Fei Su
- Zhicheng Zhao
affiliations:
- Beijing University of Posts and Telecommunications
- Qingcheng.ai
arxiv_id: '2612.41318'
url: https://arxiv.org/abs/2612.41318
pdf_url: https://arxiv.org/pdf/2612.41318
published: '2026-12-24'
collected: '2026-12-27'
category: LLM
direction: 长上下文LLM · 稀疏注意力推理优化
tags:
- Sparse-Attention
- Long-Context-LLM
- Inference-Optimization
- Indexer
- KV-Cache
one_liner: 相同计算预算下大幅降低稀疏注意力索引误差，提升长上下文LLM推理效率
practical_value: '- 长上下文Agent/RAG场景可直接复用PCLI优化稀疏注意力索引，相同精度下可降低60%+的长文档处理GPU算力成本，适配超长用户行为序列、多文档知识库检索等需求

  - 渐进剪枝+残差校正的思路可迁移到推荐粗排环节：先用轻量线性模型生成宽候选集，再逐步用少量高价值特征校正排序，相同算力预算下可提升粗排准确率

  - 按残差方差优先选校正头的策略可复用在多目标排序的特征/权重迭代环节，优先调整对排序结果影响最大的特征，降低迭代成本'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
长上下文LLM推理中，稀疏注意力的索引环节算力占比随上下文长度暴涨，从64K到1M token时占比最高可达90.8%；现有线性索引压缩方案会引入排序误差，直接全头重排的算力成本又过高，亟需兼顾精度和效率的索引方案。

### 方法关键点
- 基础版PCLI：先基于历史激活率加权生成线性扫描query，单次内积即可遍历全量key，快速筛出宽候选集，大幅降低初始遍历成本
- 进阶版PCLI†：按残差方差排序优先选择校正头，在候选集逐步缩小的每一轮补充非线性残差校正，避免线性近似的误差累积
- 最终仅对最小候选集做全头重排，既保证精度又控制总计算量，支持冻结首头顺序降低调度复杂度

### 关键结果
在LongBench v2 24个held-out上下文、GLM-5.3模型上测试：相同算力预算下，PCLI†将平均相对注意力输出误差从直接重排的0.162%降至0.035%；对比DoSA++ 16384提案方案，PCLI†仅用其53.5%的计算量，误差降低0.037个百分点；冻结首头顺序仅会将误差升至0.036%，稳定性极强。

### 核心结论
少量高方差注意力头即可引导候选集剪枝，无需全头参与早期筛选，即可在大幅降低算力的同时保留几乎全部精度
