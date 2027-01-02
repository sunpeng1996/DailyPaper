---
title: 'GroovaMusic: An End-to-End Music Generation Agent Built Around a Stable Autoregressive
  Text-to-Music Model with Continuous Representations'
title_zh: GroovaMusic：基于连续表征自回归文本转音乐模型的端到端生成Agent
authors:
- Zhiyu Cui
- Guobin Ma
- Yiyuan Peng
- Ruian Tie
- Lifang Wang
- Xinda Wu
- Haoyu Wang
- Fangqing Teng
- Huan Wang
- Guochen Yu
affiliations:
- Groova Team, Ant Group
arxiv_id: '2612.48515'
url: https://arxiv.org/abs/2612.48515
pdf_url: https://arxiv.org/pdf/2612.48515
published: '2026-12-30'
collected: '2027-01-02'
category: Agent
direction: 生成式Agent 文本转音乐系统优化
tags:
- Text-to-Music
- Autoregressive Model
- Continuous Representation
- Chain-of-Thought
- Reinforcement Learning
- Generative Agent
one_liner: 提出双组件端到端音乐生成Agent，通过多策略缓解自回归连续表征生成的误差累积问题
practical_value: '- 自回归长序列生成场景（如长营销文案、长音频广告）可复用「预训练扰动+多轮RL+中间符号表征CoT」组合策略，缓解误差累积导致的后半段质量劣化问题

  - 多模态用户需求转结构化生成参数的Composer组件可迁移到电商个性化营销素材生成链路，将用户模糊需求自动转换为模型可识别的prompt与生成控制参数

  - 连续表征替代量化表征的思路可复用在音视频广告生成场景，降低细粒度声学/视觉特征损失，提升生成素材的质感与真实度'
score: 7
source: arxiv-cs.MM
depth: abstract
---

### 动机
自回归文本转音乐模型采用连续表征可规避量化导致的细粒度声学损失，且天然支持流式推理降低首音频时延，但存在严重的误差累积问题，易导致长音频后半段生成质量劣化甚至崩溃；同时用户多模态模糊音乐需求无法直接输入模型，需额外的需求解析链路。
### 方法关键点
1. 双组件Agent架构：Composer模块负责将多模态用户请求转换为模型适配的风格prompt、结构化歌词，还支持ABC乐谱生成、校验、修正的CoT推理流程优化旋律；2. Producer模块为连续表征自回归文本转音乐模型，搭配预训练阶段的监督扰动策略、多轮RL优化，缓解自回归误差累积问题。
### 关键结果
相比公开SOTA基线，SongBench平均得分提升0.5、音乐性得分提升0.45，内部GroovaScore整体得分提升0.5，主观专家评分优于多数开源及闭源音乐生成产品。
