---
title: 'AgentAgora: Evolving Perspectives through Multi-Agent Deliberation for Research
  Ideation'
title_zh: AgentAgora：支持视角动态演化的多Agent科研创意协作系统
authors:
- Youngseung 'Noah' Jeon
- Kat Limqueco
- Benjamin Garcia
- April Yi Wang
- Xiang 'Anthony' Chen
affiliations:
- University of California, Los Angeles
- ETH Zürich
arxiv_id: '2612.39896'
url: https://arxiv.org/abs/2612.39896
pdf_url: https://arxiv.org/pdf/2612.39896
published: '2026-12-23'
collected: '2026-12-27'
category: MultiAgent
direction: 多Agent协作 · 视角动态演化
tags:
- Multi-Agent
- Perspective Evolution
- Ideation
- Human-AI Collaboration
- LLM Agent
one_liner: 提出带可解释演化视角的多Agent系统，提升科研创意质量同时降低认知负荷
practical_value: '- 多Agent persona设计可复用：电商/推荐场景下的Agent人设无需人工编写固定prompt，可从历史商品/文案/用户评论聚类生成结构化视角，覆盖的场景边界更清晰，输出稳定性更高

  - 视角演化机制可迁移到动态用户建模：每轮用户交互后自动更新Agent持有的用户视角维度（需求、预算、场景），无需全量重写prompt，降低token消耗的同时减少上下文漂移

  - 生成结果归因设计可借鉴：每个Agent的输出都关联对应支撑素材（用户行为、竞品数据、规则约束），方便运营/算法同学快速排查生成结果的合理性，无需回溯全量对话历史'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
现有多Agent创意系统普遍采用固定persona配置，存在视角形成不透明、贡献不可追溯、不会随讨论迭代三大问题，用户需要手动维护跨轮上下文，认知负荷高，创意产出的合理性、新颖性均受限

### 方法关键点
1. 三组件架构：Perspective Formation基于召回的领域文献聚类，生成含框架、立场、范围、解释、方法、价值6个可解释维度的结构化视角，每个维度关联原始支撑素材
2. 线程化讨论机制：Perspective-Guided Deliberation按主题拆分讨论线程，每个Agent发言自动关联对应视角和支撑依据，支持一键合成包含共识、分歧、开放问题的讨论结果
3. 自动视角演化：Perspective Evolution基于讨论共识自动更新各Agent的视角，同时生成核心文档修改建议和后续讨论方向，所有修改留痕可追溯

### 关键实验
两个组内实验共18名科研人员参与，对比两类基线：
1. 对比普通群聊多Agent基线，产出假设的新颖性提升1.60分、合理性提升0.81分（均p<0.01），认知负荷降低32%，系统可用性得分提升28%
2. 对比固定persona多Agent基线，产出假设的合理性提升47%，用户用于推进创意的prompt占比提升22%，用于核对Agent状态的prompt占比降低37%

### 核心结论
多Agent协作的核心不是堆砌更多Agent，而是让每个Agent的视角可解释、可追溯、可动态演化，才能在提升创意多样性的同时降低用户认知负荷
