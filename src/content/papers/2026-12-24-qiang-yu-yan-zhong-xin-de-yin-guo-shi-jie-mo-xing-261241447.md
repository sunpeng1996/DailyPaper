---
title: Strongly Language-Centric Causal World Models
title_zh: 强语言中心的因果世界模型
authors:
- Shengqu Cai
- Jiuhai Chen
- Zhiyang Xu
- Hansheng Chen
- Boyang Deng
- Ceyuan Yang
- Zhengzhong Liu
- Lvmin Zhang
- Maneesh Agrawala
- Leonidas Guibas
affiliations:
- Stanford University
- Institute of Foundation Models, MBZUAI
- CUHK
arxiv_id: '2612.41447'
url: https://arxiv.org/abs/2612.41447
pdf_url: https://arxiv.org/pdf/2612.41447
published: '2026-12-24'
collected: '2026-12-28'
category: Agent
direction: Agent 世界模型架构优化
tags:
- World_Model
- Causal_Reasoning
- Agent
- LLM
- Multimodal
- Joint_Training
one_liner: 提出双维度强语言中心因果世界模型架构，显著提升序列推演稳定性和记忆能力
practical_value: '- 电商多模态Agent（数字人导购、场景化种草内容生成）可借鉴细粒度文本状态+渲染器解耦架构，由LLM处理因果逻辑，降低长视频生成漂移问题

  - 长序列交互推荐（用户逛店路径推演、营销效果模拟）可复用双维度语言融合思路，用高粒度文本状态记录交互历史，提升长序列推演稳定性

  - 多模态模型联合训练可直接复用跨模态历史注意力共享+端到端联合训练trick，缩小文本与视觉模态的信息差'
score: 7
source: arxiv-cs.AI
depth: abstract
---

### 动机
现有视频世界模型仅将语言作为单片段的浅层prompt，基于像素的因果逻辑建模效率低，长序列推演易出现漂移、历史记忆丢失问题。
### 方法关键点
1. 定义语言中心性双衡量维度：语言粒度（单帧对应文本token数、文本更新频率）、语言融合度（LLM与视频生成器的协同深度）
2. 每隔数帧由LLM生成覆盖全场景细节的高密度文本状态，流匹配视频生成器仅负责渲染文本未明确描述的像素信息
3. 两个模块共享跨模态 interleaved 历史注意力，端到端联合训练，缩小文本与视频模态的信息gap
### 关键结果
在世界模型两大核心挑战（滚动推演稳定性/漂移、历史记忆能力）的评测中，强语言中心设计均实现大幅性能提升
