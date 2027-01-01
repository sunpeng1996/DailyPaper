---
title: When Does Prediction Help Planning? A Survey of World Models for Language Agents
title_zh: 语言Agent世界模型预测保真度与下游性能关联分析综述
authors:
- Tusher Bhomik
- Soumik Bhattacharjee
affiliations:
- Bangladesh University of Engineering and Technology (BUET)
arxiv_id: '2612.51004'
url: https://arxiv.org/abs/2612.51004
pdf_url: https://arxiv.org/pdf/2612.51004
published: '2026-12-31'
collected: '2027-01-01'
category: Agent
direction: 语言Agent · 世界模型评估与选型
tags:
- World Model
- LLM Agent
- Predictive Fidelity
- Agent Planning
- Model Selection
one_liner: 通过1431组对比量化语言Agent世界模型保真度与下游性能的一致性，给出选型和评估建议
practical_value: '- 电商导购、客服类Agent的世界模型选型时，若不同模型预测得分差<10pp，不要只看保真度排序，必须做端到端业务场景实测，该场景下两者一致性仅57%

  - 若用世界模型做动作排序（如导购话术选择、商品候选排序），优先评估动作排名一致性，而非整体状态预测准确率，避免高文本重叠掩盖关键决策细节错误

  - 世界模型落地前必须做三类对照测试：无预测、乱序预测、ground truth预测，确认预测信息确实带来正向收益再上线，避免无效甚至负向的预测干扰

  - 用世界模型做Agent训练仿真时，优先修正对动作排序影响大的错误，而非优化平均预测误差，避免仿真误差累积导致训练出的策略在真实环境失效'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
现有语言Agent普遍采用世界模型预测动作后果辅助规划，但长期默认预测保真度越高下游性能越好，缺乏量化一致性验证，模型选型无明确可落地的指导规则，常出现高保真模型实际表现不达预期的问题。

### 方法关键点
- 梳理126篇相关研究，构建按构造方式、使用场景、应用领域划分的世界模型分类体系
- 筛选41篇符合对照条件的研究，提取1431组同Agent下不同世界模型变体的预测保真度（P）与下游性能（D）配对数据
- 设计一致性指标衡量P、D对模型变体排序的匹配度，排除研究自带SOTA方法对比的偏置，拆分不同场景下的一致性表现

### 关键结果
- 排除研究提出的自研方法对比对后，26篇研究的平均一致性为75%（95% CI：66~84%），遍历所有合法metric组合时一致性降至70%
- 当不同模型预测得分差<10个百分点时，一致性仅57%，接近随机水平
- 在≥3个变体的选型场景中，选择预测得分最高的变体拿到最优下游性能的概率仅46%，仅比随机选择（26%）高20pct

> 最值得记住的一句话：世界模型的预测保真度仅在模型得分差距较大时可作为选型参考，任何情况下都不能替代端到端的下游任务实测。
