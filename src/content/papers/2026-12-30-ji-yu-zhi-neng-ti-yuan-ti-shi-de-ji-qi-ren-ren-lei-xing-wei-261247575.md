---
title: An Agentic Meta-Prompting Approach for Robots to Infer Human Perceptions of
  Their Behavior
title_zh: 基于智能体元提示的机器人人类行为感知推断方法
authors:
- Qiping Zhang
- Kate Choi
- Austin Narcomey
- Hao-Tien Lewis Chiang
- Marynel Vázquez
affiliations:
- Yale University
- Google DeepMind
arxiv_id: '2612.47575'
url: https://arxiv.org/abs/2612.47575
pdf_url: https://arxiv.org/pdf/2612.47575
published: '2026-12-30'
collected: '2026-12-31'
category: Agent
direction: 智能体 · 自动prompt优化
tags:
- Agentic Prompting
- Prompt Optimization
- Human-Robot Interaction
- LLM Agent
- Privacy Preserving
one_liner: 提出隐私友好的双智能体元提示框架，自动生成的prompt效果媲美领域专家手写版本
practical_value: '- 可直接复用「联网Builder+离线沙箱Predictor」的双智能体架构，解决电商/推荐场景下用户行为、评论等隐私数据的自动prompt优化需求，完全避免原始数据泄露风险

  - 自动prompt迭代时无需向优化模块暴露原始样本，仅返回预测结果、解释、准确率反馈即可收敛，可套用到用户偏好预测、评论情感分析、商品文案匹配等业务场景

  - 难分类任务优先做训练集类别均衡，而非无脑增加迭代轮次或更换更强模型，能有效提升泛化能力，可复用到小众类目推荐、冷启动用户偏好预测等场景

  - 3轮迭代是自动prompt优化的性价比拐点，超过3轮后训练集效果上升但泛化能力下降，可作为业务自动prompt工具的默认迭代次数，平衡计算成本与效果'
score: 8
source: arxiv-cs.HC
depth: full_pdf
---

### 动机
人机交互场景下机器人行为的人类感知推断是提升交互体验的核心，传统方法依赖领域专家手写prompt，迭代成本高、效率低；同时人机交互数据隐私性极强，无法直接提供给联网大模型做优化，现有自动prompt方案未兼顾隐私约束与效果表现。
### 方法关键点
- 双智能体隔离架构：联网Builder智能体可调用搜索工具获取领域知识、生成/迭代prompt函数，全程无权限接触原始交互数据；离线沙箱Predictor智能体无网络权限，仅用Builder生成的prompt处理敏感数据
- 隐私友好迭代机制：Evaluator模块仅向Builder返回预测准确率、单样本预测结果+解释+对错标签，不泄露任何原始数据，Builder基于反馈迭代优化prompt，默认3轮迭代
- 支持两种Predictor模式：单模型调用版（低token消耗、速度快，适合绝大多数场景）、多步推理带代码执行版（仅适用于复杂计算任务）
### 关键结果
在10个HRI数据集共34个感知预测任务上测试：Gemini 3.8 Flash作为底座时，自动生成的prompt在15个任务上显著优于专家手写零样本prompt，仅5个任务表现更差；3轮迭代后训练集F1平均提升0.1；难分类任务中增加迭代到10轮会出现过拟合、泛化性能下降，而训练集类别均衡可使4/5的任务泛化F1提升。

隐私敏感场景的自动prompt优化，只需隔离知识获取与数据处理环节，仅用指标反馈迭代即可达到媲美领域专家的效果。
