---
title: Copulas for Explainable AI -- From Scenario-Specific Sensitivity to Distribution-Based
  Explainability
title_zh: 基于Copula的可解释AI框架：从场景敏感度到分布级可解释性
authors:
- Vahidin Jeleskovic
arxiv_id: '2612.49757'
url: https://arxiv.org/abs/2612.49757
pdf_url: https://arxiv.org/pdf/2612.49757
published: '2026-12-31'
collected: '2027-01-02'
category: Other
direction: 可解释AI · 模型无关分布级解释
tags:
- XAI
- Copula
- Model-Agnostic
- Sensitivity Analysis
- Surrogate Model
one_liner: 提出基于Copula的模型无关全局XAI框架，无需重跑原模型即可支持多场景解释查询
practical_value: '- 推荐/广告排序模型可解释性分析可复用该框架思路，无需访问模型内部结构，仅用历史输入输出日志即可完成多场景敏感度验证

  - 人群运营的决策边界分析（如优惠券发放、用户分层阈值变动影响）可复用其决策切换概率假设检验方法，量化规则变动的业务影响

  - 冷启动场景下未知输入组合的输出预测可借鉴其Copula联合分布插值方法，减少模型推理调用开销'
score: 6
source: arxiv-stat.ML
depth: abstract
---

### 动机
现有XAI方法难以准确刻画依赖输入变量联动变化对模型行为的影响，传统敏感度指标无法精准识别特定场景的决策变化，反复调用原模型做多场景解释的开销极高。
### 方法关键点
1. 提出模型无关的全局解释框架，基于历史输入输出观测拟合Copula联合分布作为冻结预测模型的代理，无需重跑原模型即可响应重复的场景解释查询
2. 支持单输入/多输入联动变化的输出分布分析、个体决策变化推演，推导了统计可靠的插值条件，以及决策切换概率的保守假设检验方法
### 关键结果
理论证明降维输入输出分布与传统敏感度指标存在信息缺陷，不足以识别场景级决策变化；通过收入-工作经验合成案例验证了基于秩棋盘估计器的框架落地可行性，无需知晓原模型内部结构即可完成多场景解释
