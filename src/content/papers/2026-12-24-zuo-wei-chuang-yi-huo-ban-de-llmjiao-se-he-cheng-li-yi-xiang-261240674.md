---
title: 'LLM Personas as Creative Partners: How Synthetic Stakeholder Roles Shape Video-Based
  Ideation'
title_zh: 作为创意伙伴的LLM角色：合成利益相关者对视频创意构思的影响
authors:
- Tianhao He
- Yonghao Hu
- Ruben Jöres
- Evangelos Niforatos
- Gerd Kortuem
affiliations:
- Delft University of Technology
arxiv_id: '2612.40674'
url: https://arxiv.org/abs/2612.40674
pdf_url: https://arxiv.org/pdf/2612.40674
published: '2026-12-24'
collected: '2026-12-27'
category: Agent
direction: Agent角色设定 · 创意生成辅助
tags:
- LLM-Persona
- Ideation
- Agent
- Human-AI-Collaboration
- RAG
one_liner: 通过40名设计从业者对照实验，验证LLM角色设定可显著提升视频创意构思的质量与共情水平
practical_value: '- 做电商短视频创意生成Agent时，可预设类目运营/目标消费者等垂直角色prompt，相比通用prompt能直接提升创意相关度、真实度，落地门槛极低

  - 创意类Agent可复用「角色认知边界+RAG注入领域知识」的框架，角色设定本身就是低耗的认知脚手架，无需仅靠增加RAG召回内容约束生成质量

  - 面向创作者的辅助类Agent无需优先优化信任指标，角色设定不会降低用户对输出的信任度，可优先对齐内容相关度、具体度等业务指标'
score: 7
source: arxiv-cs.HC
depth: abstract
---

### 动机
当前LLM已广泛应用于视频创意构思辅助场景，但LLM所承担的对话角色对辅助效果的影响机制尚无明确实证结论，无法指导角色化Agent的设计优化。
### 方法关键点
采用被试间对照实验，招募40名专业设计从业者，对比三类LLM配置的效果：① 利益相关者类角色（公交司机）、② 协同设计师类角色（同事）、③ 无特定角色的基线版本；底层框架融合VLM视频理解、RAG领域知识检索、角色约束的LLM对话Agent三层模块。
### 关键结果数字
两类角色设定组生成的创意相关度、真实度均显著优于基线组；利益相关者角色组生成的创意具体度高于基线组；两类角色组的用户共情提升幅度均优于基线；三组用户对LLM输出的信任度无显著差异。
