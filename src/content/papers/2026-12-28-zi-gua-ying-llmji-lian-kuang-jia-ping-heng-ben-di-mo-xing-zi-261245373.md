---
title: Trading Off Autonomy and Learning with Adaptive LLM Cascades
title_zh: 自适应LLM级联框架：平衡本地模型自主性与推理性能
authors:
- Yilun Hua
- Yoav Artzi
affiliations:
- Cornell University
- Cornell Tech
arxiv_id: '2612.45373'
url: https://arxiv.org/abs/2612.45373
pdf_url: https://arxiv.org/pdf/2612.45373
published: '2026-12-28'
collected: '2026-12-29'
category: LLM
direction: LLM部署优化 · 自适应级联与在线蒸馏
tags:
- LLM Cascade
- Contextual Bandit
- Online Distillation
- Edge Deployment
- LinUCB
one_liner: 提出结合LinUCB路由与在线自蒸馏的自适应LLM级联系统，用极小性能损失降低云大模型调用量
practical_value: '- 电商/搜索混合大模型部署可直接复用该架构：本地小模型+云大模型，用LinUCB路由判断是否调用云模型，既降低API成本又避免用户敏感query泄露

  - 黑盒API场景下的小模型蒸馏可复用该trick：仅在调用云模型时把query和返回结果加入训练buffer，用自蒸馏更新小模型，不需要云模型logits

  - 路由奖励设计可直接借鉴：通过τ超参数灵活控制性能与成本的trade-off，大促期调小τ保准确率，平峰期调大τ降成本，无需重新训练路由

  - 动态query分布场景可复用自适应路由能力：应对大促、热点事件带来的query分布偏移时，无需离线重训路由模型，大幅降低冷启动成本'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
本地部署小LLM受资源限制性能远低于云大模型，但全量调用云大模型既会产生高额API成本，还会泄露用户敏感query（如电商用户的消费需求、咨询内容）；现有静态LLM级联的路由与小模型均固定，无法适配动态变化的query分布，也不能持续提升小模型的自主处理能力。

### 方法关键点
- 整体为EVOLVING CASCADE框架：包含本地学生小模型、云教师大模型、自适应路由三个模块，全流程在线学习，无单独训练、部署阶段
- 路由设计：将路由决策抽象为上下文赌博机问题，用改进的LinUCB算法，仅为调用教师模型的动作加探索bonus，不调用教师的动作奖励固定为0，避免无效探索；奖励函数通过τ超参数直接控制性能与调用量的trade-off
- 学生模型更新：仅在调用云模型时，将query与云模型返回结果存入minibatch buffer，满额后用自蒸馏方式更新小模型，不需要云模型的参数或logits，完美适配黑盒API场景

### 关键实验结果
数据集覆盖分类、数学推理、表格理解等6类任务，构造3种分布偏移的query流：平稳混合流、任务突变流、增量新增任务流；对比无蒸馏自适应路由、置信度阈值路由、MLP路由三类基线。相比全量调用Gemini 3.1 Pro，该方法最多减少46%的云模型调用，仅损失2.2pp准确率；所有分布偏移场景下Pareto效率均优于基线，相同准确率下云调用量比MLP/置信度路由低5.1~26.1pp。

最值得记住的一句话：LLM级联中的云模型调用不再只是成本开销，同时也是免费的训练样本来源，路由与小模型协同迭代可以持续提升本地模型 autonomy，在几乎不损失性能的前提下持续降低成本。
