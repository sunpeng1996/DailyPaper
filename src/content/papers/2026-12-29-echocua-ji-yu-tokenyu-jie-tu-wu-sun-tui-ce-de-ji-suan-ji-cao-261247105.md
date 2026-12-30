---
title: 'EchoCUA: Accelerating Computer-Use Agents with Lossless Speculation on Tokens
  and Screenshots'
title_zh: EchoCUA：基于token与截图无损推测的计算机操作Agent加速框架
authors:
- Xiangru Jian
- Zhiang Wu
- Lingwei Gu
- Wei Pang
- Jimmy Lin
- Hong Zhang
affiliations:
- University of Waterloo
arxiv_id: '2612.47105'
url: https://arxiv.org/abs/2612.47105
pdf_url: https://arxiv.org/pdf/2612.47105
published: '2026-12-29'
collected: '2026-12-30'
category: Agent
direction: 计算机操作Agent · 推理加速优化
tags:
- Computer-Use-Agent
- Speculative-Decoding
- Inference-Optimization
- Lossless-Acceleration
- Multimodal-LLM
one_liner: 融合混合推测解码与自适应等待机制，无损降低CUA端到端时延最高53.8%
practical_value: '- 针对电商客服Agent、推荐理由/广告文案生成等重复pattern多的场景，可复用EchoTree的同任务历史检索+轻量GRU跨任务推测混合树方案，无需修改模型即可实现1.5x以上无损解码提速

  - 搜索推荐系统、Agent流程中存在外部接口调用、页面跳转等等待间隙的场景，可复用EchoWait的自适应稳定性检测+共享上下文KV cache预填充+取消任务token回收机制，最高降低GPU
  idle率80%以上

  - 业务落地speculative decoding时，优先融合实时历史检索和离线训练轻量草稿的双路候选，比单一来源候选的解码增益高10%~20%'
score: 8
source: arxiv-cs.LG
depth: full_pdf
---

### 动机
计算机操作Agent（CUA）端到端时延高是落地核心瓶颈，现有架构存在两个显著效率漏洞：一是生成token重复率超66%（同任务重复41%+跨任务重复49%）却每次从零解码，现有speculative decoding方案只能覆盖单一场景重复，增益有限；二是固定动作后等待策略导致GPU idle率超44%，要么截图过时影响任务成功率，要么等待冗余增加时延，工业落地迫切需要不损失效果的无损加速方案。

### 方法关键点
- **EchoTree解码加速**：融合同任务历史检索的连续候选、离线训练的81M参数量轻量GRU跨任务草稿，拼成15节点推测树，单轮前向即可批量验证所有候选，全程不修改模型输出，完全无损。
- **EchoWait等待优化**：替换固定延迟为0.5s间隔的截图像素对比自适应稳定检测，等待期间预填充共享上下文KV cache，对未稳定截图提前启动推测推理，取消的推理生成token直接回收为EchoTree的候选草稿。
- 两个模块天然互补，解码提速和空闲时间复用的增益叠加，全程无精度损失。

### 关键实验
在OSWorld桌面Agent、MobileWorld移动端Agent基准上，对比自回归解码（AR）、SuffixDecoding、SSSD等SOTA基线：解码吞吐量提升1.55×~3.09×，端到端任务时间降低39.7%~53.8%，任务成功率与基线持平，GPU idle率最高降低81.3%。

### 最值得记住的一句话
Agent类场景的加速需同时优化推理本身与流程空闲间隙，基于无损推测的跨模块资源复用可在不损失效果的前提下实现显著时延下降。
