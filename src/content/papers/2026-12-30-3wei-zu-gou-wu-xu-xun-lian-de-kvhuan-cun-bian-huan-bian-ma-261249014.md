---
title: 'Three Bits Are Enough: Training-Free Transform Coding of the Key-Value Cache'
title_zh: 3位足够：无需训练的KV缓存变换编码方法FaP
authors:
- Juan Aparicio
- Xavier Barber
- Juanjo Milla
affiliations:
- Miguel Hernández University
- Milmoh S.L.
arxiv_id: '2612.49014'
url: https://arxiv.org/abs/2612.49014
pdf_url: https://arxiv.org/pdf/2612.49014
published: '2026-12-30'
collected: '2026-12-31'
category: LLM
direction: LLM推理优化 · KV cache压缩
tags:
- KV_cache
- quantization
- transform_coding
- long_context_inference
- training_free
one_liner: 提出无需训练的KV缓存变换编码方案FaP，3bit下保真度显著优于现有同bit率基线
practical_value: '- 业务侧LLM推理服务（电商智能客服、Agent工具调用、长文档商品检索）可直接复用FaP方案，3bit压缩下内存仅为FP8的37%，官方任务得分无显著损失，无需重新训练模型即可快速上线

  - 多PCA基适配不同类型token、RoPE兼容坐标加权、异常token逃逸的设计思路，可迁移到推荐系统序列模型缓存、多兴趣召回模型的特征压缩场景

  - 评估KV压缩方案时可复用论文的元数据全计入bit预算的核算协议，避免仅算编码比特导致的真实内存开销虚高的问题

  - 对需要严格对齐原模型输出的场景（如工具调用、结构化信息抽取），可优先采用FaP的3bit压缩方案，比现有同bit率方案的输出一致性高7~15个百分点'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
长上下文LLM推理中KV缓存是核心内存瓶颈，现有3bit级免训练压缩方案普遍存在准确率掉点严重、评估时未计入元数据开销、依赖特定模型调优泛化性差的问题，无法满足Agent工具调用、代码生成等需严格对齐原模型输出的生产场景需求。
### 方法关键点
- 针对注意力沉底、分隔符、内容token等不同类型token的统计特性差异，每层拟合多个PCA基，每个token选择重构误差最小的基编码
- Key编码采用RoPE兼容坐标，按Query对每个方向的使用权重加权，降低注意力logit的失真
- 系数采用0~8bit动态分配，通过拉格朗日规则选择最优bit拆分，所有元数据全部计入bit预算
- 新增异常token逃逸机制，超出校准范围的token自动切换更高精度编码，避免极端失真
### 关键结果
在LongBench、RULER基准上对比AATC、KVTC、KIVI等5个现有基线，在5个未参与开发的指令微调模型上，3bit下FaP保持73%~83%的回答与原模型完全一致，比最强基线AATC高出7.1~15.3个百分点；LongBench官方得分与原模型、FP8无显著差异，内存仅为FP8的37%；4k~32k上下文RULER得分与原模型差距不超过0.6个点。
### 最值得记住
免训练3bit KV缓存压缩已达到生产可用保真度，内存占用不到FP8的4成，可直接替代现有FP8缓存部署长上下文LLM服务。
