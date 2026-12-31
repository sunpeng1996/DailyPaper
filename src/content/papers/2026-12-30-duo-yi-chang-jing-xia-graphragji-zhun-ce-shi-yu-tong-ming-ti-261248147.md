---
title: Benchmarking and Improving GraphRAG Methods Under Polysemous Scenarios
title_zh: 多义场景下GraphRAG基准测试与同名实体噪声消除方法
authors:
- Chenfeng Xu
- Tao Gong
- Qi Chu
- Nenghai Yu
affiliations:
- University of Science and Technology of China
- Anhui Province Key Laboratory of Digital Security
arxiv_id: '2612.48147'
url: https://arxiv.org/abs/2612.48147
pdf_url: https://arxiv.org/pdf/2612.48147
published: '2026-12-30'
collected: '2026-12-31'
category: RAG
direction: GraphRAG · 同名实体噪声消除
tags:
- GraphRAG
- Polysemy
- EntityDisambiguation
- RAGOptimization
- Benchmark
one_liner: 构建多义场景QA基准PolysemyQA，提出可插拔DeNoM插件缓解GraphRAG同名实体噪声
practical_value: '- 电商导购/知识库问答等存在大量同名实体的场景（如同名商品/品牌/地址），可直接复用DeNoM的「分层聚类解耦节点+上下文过滤」流程，降低GraphRAG的事实错误率

  - 自建垂直领域RAG评估集时，可参考PolysemyQA的三类问题（推理/对比/陷阱）设计，尤其是陷阱类问题可有效测试系统抗干扰能力，避免业务出现张冠李戴的错误回答

  - DeNoM为无侵入可插拔组件，无需修改现有GraphRAG主干逻辑，仅需在图构建阶段新增实体描述聚类拆分、检索阶段新增问题感知节点过滤两步，工程改造量极低

  - 精度优先、延迟容忍度高的场景用生成式过滤，延迟敏感场景用图算法/判别式重排序过滤，可根据业务资源灵活选型'
score: 8
source: arxiv-cs.CL
depth: full_pdf
---

### 动机
现有GraphRAG为保证图连通性，会合并表面名称相同的实体节点，导致多义场景下（如同名地点/商品/人物）不同实体的知识被混存在同一节点，检索时引入无关噪声，大幅降低问答准确率，但该问题此前缺乏系统性基准测试和通用解决方案。

### 方法关键点
- 构建PolysemyQA基准：基于维基百科消歧义页构建含1659道多义场景QA题的数据集，分为推理（识别目标实体并推理属性）、对比（区分同名实体属性差异）、陷阱（识别同名实体属性归属冲突）三类，专门测试GraphRAG抗多义噪声能力
- 提出DeNoM可插拔插件：第一步图构建阶段，对同名节点的实体描述向量做分层聚类，将混合了不同实体的节点拆分为多个独立细粒度节点；第二步检索阶段，从问题中提取关键概念，用图算法/判别式重排序/生成式三种方法筛选与问题最相关的细粒度节点，仅保留关联知识作为生成上下文

### 关键实验结果
在PolysemyQA上测试8种主流GraphRAG方法，发现其平均准确率比普通文本RAG低7~15个百分点，多义噪声会完全抵消GraphRAG的结构优势；接入DeNoM后，LightRAG、KG2RAG、LinearRAG的整体准确率分别提升9.71、5.19、4.29个百分点，陷阱类问题准确率最高提升10.15个百分点；同时DeNoM可在HotpotQA、2WikiMultihopQA等通用QA基准上保持或提升原有性能。

### 核心结论
同名实体合并带来的噪声是多义场景下GraphRAG性能下降的核心原因，仅需通过无侵入的节点解耦+上下文过滤即可大幅恢复甚至提升GraphRAG的性能。
