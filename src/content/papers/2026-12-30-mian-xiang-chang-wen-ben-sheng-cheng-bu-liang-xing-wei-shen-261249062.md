---
title: Concept Trajectories for Auditing Undesirable Behavior in Long-Form Generation
title_zh: 面向长文本生成不良行为审计的概念轨迹方法
authors:
- Xuemin Yu
- Ankur Garg
- A. B. Siddique
- Samira Ebrahimi Kahou
- Hassan Sajjad
affiliations:
- Dalhousie University
- University of Calgary
- University of Kentucky
- Mila – Quebec AI Institute
- New York University Abu Dhabi
arxiv_id: '2612.49062'
url: https://arxiv.org/abs/2612.49062
pdf_url: https://arxiv.org/pdf/2612.49062
published: '2026-12-30'
collected: '2026-12-31'
category: Eval
direction: LLM长文本生成不良行为审计评估
tags:
- LLM Safety
- Concept Trajectory
- Long-form Generation
- Audit
- Interpretability
one_liner: 提出CTA框架，通过概念轨迹为LLM长文本生成不良行为提供可解释审计证据
practical_value: '- 可借鉴CTA的隐状态映射概念词典思路，用于Agent生成回复的实时合规检测，定位不良内容生成的具体位置，无需全量二次审核，降低算力开销

  - 概念轨迹的局部模式打分方法可复用到电商商品文案/客服回复的风险审计，快速定位高风险话术片段，补充现有输出层合规检测的可解释性

  - 长文本生成的行为曲线构建逻辑可迁移到搜索推荐的Query改写/生成场景，监控恶意Query生成的触发节点，优化内容安全拦截策略'
score: 7
source: arxiv-cs.CL
depth: abstract
---

### 动机
现有LLM长文本生成的不良行为评估仅在输出层打标签，无法定位不良行为关联隐状态的出现时机、明确驱动的内部概念，缺乏可落地的审计证据，难以满足高风险场景的合规要求。

### 方法关键点
提出CTA（Concept Trajectory Analysis）框架：1. 将每个token的隐状态映射到预构建的概念词典，关联可解释的语义概念；2. 对局部连续的概念模式打分，识别与不良行为强关联的概念组合；3. 将整段生成内容转换为连续的潜在行为曲线，高得分区间对应不良概念持续出现的文本片段。

### 关键结果
在长文本安全、毒性合规共7个测试场景中，CTA相比隐状态探针基线，在6个场景下提供的审计证据有效性更优，可准确识别不良关联隐态、揭示不同不良行为的轨迹模式。
