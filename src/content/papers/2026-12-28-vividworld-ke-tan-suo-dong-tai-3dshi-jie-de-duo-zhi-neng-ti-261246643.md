---
title: 'VividWorld: Agentic Generation of Explorable and Dynamic 3D Worlds'
title_zh: VividWorld：可探索动态3D世界的多智能体生成框架
authors:
- Zhengyuan Lin
- Xiaojie Xu
- Zhen Li
- Yufei Zheng
- Runyi Li
- Yonghao Yu
- Gongxuan Wang
- Zian Meng
- Yuanyang Yin
- Chuanhao Li
affiliations:
- The University of Tokyo
- Alaya Lab
- Shanghai Innovation Institute
arxiv_id: '2612.46643'
url: https://arxiv.org/abs/2612.46643
pdf_url: https://arxiv.org/pdf/2612.46643
published: '2026-12-28'
collected: '2027-01-02'
category: MultiAgent
direction: 多智能体协作 · 3D内容生成
tags:
- MultiAgent
- Text-to-3D
- Multimodal LLM
- Agent Collaboration
- 3D Content Generation
one_liner: 提出多智能体协作框架VividWorld，单文本Prompt即可生成高时空一致性、可自由探索编辑的动态3D世界
practical_value: '- 多Agent分工协作（规划师/构建者/评审员/监督员）的架构可直接复用在内容生成类Agent系统（如电商3D商品建模、虚拟直播间场景搭建）的任务拆解流程

  - 按可到达视角的资产可见度分配建模算力的策略，可迁移到推荐系统资源分配场景，对高曝光内容倾斜资源、低曝光内容控制成本

  - 共享任务规范+多轮评审迭代的工作流，可优化大模型生成类业务（如商品文案、推荐理由生成）的输出一致性，降低意图偏离率'
score: 7
source: huggingface-daily
depth: abstract
---

### 动机
文本生成可自由探索的动态3D世界需要长期时空一致性，现有视频世界模型生成的内容在长时间探索、重复回访时一致性难以维持，传统3D建模又依赖大量人工操作，效率极低。
### 方法关键点
提出多Agent协作的VividWorld框架：
1. 规划Agent先完成主题调研，输出包含场景构成、可导航区域、画质要求、动态行为的共享世界规范，按可到达视角的资产可见度分配建模算力，优先保障高曝光区域的细节质量
2. 构建Agent参考规范和预设设计完成资产建模与动画生成，保障时空一致性
3. 独立评审Agent采样评估渲染视图、遍历序列、运动片段，监督Agent统筹全流程并根据反馈指导迭代优化
### 关键结果
最终生成的3D世界支持自由探索、编辑与扩展，时空一致性、可探索性均显著优于纯视觉生成的世界模型。
