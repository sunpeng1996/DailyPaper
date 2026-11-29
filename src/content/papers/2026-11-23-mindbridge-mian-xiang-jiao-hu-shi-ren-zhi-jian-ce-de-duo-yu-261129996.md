---
title: 'MindBridge: A Multilingual and Multimodal Tool for Interactive Cognitive Monitoring'
title_zh: MindBridge：面向交互式认知监测的多语言多模态工具
authors:
- Xiaojie Gu
- Haoyu Zhang
- Qian Niu
- Fan Gao
- Rio Yang
- Eleni Friligkou
- Kevin Jin
- Yutaka Matsuo
- Irene Li
affiliations:
- The University of Tokyo
- Yale School of Medicine
arxiv_id: '2611.29996'
url: https://arxiv.org/abs/2611.29996
pdf_url: https://arxiv.org/pdf/2611.29996
published: '2026-11-23'
collected: '2026-11-29'
category: Other
direction: 多模态人机交互 · 认知监测工具研发
tags:
- Multimodal
- Explainable AI
- HCI
- Multilingual
- User Study
one_liner: 提出融合多语言多模态交互与可解释报告的认知监测工具MindBridge
practical_value: '- 解释优先的结果展示范式可复用在电商推荐理由、风险类产品分数展示场景，避免用户对单一指标过度解读

  - 分输入类型、分语言的错误模式分析方法，可迁移到跨区域多语言电商多模态搜索推荐的bad case归因

  - 用户可控的交互数据采集设计，可参考用于LLM推荐/Agent的用户反馈收集，降低主动采集的假设偏差'
score: 4
source: arxiv-cs.MM
depth: abstract
---

**动机**
现有认知监测工具仅输出单一分数，透明度低易引发用户过度解读，缺乏多语言多模态支持，未给予用户交互控制权
**方法关键点**
1. 设计参与者可控的交互式访谈流程，采集文本、语音等多模态输入，支持多语言适配
2. 输出可解释报告，将词汇多样性、停顿模式等特征关联到原始输入证据，同步披露数据质量与缺失情况
3. 针对不同输入类型、语言单独分析错误模式，优化预测效果
**关键结果**
90%参与者偏好解释优先的报告形式，所有参与者认为仅分数报告易引发过度反应；DementiaBank数据集上最优配置零样本准确率达70.3%，较56.0%的多数类基线提升14.3个百分点
