---
title: 'FrontierScholar: Mapping Scientific Progress to Navigate Research Frontiers'
title_zh: FrontierScholar：构建层级化学术知识库助力科研Agent探索前沿
authors:
- Angqing Jiang
- Jianlyu Chen
- Changxiong Liu
- Peisheng Jin
- Mengyi Hu
- Jingjing Yang
- Rui Tang
- Junwei Lan
- Longzhang Liu
- Yufei Ye
affiliations:
- University of Science and Technology of China
- State Key Laboratory of Cognitive Intelligence
arxiv_id: '2612.48820'
url: https://arxiv.org/abs/2612.48820
pdf_url: https://arxiv.org/pdf/2612.48820
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 科研Agent · 结构化知识库构建
tags:
- Research Agent
- Hierarchical Knowledge Base
- Literature Retrieval
- Autonomous Discovery
- Structured RAG
one_liner: 提出离线预组织的层级化学术文献wiki，大幅提升科研Agent的文献处理与idea生成能力
practical_value: '- 可复用离线结构化知识库架构：电商/推荐场景可将商品/内容离线拆解为核心属性、卖点、用户反馈等结构化卡片，按类目/场景分层组织，替代单次查询临时RAG拼接，大幅降低Agent检索的token开销与latency

  - 主副标签+关联召回思路可迁移到推荐召回层：给每个item打1个主类目+多个关联副类目标签，同时基于属性/方法/场景聚类做跨类目关联召回，既能提升长尾item的召回率，也能丰富推荐多样性

  - Agent接口设计可借鉴：给Agent的工具返回增加前置token预估、分页读取、结构化标识，支持渐进式加载内容，适配不同上下文窗口限制，减少无效token消耗

  - 评估方法可复用：采用多大模型共识补充静态ground truth的缺失，解决推荐/检索评估中人工标注漏标长尾样本的问题，避免打压覆盖长尾的策略'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前科研Agent依赖无结构文献检索，每次查询都需从零散片段、长文档中拼接领域上下文，受限于上下文窗口容量，不仅容易遗漏长尾相关文献，也无法快速掌握领域演进脉络与待解决空白，成为科研ideation阶段的核心瓶颈。
### 方法关键点
- 离线四步构建层级知识库：首先将每篇论文蒸馏为Problem/Method/Evaluation/Mechanism结构化页面，保留原作者摘要做溯源；再用层次聚类+LLM校验生成三级研究树（20个领域→1500+主题→近2万子主题）；每篇论文分配1个主类目+多个副类目，解决跨领域文献归类问题；每个子主题自动合成演进时间线、前沿方法、开放缺口的frontier页面，关联支撑文献。
- 在线Agent轻量化接口：提供6个CLI命令支持层级导航、检索、渐进式读取，返回带前置token预估，无实时LLM调用，响应速度快，严格适配Agent上下文限制。
- 增量更新机制：每日路由新论文，每周局部调整树结构，无需全量重构。
### 关键结果
覆盖101万篇CS论文，对比Web搜索、Google AI Studio、alphaXiv等基线：
1. 文献检索召回相对Web搜索提升21%~25%，补全动态ground truth后IoU领先13~16.5个百分点，精度达70.8%~76.8%
2. 报告生成的引用召回提升4.2个百分点，整体质量与Web搜索持平
3. 研究idea新颖度评分相对Web搜索提升2.1分
### 核心洞见
将无结构文档集合预组织为持久化、可导航的知识基础设施，是从根源上解决Agent检索上下文碎片化问题的核心路径，效果远优于单次查询临时构造RAG。
