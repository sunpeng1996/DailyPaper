---
title: 'Articulation Matters: Understanding How Prompt Refinement Support Shapes Human-AI
  Co-Creation'
title_zh: 意图表达的重要性：提示词优化方式对人机协同创作的影响研究
authors:
- Jingzhu Chen
- Peinuan Qin
- Qi Liu
- Taoran Xie
- Yi-Chieh Lee
affiliations:
- National University of Singapore
- Zhejiang University
- University of Cambridge
arxiv_id: '2612.49705'
url: https://arxiv.org/abs/2612.49705
pdf_url: https://arxiv.org/pdf/2612.49705
published: '2026-12-31'
collected: '2027-01-02'
category: Agent
direction: 人机协同创作 · 提示词优化设计
tags:
- Prompt Engineering
- Human-AI Collaboration
- Co-creation
- Prompt Optimization
- User Experience
one_liner: 对比两类提示词优化方案与基线，明确人机协同创作提示优化的核心设计原则
practical_value: '- 电商AI生成商品图/营销文案的Agent系统优先采用AI-scaffolded提示优化方案，既提升产出多样性，又不会降低用户对生成内容的所有权感知

  - 设计C端生成类产品交互时，保留用户在prompt细化环节的参与度，相比AI全自动优化可获得更高的用户满意度与留存率

  - 评估生成类系统效果时，可新增用户意图清晰度、内容所有权感知等心理指标，有效降低用户对生成内容的投诉率'
score: 6
source: arxiv-cs.HC
depth: abstract
---

### 动机
人机协同生成场景下用户初始prompt普遍模糊、缺失上下文，现有prompt优化方案多在独立系统中评估，不同方案对创作体验、产出质量的影响缺乏横向对比结论。
### 方法
开展N=66的组间对照文本生成图像实验+深度访谈，横向对比三类方案：无优化基线、AI全自动完成prompt优化、AI脚手架式引导用户参与的prompt优化。
### 关键结果
1. AI全自动优化可降低用户操作工作量，但用户对生成内容的所有权感知显著低于基线
2. AI脚手架式优化的产出视觉多样性显著高于基线，且用户所有权感知与基线无统计学差异
3. 用户对自身创意意图的表达清晰度越高，对生成内容的所有权感知越强
