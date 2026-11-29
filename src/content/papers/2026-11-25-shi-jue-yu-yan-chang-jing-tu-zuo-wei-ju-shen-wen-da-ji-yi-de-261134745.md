---
title: How Well Do Vision-Language Scene Graphs Serve as Memory for Embodied Question
  Answering?
title_zh: 视觉语言场景图作为具身问答记忆的效用评估研究
authors:
- Divyansh Pandey
- Shubh Garg
- Vedant Khandelwal
- Niyati Rawal
- Amit Sheth
affiliations:
- Indian AI Research Organisation (IAIRO)
- AI Institute, UofSC (AIISC)
- BITS Pilani
arxiv_id: '2611.34745'
url: https://arxiv.org/abs/2611.34745
pdf_url: https://arxiv.org/pdf/2611.34745
published: '2026-11-25'
collected: '2026-11-29'
category: Agent
direction: 具身Agent · 问答记忆评估
tags:
- Embodied QA
- Scene Graph
- Vision-Language
- Agent Memory
- Evaluation Metric
one_liner: 提出answerability指标拆解具身QA准确率混淆因素，量化视觉语言场景图记忆效用
practical_value: '- 做电商导购/家居Agent的记忆模块评估时，可引入answerability类指标，单独量化记忆内容质量，避免端到端准确率混淆记忆、推理、先验三类误差

  - 构建多模态结构化记忆（如用户浏览场景、全屋商品布局记忆）时，可复用本文的靶向修复方法解决标签抖动、实体重复问题，大幅提升记忆召回

  - 业务中落地结构化记忆（如用户行为图、场景图）时，不能仅参考实体F1等传统指标，需结合下游任务实际可用性评估，避免高F1但下游效果下降'
score: 4
source: arxiv-cs.AI
depth: abstract
---

### 动机
具身QA的端到端准确率混合了记忆留存质量、阅读器推理误差、问题先验三类因素，无法单独评估视觉语言场景图作为记忆模块的实际效用，现有评估体系存在明显混淆问题。
### 方法关键点
1. 定义answerability指标：固定规则阅读器仅基于场景图就能正确回答的问题占比，单独衡量记忆本身的质量，剥离推理和先验的干扰
2. 针对基线场景图存在的房间标签抖动、可见实体召回低的问题，引入四项靶向修复策略优化场景图构建
3. 覆盖模拟环境、真实视频两类测试场景，同时对比问题先验的基准表现
### 关键结果
修复后可见实体召回翻倍，answerability从27.2%提升至37.4%，端到端QA准确率从71.4%升至75.9%；更高的物体F1可能反而降低answerability，问题先验在所有预测场景图上的表现均优于规则阅读器，真实视频测试中引入场景图记忆反而降低准确率。
