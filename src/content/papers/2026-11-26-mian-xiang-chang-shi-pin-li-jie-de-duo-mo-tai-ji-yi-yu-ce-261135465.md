---
title: 'VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control
  for Long-Video Understanding'
title_zh: 面向长视频理解的多模态记忆+预测控制Agent框架VideoNPC
authors:
- Wei-Yao Wang
- Kazuya Tateishi
- Takashi Shibuya
- Shusuke Takahashi
- Yuki Mitsufuji
affiliations:
- Sony Group Corporation
arxiv_id: '2611.35465'
url: https://arxiv.org/abs/2611.35465
pdf_url: https://arxiv.org/pdf/2611.35465
published: '2026-11-26'
collected: '2026-11-30'
category: Agent
direction: 多模态Agent · 长视频理解
tags:
- Long-Video Understanding
- Multimodal Agent
- Model Predictive Control
- Multimodal Memory
- LLM-based Planning
one_liner: 融合多模态导航记忆与预测检索控制，显著提升长视频理解Agent性能
practical_value: '- 多模态统一索引+LCE关联图谱的记忆架构可直接复用在电商直播、商品短视频等多模态内容检索场景，解决跨片段关联实体/属性召回不全的问题，无需依赖纯文本caption覆盖所有视觉细节

  - 模型预测检索控制（MPRC）的滚动规划逻辑可迁移到电商导购Agent、搜索意图理解Agent的多步工具调用决策，替代ReAct式短视行动，减少无效工具调用，提升复杂用户query的信息收集效率

  - 多模态嵌入融合文本、视觉、音频的方案可用于短视频/直播的语义召回，相比纯文本嵌入平均提升3%以上的相关度，适配用户对商品外观、声音等非文本属性的检索需求

  - 行动选择时同时评估答案可解性和信息增益的逻辑，可直接复用到所有Agent的工具调用模块，降低冗余推理成本，尤其适合长序列复杂任务场景'
score: 8
source: arxiv-cs.AI
depth: full_pdf
---

### 动机
现有长视频理解Agent存在两大核心缺陷：一是仅依赖文本类记忆（字幕、摘要、caption），丢失细粒度视觉、音频线索，导致实体/属性匹配精度低；二是采用ReAct式短视行动选择，未预判行动对后续不确定性的消减效果，复杂问题推理易走入死路，无法高效定位跨时间分布的稀疏证据。
### 方法关键点
1. 离线构建多模态导航记忆：将长视频切分为30s片段，用OmniUE-7B将每个片段的视觉、文本、音频编码到统一嵌入空间，同时构建Locator-Concept-Evidence（LCE）图，关联跨时间片段的同一实体/事件，支持时序、关联、多模态相似度三种邻域扩展检索。
2. 在线部署模型预测检索控制（MPRC）：每步生成3条候选2步行动轨迹，用LLM动力学模型预测每条轨迹的预期信息类别、待消解不确定性、残留不确定性，再由验证器基于答案可解性和信息增益选最优轨迹，仅执行第一步后重新规划。
3. 配套5种粒度的工具集：视频概览、片段检索、LCE检索、视觉验证、返回答案，覆盖不同信息获取需求。
### 关键结果
在EgoSchema、LVBench、VideoMME、LongVideoBench四个长视频基准上测试，相比现有Agent基线平均准确率提升5.4%，相比最强底座模型GPT-6.1-Sol平均提升7.8%；消融实验显示多模态记忆和MPRC分别带来3~4pct、2~3pct的独立增益，两者结合效果最优。
### 核心结论
Agent的行动决策不能仅评估即时收益，通过滚动规划预判多步行动的信息增益，搭配结构化多模态关联记忆，是提升长序列复杂任务性能的核心路径
