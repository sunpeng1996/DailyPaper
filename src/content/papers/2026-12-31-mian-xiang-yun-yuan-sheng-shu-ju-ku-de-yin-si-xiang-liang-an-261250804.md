---
title: Private Vector Search for Cloud-Native Databases
title_zh: 面向云原生数据库的隐私向量搜索方案
authors:
- Rahul Rampure
- Aryan Mondal
affiliations:
- University of Massachusetts Amherst
arxiv_id: '2612.50804'
url: https://arxiv.org/abs/2612.50804
pdf_url: https://arxiv.org/pdf/2612.50804
published: '2026-12-31'
collected: '2027-01-01'
category: RAG
direction: 隐私向量检索 · 云原生数据库优化
tags:
- vector search
- privacy-preserving
- cloud-native database
- two-party computation
- RAG infrastructure
one_liner: 提出带位置感知数据布局的隐私向量数据库，查询计算量降50%，recall@10仅损失3.5%
practical_value: '- 涉及用户敏感数据的向量检索场景（如电商用户偏好embedding搜索、金融/医疗RAG），可复用安全两方计算框架实现隐私查询，避免数据泄露

  - 大流量向量检索场景下，索引构建阶段可加入locality-aware数据布局优化，在极小召回损失下将查询算力开销砍半，实现降本

  - 云原生存算分离架构的向量数据库部署，可参考该方案的隐私计算层设计，平衡数据安全和查询性能'
score: 7
source: arxiv-cs.IR
depth: abstract
---

### 动机
云原生向量数据库普遍采用存算分离架构，若服务端与客户端分属互不信任主体，存在查询embedding、服务端敏感语料泄露风险；现有隐私最近邻搜索算法多为独立密码学协议，未集成到数据库系统，计算成本过高无法落地。
### 方法关键点
1. 实现全查询流程走客户端-服务端安全两方计算的向量数据库，从架构层面满足双向隐私约束
2. 索引构建阶段预计算locality-aware数据布局，优化查询计算路径
### 关键结果
在两个标准基准测试上，相比基线方案，服务端单查询计算量降低近50%，recall@10仅相对下降约3.5%，满足实用要求
