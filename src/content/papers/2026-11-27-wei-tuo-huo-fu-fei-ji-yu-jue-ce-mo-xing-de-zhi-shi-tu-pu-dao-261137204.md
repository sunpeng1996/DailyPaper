---
title: 'Delegate or Pay: LLM Agents Navigating Knowledge Graphs with Decision Models'
title_zh: 委托或付费：基于决策模型的知识图谱导航LLM Agent
authors:
- Riccardo Terrenzi
affiliations:
- University of Southern Denmark
arxiv_id: '2611.37204'
url: https://arxiv.org/abs/2611.37204
pdf_url: https://arxiv.org/pdf/2611.37204
published: '2026-11-27'
collected: '2026-11-30'
category: Agent
direction: Agent任务拆分 · 知识图谱问答降本
tags:
- KGQA
- LLM Agent
- Decision Model
- Cost Optimization
- Knowledge Graph
one_liner: 拆分KGQA Agent为规划导航和决策执行双角色，降token成本4~6倍且不损失精度
practical_value: '- Agent架构拆分思路可复用：将复杂任务拆分为「大模型做全局规划+小模型做选项类判断」，例如推荐场景中用大模型做用户需求理解，小模型承接候选item的规则筛选、标签匹配任务，可大幅降低大模型token消耗

  - 工具返回仅给摘要不给全量内容的设计可迁移到RAG/多工具调用Agent，既避免大模型上下文被无关信息填充，也可降低长上下文对输出效果的干扰

  - 轻量模型选型参考：选项匹配、条件过滤、排序类简单判断任务，4B参数决策模型即可达到27B大模型的效果，电商场景的类目匹配、属性校验等任务可直接用小模型承接，无需调用大模型

  - 成本优化思路可复用：不同复杂度子任务分配到不同成本的模型，整体成本可降低50%以上且不损失精度，适合广告/推荐等高吞吐业务场景'
score: 8
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
现有训练-free的KGQA LLM Agent要么剪枝候选集损失精度，要么将全量检索结果返回给大模型读取，导致token成本高、长上下文干扰；而大部分读取工作都是简单的选项匹配类任务，完全无需用昂贵的大模型处理。

### 方法关键点
- 拆分Agent为双角色：27B左右的LLM作为导航者，仅负责全局搜索规划、调用工具，不读取全量检索结果，仅接收结果的形状摘要（数量、字段等，结果<=5行才返回全量）
- 4B左右的轻量决策模型作为执行者，承接工具调用背后的3类核心任务：Choose（选择匹配的关系/选项）、Judge（判断行是否符合条件）、Reduce（大候选集分批筛选），不生成文本，token成本极低
- 导航者提供4类工具：step（沿关系遍历）、filter（条件过滤）、select（选最优项）、finish（返回结果），所有需要读取全量数据的操作全部由决策模型处理

### 关键实验结果
在4个Freebase基准数据集（WebQSP、CWQ、GrailQA、SimpleQuestions）上和SOTA训练-free方法SoG对比：
- 精度与SoG相当，CWQ数据集上还高出2.2个百分点
- 导航大模型的token读取量降低4~6倍，1000次WebQSP请求的API成本仅为SoG的一半不到
- 消融实验显示：决策模型仅需4B参数即可达标，导航模型需要27B参数，小模型加思考逻辑可以缩小但不能替代大模型的规划能力

最值得记住的一句话：把规划和读数据任务拆分给不同能力的模型，比单靠优化单个大模型的成本效率高得多
