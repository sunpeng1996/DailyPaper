---
title: 'Tournament on Path: Global Relation Abstraction and Pair-wise Ranking for
  Knowledge Graph Reasoning'
title_zh: Tournament on Path：面向知识图谱推理的全局关系抽象与成对排序
authors:
- Yihan Wu
- Shihao Xiang
- Yinan Yu
- Shuai Wang
affiliations:
- Chalmers University of Technology
arxiv_id: '2611.36664'
url: https://arxiv.org/abs/2611.36664
pdf_url: https://arxiv.org/pdf/2611.36664
published: '2026-11-26'
collected: '2026-11-30'
category: Reasoning
direction: 知识图谱多跳推理 · LLM路径排序
tags:
- KG Reasoning
- Multi-hop Reasoning
- Pair-wise Ranking
- Path Pruning
- LLM Agent
one_liner: 提出ToP框架，通过实体无关关系路径抽象与锦标赛成对排序提升KG多跳推理性能
practical_value: '- 电商商品/用户图谱多跳召回场景可复用实体无关关系路径抽象技巧，优先按关系序列剪枝过滤实体噪声，降低候选集规模与计算量

  - 搜索推荐的候选排序、Query意图匹配环节可将点式scoring替换为锦标赛成对排序，小模型场景下可显著降低排序波动、提升准确率

  - RAG、KGQA类Agent的候选筛选环节可先用embedding做语义预过滤保留TopN候选，再进LLM成对排序，平衡效果与推理成本'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有LLM结合KG的多跳推理框架多采用逐步局部剪枝策略，存在决策短视、点式评分不稳定、随机采样易丢失有效候选的问题，导致复杂知识查询、多跳召回等场景准确率低、波动大，小模型下表现尤其差。
### 方法关键点
- 实体无关关系路径剪枝：将KG探索路径按相同起始实体+关系序列合并，忽略中间实体，支持LLM全局评估路径语义，降低实体级噪声
- 锦标赛候选选择：先通过embedding语义预过滤保留Top30路径，再基于类归并排序的锦标赛算法，用LLM做成对比较选出Top3最优路径，替代不稳定的点式评分
- 差分Prompt设计：成对比较时提取路径最长公共前缀作为已知条件，仅展示差异化路径段，引导LLM聚焦差异点降低推理难度
### 关键实验结果
在CWQ、WebQ、WebQSP、GrailQA四个KGQA基准上对比基线ToG，跨4款不同规模LLM均获得稳定提升：小模型Gemma 4 E2B场景下EM最高提升57.0%（GrailQA），大模型Qwen 3 32B场景下最高提升24.0%（GrailQA）；消融实验验证两个核心模块分别在CWQ数据集上带来13.0%、13.5%的EM增益。
### 核心结论
LLM做候选选择时，相对成对排序的稳定性和准确率远高于绝对点式评分，配合语义预过滤可兼顾效果和推理效率
