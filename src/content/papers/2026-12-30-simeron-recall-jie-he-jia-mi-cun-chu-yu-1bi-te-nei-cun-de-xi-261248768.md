---
title: Simeron Recall pairs dual-plane retrieval with encrypted and one-bit memory
title_zh: Simeron Recall：结合加密存储与1比特内存的双平面检索系统
authors:
- Konstantinos Sarantinos
- Gregory Sarantinos
affiliations:
- Simeron Technologies, Athens, Greece
arxiv_id: '2612.48768'
url: https://arxiv.org/abs/2612.48768
pdf_url: https://arxiv.org/pdf/2612.48768
published: '2026-12-30'
collected: '2026-12-31'
category: RAG
direction: RAG 无明文检索与存储效率优化
tags:
- RAG
- Encrypted Storage
- One-bit Quantization
- Retrieval
- Frozen LLM
one_liner: 提出零明文泄漏的双平面检索架构，搭配两种可互换存储后端，性能优于主流RAG且存储开销极低
practical_value: '- 电商合规知识库、用户隐私数据检索场景可直接复用其AES-256-GCM加密压缩vault方案：零明文泄漏，存储占用比SQLite
  FTS5低2~3倍，同CPU检索latency更优，满足等保要求

  - RAG系统可替换外部重排器为冻结LLM原生自排序方案，搭配prompt分桶优化，H100上latency仅88.8ms，比bge-reranker-v2-m3快2.7倍，无需额外存储重排器权重，显著降本

  - 低资源/端侧RAG部署可借鉴1比特量化+Haar旋转球形编码方案，固定存储预算下1比特权重检索准确率远超BF16/INT4，16MiB预算下序列恢复率达85.25%，适配边缘设备资源限制

  - 需频繁更新知识的Agent系统（如电商活动规则、商品政策更新）可复用其亚毫秒级增删改能力，无遗忘、无KL漂移，无需重新训练或重建全量索引'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有RAG方案依赖明文存储文档+稠密向量索引+外部重排器，存储开销大、隐私风险高；而LLM权重编辑/持续微调易发生灾难性遗忘、无法保证数据彻底删除，无法满足企业级隐私合规、频繁知识更新的需求。

### 方法关键点
- 双平面路由：采用Haar旋转球形编码（RaBitQ）做语义检索，键控BLAKE2b词法Bloom过滤器做精确匹配，经过尺度不变分数融合选出top-k候选
- 两种可互换存储后端：1）锁相1比特权重库，基于Bussgang符号量化，相同存储预算下原型维度比BF16高16倍，有效抑制跨token干扰；2）AES-256-GCM加密Zstandard压缩vault，零明文泄漏，支持亚毫秒级增删改，跨冻结LLM可直接复用无需重打包
- 冻结LLM原生自重排：候选直接输入LLM Layer0，用最终prompt token的logit计算相关性，无需外部重排器；搭配prompt分桶优化避免内核重编译，大幅降低推理latency

### 关键结果数字
在SQuAD、Wikipedia、6个BEIR基准、128K NIAH、百万事实集上测试，对比OpenAI/Google商用嵌入、BAAI混合RAG+重排器、SQLite FTS5等基线：
- 16MiB存储预算下，1比特权重序列恢复率达85.25%，远超同预算下的BF16/INT4；32MiB预算下恢复率达99.75%
- 加密vault版存储仅24.62MiB（为商用嵌入方案的1/25），Wikipedia 50K EM达89.5%，超过BAAI混合RAG+重排器；128K NIAH场景H100上latency仅385ms，是原生长上下文推理速度的18倍
- 6个BEIR基准上，4-bit RaBitQ版NDCG@10超SQLite加权检索3.33个百分点，自重排版比Qwen3重排器快3.9倍，无额外权重开销

固定存储预算下，将比特精度让渡给原型维度的1比特量化方案检索效果显著优于更高精度存储方案；纯检索场景下，加密压缩vault的实用性全面优于1比特参数存储
