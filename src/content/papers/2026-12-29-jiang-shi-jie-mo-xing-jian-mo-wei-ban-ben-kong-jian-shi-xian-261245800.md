---
title: 'World Models as Version Spaces: Safe Tool Use under Hidden Rules'
title_zh: 将世界模型建模为版本空间实现隐规则下的安全工具调用
authors:
- Yi Xu
- Qiang Chen
- Jian Yang
- Sijin Wang
- Yi Chen
- Xin Cao
affiliations:
- University of New South Wales
- The Hong Kong University of Science and Technology
- Monash University
- University of Adelaide
arxiv_id: '2612.45800'
url: https://arxiv.org/abs/2612.45800
pdf_url: https://arxiv.org/pdf/2612.45800
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: Agent 安全工具调用优化
tags:
- World Model
- Tool Agent
- Safe Agent
- Flow Matching
- Hidden Rule
one_liner: 提出VERSA框架通过版本空间建模可行执行规则，实现隐规则环境下的高安全度工具调用
practical_value: '- 电商售后/运营Agent规则建模可复用版本空间思路：无需硬编码所有商家/区域的差异化规则（如退款、退改规则），仅保留与当前决策相关的可行规则集合，既降低规则维护成本，也可避免不可逆操作（如重复退款、误取消订单）

  - 风险约束规划逻辑可直接落地：对高风险候选操作（如改价、核销、退款）先估计不同规则下的违规概率，仅当概率低于预设阈值时执行，适合电商高风险操作的Agent管控

  - 信息价值评估trick可降低交互成本：无需穷尽所有规则查询，仅获取能改变当前决策的信息，例如仅在自动/手动退款两种规则下决策结果不同时，才发起用户/后台查询，减少不必要的API调用和用户打扰'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
LLM Agent调用工具时，相同接口在不同部署环境下的执行规则往往是隐式的（如不同商家的退款阈值、不同航司的退改要求），直接执行易产生不可逆的安全问题；现有方法要么假设规则已知，要么仅收敛到单一规则假设，容易忽略其他可能的规则变体导致风险。

### 方法关键点
- 用条件流匹配学习执行规则的联合后验分布，保留所有与现有证据一致的可行规则集合（版本空间），无需强制收敛到单一规则
- 训练规则感知的状态转移模型，预测不同规则假设下候选操作序列的执行结果，同时覆盖延迟效应（如退款延迟到账）的影响
- 风险约束规划：优先选择违规概率低于阈值的操作中安全成功率最高的选项；同时评估信息获取的价值，仅查询能提升决策收益的规则信息，避免不必要的开销

### 关键实验
基于τ-bench的零售、航司两个真实业务工作流测试，对比ReAct、ReAct+RAG、WebDreamer、RAP等基线（基于Qwen2.5-7B、Llama3.1-8B）：VERSA在零售场景安全成功率达97.92%，较最强基线高38.54个百分点，违规率仅2.08%；航司场景安全成功率达88.09%，较最强基线高21.86个百分点，违规率仅3.52%，同时工具调用成本更低。

### 核心结论
不需要完全识别所有隐式规则，只要保留与当前决策相关的可行规则集合，就能在可控风险下实现接近最优的工具调用效果
