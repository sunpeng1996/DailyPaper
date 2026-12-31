---
title: Rethinking Visual Document Retrieval with Agentic Search using Learned Sparse
  Representations
title_zh: 基于学习稀疏表示的智能体视觉文档检索再思考
authors:
- Tz-Huan Hsu
- Jimmy Lin
affiliations:
- University of Waterloo
arxiv_id: '2612.48794'
url: https://arxiv.org/abs/2612.48794
pdf_url: https://arxiv.org/pdf/2612.48794
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: Agent 多模态检索优化
tags:
- Agentic Search
- Learned Sparse Retrieval
- Visual Document Retrieval
- V-SPLADE
- Multimodal Retrieval
one_liner: 扩展Piika文本搜索智能体到视觉领域，用学习稀疏检索缩小与稠密检索的效果差距
practical_value: '- 视觉商品/文档检索场景可尝试学习稀疏检索（如V-SPLADE）搭配轻量Agent迭代搜索，用更小的参数和存储成本逼近稠密检索效果，显著降本

  - 多语言/跨域OOD检索场景，Agent迭代搜索可大幅补全单阶段稀疏检索的效果短板，非英语商品/内容检索可直接复用该架构

  - 多模态Agent工具设计上，可优先返回低分辨率预览图，减少zoom工具调用频率，大幅降低token消耗和推理延迟

  - 资源受限部署场景，可选择小参数稀疏检索器搭配中等能力VLM的组合，平衡检索效果、存储成本和推理开销'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前视觉文档检索主流方案是稠密检索，虽然效果优异，但大语料下索引存储、检索计算成本极高；学习稀疏检索虽然存储成本低、检索速度快，但单阶段效果与稠密检索存在明显差距。文本域已有研究验证Agent搜索可缩小稀疏与稠密检索的效果差距，因此探索稀疏检索搭配Agent能否支撑高效的视觉文档检索，可进一步降低多模态检索的落地成本。

### 方法关键点
- 扩展文本域Piika搜索Agent适配视觉场景，替换原BM25检索器为V-SPLADE多模态学习稀疏检索器，基于Pyserini构建倒排索引搜索后端
- 新增zoom工具，支持Agent指定bbox裁剪高分辨率图片局部区域做细粒度核验
- 保留原Agent的软硬终止策略，新增图片输入预算触发的终止逻辑，避免超过VLM输入限制

### 关键实验
在MMEB-V2的16个视觉文档检索集（含ViDoRe v1、ViDoRe v2、2个OOD集，共7003条测试查询）上对比5个稠密检索基线、2个单阶段稀疏检索基线：
1. ViDoRe v1上，单阶段V-SPLADE-Efficient nDCG@5为67.0，落后最强稠密基线22.6分，搭配GPT-6.1-Terra的Piika将该指标提升到87.1，差距缩小到2.5分
2. ViDoRe v2和OOD集上，Piika（GPT-6.1-Terra）nDCG@5分别达到75.9、83.6，全面超越所有单阶段稠密基线
3. 非英语查询集上，Piika相对单阶段V-SPLADE-Efficient的nDCG@5提升达50.4分

**最值得记住的一句话**：Agent迭代搜索可以大幅缩小单阶段稀疏检索与稠密检索的效果差距，多模态检索场景下无需为了效果盲目选择高成本的稠密检索方案
