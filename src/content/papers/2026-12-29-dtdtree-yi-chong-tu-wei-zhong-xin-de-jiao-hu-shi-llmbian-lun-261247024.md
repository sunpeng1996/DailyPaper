---
title: 'DtDTree: From Debate to Decision through Interactive Conflict-Centered LLM
  Debate Trees'
title_zh: DtDTree：以冲突为中心的交互式LLM辩论树决策支持框架
authors:
- Lan Luo
- Yuqi Liang
- Shiyi Wang
- Jie Cai
- Chun Yu
- Pan Hui
affiliations:
- The Hong Kong University of Science and Technology (Guangzhou)
- Tsinghua University
- Nankai University
- The Hong Kong University of Science and Technology
arxiv_id: '2612.47024'
url: https://arxiv.org/abs/2612.47024
pdf_url: https://arxiv.org/pdf/2612.47024
published: '2026-12-29'
collected: '2026-12-30'
category: MultiAgent
direction: 多智体 人在环决策支持系统设计
tags:
- LLM-debate
- human-in-the-loop
- decision-support
- tree-structure
- interactive-system
one_liner: 提出人在环多LLM辩论树框架，显式外化决策冲突提升复杂决策思考质量
practical_value: '- 电商选品、营销方案决策等内部业务场景可复用双LLM对立辩论+Moderator结构化输出的架构，解决单一LLM输出中庸、视角不全的问题，提升决策的全面性

  - 节点级用户反馈控制分支扩展的策略可迁移到LLM4Rec流程：用户对推荐理由打标后，动态扩展或收缩对应推荐分支，同时保留用户决策主动权，提升推荐可解释性和用户满意度

  - 基于JSD的对立论点分布差异计算方法可直接用于多Agent辩论的质量评估，过滤冗余重复论点，优化多Agent系统的运行效率'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
现有线性对话式LLM决策支持存在三大痛点：一是倾向将冲突视角揉进单一折中建议，无法显式外化决策冲突；二是过早给出推荐，引导用户从深度思考转向直接求答案，丧失决策主体性；三是线性聊天结构难以跨轮对比历史论点，复杂决策效率低。面向育儿、商业选择等高冲突、无标准答案的决策场景，亟需新的交互框架解决以上问题。
### 方法关键点
- 核心采用多Agent架构：2个LLM分别担任正反方辩论Agent，1个Moderator Agent将辩论内容自动拆解为「问题-立场-论点」三级树形结构，用层级边关联上下级节点，对立边关联跨立场冲突论点。
- 设计人在环 steering 机制：用户可对每个论点打标「同意/不同意/不确定/无需评价」，系统根据打标动态调整分支扩展策略：不同意则停止该分支扩展，同意则扩展1条支撑论点，不确定/无需评价则扩展2-3条补充论点。
- 提出基于JSD的辩论冲突度量化指标，计算正反方论点语义分布的Jensen-Shannon散度，数值越高代表对立视角差异越大、辩论质量越高。
### 关键结果
24名家长参与的组内对照实验，对比3组条件：普通LLM对话（C1）、单LLM生成正反论点的树形结构（C2）、双LLM辩论的完整DtDTree（C3）：
- C3在「发现未考虑的视角」得分比C1高33.9%、比C2高15.4%；「对立观点对比支持」得分比C1高35.1%、比C2高10.6%；决策不确定性得分比C1高64.1%、比C2高11.0%。
- 跨模型辩论（DeepSeek+GPT）的冲突度比同模型自辩论平均高61.8%，论点多样性更优。

复杂决策支持的核心不是替用户给出答案，而是外化冲突、拓展视角，让用户掌握决策主动权。
