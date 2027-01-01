---
title: 'WSP4Rec: Towards Controllable Weight-Space Programming for Recommender Systems'
title_zh: WSP4Rec：面向推荐系统的可控权重空间编程框架
authors:
- Hongxu Ma
- Hanchen Yang
- Chenghou Jin
- Jiaqi Wang
- Wenqi Rao
- Han Zhou
- Bingzhe Yu
- Renliang Qian
- Jihong Guan
- Peng Jiang
affiliations:
- Fudan University
- Kuaishou Technology
- Tongji University
- Shanghai University of Finance and Economics
arxiv_id: '2612.50459'
url: https://arxiv.org/abs/2612.50459
pdf_url: https://arxiv.org/pdf/2612.50459
published: '2026-12-31'
collected: '2027-01-01'
category: RecSys
direction: 推荐系统可控优化 · LLM权重编辑
tags:
- Weight-Space Programming
- Controllable Recommendation
- LLM4Rec
- Weight Editing
- Zero-shot Adaptation
one_liner: 提出理论引导的LLM驱动WSP4Rec框架，零数据零前向实现推荐模型可控权重编辑，弥合可编辑性与可控性差距
practical_value: '- 针对紧急平台策略调整（如去流行度bias、扶持新品/长尾内容），可复用4条权重空间推理原则，指导LLM无需新标注数据快速编辑推荐模型权重，响应速度远快于重训，且能覆盖召回层调整，突破重排仅能干预候选池的限制

  - 双LLM代理（PGP+PGC）架构可迁移到各类模型编辑场景，由一个LLM生成编辑方案，另一个基于先验规则校验风险，大幅降低编辑对原有个性化排序效果的负向影响

  - 多目标适配场景可直接叠加独立编辑得到的权重增量，无需联合训练调参，尤其适合电商大促、专项活动等多目标快速叠加的业务场景

  - 业务侧可根据算力约束调整LLM推理步数，高算力下JSR达93.3%，降低推理成本32.4%时JSR仍达86.7%，优于所有few-shot微调基线，可灵活平衡可控性与计算成本'
score: 9
source: arxiv-cs.IR
depth: full_pdf
---

### 动机
当前推荐系统适配新平台目标（如去流行度偏差、扶持长尾内容）时，传统微调需要等待新用户反馈积累，重排只能干预排序层结果，无法触达召回层；而现有LLM权重空间编程（WSP）存在可编辑性-可控性差距：虽能方向正确地调整偏好，但易损失原有个性化排序效果，严重时会带来业务收入损失。
### 方法关键点
- 基于推荐模型稀疏-稠密耦合的结构特性，推导4条权重空间推理原则：编辑定位（选择最优干预层）、方向解耦（最小化无关排序变化）、量级控制（平衡目标达成与性能损失）、行为可达性（判断单头更新能否达成目标）
- 双阶段WSP4Rec框架：①原则引导的程序员（PGP）：LLM基于4条原则定位干预路径，生成权重更新方案；②原则引导的评审员（PGC）：独立LLM校验方案的目标达成率与个性化保留风险，选择保留、重缩放或重新设计更新
- 全程无需交互数据、前向推理或梯度计算，严格符合零数据、零前向约束
### 关键实验
在MIND-large（新闻）、KuaiRec（短视频）两个真实数据集，覆盖6种判别式/生成式推荐架构，对比微调（Full-FT、LoRA-FT等）、无引导WSP等基线：①MIND-large上联合成功率（JSR）达93.3%，相对无引导WSP提升44.8%，相对最强微调基线提升20%；②KuaiRec上JSR达88.9%，是最强微调基线的2倍；③多目标叠加场景下，三目标组合JSR达40%，是无引导WSP的2倍；④零数据下效果优于使用1024条标注样本的微调方案。
### 核心结论
LLM驱动的权重空间编程可以让推荐系统在无需新增标注数据的前提下，快速响应平台策略变化，同时通过理论原则约束大幅降低编辑的副作用，是比重训、重排更灵活的全链路可控调整手段。
