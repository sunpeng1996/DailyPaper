---
title: Causal Hypergraph Memory for Self-Evolving Multimodal Multilingual Agentic
  RAG
title_zh: 面向自演进多模态多语言智能体RAG的因果超图记忆框架
authors:
- Tendai Mukande
- Blessed Ziyambe
- Ruvimbo Maud Munetsi
- Noel O'Connor
affiliations:
- Rinn Artificial Intelligence
- Dublin City University
- University of Johannesburg
- Harare Institute of Technology
arxiv_id: '2612.39079'
url: https://arxiv.org/abs/2612.39079
pdf_url: https://arxiv.org/pdf/2612.39079
published: '2026-12-23'
collected: '2026-12-26'
category: RAG
direction: Agentic RAG · 多模态多语言记忆优化
tags:
- Agentic RAG
- Multimodal Retrieval
- Causal Hypergraph
- Low-resource Language
- Hypergraph Memory
- Cross-lingual Retrieval
one_liner: 提出RM3CHM因果超图记忆框架，支撑多模态多语言Agentic RAG自演进迭代检索
practical_value: '- 电商多模态商品检索场景可复用因果超图记忆机制，将商品文本/图片/视频/多语言评论构建超边关联，替代传统pairwise相似度匹配，提升跨模态跨语言召回准确率

  - 客服/导购Agent的RAG系统可借鉴因果缺口发现逻辑，通过置信度评分识别证据不足的关系，自动触发定向检索补全信息，降低回答幻觉率

  - 低资源语种跨境电商场景可复用五维置信度评分（语义支持/跨模态一致性/跨语言对齐/时序兼容/矛盾检测），无需全量微调大模型，仅训练轻量MLP即可适配小语种检索需求'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有多模态多语言RAG大多依赖pairwise相似度匹配和静态记忆，无法捕获跨实体、模态、语言的高阶关联，也无法主动识别证据缺口，低资源语种场景下检索准确率低、幻觉率高，无法满足需要多源证据关联的复杂查询需求。

### 方法关键点
- 提出RM3CHM框架，用因果超图存储异构实体（文本/图像/音频/视频等），超边关联多个实体代表语义关系，自带置信度评分和证据需求描述
- 设计因果缺口发现机制：通过五维特征（语义支持/跨模态一致性/跨语言对齐/时序兼容性/矛盾度）训练MLP输出超边置信度，低于阈值的标记为缺口，转化为定向检索目标
- 不确定性驱动检索策略：综合检索动作的预期证据增益和执行成本选择最优检索动作，新证据自动更新超图，迭代至缺口消除或预算耗尽
- 训练仅微调12.4M轻量化参数（投影层/评分器/检索策略），大模型和多模态编码器全冻结，训练成本极低

### 关键结果
在WIT、XM3600、VATEX等5个多模态多语言数据集上对比CLIP、MURAL、GraphRAG、CRAG等SOTA基线：
1. 多模态检索任务Recall@10最高提升2.9pp，MRR最高提升4.1pp
2. 低资源语种跨语言检索Recall@10最高提升2.1pp
3. 递归检索场景下缺口 reduction 达76.8%，比CRAG高38.2pp，MRR达0.781，幻觉率仅5.7%

### 核心结论
RAG的本质不是单次语义匹配检索文档，而是迭代构建、验证、补全因果证据关系的过程
