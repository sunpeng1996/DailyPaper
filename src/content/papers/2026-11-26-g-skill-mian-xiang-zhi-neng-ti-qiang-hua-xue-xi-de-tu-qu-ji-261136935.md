---
title: 'G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning'
title_zh: G-Skill：面向智能体强化学习的图驱动技能演化框架
authors:
- Jue Hou
- Chengyi Yang
- Renxu Bao
- Zhishang Xiang
- Junnan Zhu
- Delai Qiu
- Yining Wang
- Shengping Liu
- Jinsong Su
affiliations:
- 厦门大学
- 中国科学院自动化研究所
- 云知声
arxiv_id: '2611.36935'
url: https://arxiv.org/abs/2611.36935
pdf_url: https://arxiv.org/pdf/2611.36935
published: '2026-11-26'
collected: '2026-11-30'
category: Agent
direction: Agent强化学习 · 技能演化与复用
tags:
- LLM Agent
- Agentic RL
- Skill Reuse
- State Transition Graph
- Dual-granularity Skill
one_liner: 基于持久化状态转移图实现无LLM蒸馏的双粒度技能演化，大幅提升Agent RL效果
practical_value: '- 电商导购、网页交互类Agent可直接复用这套状态转移图架构沉淀交互经验，无需LLM蒸馏即可生成可复用技能，大幅降低技能构建的API调用和推理成本

  - 双粒度技能设计可迁移到电商推荐的用户转化路径优化：Task Skill对应不同场景下的最短转化路径，Step Skill对应每个页面节点的最优引导操作排序，直接提升转化效率

  - 技能细粒度原地更新而非全量增删的思路，可用于推荐系统的策略库/规则库迭代，避免有效经验被误删，大幅降低迭代成本

  - BM25混合任务+状态相似度的检索方案，可直接复用在Agent记忆检索模块，平衡检索效率和相关性'
score: 8
source: huggingface-daily
depth: full_pdf
---

### 动机
现有LLM Agent的技能学习方法依赖LLM蒸馏生成孤立技能，技能库更新仅支持全量增删，存在跨轨迹经验浪费、技能构建成本高、局部缺陷难修正三大问题，长周期任务样本效率极低，难以落地电商导购、网页交互等实际场景。

### 方法关键点
- 用持久化任务专属状态转移图替代孤立技能存储，所有交互轨迹自动合并到图结构中，共享状态自动关联
- 无LLM调用的轻量技能构建：通过反向BFS计算每个状态到目标的最短距离，自动生成双粒度技能：Task Skill是当前已知最短完成路径，Step Skill是每个状态下按目标距离缩减率排序的候选动作集合
- 技能细粒度演化：新轨迹更新图结构后自动重算距离，Task Skill自动优化为更短路径，Step Skill的动作排序自动更新，无需人工干预或LLM蒸馏
- 检索层用BM25分别匹配任务描述和状态相似度，取Top1 Task Skill和Top2 Step Skill注入prompt指导当前决策

### 关键实验
在ALFWorld（家居交互）和WebShop（电商购物交互）两个基准上测试，对比GRPO、SkillRL、D2Skill等基线：WebShop场景下搭配GRPO，Qwen2.5-3B的成功率从62.8%提升到89.4%；ALFWorld场景下搭配GRPO，Qwen3-4B的成功率从38.7%提升到77.6%；搭配GraphGPO可获得进一步增益，技能构建耗时仅0.03~0.07ms/图，无额外LLM调用成本。

### 核心结论
可复用的Agent技能无需是从单轨迹蒸馏的孤立文本，保留跨轨迹结构关联的持久化状态图，能以极低的成本实现技能持续演化。
